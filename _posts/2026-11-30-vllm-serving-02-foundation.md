---
title: "vLLM으로 LLM 서빙하기 2편: vLLM 구조부터 Docker·Kubernetes 위 첫 API 서빙까지"
date: 2026-11-30 12:31:00 +0900
categories: [tech]
tags: [vLLM, LLM서빙, Docker, Kubernetes, GPU]
description: "vLLM 내부에서 요청이 처리되는 흐름을 보고, Docker와 Kubernetes 위에 vLLM을 띄워 OpenAI 호환 API로 검증하는 과정까지 정리합니다."
---

> 시리즈: [1편 프로덕션 LLM 서빙 아키텍처 이해]({% post_url 2026-11-30-vllm-serving-01-production-architecture %}) → **2편 기초와 실행 환경** → 3편 GPU 가상화와 배포 → 4편 처리량과 지연 시간 → 5편 메모리와 비용 → 6편 운영

## 왜 지금 이 이야기인가

1편에서 "서빙 엔진이 왜 필요한가"를 봤다면, 이번에는 실제로 손에 잡히는 단계입니다. vLLM 안에서 요청이 어떻게 흘러가는지 이해하고, 그걸 컨테이너와 Kubernetes 위에 올려 **API 한 번 호출해 보는 것**까지가 이번 글의 목표입니다. 이후 모든 최적화는 이 기본 구성 위에서 이뤄집니다.

## 핵심 정리

### 1. vLLM 안에서 요청이 처리되는 흐름

vLLM에 요청 하나가 들어오면 대략 이런 순서를 거칩니다.

```
HTTP 요청 (OpenAI 호환 API 서버)
   │
토크나이저: 텍스트 → 토큰
   │
엔진(스케줄러): 대기열에 넣고, 이번 단계에 실행할 요청 묶음을 고름
   │        └─ KV 캐시 블록 관리자: 블록이 남아 있는지 확인·할당
   │
모델 실행기(워커): GPU에서 한 단계 실행 → 다음 토큰 확률
   │
샘플러: temperature, top_p 등으로 다음 토큰 선택
   │
디토크나이저 → 스트리밍 응답
```

여기서 핵심은 **스케줄러**입니다. 매 단계마다 "지금 GPU에 무엇을 올릴지"를 다시 정합니다. 새로 들어온 요청의 입력 처리(prefill)와 이미 생성 중인 요청의 다음 토큰 생성(decode)을 함께 섞고, KV 캐시가 부족하면 일부 요청을 잠시 밀어내기도(preemption) 합니다. 1편에서 말한 continuous batching이 바로 이 스케줄러에서 일어납니다.

모델이 GPU 한 장에 들어가지 않으면 여러 장에 나눠 올립니다.

- **텐서 병렬화(`--tensor-parallel-size`)**: 한 레이어의 연산을 여러 GPU가 나눠 맡습니다. 보통 한 서버 안의 GPU끼리 씁니다.
- **파이프라인 병렬화(`--pipeline-parallel-size`)**: 레이어를 앞뒤로 나눠 여러 GPU(또는 여러 노드)에 배치합니다.

### 2. Docker로 실행 환경 만들기

가장 빠른 시작은 공식 이미지입니다. vLLM은 OpenAI 호환 서버가 들어 있는 `vllm/vllm-openai` 이미지를 제공합니다.

```bash
docker run --gpus all \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  -e HF_TOKEN=$HF_TOKEN \
  -p 8000:8000 \
  --ipc=host \
  vllm/vllm-openai:latest \
  --model Qwen/Qwen2.5-7B-Instruct
```

- `--gpus all`: 호스트의 NVIDIA GPU를 컨테이너에 넘깁니다. 호스트에 NVIDIA 드라이버와 NVIDIA Container Toolkit이 있어야 합니다.
- `-v ~/.cache/huggingface:...`: 모델 가중치를 매번 다시 받지 않도록 캐시를 공유합니다.
- `--ipc=host`: 여러 GPU를 쓸 때 프로세스 간 공유 메모리가 부족하지 않게 합니다.
- 실무에서는 `latest` 대신 **버전 태그를 고정**하는 게 좋습니다. vLLM은 릴리스가 빠르고 옵션 이름이 바뀌기도 합니다.

처음 손대게 되는 옵션은 몇 개뿐입니다.

| 옵션 | 의미 |
|---|---|
| `--gpu-memory-utilization` | GPU 메모리 중 vLLM이 쓸 비율 (기본 0.9). 나머지가 KV 캐시 크기를 결정 |
| `--max-model-len` | 요청 하나의 최대 길이(입력+출력). 줄이면 같은 메모리로 더 많은 요청을 받음 |
| `--tensor-parallel-size` | 모델을 나눠 올릴 GPU 수 |
| `--max-num-seqs` | 한 번에 동시에 처리할 최대 요청 수 |

### 3. Kubernetes와 GPU 실습 환경

여러 서버, 여러 모델로 넘어가면 Kubernetes가 자연스러운 선택입니다. GPU를 쓰려면 준비가 조금 더 필요합니다.

- **NVIDIA GPU Operator**: 드라이버, 컨테이너 툴킷, device plugin, 모니터링 도구(DCGM exporter)를 노드에 한 번에 설치·관리합니다.
- **device plugin**: 노드의 GPU를 `nvidia.com/gpu`라는 자원으로 Kubernetes에 알려 줍니다. 파드는 이 자원을 요청해서 GPU를 받습니다.

가장 단순한 배포는 이런 모양입니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-qwen7b
spec:
  replicas: 1
  selector:
    matchLabels: { app: vllm-qwen7b }
  template:
    metadata:
      labels: { app: vllm-qwen7b }
    spec:
      containers:
        - name: vllm
          image: vllm/vllm-openai:latest   # 실제로는 버전 고정
          args: ["--model", "Qwen/Qwen2.5-7B-Instruct", "--max-model-len", "8192"]
          ports: [{ containerPort: 8000 }]
          resources:
            limits:
              nvidia.com/gpu: 1
          readinessProbe:
            httpGet: { path: /health, port: 8000 }
            initialDelaySeconds: 60
          volumeMounts:
            - { name: shm, mountPath: /dev/shm }
      volumes:
        - name: shm
          emptyDir: { medium: Memory, sizeLimit: 8Gi }
```

주의할 점은 **기동 시간**입니다. 모델 가중치를 내려받고 GPU에 올리는 데 수십 초에서 수 분이 걸립니다. readiness probe의 대기 시간을 넉넉히 주지 않으면, 준비되기 전에 트래픽을 받거나 재시작이 반복됩니다. 가중치를 PVC나 노드 로컬 디스크에 미리 받아 두면 기동이 훨씬 빨라집니다.

### 4. 기본 API 서빙과 검증

서버가 뜨면 OpenAI API와 같은 모양으로 호출할 수 있습니다.

```bash
# 떠 있는 모델 확인
curl http://localhost:8000/v1/models

# 채팅 요청
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen2.5-7B-Instruct",
    "messages": [{"role": "user", "content": "vLLM을 한 문장으로 설명해 줘"}],
    "max_tokens": 128
  }'
```

기존 OpenAI SDK도 주소만 바꾸면 그대로 씁니다.

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")
resp = client.chat.completions.create(
    model="Qwen/Qwen2.5-7B-Instruct",
    messages=[{"role": "user", "content": "안녕"}],
    stream=True,
)
for chunk in resp:
    print(chunk.choices[0].delta.content or "", end="")
```

"됐다"고 판단하기 전에 확인할 것들입니다.

- `/health`가 200을 돌려주는지 (probe용)
- 스트리밍 응답이 끊김 없이 오는지
- 기동 로그에 찍히는 **KV 캐시 용량**(몇 개 토큰분의 블록을 확보했는지)과 최대 동시 처리 가능 수
- `/metrics`에서 Prometheus 지표가 나오는지 (6편에서 본격적으로 씁니다)
- 외부에 열 때는 `--api-key` 옵션이나 앞단 게이트웨이로 인증을 걸었는지

## 내 생각

이 단계는 지루해 보이지만, 나중에 겪는 문제의 상당수가 여기서 생깁니다. 버전을 고정하지 않아서 옵션이 바뀌거나, 기동 시간을 고려하지 않아서 배포 때마다 장애가 나거나, `--max-model-len`을 모델 최대값으로 둬서 동시 처리 수가 기대보다 훨씬 낮게 나오는 식입니다.

특히 기동 로그의 KV 캐시 용량은 꼭 읽어 볼 만합니다. "이 GPU에서 이 모델로 동시에 몇 개를 처리할 수 있는가"라는, 비용과 직결되는 숫자가 처음으로 드러나는 곳이기 때문입니다.

## 참고 자료

- [vLLM 문서: OpenAI 호환 서버](https://docs.vllm.ai/en/latest/serving/openai_compatible_server.html)
- [vLLM 문서: Docker로 배포하기](https://docs.vllm.ai/en/latest/deployment/docker.html)
- [vLLM 문서: Kubernetes 배포](https://docs.vllm.ai/en/latest/deployment/k8s.html)
- [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html)
