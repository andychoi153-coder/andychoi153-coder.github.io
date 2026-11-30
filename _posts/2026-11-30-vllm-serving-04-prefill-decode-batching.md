---
title: "vLLM으로 LLM 서빙하기 4편: Prefill·Decode, 배칭 전략, 성능 측정과 튜닝"
date: 2026-11-30 12:33:00 +0900
categories: [tech]
tags: [vLLM, LLM서빙, 성능튜닝, 배칭, PD분리]
description: "LLM 추론의 두 단계인 Prefill과 Decode의 성질 차이, 둘을 분리하는 서빙, 배칭 전략, 그리고 성능을 재고 튜닝하는 방법을 정리합니다."
---

> 시리즈: [1편]({% post_url 2026-11-30-vllm-serving-01-production-architecture %}) → [2편]({% post_url 2026-11-30-vllm-serving-02-foundation %}) → [3편 GPU 가상화와 배포]({% post_url 2026-11-30-vllm-serving-03-gpu-virtualization %}) → **4편 처리량과 지연 시간** → 5편 메모리와 비용 → 6편 운영

## 왜 지금 이 이야기인가

같은 GPU, 같은 모델이라도 설정에 따라 처리량이 몇 배씩 차이 납니다. 그 차이의 대부분은 LLM 추론이 **성질이 전혀 다른 두 단계**로 이루어져 있다는 데서 나옵니다. 이 둘을 이해해야 배칭과 튜닝이 왜 그렇게 동작하는지 보입니다.

## 핵심 정리

### 1. Prefill과 Decode는 다른 종류의 일이다

| | Prefill | Decode |
|---|---|---|
| 하는 일 | 입력 프롬프트 전체를 한 번에 처리하고 KV 캐시를 채움 | 토큰을 하나씩 생성, 매번 KV 캐시를 읽음 |
| 한 번에 처리하는 토큰 | 많음 (입력 길이만큼) | 요청당 1개 |
| 병목 | **연산** (GPU 연산 유닛을 꽉 채움) | **메모리 대역폭** (가중치와 KV 캐시를 매번 읽어야 함) |
| 영향을 주는 지표 | TTFT (첫 토큰까지 시간) | 토큰 간 지연(ITL/TPOT) |

Decode 한 단계는 토큰 하나를 만들기 위해 모델 가중치 전체를 메모리에서 읽어야 합니다. 요청 하나만 처리하면 연산 유닛은 대부분 놀고 메모리 읽기만 하는 셈입니다. 그래서 **여러 요청의 decode를 한 번에 묶으면**, 같은 가중치 읽기로 여러 토큰을 만들 수 있어 효율이 크게 오릅니다. 이것이 배칭의 근본적인 이유입니다.

### 2. 둘이 섞이면 생기는 문제와 Chunked Prefill

문제는 긴 프롬프트의 prefill이 들어오는 순간입니다. 큰 prefill이 GPU를 차지하는 동안, 이미 답을 생성하던 다른 요청들의 decode가 밀려 **글자가 툭 끊기는** 현상이 생깁니다.

vLLM의 **chunked prefill**은 긴 prefill을 작은 조각으로 나눠 decode와 같은 배치에 섞어 넣습니다. 한 단계에 처리할 토큰 예산(`--max-num-batched-tokens`)을 정해 두고, 그 안에서 decode를 먼저 채우고 남는 자리에 prefill 조각을 넣는 방식입니다. 최근 버전의 vLLM에서는 기본으로 켜져 있습니다.

- 토큰 예산을 **작게** 잡으면 decode가 덜 밀려 토큰 간 지연이 안정되지만, prefill이 느려져 TTFT가 늘어납니다.
- **크게** 잡으면 TTFT와 처리량이 좋아지지만 토큰 간 지연이 출렁입니다.

### 3. Prefill·Decode 분리 서빙 (Disaggregated Serving)

한 발 더 나아가면, prefill과 decode를 **아예 다른 GPU(인스턴스)에서** 처리할 수 있습니다.

```
요청 → [Prefill 인스턴스] ── KV 캐시 전송 ──▶ [Decode 인스턴스] → 토큰 스트리밍
```

- 장점: 두 단계가 서로 방해하지 않으므로 TTFT와 토큰 간 지연을 **따로** 맞출 수 있습니다. 각 단계에 맞는 GPU 수와 병렬화 설정을 다르게 줄 수도 있습니다.
- 대가: prefill이 만든 KV 캐시를 decode 쪽으로 빠르게 옮겨야 해서, 빠른 GPU 간 연결(NVLink, RDMA 등)과 전송 계층이 필요합니다. 구성도 훨씬 복잡해집니다.

vLLM은 KV 전송 커넥터(NIXL, LMCache 등)를 통해 이 방식을 지원하고 있고, llm-d 같은 프로젝트가 Kubernetes 위에서의 구성을 다룹니다. 다만 빠르게 바뀌는 영역이라 **사용하는 vLLM 버전의 문서를 먼저 확인**하는 것을 권합니다. 트래픽이 크고 지연 요구가 엄격할 때 고려할 선택지이지, 처음부터 필요한 구조는 아닙니다.

### 4. 배칭 전략과 처리량 최적화

vLLM에서 배칭에 직접 영향을 주는 손잡이들입니다.

| 옵션 | 효과 |
|---|---|
| `--max-num-seqs` | 동시에 실행할 최대 요청 수. 높이면 처리량↑, 요청별 지연↑ |
| `--max-num-batched-tokens` | 한 단계에서 처리할 최대 토큰 수 (chunked prefill 예산) |
| `--max-model-len` | 요청 최대 길이. 줄이면 요청당 KV 캐시 부담↓ → 동시 처리↑ |
| `--gpu-memory-utilization` | KV 캐시에 쓸 메모리 양 |
| `--enable-prefix-caching` | 같은 앞부분을 공유하는 요청의 prefill 재사용 |

동시 처리 수의 실제 상한은 대부분 **KV 캐시 용량**이 정합니다. `--max-num-seqs`를 아무리 높여도 KV 캐시가 차면 요청은 대기하거나 밀려납니다(preemption). 그래서 배칭 튜닝은 결국 5편에서 다룰 메모리 문제와 이어집니다.

### 5. 추론 성능 측정과 튜닝

튜닝은 감이 아니라 측정으로 해야 합니다. vLLM에는 서빙 벤치마크 도구가 들어 있습니다(`vllm bench serve`, 버전에 따라 `benchmarks/benchmark_serving.py`).

측정할 때 지킬 것들입니다.

- **실제 트래픽과 비슷한 입력·출력 길이 분포**를 씁니다. 짧은 질문 위주인지, 긴 문서 요약 위주인지에 따라 결과가 완전히 달라집니다.
- **요청 도착률을 바꿔 가며** 여러 번 잽니다. 처리량은 부하가 올라가면 어느 지점에서 포화되고, 그 직전부터 지연이 급격히 늘어납니다.
- 평균이 아니라 **p50, p95, p99**로 봅니다. 사용자 불만은 꼬리 지연에서 나옵니다.
- 결과를 "우리 SLO(예: TTFT p95 1초 이하) 안에서 낼 수 있는 최대 처리량"으로 정리합니다.

튜닝 순서는 보통 이렇게 갑니다.

1. 기준선 측정 (기본 설정)
2. `--max-model-len`을 실제 필요한 길이로 줄이기
3. `--max-num-seqs`, `--max-num-batched-tokens` 조정하며 SLO 안의 최대 처리량 찾기
4. prefix caching, 양자화(5편) 등으로 메모리 여유 만들기
5. 그래도 부족하면 GPU 추가 또는 PD 분리 검토

## 내 생각

처리량과 지연은 늘 맞바꾸는 관계라서, "가장 빠른 설정"은 없고 **"우리 서비스에 맞는 설정"**만 있습니다. 채팅 서비스라면 TTFT와 토큰 간 지연이 중요하고, 야간 배치 요약이라면 지연은 상관없고 처리량이 전부입니다.

그래서 튜닝 전에 SLO를 숫자로 정하는 일이 가장 먼저라고 생각합니다. 그 숫자가 있어야 "GPU를 더 살지, 설정을 더 만질지"라는 비용 결정을 할 수 있습니다.

## 참고 자료

- [vLLM 문서: 최적화와 튜닝](https://docs.vllm.ai/en/latest/configuration/optimization.html)
- [vLLM 문서: Disaggregated Prefilling](https://docs.vllm.ai/en/latest/features/disagg_prefill.html)
- [DistServe: Disaggregating Prefill and Decoding (OSDI 2024)](https://arxiv.org/abs/2401.09670)
- [Sarathi-Serve: chunked prefill (OSDI 2024)](https://arxiv.org/abs/2403.02310)
