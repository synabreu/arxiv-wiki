# What Should LLM Agents Learn from Their Peers? Selective Experience Transfer with FLEET

- **게시일:** 2026-12-31
- **arXiv:** [2612.48281v1](http://arxiv.org/abs/2612.48281v1) · [PDF](https://arxiv.org/pdf/2612.48281v1)
- **저자:** Ruiyi Yang, Du Yin, Zechen Li, Lihuan Li, Baiyu Chen, Jiru Wang, Imran Razzak, Hao Xue, Flora D Salim
- **분야:** cs.AI
- **선정 점수:** 6.33
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.5, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.5

[← 2026-12-31 목록으로 돌아가기](../daily/2026-12-31.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Qwen on Airline (task 1@11, seed 40). FLEET filters the same two peer examples and adds conditional](../assets/papers/what-should-llm-agents-learn-from-their-peers-selective-experience-transfer-with-fleet/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Qwen on Airline (task 1@11, seed 40). FLEET filters the same two peer examples and adds conditional*

![Figure 2: Overview of FLEET. Peers contribute to a fixed practice pool. The recipient can reuse a booking lookup](../assets/papers/what-should-llm-agents-learn-from-their-peers-selective-experience-transfer-with-fleet/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2: Overview of FLEET. Peers contribute to a fixed practice pool. The recipient can reuse a booking lookup*

![Figure 3: Inside FLEET. (a) Successes supply examples and rules. (b) Each failure receives a diagnosis. A NONE](../assets/papers/what-should-llm-agents-learn-from-their-peers-selective-experience-transfer-with-fleet/figure-3.jpg)

*Figure · 원문 PDF 4쪽 · Figure 3: Inside FLEET. (a) Successes supply examples and rules. (b) Each failure receives a diagnosis. A NONE*

<!-- paper-visuals:end -->

## 한 문장 요약

FLEET는 에이전트 간 정책 충돌로 인한 잘못된 경험 전이를 줄이기 위해 성공 사례의 정책 의존적 결정과 결과를 마스킹하고, 근거가 있는 실패에서만 조건부 규칙을 생성하는 비학습형 메모리 방법이다.

## 해결하려는 문제

기존의 동료 실행 기록 검색이나 전략 추출은 성공 사례를 통째로 전달하거나 실패를 일반적 조언으로 요약할 수 있다. 그러나 하나의 실행에는 재사용 가능한 조회 절차와 수신자의 정책에 맞지 않는 결정이 함께 존재한다. 반대로 실패한 실행에도 올바른 절차가 남아 있을 수 있으며, 실패 여부만으로는 무엇을 고쳐야 하는지 알기 어렵다. 이 논문은 동료 실행의 어떤 단계를 공유하고 어떤 실패에서 규칙을 만들어야 수신자의 정책을 유지하면서 절차를 재사용할 수 있는지 묻는다.

## 핵심 기여

- 성공 실행에서 정책 문구와 정책 의존적 결정 단계를 식별하고, 해당 행동과 직후 결과를 함께 가리는 결정 마스킹을 제안한다.
- 실패 기록, 성공한 재시도 또는 테스트 보고서에 수정 근거가 있을 때만 조건·행동·예외를 갖춘 규칙을 만들고, 근거가 부족하면 생성을 보류한다.
- Airline과 Retail에 각각 두 정책을 구성하고 동일한 최종 상태를 양쪽 정책으로 평가해, 동료 정책에서만 성공으로 인정되는 오류를 측정한다.

## 접근 방법

* 동일한 고정 LLM을 사용하는 동료들의 사전 실행 풀을 성공과 실패로 나누고, 평가 전에 예제 인덱스와 규칙집을 고정한다.
* 예제 채널에서는 LLM을 제로샷 태거로 사용해 성공 기록의 정책 진술과 결정 행동을 표시하고, 표시된 행동은 [MASK], 바로 다음 결과는 [OMIT]으로 대체한다.
* 일반 조회와 계산, 이후 표시되지 않은 단계는 유지하며 검색 키는 원래 작업 설명을 사용한다.
* 규칙 채널에서는 최대 48개 성공을 표본 추출해 절차를 요약하고, 표본에 성공한 재시도가 있으면 같은 작업의 첫 실패와 비교한다.
* 각 실패도 한 번 진단하되 보고서가 없으면 거부된 명령처럼 기록에 드러난 오류가 있을 때만 수정을 제안하고, 그렇지 않으면 NONE을 반환하도록 한다.
* 초안을 조건별로 통합하고 길이 제한 및 도메인별 필터를 적용한다.
* 추론 시 작업 유사도로 마스킹된 예제를 검색해 수신자 정책, 규칙집, 예제, 현재 요청 순으로 제공한다.
* 통제된 Airline 실험에서는 최대 2개, Retail과 절차 전이 실험에서는 최대 3개 예제를 사용한다.
* FLEET-CORE와 FLEET-RULES는 각각 예제와 규칙만 사용하는 변형이다.

## 주요 결과

- 절차 전이: Qwen3.5-27B의 6개 설정에서 FLEET의 ReAct 대비 평균 점수 향상은 17.4점, 입력 토큰 비율은 2.04배였다. Memp는 각각 15.1점과 2.03배였다. Qwen·Gemma·Muse의 총 11개 설정 중 10개에서 두 채널 결합의 평균 점수가 각 단일 채널보다 높았다.
- AppWorld Consolidation: Qwen의 작업 완료율은 ReAct 52.31%, ExpeL 65.47%, FLEET 74.79%였다. FLEET와 ExpeL의 차이는 9.32%p였으며 95% 신뢰구간은 5.21~13.68%p, Holm 보정 p값은 0.0011이었다. 다만 AppWorld에서 FLEET는 연습 보고서를 사용한 반면 ExpeL은 실행 기록만 사용했다.
- 실패 보고서 대조: Qwen에 동일한 예제와 순서를 제공하고 보고서 기반 규칙 길이를 무보고서 규칙 이하로 제한했을 때, 전체 1,170회 완료율은 70.85%에서 74.79%로 3.93%p 상승했다. 연습에서 동료가 성공하지 못한 시나리오는 462회 중 159회에서 210회로 증가해 11.04%p 상승했다.
- Airline 정책 충돌: 정책이 서로 다른 14개 작업의 양방향·4개 사용자 시드, 총 112회에서 Qwen이 동료 정책만 만족한 횟수는 원본 시연 사용 시 63회, FLEET 사용 시 16회, 메모리가 없을 때 15회였다. 수신자 정책 정확도는 각각 29.5%, 68.8%, 67.0%였다.
- 마스킹 대조: 같은 Airline 충돌 작업에서 규칙 없이 결정과 직후 결과를 마스킹한 FLEET-CORE의 정확도는 71.4%로, 같은 수의 단계를 무작위로 가린 경우의 33.9%보다 37.5%p 높았다. 95% 신뢰구간은 22.3~53.6%p였다. 원본 결정 옆에 정책 준수 문구만 추가한 경우 정확도는 32.1%였다.

## 한계

- 저자 명시: 평가는 고정된 연습 풀과 세 개의 고정 모델에 한정되며, 정책 충돌 실험은 Airline과 Retail에서 각각 두 정책만 다룬다. 정책이 바뀌면 기존 기록에서 마스킹해야 할 단계도 달라질 수 있다.
- 저자 명시: 마스킹 이후의 단계가 가려진 결정을 다시 드러내거나 개인정보를 반복할 수 있다. 실험은 모의 상호작용이며 동료 기록의 공유 권한을 가정한다.
- 실험 범위에서 확인: 모델 기반 태깅은 완전한 차단을 보장하지 않는다. 결정론적 기준의 정책 관리 도구 호출에 대한 재현율은 Airline에서 Qwen 90.7%, Muse 46.3%, Gemma 40.0%였다. 이 수치는 사람이 검증한 절대 정답이 아니라 결정론적 기준과의 비교다.
- 실험 범위에서 확인: 두 채널 결합이 항상 최선은 아니다. text Crafter에서 규칙만 사용한 기하평균 점수는 8.50, 전체 FLEET는 6.20이었다. Gemma WebShop에서는 예제만 사용한 평균 점수가 전체 FLEET보다 높았다. ExpeL 대비 11개 설정의 다중 검정 보정 결과에서는 Qwen과 Gemma의 AppWorld Consolidation 두 설정만 유의한 향상을 보였다.

## 개발자 관점

- 재현: vLLM과 BF16으로 모델을 서빙하고 Qwen3-Embedding-0.6B를 검색에 사용했다. 주요 절차 실험의 세 번 실행은 탐욕적 생성에서 GPU 배치에 따른 반복성을 측정한 것이므로 독립적인 표본으로 해석하지 않아야 한다. 논문은 코드·프롬프트·익명 로그를 출판 시 공개할 계획이라고만 밝혔다.
- 구현: 예제는 작업 설명으로 인덱싱하고 표시 시 태그를 적용한다. 정책 의존적 행동뿐 아니라 바로 뒤 도구 결과도 숨기며, 수신자 정책을 규칙과 예제보다 먼저 제시한다. 태거의 누락과 후속 단계에서의 정보 재노출을 별도로 점검해야 한다.
- 실패 처리: 테스트 보고서가 있으면 놓친 요구사항에 연결된 조건부 규칙을 만들고, 보고서가 없으면 실행 기록에 오류 근거가 없을 때 생성 자체를 보류하도록 설계한다. 평가기 내부 필드와 부적절한 지시를 제거하는 도메인별 필터도 필요하다.
- 비용: Qwen AppWorld Consolidation에서 오프라인 구축 비용은 FLEET 224회 호출·약 104.3만 토큰, ExpeL 91회 호출·약 137.3만 토큰이었다. 추론 시 예제를 추가하면 규칙만 쓸 때보다 입력 비용이 커질 수 있으므로 작업별 성능과 비용을 함께 측정해야 한다.
- 배포와 안전성: 마스킹을 접근 통제나 개인정보 삭제의 대체재로 취급하지 않는다. 공유 권한을 확인하고 민감정보를 제거하며, 중요한 도구 호출은 실행 직전에 수신자의 최신 정책으로 별도 검증한다. Retail 실험은 허용 범위를 정책에 명시하는 것만으로도 충돌하는 동료 조언의 영향을 줄일 수 있음을 보여준다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 1~22쪽 추출 텍스트의 본문, 표와 부록을 사용했으며 원본 PDF와 코드·실험 로그는 별도로 확인하지 않았다. 수치의 비교 조건과 보고서 제공 여부가 서로 다른 경우를 구분해 기술했다.
