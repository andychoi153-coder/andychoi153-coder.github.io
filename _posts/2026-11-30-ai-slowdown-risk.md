---
title: "AI는 당분간 느려질까: 엔비디아 리스크, 중국 GPU 게이트, 그리고 워싱턴의 속도 조절론"
date: 2026-11-30 13:20:00 +0900
categories: [economy]
tags: [AI 인프라, 반도체·전력]
description: "2026년 11월, 엔비디아 거버넌스 리스크와 중국 GPU 밀반출 의혹, 중간선거 이후 민주당의 데이터센터 속도 조절론이 한꺼번에 터졌습니다. AI 발전이 당분간 느려질 수 있는 근거와, 그래도 쉽게 멈추지 않을 이유를 함께 정리합니다."
---

## 배경: 11월, 세 개의 악재가 한 달에 겹쳤다

2026년 11월은 AI 산업에 유난히 시끄러운 한 달이었습니다.

- **엔비디아**가 CEO 젠슨 황의 개인 스캔들과 이사회 거버넌스 문제로 흔들렸고, 신용평가사 S&P가 신용등급 하향 검토에 들어갔습니다.
- 그 스캔들이 **중국으로의 GPU 밀반출 의혹**과 엮이면서, 수출이 금지된 칩이 중국 최신 모델 학습에 쓰였다는 분석까지 나왔습니다.
- 11월 3일 **미국 중간선거**에서 민주당이 크게 이기며, 데이터센터 건설을 늦추겠다고 공약한 의원과 주지사들이 대거 당선됐습니다.

엔비디아 주가는 11월 한 달 동안 26% 떨어졌고, 10월 고점 대비 시가총액이 약 2.2조 달러 줄었습니다. 한 자산운용사 대표의 말이 분위기를 잘 요약합니다. "시장은 AI를 완벽을 전제로 가격을 매겨 왔는데, 이제는 모든 의심을 한꺼번에 반영하고 있다."

이 글에서는 이 세 가지가 **AI 발전 속도를 당분간 늦출 수 있는지**를 근거와 함께 따져 보고, 반대로 쉽게 멈추지 않을 이유도 같이 적어 보겠습니다.

## 핵심 정리

### 1. 엔비디아 리스크: 칩이 아니라 '사람과 지배구조'의 문제

이번 엔비디아 리스크는 실적이나 기술 문제가 아닙니다. 보도를 정리하면 흐름은 이렇습니다.

- 젠슨 황이 사내 이메일로 개인 스캔들을 인정하고 물러났다가, 2주도 안 된 **11월 23일 이사회가 CEO로 복귀**시켰습니다. 이사회는 그의 "솔직함과 리더십"을 이유로 들었습니다.
- 스캔들 상대방이 엔비디아의 동남아 최대 고객으로 알려진 싱가포르 회사 출신이라는 점, 그리고 중국 정보기관과의 연관 의혹이 보도되면서 문제가 개인사를 넘어 **수출 통제 위반 가능성**으로 번졌습니다. 이사회는 외부 로펌을 선임해 독립 조사를 시작했습니다.
- **S&P**는 엔비디아의 AA 등급을 '하향 검토(CreditWatch negative)'에 올렸습니다. 이유는 경영 약점, 이사회 구조, 수출 통제 위반 가능성, 그리고 한 사람에게 지나치게 의존하는 **'키맨 리스크'**입니다. **무디스**도 등급 전망을 '긍정적'에서 '안정적'으로 낮췄습니다.
- 이번 주(11월 30일 주간) 젠슨 황은 의원들과 비공개 면담을 하고, 상원 은행위원회 공개 청문회에 섭니다.

**왜 이게 AI 속도와 연결되나?** AI 하드웨어 공급이 사실상 한 회사, 그리고 그 회사 안에서도 한 사람에게 몰려 있기 때문입니다. 등급이 한 단계 내려가도 엔비디아의 재무가 위험해지지는 않지만, 경영진이 청문회와 조사에 시간을 쓰는 동안 **신제품 일정, 고객 협상, 수출 허가** 같은 의사결정이 느려질 수 있습니다. 투자자 입장에서는 "AI 인프라의 핵심 공급자가 생각보다 취약하다"는 사실을 처음으로 가격에 반영하기 시작한 셈입니다.

### 2. 중국 GPU 게이트: 통제는 새고, 대가는 '더 강한 통제'

두 번째 축은 중국으로 흘러간 GPU입니다.

- 미 법무부는 슈퍼마이크로 공동창업자 등을 H200·B200 GPU가 들어간 **약 25억 달러어치 서버**를 동남아 위장회사를 거쳐 중국으로 보낸 혐의로 기소했습니다. 공동 피고인 한 명은 10월 유죄를 인정했고, 재판은 2027년 3월로 미뤄졌습니다. (슈퍼마이크로 회사 자체는 기소되지 않았고 피해자라는 입장입니다.)
- 싱가포르의 Megaspeed는 2년간 **48억 달러 넘는 엔비디아 칩**을 샀고, 그중 약 20억 달러어치가 말레이시아·인도네시아에 설치된 것으로 보도됐습니다. 회사는 혐의를 부인하고, 엔비디아도 이전에 전용 의혹이 "철저히 조사됐고 근거 없다"고 밝혔습니다.
- 한 연구자는 중국 모델의 가중치를 분석해 **DeepSeek V4, Kimi K3 학습에 블랙웰 칩이 쓰인 흔적**이 있다고 주장했습니다. 블랙웰은 대중국 수출 금지 품목입니다. 다만 모델 전체를 엔비디아 칩으로 학습했다는 뜻은 아니고, 칩이 중국 밖 데이터센터에 있었을 가능성도 있다는 단서가 붙습니다.
- Epoch AI는 2025년 말까지 **H100 기준 29만~160만 개**에 해당하는 칩이 중국으로 밀반입됐다고 추정합니다. 범위가 넓은 만큼 정확한 규모는 아무도 모른다는 뜻이기도 합니다.

**왜 이게 속도를 늦추나?** 밀반출이 드러날수록 워싱턴의 답은 하나입니다. **더 촘촘한 통제**입니다. 동남아 같은 우회 지역에 대한 수출 심사가 강화되면, 중국만이 아니라 그 지역에서 정상적으로 데이터센터를 짓는 회사들까지 칩을 받는 데 시간이 더 걸립니다. 현재 대중국 수출이 허용된 H200도 25% 관세가 붙고, 홍콩에는 중국 수입 승인을 기다리는 H200이 약 60만 개 쌓여 있다고 보도됐습니다. 정책 불확실성이 커질수록 엔비디아의 매출 예측도, 고객의 증설 계획도 보수적으로 바뀝니다.

중국 쪽에서도 속도는 떨어집니다. 화웨이는 차세대 Ascend 960 출시를 2027년 1분기로 앞당겼지만, 로이터에 따르면 여전히 **중국 내 수요를 다 채우지 못하고** 있고, 첨단 공정 생산능력과 HBM(고대역폭 메모리)이 가장 큰 병목입니다.

### 3. 워싱턴의 속도 조절론: "국가 데이터센터 모라토리엄"

세 번째 축은 정치입니다. 먼저 사실관계를 정확히 해 둘 필요가 있습니다.

> 지금 미국 대통령은 여전히 **트럼프**이고, 트럼프 행정부는 AI 산업에 매우 우호적입니다. 바뀐 것은 **의회와 주(州) 정부**입니다. 새 의회는 2027년 1월에 시작합니다.

그래서 "민주당 정권"이라기보다 **"민주당이 다수가 된 의회와 지방 정부"**가 속도 조절론의 주체입니다. 그 근거는 꽤 구체적입니다.

- 중간선거에서 데이터센터 건설을 늦추겠다고 공약한 민주당 후보들이 텍사스, 오하이오, 조지아, 사우스캐롤라이나, 아이오와 등에서 공화당 현역을 이겼습니다.
- 같은 날 치러진 지역 주민투표에서는 **데이터센터 제한안이 거의 전부 통과**했습니다(집계에 따라 45건 중 44건, 41건 중 40건). 메인주의 180일 건설 중단, 오하이오의 건설 금지 같은 사례가 포함됩니다.
- 버니 샌더스 상원의원은 "국가 데이터센터 모라토리엄을 지금 당장"이라고 요구했고, 에드 마키 상원의원은 "소환장을 찍으려면 숲을 새로 심어야 할 것"이라며 강도 높은 청문·조사를 예고했습니다. 이미 의회에는 통제를 벗어난 모델의 '킬 스위치', 개발 속도 완화 가이드라인, '초지능' 금지 같은 법안이 올라와 있습니다.
- 민심도 받쳐 줍니다. UMass Amherst의 2026년 8월 조사에서 미국인의 **65%가 자기 동네 데이터센터에 반대**했고(민주당 지지층 76%, 무당층 67%, 공화당 지지층 52%), 반대층은 민주당 하원 후보를 48% 대 25%로 더 지지했습니다.

산업계도 이를 심각하게 받아들이고 있습니다. OpenAI는 데이터센터의 인프라·전기 비용을 전부 스스로 부담하겠다는 원칙을 내놓고 법으로 만들어 달라고 했고, Anthropic은 상장 신고서에 "모라토리엄이 시설 일정을 늦출 수 있다"는 위험 요인을 적었습니다.

**왜 이게 속도를 늦추나?** 전국 단위 모라토리엄은 통과가 어렵고 통과해도 대통령 거부권에 막힐 가능성이 큽니다. 진짜 효과는 그보다 **작고 느린 곳**에서 나옵니다. 지역 인허가, 전력망 연결 심사, 전기요금 분담 협상, 의회 청문회와 자료 제출 요구가 하나씩 늘어나면, 데이터센터 한 곳이 완공되는 데 걸리는 시간이 몇 달씩 밀립니다. [토큰 이코노믹스 글]({% post_url 2026-11-30-token-economics %})에서 정리했듯, 토큰 공장의 생산 상한은 결국 **쓸 수 있는 전기**입니다. 정치가 전기와 부지를 붙잡으면, 칩이 아무리 빨라도 공장은 늦게 돌아갑니다.

### 4. 덤으로 붙은 네 번째 변수: 비싸진 돈

세 악재 위에 거시 환경도 우호적이지 않습니다. 11월 말 기준 시장은 다음 주 연준의 **금리 인상 가능성을 거의 100%** 반영하고 있고, 미국 10년물 국채 금리는 4.9% 수준입니다. AI 인프라는 대부분 빚과 미래 기대로 짓는 사업이라, 자본 비용이 오르면 "일단 짓고 보자"는 투자가 가장 먼저 줄어듭니다.

### 그런데, 정말 느려질까? 반대 근거

솔직히 말하면, **반대 근거도 강합니다.**

- **돈은 아직 줄지 않았습니다.** 아마존·알파벳·메타·마이크로소프트 등은 2026년 설비투자로 약 **8천억 달러 이상**을 쓸 전망이고, 3분기 합계는 전 분기보다 약 20% 늘었습니다. 무디스는 2027년 하이퍼스케일러 설비투자가 **1조 달러에 근접**할 것으로 보고, 모건스탠리는 2027년 클라우드 설비투자가 29% 더 늘 것으로 봅니다. 알파벳 CFO는 2027년 설비투자가 "크게 늘어날 것"이라고 말했습니다.
- **수요가 공급을 넘고 있습니다.** 2026년 1분기 구글 클라우드 매출은 전년 대비 63%, 마이크로소프트의 AI 매출 런레이트는 123% 늘었습니다. 하이퍼스케일러들은 최근 두 분기 동안 약 7천억 달러의 수주 잔고를 새로 쌓았습니다.
- **엔비디아의 문제는 재무가 아니라 지배구조입니다.** 등급이 한 단계 내려가도 AA-로, 여전히 매우 높은 등급입니다. 칩 공급 자체가 멈추는 시나리오는 아닙니다.
- **중국은 오히려 가속할 수 있습니다.** 통제가 강해질수록 화웨이·캠브리콘 같은 자국 칩에 대한 투자와 수요가 커집니다. 중국은 2026년 자국산 가속기만 100만 개 넘게 확보할 수 있다는 추정도 있습니다. 미국 규제가 '전 세계 AI 속도'를 늦추는 효과는 생각보다 작을 수 있습니다.
- **효율이 물량을 대신합니다.** 칩과 데이터센터가 늦게 깔려도, 같은 GPU로 토큰을 더 많이 뽑는 서빙 최적화와 더 작은 모델의 성능 향상은 계속됩니다. "인프라 증설 속도"와 "AI 능력의 발전 속도"는 같은 말이 아닙니다.

## 내 생각

저는 "AI 발전이 멈춘다"기보다 **"AI 인프라 확장이 당분간 비싸지고, 울퉁불퉁해진다"**는 쪽에 가깝다고 봅니다.

근거를 다시 정리하면, 세 악재는 서로 다른 지점을 건드립니다. 엔비디아 리스크는 **공급자에 대한 신뢰**를, 중국 GPU 게이트는 **칩이 국경을 넘는 속도**를, 워싱턴의 속도 조절론은 **전기와 부지를 확보하는 속도**를 늦춥니다. 여기에 금리까지 오르면, 2027년 상반기까지는 데이터센터 완공 일정이 밀리고, 설비투자 계획이 "발표치"보다 덜 집행되고, 시장이 AI 관련 기업에 더 높은 리스크 프리미엄을 요구하는 그림이 꽤 그럴듯합니다.

다만 이것이 곧 "AI 능력의 발전이 느려진다"로 이어지지는 않을 수 있습니다. 물량이 막히면 업계는 효율로 돌아갑니다. 같은 전기, 같은 GPU로 더 많은 토큰을 만드는 기술의 가치가 오히려 커지는 시기입니다. 그래서 앞으로 몇 달간 제가 지켜볼 신호는 세 가지입니다.

1. **이번 주 젠슨 황 청문회와 S&P의 최종 판단**: 지배구조 문제가 수출 통제 위반으로 번지는지.
2. **동남아 수출 심사 강화 여부**: 말레이시아·싱가포르 경유 물량에 새 규제가 붙는지.
3. **2027년 1월 새 의회의 첫 법안과 청문회**: 모라토리엄이 구호에 그치는지, 전력요금·인허가 같은 실무 규제로 내려오는지.

이 세 가지가 모두 나쁜 쪽으로 가면, "당분간 느려진다"는 가설은 꽤 단단해질 겁니다. 반대로 하나씩 풀리면, 11월의 공포는 몇 년 뒤 "그때가 저점이었다"는 이야기로 남을 수도 있습니다.

## 참고 자료

- [Reuters via Free Malaysia Today, Asia shares extend rally, Nvidia remains a risk (2026-11-30)](https://www.freemalaysiatoday.com/category/business/2026/11/30/asia-shares-extend-rally-nvidia-remains-a-risk)
- [CNBC, S&P warns Nvidia credit rating could be cut over 'rising' management and governance risk (2026-11-26)](https://www.cnbc.com/2026/11/26/nvidia-market-governance-risk.html)
- [The Motley Fool, Nvidia Faces Yet Another Risk (2026-11-28)](https://www.fool.com/investing/2026/11/28/nvidia-faces-yet-another-risk-here-s-what-it-means-for-investors/)
- [Fortune, 2 scandals, 1 destination: Why Nvidia can't shake China smuggling allegations (2026-11-10)](https://fortune.com/2026/11/10/2-scandals-1-destination-why-nvidia-cant-shake-china-smuggling-allegations/)
- [TechCrunch, Export-banned Nvidia chips are behind China's most powerful AI models (2026-11-13)](https://techcrunch.com/2026/11/13/export-banned-nvidia-chips-are-behind-chinas-most-powerful-ai-models-uh-oh-jensen/)
- [CNBC, Top Democrats call to rein in AI buildout after midterms sweep (2026-11-05)](https://www.cnbc.com/2026/11/05/democrats-data-center-restrictions-midterms.html)
- [WJLA, AI industry faces new political reality after Democratic gains in midterms (2026-11-06)](https://wjla.com/news/connect-to-congress/ai-industry-faces-new-political-reality-after-democratic-gains-in-midterms-data-centers-moratorium-regulations)
- [The Conversation via TPM, Backlash against data centers helped Democrats win the midterms (2026-11-26)](https://talkingpointsmemo.com/cafe/data-center-backlash-helped-democrats-2026-midterms)
- [Foreign Policy, The Democratic Party's Three Conflicting Camps on AI (2026-11-23)](https://foreignpolicy.com/2026/11/23/democratic-party-ai-race-china-regulation-nvidia-data-centers/)
- [Hargreaves Lansdown, AI hyperscalers are expected to finish the year spending $828 billion on capex (2026-10-30)](https://www.hl.co.uk/news/ai-hyperscalers-are-expected-to-finish-the-year-spending-a-whopping-828-billion-on-capex)
- [DCD, Moody's hyperscaler capex forecasts close in on $1trn by 2027](https://datacenterdynamics.com/en/news/moodys-hyperscaler-capex-forecasts-marked-up-by-85bn-to-close-in-on-1trn-by-2027/)
- [Seeking Alpha, Cloud capex forecast calls for 29% jump in 2027 (2026-08-08)](https://seekingalpha.com/news/4629570-cloud-capex-forecast-calls-for-29-jump-in-2027-as-compute-demand-exceeds-capacity-ms)
- [TechRepublic, Huawei moves its next AI chip forward (2026-09-18)](https://www.techrepublic.com/fr/article/news-huawei-ascend-960dt-ai-chip-2027-china-apac/)
- [Tom's Hardware, China's chip champions ramp up production of AI accelerators (2025-09-10)](https://www.tomshardware.com/tech-industry/artificial-intelligence/chinas-chip-champions-ramp-up-production-of-ai-accelerators-at-domestic-fabs-but-hbm-and-fab-production-capacity-are-towering-bottlenecks)
