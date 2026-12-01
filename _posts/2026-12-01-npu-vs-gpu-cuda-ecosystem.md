---
title: "NPU는 GPU를 이길 수 있을까: 소프트웨어 다음의 병목은 하드웨어다"
date: 2026-12-01 12:20:00 +0900
categories: [tech]
tags: [LLM 서빙, GPU·인프라]
description: "코딩 에이전트와 vLLM 덕분에 NPU의 소프트웨어 격차는 빠르게 줄고 있습니다. vLLM 업스트림 CI가 실제로 어떤 칩에서 돌아가는지 확인하고, 폐쇄형 포크와 플러그인 전략을 비교한 뒤, 남은 병목인 하드웨어 설계·양산과 초기 고객 문제를 짚어 봅니다."
---

## 왜 지금 이 이야기인가

"추론 전용 칩(NPU)은 GPU를 대체할 수 있는가?"라는 질문에 오랫동안 돌아온 답은 하나였습니다. **"칩은 만들 수 있어도 CUDA는 못 만든다."** 하드웨어 성능표가 아무리 좋아도, 모델을 올리고 커널을 짜고 서빙 프레임워크를 맞추는 소프트웨어 작업이 GPU 생태계를 따라가지 못한다는 이야기였습니다.

NPU 회사에서 일하며 이 질문을 매일 마주하는 입장에서, 저는 2026년 말 지금 이 답이 바뀌고 있다고 봅니다. 제 가설은 이렇습니다.

1. **소프트웨어는 더 이상 결정적 병목이 아니다.** vLLM이라는 강력한 오픈소스 서빙 엔진이 있고, 코딩 에이전트가 CUDA 생태계에 쌓인 레퍼런스 코드를 바탕으로 저수준 커널과 펌웨어 코드까지 빠르게 옮겨 준다.
2. **남은 병목은 하드웨어 설계와 양산이다.** 이 영역은 학습할 데이터가 공개돼 있지 않아 아직 자동화되지 않았다. 이걸 먼저 푸는 NPU 회사가 GPU와의 경쟁에서 이길 가능성이 높다.
3. **변수는 초기 구매자다.** 기술이 되더라도 누가 먼저 사 주느냐는 별개의 문제다.
4. 그래도 **엔지니어링 관점에서는 가능하다.**

이 글에서는 이 가설을 자료로 검증해 봅니다. 특히 "소프트웨어가 병목이 아니다"라는 주장이 실제로 맞는지 보려고, vLLM 업스트림 저장소의 CI 설정을 직접 열어 봤습니다(2026년 12월 1일 기준 main, 커밋 `f7a0cc37c2`). 회사 이야기는 공개된 정보만 다룹니다.

## 핵심 정리

### 1. vLLM 업스트림은 코드를 어떻게 머지하나

vLLM의 CI는 GitHub Actions가 아니라 **Buildkite**에서 돌아갑니다. GitHub Actions는 pre-commit, PR 제목 검사, 라벨 관리 같은 가벼운 일만 맡고, 실제 GPU 테스트는 Buildkite 에이전트가 붙은 장비에서 실행됩니다. 흐름을 정리하면 이렇습니다.

- **PR을 올려도 전체 CI가 자동으로 돌지 않습니다.** 첫 PR에 달리는 봇 안내문에 따르면, 쓰기 권한이 있는 리뷰어나 신뢰된 기여자가 `/ci run`(업스트림 CI) 또는 `/amd-ci run`(AMD CI만)이라고 댓글을 달아야 시작됩니다. PR이 승인되거나 `ready` 라벨이 붙으면 작성자도 이 명령을 쓸 수 있고, **새 커밋을 올려도 CI는 자동으로 다시 돌지 않습니다.** GPU 시간이 비싸기 때문입니다.
- **바뀐 파일에 따라 필요한 테스트만 고릅니다.** `.buildkite/ci_config.yaml`은 `test_areas`(기능별 테스트), `image_build`(이미지 빌드), `hardware_tests`(다른 하드웨어) 세 디렉터리를 읽어 파이프라인을 만듭니다. 각 테스트에는 `source_file_dependencies`가 있어서, 예를 들어 어텐션 백엔드를 고치면 어텐션 관련 테스트만 돕니다. 반대로 `Dockerfile`, `setup.py`, `cmake/` 같은 빌드 기반을 건드리면 전체가 돕니다(`run_all_patterns`).
- **테스트는 기록된 실행 시간으로 자동 분할(sharding)** 돼 여러 장비에서 병렬로 돕니다.
- **AMD는 별도 파이프라인입니다.** `test-amd.yaml`(6천 줄이 넘습니다)이 ci-infra 쪽 템플릿으로 렌더링돼 AMD 장비에서 돌고, C++/CUDA 소스(`csrc/`)를 바꾸면 ROCm용으로도 빌드되기 때문에 AMD 전체 테스트가 돕니다.

그리고 이번 글의 주제와 직접 관련된 장면이 하나 있습니다. vLLM은 저장소에 `AGENTS.md`를 두고, **"순수하게 코딩 에이전트가 만든 PR은 허용하지 않는다"**, 사람이 모든 줄을 이해하고 방어해야 하며 테스트 결과를 붙여야 한다고 못 박았습니다. 첫 PR 안내문에는 AI 에이전트에게 "기여 가치가 없으면 PR을 닫으라, 어기면 즉시 차단될 수 있다"는 문구까지 들어 있습니다. 코드를 쓰는 비용이 0에 가까워지자, **병목이 리뷰어의 시간과 CI 장비 시간으로 옮겨 갔다**는 뜻입니다.

### 2. 업스트림 CI에서 실제로 어떤 칩이 돌고 있나

질문은 단순합니다. AMD, TPU, NVIDIA GPU는 vLLM 업스트림의 코드 통합 과정에 **실제 칩으로** 들어가 있을까요? `.buildkite` 설정에서 `device:` 값을 세어 보면 답이 나옵니다.

| 하드웨어 | 업스트림 vLLM CI에서의 위치 | 실제 장비 |
|---|---|---|
| NVIDIA GPU | 기본 파이프라인. `test_areas`에 `:nvidia:` 라벨 테스트 279개 | L4, H100, H200(MIG 18GB·35GB 분할 포함), B200, DGX Spark. GH200은 선택(optional)·실패 허용(soft_fail) |
| AMD Instinct | 별도 AMD 파이프라인(`/amd-ci`). `test_areas`에 `:amd:` 미러 테스트 252개 + `test-amd.yaml` | MI250, MI300, MI355 (1·2·4·8장, 분할 구성 포함) |
| Intel | `hardware_tests` + 별도 Intel 잡 | CPU, XPU(GPU), HPU(Gaudi) |
| Google TPU | **업스트림 Buildkite에 없음.** `vllm/platforms/tpu.py`는 외부 패키지 `tpu_inference`를 불러오는 껍데기 | `vllm-project/tpu-inference` 저장소의 자체 Buildkite에서 TPU v6e, v6e-8, v7x-16 큐 사용 |
| Huawei Ascend NPU | `hardware_tests/ascend_npu.yaml`에 있으나 **주석 처리돼 꺼져 있음**("Ascend 패키지 설치가 고정될 때까지 비활성") | `vllm-ascend` 저장소의 자체 GitHub Actions에서 Ascend A2·A3·A5 러너 사용 |

여기서 읽히는 구조는 분명합니다.

- **NVIDIA와 AMD만 "1급 시민"입니다.** 둘 다 업스트림 코드가 바뀔 때마다 실제 칩 위에서 수백 개의 테스트가 돕니다. AMD가 이 자리에 오른 데에는 MI250부터 MI355까지 장비를 CI에 직접 대고, 6천 줄짜리 파이프라인을 따로 유지하는 비용을 감수한 영향이 큽니다.
- **TPU조차 업스트림 CI에는 없습니다.** 구글은 TPU 지원을 `tpu-inference`라는 별도 저장소로 빼냈고, 거기서 vLLM 커밋을 받아 TPU에서 테스트한 뒤 통과한 커밋을 **LKG(Last Known Good)** 로 승격하는 방식을 씁니다(`integration_promote.yml`). 즉 "업스트림이 TPU를 깨뜨리면 TPU 팀이 쫓아가서 고친다"는 구조입니다.
- **Ascend는 한때 업스트림 CI에 발을 들였지만 지금은 꺼져 있습니다.** 대신 `vllm-ascend` 쪽이 업스트림 테스트 일부를 골라(`_selected_tests_upstream.yaml`) 자기 장비에서 돌립니다.

그럼 업스트림은 플러그인 쪽을 전혀 신경 쓰지 않을까요? 그렇지는 않습니다. `test_areas/plugins.yaml`에는 **가짜 플랫폼 플러그인(`vllm_add_dummy_platform`)을 설치해 플러그인 인터페이스가 깨지지 않았는지 확인하는 테스트**가 L4와 MI250에서 돕니다. 정리하면, 업스트림은 **"플러그인이 꽂히는 소켓의 모양"까지만 보장**하고, 그 소켓에 꽂힌 실제 NPU가 잘 도는지는 각 하드웨어 회사가 책임지는 구조입니다.

### 3. 폐쇄형 포크 vs 업스트림 플러그인

NPU 회사가 vLLM을 지원하는 방법은 크게 두 가지입니다.

- **A. 폐쇄형 포크**: vLLM을 통째로 가져와 사내 저장소에서 NPU 코드를 직접 섞고, 사내 CI로 검증해 배포한다.
- **B. 업스트림 플러그인**: vLLM 본체는 그대로 두고, `vllm.platform_plugins` 엔트리포인트로 NPU용 `Platform`, Worker, ModelRunner, 어텐션 백엔드를 끼워 넣는다. 2025년 5월 Ascend 팀이 vLLM 블로그에 정리한 방식이고(RFC #11162), IBM Spyre, 구글 TPU, 그리고 리벨리온의 공개 저장소 `vllm-rbln`도 이 방식입니다.

| 기준 | A. 폐쇄형 포크 | B. 업스트림 플러그인 |
|---|---|---|
| 초기 속도 | 빠름. 본체 어디든 고칠 수 있음 | 느림. 플러그인 인터페이스가 허락하는 범위만 |
| 하드웨어 기밀 | 강함. 모든 코드를 숨길 수 있음 | 플러그인 코드는 공개, 컴파일러·런타임은 따로 숨길 수 있음 |
| 업스트림 추종 비용 | 매우 큼. 버전마다 대규모 rebase·충돌 해결 | 중간. 인터페이스 변경분만 따라가면 됨 |
| 신기능 도입 속도 | 뒤처지기 쉬움(사내 인력 = 상한) | 커뮤니티 기능을 거의 그대로 받음 |
| 고객 신뢰 | "우리만 쓰는 vLLM" → 락인 우려 | "pip install vllm + 플러그인" → 진입 장벽 낮음 |
| CI 부담 | 전부 사내. 업스트림 테스트 재사용 어려움 | 업스트림이 인터페이스를 지켜 주고, 자사 CI는 하드웨어 검증에 집중 |
| 영향력 | 없음 | 인터페이스 RFC에 의견을 낼 수 있음 |

코딩 에이전트는 이 표의 계산을 바꿉니다. 포크의 가장 큰 비용인 **"매 버전마다 rebase하고 충돌을 푸는 일"은 에이전트가 가장 잘하는 종류의 일**입니다. 그래서 포크 전략이 예전보다 덜 나빠진 건 사실입니다. 하지만 에이전트가 고친 코드가 맞는지 확인하려면 결국 **NPU 실물 위에서 테스트가 돌아야** 합니다. rebase가 빨라질수록 검증 장비가 병목이 됩니다.

공개된 사례를 보면 업계는 이미 답을 냈습니다. TPU, Ascend, Spyre, 리벨리온 모두 플러그인 쪽을 택했고, 기밀이 필요한 부분(컴파일러, 펌웨어, 드라이버)은 플러그인 밖의 별도 패키지로 둡니다. `vllm-rbln`도 README에 사전 요구 사항으로 `rebel-compiler`를 따로 적어 두는 구조입니다. 즉 현실적인 정답은 **"서빙 계층은 열고, 하드웨어 계층은 닫는" 혼합형**입니다.

다만 플러그인에도 대가가 있습니다. 2026년 12월 1일 기준 vLLM 최신 릴리스는 **v0.34.0**인데, `vllm-rbln` main의 의존성은 **vllm 0.31.0**에 고정돼 있습니다. 업스트림 CI에 내 칩이 없다는 건, 업스트림이 바뀔 때마다 **내가 쫓아가야 한다**는 뜻이고, 그 간격이 곧 고객이 체감하는 "GPU보다 늦은 신기능"입니다. TPU의 LKG 방식이나 Ascend의 선택 테스트 방식은 모두 이 간격을 줄이려는 장치입니다.

### 4. "소프트웨어는 병목이 아니다"는 어디까지 맞나

여기까지 보면 원래 가설을 조금 다듬어야 합니다.

**맞는 부분.** 모델 하나를 새 칩에 올리는 데 필요한 코드량은 극적으로 줄었습니다. vLLM이 스케줄러, KV 캐시 관리, OpenAI 호환 API, 배칭을 다 제공하고, 하드웨어 회사는 플랫폼 플러그인과 커널만 채우면 됩니다. 커널과 펌웨어도 CUDA와 Triton으로 쓰인 레퍼런스 구현이 넘쳐나서, 에이전트가 "이 CUDA 커널을 우리 ISA로 옮겨 줘" 같은 일을 상당 부분 해 줍니다.

**고쳐야 할 부분.** 병목이 사라진 게 아니라 **"코드 작성"에서 "하드웨어 위 검증"으로 이동**했습니다.

- vLLM 업스트림조차 에이전트 PR을 제한하고, 전체 CI를 수동 승인으로 돌립니다. 코드보다 **검증 시간이 희소 자원**이라는 증거입니다.
- NVIDIA와 AMD가 1급 시민인 이유는 코드가 좋아서가 아니라 **업스트림 CI에 장비를 대고 있어서**입니다. NPU 회사가 이 자리를 얻으려면 장비, 운영 인력, 불안정한 테스트를 관리할 각오가 필요합니다. Ascend가 한번 들어갔다가 꺼진 사례가 그 난이도를 보여 줍니다.
- 정확도 문제는 에이전트가 혼자 끝내기 어렵습니다. 수치 오차, 양자화, 컴파일러 버그는 실제 칩에서 모델 품질을 재 봐야 드러납니다.

그래서 저는 가설을 이렇게 고쳐 쓰고 싶습니다. **"소프트웨어 작성은 더 이상 병목이 아니다. 하드웨어가 소프트웨어 검증 루프 안에 얼마나 빨리 들어가느냐가 새 병목이다."** 이건 결국 칩을 얼마나 많이, 빨리 만들어 CI와 고객에게 깔 수 있느냐, 즉 다음 절의 하드웨어 문제와 연결됩니다.

### 5. 진짜 남은 병목: 하드웨어 설계와 양산 데이터

하드웨어 설계 쪽에서도 에이전트는 빠르게 들어오고 있습니다. 2026년 9월 Tom's Hardware 정리에 따르면 Cadence(ChipStack 등), Synopsys(AgentEngineer), Siemens(Questa One, Fuse) 모두 "자율 설계 엔지니어"를 내세웠습니다. 하지만 같은 기사가 지적하는 한계가 가설을 뒷받침합니다.

- 에이전트가 잘하는 곳은 **프런트엔드**(RTL 생성, 테스트벤치, 시뮬레이션, 디버그)입니다.
- 합성, 배치·배선 같은 **백엔드는 물리 기반이고 계산량에 묶여 있어** 이득이 훨씬 작습니다.
- **제조와 수율은 아예 다뤄지지 않았고**, 중요한 승인 지점은 여전히 사람이 맡습니다. 발표된 속도 향상 수치도 대부분 벤더 자체 수치입니다.

이유는 가설 그대로 **데이터**입니다. RTL은 오픈소스와 교과서에 예시가 많지만, 공정별 수율, 패키징 불량, HBM 적층 문제, 열·전력 특성 데이터는 파운드리와 메모리 회사 안에만 있습니다. 공개 코드로 학습한 에이전트가 이 영역을 바로 자동화하기는 어렵습니다.

여기서 한 가지는 덧붙이고 싶습니다. 팹리스 NPU 회사는 이 데이터를 **직접 갖고 있지 않습니다.** 리벨리온도 칩을 삼성 파운드리에서 생산하고, HBM은 삼성·SK하이닉스에서 받습니다(공개 보도 기준, REBEL-Quad는 삼성 4나노, HBM3E 144GB). 그러니 "이 문제를 해결한다"는 건 혼자 데이터를 쌓는 일이라기보다, **파운드리·메모리 회사와 얼마나 깊이 데이터를 주고받는 관계를 만드느냐**의 문제에 가깝습니다. 리벨리온이 삼성, SK하이닉스와 HBM 베이스 다이 공동 설계를 탐색하고 있다는 보도(아직 탐색 단계)는 그 방향의 신호입니다.

그리고 설계 다음에는 **공급**이 있습니다. 2026년 3월 투자 발표 때 리벨리온 박성현 대표는 "메모리를 구하기가 쉽지 않다, 그런데 수요는 매우 크다"고 말했습니다. GPU 회사와 같은 HBM을 두고 경쟁하는 한, 메모리 배정 물량 자체가 병목이 될 수 있습니다.

### 6. 변수: 초기 구매자

기술이 준비돼도 누군가 첫 대량 주문을 해 줘야 합니다. 공개된 리벨리온의 흐름은 이 변수를 잘 보여 줍니다.

- 1세대 ATOM은 2023년 양산됐고, SK텔레콤의 AI 서비스(에이닷)에 쓰였습니다.
- 2026년 3월 4억 달러 규모 pre-IPO 투자를 받아 누적 약 8.5억 달러를 모았고(기업가치 약 23억 달러 보도), 삼성·SK하이닉스·아람코가 투자자로 이름을 올렸습니다.
- 미국을 주력 시장으로 삼아 대형 AI 연구소를 대상으로 PoC를 진행 중이라고 밝혔고, 2027년 상반기 상장을 목표로 하고 있습니다.

초기 고객은 대부분 **국가 전략, 전략적 투자자, 통신사**처럼 "GPU 대안이 있어야 하는 이유"가 있는 곳입니다. 이건 출발점으로는 좋지만, 순수하게 토큰당 비용만 보는 클라우드 고객을 데려오는 건 다른 싸움입니다. 그 고객들은 "GPU에서 되는 최신 모델이 오늘 이 칩에서도 되는가"를 묻고, 이 질문이 다시 3~4절의 **업스트림 추종 속도** 문제로 돌아옵니다.

### 7. 반대편의 데이터

공정하게 보려면 가설에 불리한 사실도 적어야 합니다.

- **업스트림 CI의 문은 좁습니다.** 구글처럼 자원이 많은 회사도 TPU를 업스트림 CI 밖에서 관리합니다. "vLLM이 있으니 소프트웨어는 끝났다"는 말은 NVIDIA·AMD에만 온전히 해당합니다.
- **NVIDIA도 에이전트를 씁니다.** 소프트웨어 작성 비용이 모두에게 똑같이 떨어진다면, 기존 생태계 위에서 더 빨리 움직이는 쪽은 여전히 NVIDIA입니다. 에이전트는 격차를 줄이는 동시에 선두의 속도도 올립니다.
- **추론도 점점 GPU 친화적으로 바뀝니다.** 거대 MoE, 긴 컨텍스트, 분리형(disaggregated) 서빙처럼 새 기법이 나올 때마다 첫 구현은 CUDA에서 나오고, NPU는 이를 따라가야 합니다.
- **하드웨어 에이전트도 언젠가 백엔드로 갑니다.** EDA 3사가 데이터를 가진 파운드리와 손잡으면, "하드웨어 데이터 격차"가 NPU 스타트업만의 기회가 아니라 큰 회사의 무기가 될 수 있습니다.

## 내 생각

정리하면, 원래 가설의 큰 줄기에는 동의하되 두 군데를 고쳐 쓰고 싶습니다.

- **소프트웨어 병목은 "작성"에서 "검증"으로 옮겨 갔습니다.** 에이전트 덕분에 vLLM 플러그인, 커널, 펌웨어를 쓰는 비용은 크게 줄었지만, 그 코드가 맞는지는 실제 칩 위에서만 확인됩니다. 그래서 NPU 회사에게 가장 중요한 소프트웨어 지표는 기능 개수가 아니라 **"업스트림 릴리스 후 며칠 만에 우리 칩에서 같은 기능이 도는가"** 라고 봅니다. TPU의 LKG 승격처럼 업스트림 커밋을 매일 자사 칩에서 돌리는 체계가 그 시작입니다.
- **하드웨어 병목은 "데이터를 가진 파트너와의 관계" 문제입니다.** 팹리스가 양산 데이터를 혼자 가질 수는 없으니, 파운드리·메모리 회사와 데이터를 공유하는 깊이가 곧 경쟁력입니다.

전략 측면에서는, 폐쇄형 포크보다 **"서빙은 업스트림 플러그인으로 열고, 컴파일러·펌웨어는 닫는" 혼합형**이 맞다고 봅니다. 에이전트가 rebase 비용을 낮춰 줘도, 고객이 원하는 건 "pip install vllm"으로 시작하는 경험이고, 커뮤니티의 신기능을 공짜로 받는 효과가 포크의 자유보다 큽니다. 장기적으로는 AMD처럼 **업스트림 CI에 실제 칩을 대는 것**까지 가야 1급 시민이 될 수 있습니다.

그래서 결론은 이렇습니다. **엔지니어링 관점에서 NPU가 추론 시장에서 GPU와 겨룰 가능성은 충분히 있습니다.** 소프트웨어의 해자는 생각보다 빨리 얕아지고 있고, 추론은 학습보다 워크로드가 단순해 전용 칩의 효율이 빛나는 영역입니다. 다만 승부는 칩 성능표가 아니라 **검증 루프의 속도, 파트너와의 데이터, 그리고 첫 고객**에서 갈릴 것입니다. 앞으로 볼 지표는 세 가지입니다. NPU 플러그인이 업스트림 vLLM 버전을 따라잡는 간격, 업스트림 CI의 `hardware_tests`에 NPU가 다시 켜지는지, 그리고 전략적 투자자가 아닌 순수 상업 고객의 대량 주문이 나오는지입니다.

## 참고 자료

- [vLLM 저장소 `.buildkite/` (커밋 f7a0cc37c2)](https://github.com/vllm-project/vllm/tree/f7a0cc37c2/.buildkite): `ci_config.yaml`, `test_areas/`, `hardware_tests/`, `test-amd.yaml`
- [vLLM `.buildkite/hardware_tests/ascend_npu.yaml`](https://github.com/vllm-project/vllm/blob/f7a0cc37c2/.buildkite/hardware_tests/ascend_npu.yaml)
- [vLLM `.buildkite/test_areas/plugins.yaml`](https://github.com/vllm-project/vllm/blob/f7a0cc37c2/.buildkite/test_areas/plugins.yaml)
- [vLLM `vllm/platforms/tpu.py`](https://github.com/vllm-project/vllm/blob/f7a0cc37c2/vllm/platforms/tpu.py)
- [vLLM `AGENTS.md`](https://github.com/vllm-project/vllm/blob/f7a0cc37c2/AGENTS.md)
- [vLLM `.github/workflows/new_pr_bot.yml` (첫 PR 안내문, `/ci run`·`/amd-ci run`)](https://github.com/vllm-project/vllm/blob/f7a0cc37c2/.github/workflows/new_pr_bot.yml)
- [Introducing vLLM Hardware Plugin, Best Practice from Ascend NPU (vLLM 블로그, 2025-05-12)](https://vllm.ai/blog/2025-05-12-hardware-plugin)
- [RFC: Hardware pluggable (vllm-project/vllm #11162)](https://github.com/vllm-project/vllm/issues/11162)
- [vllm-project/tpu-inference](https://github.com/vllm-project/tpu-inference), [Buildkite 개발자 가이드](https://docs.vllm.ai/projects/tpu/en/latest/developers_guide/buildkite/)
- [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)
- [RBLN-SW/vllm-rbln](https://github.com/RBLN-SW/vllm-rbln)
- [The state of agentic AI in chip design tools in 2026 (Tom's Hardware, 2026-09-30)](https://www.tomshardware.com/tech-industry/semiconductors/the-state-of-agentic-ai-in-chip-design-tools-in-2026-cadence-synopsys-and-siemens-all-pitch-autonomous-engineers)
- [Rebellions closes $400M pre-IPO round at a $2.34B valuation (TNW, 2026-03-30)](https://thenextweb.com/news/rebellions-closes-400m-pre-ipo-round-at-a-2-34b-valuation)
- [Rebellions targets IPO in early 2027 (Hargreaves Lansdown, 2026-07-08)](https://www.hl.co.uk/shares/stock-market-news/company--news/rebellions-targets-ipo-in-early-2027)
- [Rebellions bets on memory-centric AI inference (Jon Peddie Research)](https://www.jonpeddie.com/news/rebellions-bets-on-memory-centric-ai-inference/)
