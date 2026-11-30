---
title: "LLMOps 시대, Kubernetes와 Docker는 계속 'OS'로 남을까"
date: 2026-11-30 13:10:00 +0900
categories: [tech]
tags: [GPU·인프라, LLM 서빙]
description: "vLLM과 llm-d가 스스로 운영 최적화 도구가 되어 가는 흐름 속에서, 인프라의 OS 역할을 하던 Kubernetes와 Docker의 자리가 어떻게 바뀌고 있는지 자료로 짚어 봅니다."
---

## 왜 지금 이 이야기인가

지난 10년 동안 Kubernetes는 사실상 **데이터센터의 운영체제**였습니다. 서버가 몇 대든 하나의 컴퓨터처럼 다루게 해 주고, Docker 컨테이너는 그 위에서 돌아가는 "프로그램" 단위였습니다.

그런데 LLM 서빙이 커지면서 이상한 일이 생기고 있습니다. 원래 Kubernetes가 하던 일들, 즉 **스케줄링, 메모리 관리, 로드밸런싱, 장치 할당**을 LLM 서빙 도구들이 하나씩 직접 하기 시작했습니다. vLLM은 GPU 안에서 운영체제처럼 동작하고, llm-d는 Kubernetes의 네트워크 계층 역할을 가져가더니 2026년에는 Kubernetes 없이도 돌아가는 모드를 내놓았습니다.

이 글은 이런 질문에서 출발합니다. **LLMOps 도구가 운영의 핵심을 모두 가져간다면, Kubernetes와 Docker는 앞으로도 "OS"로 남을까?** 제 가설과, 그 가설을 지지하는 자료와 반대하는 자료를 함께 정리해 봅니다.

## 핵심 정리

### 1. vLLM은 GPU 위의 작은 리눅스가 되어 가고 있다

[vLLM 시리즈]({% post_url 2026-11-30-vllm-serving-01-production-architecture %})에서 다룬 vLLM의 핵심 기능들을 운영체제 교과서 옆에 놓으면 거의 일대일로 맞아떨어집니다.

| 운영체제(리눅스)가 하는 일 | vLLM이 GPU 안에서 하는 일 |
|---|---|
| 가상 메모리와 페이지 테이블 | **PagedAttention**: KV 캐시를 블록(페이지) 단위로 관리 |
| 공유 페이지, 페이지 캐시 | **Prefix caching**: 같은 앞부분의 KV 블록을 여러 요청이 공유 |
| 프로세스 스케줄러 | **Continuous batching 스케줄러**: 매 단계 실행할 요청을 다시 고름 |
| 스왑, 선점 | **Preemption**: 메모리가 모자라면 요청을 밀어내고 CPU로 옮기거나 다시 계산 |
| 계층형 저장소 (RAM → 디스크) | **KV 캐시 오프로딩**: GPU → CPU → SSD/원격 저장소 |

실제로 vLLM의 PagedAttention 논문은 제목과 본문에서 운영체제의 가상 메모리와 페이징에서 아이디어를 가져왔다고 밝힙니다. 즉 vLLM은 "GPU라는 컴퓨터를 위한 운영체제"를 처음부터 다시 만든 셈입니다. 리눅스가 CPU와 메모리의 활용률을 끌어올려 온 것처럼, vLLM은 GPU와 HBM의 활용률을 끌어올리는 방향으로 진화하고 있습니다.

### 2. llm-d는 Kubernetes의 네트워크 계층을 흡수하고 있다

llm-d는 2025년 5월 Red Hat Summit에서 Red Hat이 CoreWeave, Google Cloud, IBM Research, NVIDIA와 함께 시작한 분산 추론 프로젝트입니다. 출발점은 분명히 **"Kubernetes-native"**였습니다.

흐름을 순서대로 보면 이렇습니다.

1. **Gateway API Inference Extension (2025)**: Kubernetes 공식 프로젝트로, 기존 게이트웨이(Envoy 기반)에 LLM 전용 라우팅을 붙였습니다. 게이트웨이가 요청을 받으면 Envoy의 `ext_proc`으로 **EPP(Endpoint Picker)**에 물어보고, EPP가 각 vLLM 인스턴스의 KV 캐시 사용률, prefix 캐시 상태, LoRA 어댑터 같은 지표를 보고 "이 요청은 저 파드로 보내라"고 알려 줍니다. 일반 로드밸런서는 모르는 정보입니다.
2. **EPP가 llm-d로 이동**: 이후 EPP 코드와 관련 API는 llm-d의 `llm-d-router`로 옮겨졌고, Kubernetes 쪽 저장소에는 `InferencePool` API와 프로토콜만 남았습니다. 공식 프로젝트 문서도 프로덕션에서는 llm-d-router 같은 EPP를 쓰라고 안내합니다. **라우팅의 두뇌가 Kubernetes 프로젝트 밖으로 나간 것**입니다.
3. **Kubernetes 없는 llm-d (2026년 5월)**: llm-d는 "Running llm-d without Kubernetes"라는 글과 함께 파일 기반 엔드포인트 탐색 기능을 내놓았습니다. EPP가 API 서버, CRD, RBAC, kubeconfig 없이 `endpoints.yaml` 파일만 보고 라우팅합니다. KV 캐시 기반 점수, prefix 캐시 친화도, 과부하 차단, Prefill·Decode 분리까지 그대로 동작합니다. 동기로는 Slurm을 쓰는 HPC 센터, 강화학습 프레임워크, 벤치마크 환경을 들었습니다.

Envoy는 여전히 쓰이지만, 역할이 "Kubernetes 게이트웨이의 일부"에서 "EPP가 시키는 대로 패킷을 넘기는 데이터 평면"으로 바뀌었습니다. 결정은 EPP가 하고, 그 EPP는 이제 Kubernetes가 없어도 됩니다.

### 3. GPU 장치 계층: Docker 전용 배관에서 표준 스펙으로

GPU를 컨테이너에 넣는 방식도 바뀌었습니다.

- **예전**: NVIDIA GPU를 컨테이너에서 쓰려면 Docker에 `nvidia-container-runtime`이라는 전용 런타임과 훅을 끼워 넣어야 했습니다. "GPU 컨테이너 = Docker + NVIDIA 런타임"이라는 공식이 있었고, 이 배관이 Docker의 존재 이유 중 하나였습니다.
- **CDI (Container Device Interface)**: 장치를 컨테이너에 연결하는 방법(장치 노드, 마운트할 라이브러리, 실행할 훅)을 **런타임과 무관한 표준 스펙 파일**로 적어 두는 방식입니다. NVIDIA Container Toolkit은 v1.12부터 `nvidia-ctk cdi generate`로 이 파일을 만들어 주고, 런타임이 CDI만 이해하면 어떤 런타임이든 같은 방식으로 GPU를 붙일 수 있습니다. NVIDIA 문서는 CDI만 쓰는 장비에서는 기존 런타임 훅이 필요 없다고 안내합니다.
- **DRA (Dynamic Resource Allocation)**: Kubernetes 1.34(2025년 8월)에서 GA가 되었습니다. 기존 device plugin이 "GPU 몇 장"만 셀 수 있었다면, DRA는 GPU, MIG 조각, 다중 노드 NVLink 같은 장치를 **속성과 제약 조건까지 표현해 요청**할 수 있습니다. NVIDIA DRA 드라이버 문서는 DRA를 device plugin 구조 자체를 대체하는 것이라고 설명합니다.

한 가지 짚고 갈 점이 있습니다. CDI는 커널을 직접 여는 기술은 아닙니다. 이미 설치된 드라이버 위에서 "이 장치를 컨테이너에 이렇게 연결하라"는 설명서를 표준화한 것입니다. 하지만 그 결과가 중요합니다. **GPU를 다루는 지식이 Docker라는 특정 제품에서 빠져나와 표준 스펙과 Kubernetes API로 옮겨 갔습니다.** Kubernetes는 이미 2022년 1.24에서 Docker 전용 연결 계층(dockershim)을 제거했고, 이제 GPU 배관에서도 Docker가 특별할 이유가 줄었습니다. 컨테이너 런타임은 누구나 바꿔 끼울 수 있는 부품이 되었습니다.

### 4. 코딩 에이전트와 "from scratch"의 귀환

여기에 하나의 흐름이 더 겹칩니다. 예전에는 범용 플랫폼(Kubernetes, Docker) 위에 얹는 것이 합리적이었습니다. 직접 만드는 비용이 너무 컸기 때문입니다. 그런데 코딩 에이전트가 등장하면서 **특정 목적에 맞는 시스템을 처음부터 짜는 비용**이 크게 내려가고 있습니다.

llm-d의 Kubernetes 없는 모드도 같은 결을 보입니다. 범용 오케스트레이터의 서비스 탐색 대신 파일 하나, 범용 로드밸런서 대신 LLM 지표를 아는 EPP. "범용 계층을 빌려 쓰기"보다 "필요한 만큼만 직접 짓기"가 다시 선택지가 되고 있습니다. 이 부분은 데이터로 증명하기 어려운 **제 관점**이지만, 방향은 일관됩니다.

### 5. 반대편의 데이터: Kubernetes는 아직 줄어들지 않았다

공정하게 보려면 반대 데이터도 봐야 합니다.

- CNCF의 2025년 연례 설문(2026년 1월 발표)에서, 컨테이너를 쓰는 조직의 **82%가 Kubernetes를 프로덕션에서 운영**합니다. 2023년 66%에서 오히려 늘었습니다.
- 생성형 AI 모델을 직접 호스팅하는 조직의 **66%가 추론의 일부 또는 전부를 Kubernetes에서** 돌립니다. CNCF는 이 결과를 두고 Kubernetes를 "AI의 사실상 운영체제"라고 표현했습니다.
- 다만 **44%는 아직 AI/ML 워크로드를 Kubernetes에서 돌리지 않습니다.** 아직 정해지지 않은 땅이 넓다는 뜻이기도 합니다.
- 무엇보다 llm-d 스스로 "Kubernetes 없이" 글에서 **대규모 프로덕션에는 여전히 Kubernetes를 권장**한다고 밝혔습니다. 우선순위 기반 흐름 제어나 모델 이름 재작성 같은 기능은 Kubernetes CRD로만 설정되고, 장애가 난 워커를 찾아 파일을 고치는 일은 "주변 오케스트레이터의 몫"이라고 적었습니다.

즉 지금 일어나는 일은 Kubernetes가 사라지는 것이라기보다, **Kubernetes가 하던 일 중 LLM에 특화된 부분이 위로 빠져나가는 것**에 가깝습니다.

## 내 생각

그래서 저는 "vLLM과 llm-d가 Kubernetes와 리눅스를 대체한다"를 이렇게 다시 쓰고 싶습니다.

```
예전:  [앱]  →  [Docker]  →  [Kubernetes = 데이터센터 OS]  →  [리눅스]  →  [CPU]
지금:  [에이전트·앱]  →  [llm-d = 추론 트래픽의 OS]  →  [vLLM = GPU의 OS]  →  [GPU]
                         (Kubernetes·리눅스·런타임은 그 아래의 '배관')
```

- **가치가 있는 결정**(어느 GPU로 보낼지, 어떤 요청을 먼저 할지, 메모리를 어떻게 나눌지)은 LLM을 아는 계층으로 올라가고 있습니다. vLLM은 GPU 안에서, llm-d는 GPU들 사이에서 그 결정을 합니다.
- **Kubernetes와 리눅스는 없어지기보다 보이지 않게 될 가능성**이 큽니다. 리눅스가 오늘날 대부분의 서버에서 "당연히 있는 것"이 된 것처럼, Kubernetes도 노드와 장치를 빌려주는 바닥 계층으로 내려앉는 그림입니다.
- **Docker는 가장 먼저 존재감이 옅어지는 계층**이라고 봅니다. dockershim 제거, CDI 표준화, DRA로 이어지는 흐름은 "컨테이너 런타임은 교체 가능한 부품"이라는 방향을 분명히 하고 있습니다.
- 그리고 코딩 에이전트가 "직접 짓는 비용"을 계속 낮춘다면, 대규모 추론만을 위한 시스템이 Kubernetes를 아예 건너뛰는 사례는 늘어날 것입니다. llm-d의 no-Kubernetes 모드는 그 첫 신호로 볼 만합니다.

다만 오케스트레이션의 지루한 부분, 즉 장애 감지, 배포, 권한, 여러 팀의 자원 공유는 여전히 누군가 해야 합니다. 지금은 그 "누군가"가 Kubernetes입니다. 앞으로 2~3년 동안 볼 지표는 두 가지라고 생각합니다. llm-d가 Slurm·Ray 같은 다른 오케스트레이터용 탐색 기능을 실제로 내놓는지, 그리고 CNCF 설문에서 AI 추론의 Kubernetes 비중이 계속 오르는지입니다. 둘이 엇갈리기 시작하면, 이 글의 가설이 맞아 가고 있다는 신호일 겁니다.

## 참고 자료

- [Running llm-d without Kubernetes (llm-d 블로그, 2026-05-26)](https://llm-d.ai/blog/running-llm-d-without-kubernetes)
- [llm-d 문서: No-Kubernetes Deployment](https://llm-d.ai/docs/infrastructure/no-kubernetes-deployment)
- [llm-d-router (GitHub)](https://github.com/llm-d/llm-d-router)
- [Red Hat Launches the llm-d Community (2025-05-20)](https://llm-d.ai/blog/llm-d-press-release)
- [Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/)
- [Introducing Gateway API Inference Extension (Kubernetes 블로그, 2025-06-05)](https://kubernetes.io/blog/2025/06/05/introducing-gateway-api-inference-extension/)
- [NVIDIA Container Toolkit: Support for Container Device Interface](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html)
- [Container Device Interface 스펙](https://github.com/cncf-tags/container-device-interface)
- [Kubernetes v1.34: DRA has graduated to GA (2025-09-01)](https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/)
- [DRA Driver for NVIDIA GPUs](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/)
- [CNCF Annual Cloud Native Survey 발표 (2026-01-20)](https://www.cncf.io/announcements/2026/01/20/kubernetes-established-as-the-de-facto-operating-system-for-ai-as-production-use-hits-82-in-2025-cncf-annual-cloud-native-survey/)
- [Efficient Memory Management for LLM Serving with PagedAttention (SOSP 2023)](https://arxiv.org/abs/2309.06180)
