# The Metacognitive Anatomy of Multi-Turn Failures in LLMs

- **게시일:** 2026-12-15
- **arXiv:** [2612.22939v1](http://arxiv.org/abs/2612.22939v1) · [PDF](https://arxiv.org/pdf/2612.22939v1)
- **저자:** Gabrielle Kaili-May Liu, Ben Bogin, Shawn Xu, Dror Marcus, Shruthi Prabhakara, Avinatan Hassidim, Yossi Matias, Arman Cohan, Alon Jacovi, Mohit Agarwal
- **분야:** cs.CL, cs.AI
- **선정 점수:** 4.64
- **선정 이유:** 최근성 0.9, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.9, 개발자 관심 0.3, 학술 신호 0.5, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-15 목록으로 돌아가기](../daily/2026-12-15.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Overview of our study. (a) We record metacognitive judgments and multi-turn failures along](../assets/papers/the-metacognitive-anatomy-of-multi-turn-failures-in-llms/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: Overview of our study. (a) We record metacognitive judgments and multi-turn failures along*

![Figure 2: (a) Examples of the three multi-turn failure modes studied in this work. (b) An example of](../assets/papers/the-metacognitive-anatomy-of-multi-turn-failures-in-llms/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2: (a) Examples of the three multi-turn failure modes studied in this work. (b) An example of*

![Figure 3: Timeline of metacognitive judgment elicitation, showing when each of the eight](../assets/papers/the-metacognitive-anatomy-of-multi-turn-failures-in-llms/figure-3.jpg)

*Figure · 원문 PDF 6쪽 · Figure 3: Timeline of metacognitive judgment elicitation, showing when each of the eight*

<!-- paper-visuals:end -->

## 한 문장 요약

이 논문은 다중 턴 대화에서 LLM의 자기평가와 실패가 어떻게 관계되는지 알아보기 위해, 턴별 메타인지 판단과 은닉 상태의 선형 프로빙을 결합해 분석한다.

## 해결하려는 문제

기존 다중 턴 실패 진단은 주로 텍스트와 LLM 판정기에 의존해 실패의 내부 징후와 발생 시점을 파악하기 어렵고, 메타인지 평가는 대체로 단일 턴의 신뢰도 표현에 국한된다. 이 연구는 모델의 자기평가가 실제 행동을 추적하는지, 자기평가에서 놓친 정보가 내부 표현에는 존재하는지, 그 신호가 문맥 상실·자기모순·적응 실패의 발생에 선행하는지를 묻는다.

## 핵심 기여

- 심리학의 측정 패러다임을 적용해 다중 턴 대화에서 8종의 메타인지 판단을 턴별로 평가하는 프로토콜을 제시한다.
- 자기평가의 행동적 신뢰도와 세 가지 다중 턴 실패 유형의 발생 시점을 함께 분석한다.
- 선형 프로브와 언어화 가능성 분석으로 메타인지 및 실패의 내부 신호를 찾아내고, 표현된 자기평가와 비교한다.
- 실패 발생 시점에 대화 궤적을 정렬해 메타인지 신호와 실패 신호의 시간적 변화를 조사한다.

## 접근 방법

* 공개 가중치 모델 5종과 10개가 넘는 콘텐츠 영역에 걸친 다중 턴 과제 4종을 사용한다.
* 모델별·데이터셋별로 먼저 고정된 대화 롤아웃을 생성하고 각 턴을 채점한 뒤, 동일한 대화 이력을 별도 세션에서 재생하며 판단을 수집한다.
* 판단은 재시도 성공 가능성, 과제 난이도, 예상 능력, 예상 노력, 제약 준수 예상, 답의 정당감, 응답 중 오류 인식, 응답 후 오류 탐지의 8종이다.
* 판단은 정답 여부, 재시도 결과, 응답 길이 또는 제약 준수 등과 비교하며, 민감도·보정도·효율성을 AUROC, Goodman–Kruskal γ, ECE, Brier 점수, RMI 등으로 측정한다.
* 내부 분석에서는 각 층의 잔차 스트림·어텐션 출력·피드포워드 출력을 마지막 프롬프트 토큰, 마지막 답변 토큰, 답변 토큰 평균에서 추출한다.
* 판단과 실제 결과의 일치 여부 및 실패 유형을 예측하는 선형 프로브를 5겹 교차검증하고, 데이터셋 간 전이와 실패 발생 전후의 신호를 조사한다.
* 실패 유형은 LLM 판정기로 표기하며, 언어화 가능한 방향과 나머지 은닉 상태도 비교한다.

## 주요 결과

- 추론 기능을 끈 전체 모델의 주요 통계검정에서 다중 비교 보정 후 유의하게 0을 넘은 판단은 예상 노력뿐이었다. 노력 판단의 γ는 0.272였고 Holm 보정 p값은 0.001 미만이었다. 실제 노력의 대리 지표는 응답 토큰 수였다.
- 재시도 성공 가능성, 예상 능력 및 제약 준수 예상에서는 유의한 과신이 관찰됐다. 판단의 턴 위치에 따른 선형 추세는 보정 후 유의하지 않아, 자기평가가 대화가 길어지면서 일관되게 악화한다고 보기는 어려웠다.
- 판단과 결과의 일치 여부는 판단 생성 전 은닉 상태에서 최대 AUROC 0.96으로 선형 디코딩됐다. 다만 판단이 한쪽 척도에 집중된 경우 일치 여부는 결과 자체와 거의 같아질 수 있다. 실제로 Gemma-3-12B-IT의 DriftBench 예상 능력 판단에서는 모든 평가가 척도 중간점보다 높아 두 라벨이 동일했다.
- Gemma-3-12B-IT에서 언어화 가능한 방향이 설명한 은닉 상태 분산은 6.8~11.8%였다. 이는 관련 신호의 전부 중 해당 비율만 언어화된다는 수치가 아니라 전체 은닉 상태 분산에 대한 측정치다.
- 다중 턴 실패는 응답 생성 전에도 최대 AUROC 0.93으로 디코딩됐다. 그러나 메타인지 일치 프로브의 교차 데이터셋 AUROC는 대부분 0.40~0.62였고, 실패 프로브도 도메인 밖에서는 대체로 우연 수준이었다. 실패 유형을 다른 실패 및 정상 턴과 구분하는 3분류 프로브의 매크로 AUROC는 0.65~0.83이었다. 불균형한 클래스에서 평균 목표 유형 재현율은 0.18이었다.

## 한계

- 저자가 보고한 한계: 내부 신호와 행동적 판단은 도메인 의존적이며, 다른 데이터셋으로의 프로브 전이가 대체로 약하다.
- 저자가 보고한 한계: 실패 전 메타인지 신호의 선행 패턴은 보편적이지 않다. 추가 분석에서 Gemma와 Llama의 패턴은 Qwen3-8B에 재현되지 않았다.
- 저자가 보고한 한계: 일부 모델의 판단은 프롬프트 표현에 민감하다. Llama-3.1-8B-IT의 판단 유형별 표현 변형 간 중앙값 상관계수는 0.10~0.41이었다.
- 실험 범위에서 확인되는 제약: 선형 디코딩은 관련 정보가 추출 가능함을 보일 뿐 모델이 그 정보를 실제로 자기교정에 사용한다거나 실패의 원인이라는 것을 입증하지 않는다. 표현 조정과 표적 학습은 후속 가능성으로 제시됐을 뿐이다ȼ다 is not an intentionally corrupted string; removing it: 표현 조정과 표적 학습은 후속 가능성으로 제시됐다.!

## 개발자 관점

- 자기보고 신뢰도만으로 오류를 차단하지 말고, 제약 검사와 별도 평가를 함께 사용한다. 특히 첫 턴의 제약이 이후에도 유지되는지 턴별로 검사한다.
- 재현 시 원래 대화 롤아웃과 자기평가 세션을 분리해야 한다. 자기평가 문구가 다음 턴의 생성 이력에 들어가면 논문의 측정 조건과 달라진다.
- 프로브를 배포하려면 대상 모델과 도메인에서 별도 검증하고, AUROC뿐 아니라 클래스 불균형하의 재현율과 오탐률도 확인한다. 다른 과제에서 학습한 탐지기의 전이를 가정하지 않는다.
- 모든 층·채널·토큰 위치의 활성화를 저장하고 여러 프롬프트 변형을 실행하는 분석은 저장 공간과 추론 비용이 크다. 실제 서비스 적용 전 필요한 위치와 판단 유형을 제한해 비용을 측정한다.
- 실패 유형별·모델별 조기경보 성능을 검증하기 전에는 내부 신호를 안전 차단의 유일한 근거로 사용하지 않는다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트에는 1~12쪽의 반복·절단과 59~69쪽의 일부 내용만 확인되며, 본문 중간과 저자의 별도 한계 절은 온전히 확인할 수 없다. 따라서 데이터셋별 전체 실험 설정, 세부 결과 및 저자가 명시한 한계의 완전성은 확인하지 못했다.
