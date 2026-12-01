---
title: "FDE, 모호한 경계에서 오너십을 진다는 것: AX 시대의 '인간 에이전트'"
date: 2026-12-01 12:40:00 +0900
categories: [tech]
tags: [FDE·AX]
description: "Palantir에서 시작해 OpenAI·Anthropic으로 퍼진 FDE(Forward Deployed Engineer)라는 직무를 기원과 채용 공고, 연구 자료로 정리하고, 레거시 회사가 AI 네이티브로 바뀌는 AX 과정에서 FDE가 정치와 암묵지를 푸는 '인간 에이전트' 역할을 한다는 관점을 근거와 함께 짚어 봅니다."
---

## 왜 지금 이 이야기인가

최근 FDE Field Forum에서 "모호한 경계, 명확한 오너십: FDE의 현장 문제 해결"이라는 제목으로 30분 발표를 했습니다. 저는 NPU 회사에서 AI Deployed Engineer, 흔히 말하는 **FDE(Forward Deployed Engineer)**로 일하고 있고, 이 글은 그 발표를 글로 풀면서 한 가지 관점을 더한 것입니다.

FDE는 2025년부터 갑자기 "가장 뜨거운 직무"가 됐습니다. 그런데 막상 FDE가 무엇을 하는 사람이냐고 물으면 답이 회사마다 다릅니다. 컨설턴트 같기도 하고, SI 엔지니어 같기도 하고, 세일즈 엔지니어를 새 이름으로 부르는 것 같기도 합니다.

이 글에서 다루는 질문은 두 가지입니다.

1. **FDE는 무엇이고, 왜 지금 필요해졌나?** 기원(Palantir), 지금 회사들이 정의하는 방식(OpenAI, Anthropic, Palantir), 그리고 비판까지 자료로 정리합니다.
2. **AX(AI Transformation) 과정에서 FDE는 어떤 역할을 하나?** 레거시 회사가 에이전트 기반, AI 네이티브 회사로 바뀌려면 결국 문서에 없는 **정치와 암묵지**를 풀어야 하고, 그 일을 하는 사람이 FDE, 즉 **"인간 에이전트"**라는 제 관점을 근거와 함께 검토해 봅니다.

## 핵심 정리

### 1. FDE의 기원: Palantir의 "Delta"

FDE라는 직무는 2010년대 초 **Palantir**에서 만들어졌습니다. Pragmatic Engineer의 Gergely Orosz 정리에 따르면 Palantir 안에서는 이 역할을 **"Delta"**라고 불렀고, 2016년 무렵까지는 일반 소프트웨어 엔지니어보다 FDE가 더 많았다고 합니다.

Palantir가 직접 쓴 "Dev versus Delta" 글의 구분이 가장 깔끔합니다.

| 구분 | Dev (제품 엔지니어) | Delta (FDE) |
|---|---|---|
| 한 줄 정의 | **하나의 기능, 여러 고객** | **하나의 고객, 여러 기능** |
| 일하는 곳 | 본사, 제품 코드베이스 | 고객 현장 |
| 성공 기준 | 기능이 많은 고객에게 쓰임 | 그 고객의 문제가 실제로 풀림 |

Palantir CTO Shyam Sankar는 이 방향을 이렇게 요약했습니다. 고객의 **문제 자체**를 풀어야지, "문제의 대리물(proxy)"을 풀면 안 된다는 것입니다. 저는 발표에서 이 말을 FDE의 정의로 썼습니다. **고객이 요청한 기능이 아니라, 고객이 실제로 겪는 문제를 푸는 사람.**

Palantir에는 Delta와 짝을 이루는 **"Echo"** 팀도 있었습니다. Alvarez & Marsal 보고서(2026)는 Echo를 현장에 박혀 첫 번째 고가치 문제를 찾아내는 분석가·어카운트 리더로, Delta를 "거칠지만 맞는(rough-but-right)" 코드를 빠르게 내놓는 엔지니어로 설명합니다. 본사는 현장에서 검증된 것을 일반화해 제품으로 "포장"합니다. 이 3단 구조(Echo가 문제를 찾고, Delta가 현장에서 풀고, 본사가 일반화)는 뒤에서 AX를 이야기할 때 다시 나옵니다.

### 2. 지금 회사들은 FDE를 어떻게 정의하나

채용 공고는 회사가 이 역할에 무엇을 기대하는지 가장 솔직하게 보여 줍니다. 2026년 현재 공개된 공고를 비교하면 이렇습니다.

| 회사 | 공고가 말하는 핵심 | 오너십 범위 | 본사로의 피드백 | 출장 |
|---|---|---|---|---|
| **Palantir** (FDSE) | 고객 옆에서 가장 어려운 문제를 빠르게 이해 | 고위험 프로젝트의 end-to-end 실행 | 플랫폼 개선 | 최대 25% |
| **OpenAI** (FDE) | 전략 고객과 함께 프런티어 모델의 복잡한 배포를 끝까지 | discovery, 스코핑, 설계, 구현, 프로덕션 롤아웃 | eval 기반 피드백으로 **제품·모델 로드맵**을 바꾸는 것이 성과 지표 | 최대 50% |
| **OpenAI** (Deployment Lead) | 첫 임원 대화부터 프로덕션, **도입(adoption)**까지 | 가치·ROI 설계, 변화 관리(change management) 포함 | 현장 인사이트를 Product·Research로 | 25~50% |
| **Anthropic** (FDE, Applied AI) | 전략 고객에 박혀 "전환적 AI 도입"을 이끔 | MCP 서버, 서브에이전트, 에이전트 스킬 같은 산출물 | Product·Engineering 팀으로 | 25~50% |

몇 가지가 눈에 띕니다.

- **세 회사 모두 "끝까지(end-to-end)"를 말합니다.** 요구사항을 받아 구현만 하는 역할이 아니라, 문제 정의부터 운영까지 책임지는 역할입니다.
- **OpenAI와 Anthropic은 피드백 루프를 성과로 명시합니다.** OpenAI는 "제품과 모델 로드맵을 바꾸는 eval 기반 피드백"을 성공 기준에 넣었습니다. FDE가 현장의 센서 역할을 한다는 뜻입니다. 실제로 OpenAI FDE 팀이 고객 프로젝트에서 만든 Swarm 프레임워크가 이후 Agents SDK로 이어졌다고 합니다.
- **Anthropic 공고의 산출물이 "에이전트 부품"입니다.** MCP 서버, 서브에이전트, 스킬. FDE가 만드는 것이 대시보드나 앱이 아니라 **고객 회사 안에서 돌아갈 에이전트의 손발**이라는 점은 이 글의 두 번째 주제와 바로 연결됩니다.
- **OpenAI의 Deployment Lead 공고에는 "change management"가 들어 있습니다.** 기술 배포를 넘어 조직이 실제로 쓰게 만드는 일까지 역할에 포함됐다는 신호입니다.

OpenAI는 2025년 중반부터 최소 1,000만 달러 규모의 맞춤형 엔터프라이즈 프로젝트를 FDE 중심으로 운영한다는 보도(The Information 보도를 The Decoder가 인용)도 나왔습니다. Palantir, Accenture와 같은 시장에 직접 들어간 셈입니다.

### 3. 수요는 폭발했지만, 숫자는 조심해서 읽어야 한다

FDE 채용 증가를 다룬 기사는 많지만 **측정 대상이 서로 다릅니다.**

| 출처 | 수치 | 무엇을 쟀나 |
|---|---|---|
| FT (PYMNTS 인용) | +800% 이상 | 월간 FDE 공고, 2025년 1월 → 9월 |
| WSJ (Indeed 데이터) | 10배 이상 | Indeed 공고, 2025년 vs 2024년 |
| Bloomberry (Paraform 인용) | +1,165% | 공고 1,000건 분석, 전년 대비 |
| Paraform 자체 데이터 | +350% | 2025년 1분기 → 2026년 1분기 |

어느 숫자를 써도 "몇 배"는 맞지만, 출처마다 기준이 다르니 하나만 인용할 때는 기준을 같이 적는 것이 맞습니다. 연봉도 높습니다. Paraform은 기본급 중간값을 18만 달러대로, AI 연구소의 중·시니어 총보상은 35만~55만 달러로 추정합니다(채용 회사의 자료라 참고만).

### 4. 비판: "컨설팅에 더 좋은 이름을 붙인 것 아닌가"

이 질문은 FDE를 이야기할 때 반드시 같이 봐야 합니다. 대표적인 비판은 세 갈래입니다.

- **서비스 함정 (a16z, Marc Andrusko, 2026-01):** Palantir는 "한 개뿐인 카테고리"이고, 이를 흉내 낸 스타트업은 "소프트웨어 밸류에이션을 받는 비싼 서비스 회사"가 될 위험이 있다는 지적입니다. 고객마다 맞춤 개발이 수천 건 쌓이면 "더 예쁜 화면을 가진 Accenture"가 된다는 것입니다. 해법으로 90일 단위 배포, ARR 100만 달러당 엔지니어 수 같은 명시적 비율, 맞춤 코드를 분기마다 템플릿으로 재활용하는 규칙을 제안합니다.
- **반대 의견 (a16z, Joe Schmidt, 2025-06):** 같은 회사 안에서도 다른 시각이 있습니다. Salesforce, ServiceNow, Workday도 초기에는 구현 서비스로 마진을 깎아 가며 시스템 오브 레코드(system of record) 자리를 잡았고, AI도 같은 길이라는 주장입니다. "엔터프라이즈가 AI를 사는 건 할머니가 아이폰을 사는 것과 같다. 쓰고는 싶은데 설정은 해 줘야 한다."
- **엔지니어가 원하지 않는다 (Pragmatic Engineer, 2026-03):** 공고는 폭증했는데 실제로 이 역할을 원하는 엔지니어는 시장의 10% 정도라는 채용 담당자 발언과, FDE로 입사했지만 개발은 하지 않고 영업 지원만 하다 4주 만에 나온 사례가 소개됩니다. 이름만 FDE이고 실제로는 세일즈 엔지니어인 자리가 늘고 있다는 뜻입니다.

저는 이 비판들이 FDE의 핵심을 오히려 잘 드러낸다고 봅니다. **같은 일을 해도 "현장에서 배운 것이 제품으로 돌아가느냐"**가 FDE와 컨설턴트를 가르는 선입니다. Palantir의 Dev/Delta 구조, OpenAI의 로드맵 피드백 지표, a16z의 템플릿 재활용 규칙이 모두 같은 지점을 가리킵니다.

## 발표에서 한 이야기: 모호한 경계와 오너십

### DS가 그랬던 것처럼, FDE도 처음엔 정의가 제각각이다

발표에서 저는 FDE를 10년 전 **데이터 사이언티스트(DS)**와 비교했습니다. DS가 처음 뜰 때도 "그건 DE, DA, ML 엔지니어가 나눠 하던 일 아니냐"는 질문이 있었습니다. FDE에게도 "그건 SI, PM, 컨설턴트가 나눠 하던 일 아니냐"는 질문이 똑같이 붙습니다.

```
DS (과거)   : 클라우드로 적재·분석 비용 하락  → DE · DA · ML 세 축을 한 사람이  → 기업 수요
FDE (현재)  : AI로 기획·개발·운영 비용 하락   → 컨설턴트 · SI/PM · 엔지니어를 한 사람이 → 기업 수요
```

제 생각에 이런 직무는 새로운 일을 만든 것이 아닙니다. **기술 덕분에 여러 사람이 나눠 하던 일을 한 사람이 감당할 수 있게 됐고, 그 자리에 수요가 생긴 것**입니다. 그리고 DS가 회사마다 다른 모습으로 자리 잡았듯 FDE도 그렇습니다.

| | 유형 A: 기술이 강한 회사 | 유형 B: 고객 접점이 강한 회사 |
|---|---|---|
| 강점 | 앞선 핵심 기술·제품 (예: 딥테크) | 고객 관계, 업무(도메인) 이해 |
| 약점 | 고객 환경 적용 경험, 레퍼런스 | 자체 AI 기술·제품 역량 |
| FDE의 일 | 고객 환경에서 제품이 **돌아가게** 만들기 (최적화, 설치, 검증) | 고객 문제를 정의하고 AI로 직접 만들어 **업무에 정착** |
| 임팩트 | 기술 도입 | 업무 성과 |

요약하면 **FDE는 조직의 강점이 아니라 비어 있는 자리를 메웁니다.** 그래서 회사마다 FDE의 모습이 다를 수밖에 없습니다. 칩 회사의 FDE인 저는 유형 A에 가깝습니다.

### 코드 비용이 0에 가까워져도 남는 것

AI 코딩 에이전트 덕분에 코드를 쓰는 비용은 빠르게 내려가고 있습니다. 발표에서는 "0에 수렴한다"고 표현했지만, 정확히는 **반복 구현의 비용**이 내려간 것입니다. 그 대신 남는 비용이 있습니다.

| AI 이전의 가치 기준 | AI 이후의 가치 기준 |
|---|---|
| 구현 대행, 인력 공급 | 의사결정, 우선순위 판단 |
| 개발된 코드 | 검증된 결과와 판단 근거 |
| 납기와 공수 | 고객 도입과 제품 반영 |

**무엇을 만들지 판단하는 비용, 고객과 맞추는 비용, 끝까지 책임지는 비용**은 줄지 않았습니다. 이것이 제가 "오너십"이라고 부르는 것이고, FDE가 비싼 이유입니다.

### 현장의 예: 제약 안에서 판단하기

발표 후반에는 실제 현장에서 반복된 제약 세 가지를 다뤘습니다(고객사와 수치는 공개하지 않습니다).

- **폐쇄망:** 원칙은 "밖에서 준비하고 안에서 검증한다"입니다. 의존성과 모델을 재현 가능하게 묶고, 고객의 보안 정책과 승인 절차를 **우회하지 않고** 그 안에서 되는 설계를 찾습니다. 업데이트는 작은 변경분으로, 문제가 생겼을 때 공유할 진단 정보의 범위는 미리 합의합니다.
- **카드 한 장의 메모리:** 예를 들어 gpt-oss-120b(116.8B)는 16비트로 약 234GB, 8비트로 약 117GB라 80GB 카드 한 장에 올라가지 않지만, 4비트급(MXFP4, 약 65GB)이면 들어갑니다. 다만 양자화는 정확도와 지연을 맞바꾸는 일이라, **고객 업무 기준의 평가셋에서 허용 범위 안일 때만** 채택합니다.
- **모델 enable 우선순위:** 어떤 새 모델을 우리 칩과 소프트웨어 위에서 먼저 돌아가게 만들지는 고객 요구, 시장 수요(Hugging Face 다운로드), 구현 난이도(새 연산자나 새 어텐션 방식이 있는지)로 정합니다. 공개 리더보드 1등이 고객 지표에서도 1등은 아니므로, 후보는 고객 기준으로 다시 잽니다.

그리고 일하는 방식은 **"런칭 전에 먼저 보여 주고 듣는 구조"**입니다. 제품 로드맵과 별도로 PoC 브랜치에서 양자화, 모델 enable, 최적화를 먼저 해 보고, 프리뷰로 고객 반응을 받은 뒤, 일반화하고 리뷰를 거친 것만 main으로 되돌립니다. Palantir의 Delta → 본사 일반화 구조와 같은 모양입니다.

## AX 시대의 FDE: "인간 에이전트"라는 관점

여기서부터는 발표에 없던, 제가 요즘 하고 있는 생각입니다.

### 가설: AX의 병목은 모델이 아니라 정치와 암묵지다

레거시 회사가 에이전트 기반으로, AI 네이티브 회사로 바뀌려면 무엇이 필요할까요? 모델은 이미 충분히 좋습니다. 그런데도 대부분의 전환이 멈춥니다. 자료는 같은 방향을 가리킵니다.

- **MIT NANDA, "The GenAI Divide" (2025-08):** 생성형 AI 파일럿의 약 95%가 의미 있는 매출 효과를 내지 못했다는 보고서입니다. 원인으로 꼽은 것은 모델 품질이 아니라 **"학습 격차(learning gap)"**, 즉 범용 도구가 회사의 워크플로에서 배우고 적응하지 못한다는 점이었습니다. 흥미롭게도 전문 벤더에서 사거나 파트너와 함께 만든 경우 성공률이 약 67%로, 내부에서 혼자 만든 경우의 약 2배였습니다. (150건 인터뷰, 350명 설문, 300건 공개 사례 분석. "95%"는 정의와 표본에 대한 비판도 많은 숫자라 방향만 참고하는 게 맞습니다.)
- **BCG의 10-20-70 규칙:** AI 가치의 10%는 알고리즘, 20%는 데이터와 기술, **70%는 사람과 프로세스**에서 나온다는 것이 BCG의 일관된 주장입니다. 2026년 1월 발표에서도 같은 비율을 다시 강조했습니다.
- **폴라니의 역설:** 철학자 마이클 폴라니는 "우리는 말할 수 있는 것보다 더 많이 안다"고 했고, 경제학자 David Autor는 2014년 이를 "폴라니의 역설"이라 부르며 **명문화되지 않은 지식이 자동화의 경계**라고 설명했습니다.

에이전트에게 일을 맡기려면 일이 **명시적**이어야 합니다. 입력이 무엇이고, 어떤 규칙으로 판단하고, 예외는 누가 승인하는지. 그런데 레거시 회사의 진짜 업무 규칙은 상당 부분 문서 밖에 있습니다.

- **암묵지:** "이 거래처는 원래 사흘 늦게 줘도 돼요", "이 수치는 월말에만 맞아요" 같은, 오래 일한 사람 머릿속에만 있는 예외와 임계값.
- **정치:** 이 데이터의 주인은 누구인지, 이 프로세스를 바꾸면 어느 팀의 권한이 줄어드는지, 누가 승인해야 실제로 움직이는지.

시스템 연동 API는 문서가 있지만, **조직 연동 API는 문서가 없습니다.**

### 그래서 FDE는 "인간 에이전트"다

에이전트가 일하는 방식을 떠올려 보면 FDE의 역할이 잘 보입니다. 에이전트는 목표를 받고, 맥락을 모으고, 도구를 호출하고, 결과를 검증하고, 막히면 사람에게 넘깁니다. FDE도 같은 루프를 돕니다. 다만 에이전트가 호출할 수 없는 "도구"를 씁니다.

```
             [ AI 에이전트 ]                        [ FDE = 인간 에이전트 ]
맥락 수집    문서·DB·API 읽기                       인터뷰, 현장 관찰, "원래 이렇게 해요" 듣기
도구 호출    MCP 서버, 함수 호출                    회의, 승인 요청, 이해관계자 설득
검증         eval, 테스트                           고객 업무 기준의 평가셋, 현업 검수
산출물       작업 결과                               에이전트가 쓸 수 있게 명시화된 규칙·도구
                                                    (MCP 서버, 스킬, 평가셋, 런북)
```

핵심은 마지막 줄입니다. 좋은 FDE는 문제를 대신 풀어 주는 데서 멈추지 않고, **암묵지를 에이전트가 읽을 수 있는 형태로 번역**합니다. 예외 규칙을 스킬과 프롬프트로, 승인 흐름을 도구 호출과 사람 확인 지점으로, "잘 됐다"는 감을 평가셋으로 바꿉니다. Anthropic의 FDE 공고가 산출물로 MCP 서버, 서브에이전트, 스킬을 적어 둔 것이 정확히 이 그림입니다. O'Reilly의 최근 글(2026-09)도 "더 좋은 검색은 기록된 것을 찾게 해 줄 뿐, 기록되지 않은 전문성은 되살리지 못한다"며 암묵지를 끌어내는(elicitation) 과정 자체를 엔터프라이즈 AI 아키텍처의 첫 단계로 둡니다.

이렇게 보면 AX에서 FDE의 위치는 Palantir 구조와 겹칩니다. **Echo처럼 진짜 문제와 숨은 이해관계를 찾고, Delta처럼 현장에서 풀고, 그 결과를 에이전트가 재사용할 수 있는 형태로 남깁니다.** 본사로 돌아가는 피드백이 "제품 기능"이었다면, AX에서는 "고객 회사의 에이전트가 쓸 수 있는 지식"이 하나 더 생깁니다.

### 다만, 이 관점에서 조심해야 할 세 가지

이 가설을 쓰면서 스스로 반박해 본 부분도 같이 적습니다.

**1. FDE는 정치를 "해결"하지 못한다. 드러내고, 결정권자에게 가져갈 뿐이다.**
FDE는 대부분 외부인이고 고객 조직 안에서 공식 권한이 없습니다. 어느 팀의 권한을 줄일지, 어느 프로세스를 없앨지는 고객 회사의 결정입니다. A&M 보고서가 꼽은 실패 패턴 중 하나가 "현장 팀이 스폰서의 쉬운 문제만 푸는 것"인데, 정치를 직접 풀려다 보면 바로 이 함정에 빠집니다. 그래서 저는 "정치를 푼다"보다 **"정치적 제약을 명시적인 의사결정 항목으로 바꿔 스폰서에게 올린다"**가 더 정확한 표현이라고 봅니다. 폐쇄망 작업에서 "정책을 바꾸기보다 정책 안에서 되는 설계를 찾는다"는 원칙도 같은 이야기입니다.

**2. 인간 에이전트가 영원히 필요하다면, 그건 전환이 실패했다는 뜻이다.**
FDE가 매번 사람 손으로 맥락을 이어 붙여야 회사가 돌아간다면, 그 회사는 AI 네이티브가 된 것이 아니라 비싼 외주를 하나 더 붙인 것입니다. a16z의 "서비스 함정" 비판이 고객 쪽에서도 똑같이 적용됩니다. 좋은 FDE의 성과 지표는 오히려 **"내가 빠져도 돌아가는가"**입니다. 명시화한 규칙, 평가셋, 런북이 남고, 다음 프로젝트에서는 FDE의 손이 덜 가야 합니다.

**3. 암묵지가 끝까지 사람 몫이라는 보장도 없다.**
MIT의 Michael Piore는 Autor의 결론이 "틀렸다기보다 이르다"고 했습니다. 상관관계로 배우는 머신러닝은 오히려 형식지보다 암묵지에 더 잘 접근할 수도 있다는 지적입니다. 실제로 에이전트가 로그, 메일, 티켓을 읽으며 "원래 이렇게 하던 방식"을 꽤 잘 추론하기 시작했습니다. 그렇다면 FDE의 가치는 암묵지를 **아는 것**보다, 에이전트가 추론한 암묵지가 **맞는지 검증하고 책임지는 것**으로 옮겨 갈 겁니다. 이건 발표에서 말한 "코드 비용이 내려간 뒤에도 남는 검증·판단·책임"과 같은 결론입니다.

## 내 생각

FDE는 컨설턴트, SI 엔지니어, 제품 엔지니어 사이의 **모호한 경계**에 있는 직무이고, 그 모호함은 당분간 사라지지 않을 겁니다. DS가 그랬듯 회사마다 다른 모습으로 자리 잡을 것이고, "FDE란 무엇인가"에 대한 단일 정답은 없을 가능성이 큽니다.

그래도 한 가지는 분명하다고 생각합니다. **경계가 모호할수록 오너십은 명확해야 합니다.** 누구의 일인지 애매한 문제가 결국 아무의 일도 아니게 되는 순간, 그걸 "제 일입니다"라고 가져오는 사람이 FDE입니다.

AX의 관점에서 보면 이 역할은 더 커집니다. 레거시 회사를 에이전트가 일하는 회사로 바꾸는 과정은 결국 **사람 머릿속과 조직 사이에 있던 맥락을 에이전트가 읽을 수 있는 형태로 옮기는 일**이고, 그 첫 번째 번역기는 당분간 사람일 수밖에 없습니다. 다만 좋은 인간 에이전트는 자기 자리를 영원히 지키는 사람이 아니라, 자기가 했던 일을 다음에는 에이전트가 하도록 남겨 두고 다음 문제로 넘어가는 사람이라고 봅니다.

앞으로 지켜볼 지표는 두 가지입니다. FDE 채용 공고에서 **"change management", "adoption" 같은 조직 쪽 단어가 계속 늘어나는지**, 그리고 FDE 조직을 키운 회사들이 **엔지니어 1인당 고객 수나 템플릿 재사용률 같은 레버리지 지표를 공개하기 시작하는지**. 앞의 것이 늘면 "인간 에이전트" 관점이 맞아 가는 것이고, 뒤의 것이 늘면 FDE가 서비스 함정을 피해 가고 있다는 신호일 겁니다.

저도 아직 답을 찾는 중입니다. 여러분이 생각하는 FDE의 정의도 궁금합니다.

## 참고 자료

- [What are Forward Deployed Engineers, and why are they so in demand? (Pragmatic Engineer, 2025-08-12)](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers)
- [Is the FDE role becoming less desirable? (Pragmatic Engineer, 2026-03-26)](https://newsletter.pragmaticengineer.com/p/is-the-fde-role-becoming-less-desirable)
- [Trading Margin for Moat: Why the Forward Deployed Engineer Is the Hottest Job in Startups (a16z, 2025-06-04)](https://a16z.com/services-led-growth/)
- [The Palantirization of everything (a16z, 2026-01-16)](https://a16z.com/the-palantirization-of-everything/)
- [The Rise and Role of the Forward Deployed Engineer (Alvarez & Marsal, 2026-04, PDF)](https://www.alvarezandmarsal.com/sites/default/files/2026-04/The%20Rise%20and%20Role%20of%20the%20Forward%20Deployed%20Engineer.pdf)
- [Forward-Deployed Engineers Emerge as One of AI's Fastest-Growing Jobs (PYMNTS, FT 인용)](https://www.pymnts.com/artificial-intelligence-2/2026/forward-deployed-engineers-emerge-as-one-of-ais-fastest-growing-jobs/)
- [How to hire a forward deployed engineer in 2026 (Paraform)](https://www.paraform.com/insights/forward-deployed-engineer-demand-quadrupled)
- [OpenAI 채용: Forward Deployed Engineer (FDE)](https://openai.com/careers/forward-deployed-engineer-(fde)-sf-san-francisco/), [Seoul](https://openai.com/careers/forward-deployed-engineer-seoul), [Deployment Lead, FDE](https://openai.com/careers/deployment-lead-fde-sf-san-francisco/)
- [Anthropic 채용: Forward Deployed Engineer, Applied AI](https://job-boards.greenhouse.io/anthropic/jobs/4985877008)
- [Palantir 채용: Forward Deployed Software Engineer](https://jobs.lever.co/palantir/dab396d4-2f14-4796-aac0-0d82883dccf0)
- [OpenAI is charging at least $10 million per client for its enterprise AI consulting services (The Decoder, 2025-07-01)](https://the-decoder.com/openai-is-charging-at-least-10-million-per-client-for-its-enterprise-ai-consulting-services/)
- [MIT report: 95% of generative AI pilots at companies are failing (Fortune, 2025-08-18)](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/)
- [BCG: Where's the Value in AI? (10-20-70)](https://bcg.com/featured-insights/how-to/roi-of-ai), [What is driving AI value (BCG, 2026-01-26)](https://www.bcg.com/news/26january2026-what-is-driving-ai-value)
- [Polanyi's paradox (Wikipedia)](https://en.wikipedia.org/wiki/Polanyi%27s_paradox), [Tacit Knowledge and the Future of Work Debate (Michael Piore, MIT)](https://economics.mit.edu/research/publications/tacit-knowledge-and-future-work-debate)
- [Architecting for the Knowledge You Can't Capture (O'Reilly Radar, 2026-09-16)](https://www.oreilly.com/radar/architecting-for-the-knowledge-you-cant-capture/)
- [gpt-oss 모델 카드 (arXiv 2508.10925)](https://arxiv.org/abs/2508.10925)
