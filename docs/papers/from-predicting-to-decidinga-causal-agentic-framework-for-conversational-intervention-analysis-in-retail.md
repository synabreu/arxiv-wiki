# From Predicting to Deciding:A Causal Agentic Framework for Conversational Intervention Analysis in Retail

- **게시일:** 2026-12-10
- **arXiv:** [2612.15411v1](http://arxiv.org/abs/2612.15411v1) · [PDF](https://arxiv.org/pdf/2612.15411v1)
- **저자:** Sourish Dey
- **분야:** cs.LG, cs.AI
- **선정 점수:** 5.55
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.5, 학술 신호 1.0, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-10 목록으로 돌아가기](../daily/2026-12-10.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Assumed causal graph. Confounders X influence both the markdown lever T and weekly](../assets/papers/from-predicting-to-decidinga-causal-agentic-framework-for-conversational-intervention-analysis-in-retail/figure-1.jpg)

*Figure · 원문 PDF 6쪽 · Figure 1: Assumed causal graph. Confounders X influence both the markdown lever T and weekly*

![Figure 2: Double Machine Learning with cross-fitting. Outcome and treatment are separately](../assets/papers/from-predicting-to-decidinga-causal-agentic-framework-for-conversational-intervention-analysis-in-retail/figure-2.jpg)

*Figure · 원문 PDF 7쪽 · Figure 2: Double Machine Learning with cross-fitting. Outcome and treatment are separately*

![Figure 3: End-to-end architecture. The multi-hop ReAct agent maps free text to one of three causal](../assets/papers/from-predicting-to-decidinga-causal-agentic-framework-for-conversational-intervention-analysis-in-retail/figure-3.jpg)

*Figure · 원문 PDF 9쪽 · Figure 3: End-to-end architecture. The multi-hop ReAct agent maps free text to one of three causal*

<!-- paper-visuals:end -->

## 한 문장 요약

대화형 LLM 에이전트에 인과추론(이중 머신러닝 기반 인과 포리스트와 DoWhy 그래프 식별/재검증)을 결합해 소매업의 개입(마크다운 등)에 대해 개인화된(세그먼트별) 인과효과와 신뢰도-자격 추천을 자연어로 제공하는 프레임워크와 그 평가·거버넌스 층을 제안한다.

## 해결하려는 문제

기존 비즈니스 분석 도구와 LLM 에이전트는 주로 예측적 상관관계에 의존하므로 ‘어떤 레버를 얼마나 조정해야 목표를 달성할까’ 같은 개입형 질문에 대해 교란(confounding) 때문에 잘못된 추천을 할 위험이 있다. 또 LLM 에이전트는 유창하게 답하지만 툴 오용·수치 조작·잘못된 인자 해석 같은 런타임 오케스트레이션 실패를 은밀히 일으킬 수 있어, 인과적으로 타당한 추정치와 에이전트 행동의 가시성(관찰성)이 동시에 필요하다.

## 핵심 기여

- 인과–에이전틱(causal–agentic) 프레임워크 설계: 이중엔진(이질적 효과 추정용 DML causal forest + 식별·재검증용 DoWhy)과 대화형 에이전트(상태 지속성 포함)를 연결하여 자연어로 개입질문을 처리하도록 구현(섹션 3·4).
- LLM 관찰성(오브저버빌리티) 계층과 평가 파이프라인: 툴 호출 추적·답변의 faithfulness, context relevance, answer relevance를 LLM-as-judge로 점수화하고, 24문항 골든셋·온라인 트레이스·적대적(프롬프트 인젝션) 및 절제(ablation) 평가를 함께 수행(섹션 4.5·6.8·6.10).
- 거버넌스·가드레일 감사지원: 액션 스페이스 봉인(권고만), bounded ReAct 루프(반복 ≤10), 실패 포획, 단계적 신뢰도 표기, 감시 가능한 로그, 인간-심사 구조 등 구현·코드 기준 감사(섹션 5, 표1).
- 공개 소매 패널(421,570행, 45개 상점, 81개 부서)에서 시스템을 스트레스 테스트하고, 두 마크다운 레버의 평균효과가 기본 규격에서는 유의하지만 서로 다른 검증에서 각각 실패함을 보여 ‘사양-의존적(specification-dependent)’ 결론을 정직하게 보고함(섹션 6).

## 접근 방법

* 문제는 CATE τ(x)=E[Y(1)−Y(0)\|X=x]와 ATE로 규정하고(섹션 3.1), Robinson 분해와 잔차-대-잔차 회귀(R-learner 형태)를 사용하는 DML(교차적합) 파이프라인을 통해 이질적 효과를 추정한다(회귀·성능은 EconML의 CausalForestDML, 랜덤포레스트로 뉴이선스 추정).
* 회귀잔차에 대해 인과 포리스트를 적합해 관측단위별 ˆτ(Xi)와 분산을 얻고, 잎(leaf) 단위 평균을 이용해 SLSQP로 다중 레버 제약 최적화(목표 백분율만큼 매출을 올리는 최소 δ 벡터)를 수행(섹션 3.2–3.3).
* 식별·재검증은 DoWhy CausalModel의 backdoor.linear_regression(공변량 조정 OLS)과 세 가지 refuters(placebo treatment, random common cause, data subset)를 사용해 신뢰도를 정성적 신호로 생성한다(섹션 3.4).
* 에이전트는 LangGraph/LangChain 기반의 multi-hop ReAct 루프(최대 10회 반복), 두-티어 메모리(AgentState.messages와 deterministic SESSION_STATE)를 채택해 범위(scope) 지속성과 안전성을 확보한다(섹션 4.1–4.2).
* 툴 인터페이스는 find_optimal_levers, analyze_whatif_scenario, analyze_variable_impact로 노출되며(각각 포리스트+옵티마이저, 시뮬레이션, DoWhy 백도어), 변수·날짜·수량 의미 해석은 티어드(정규식→LLM→퍼지매칭) 캐스케이드로 처리해 점진적 열화(degrade-gracefully)를 보장한다(섹션 4.3–4.4).
* 런타임 관찰성은 콜백으로 모든 툴 호출을 로깅하고 (q,c,a) 트리플을 판정용 LLM에 넘겨 세 축 점수와 근거를 LangSmith에 보낸다(섹션 4.5).

## 주요 결과

- 데이터: 공개 소매 패널(보고된 전처리 산출물: 421,570 행, 45 stores, 81 departments).
- 주요 발견(마크다운 레버): 기본 store–department–week 교차단면 사양에서 두 마크다운 레버(MarkDown2, MarkDown3)가 평균효과(ATE)에서 유의한 양(positive)을 보였으나 추가 검증에서 서로 다른 방식으로 실패해 ‘어느 평균을 신뢰할지’가 사양 의존적이라는 결론으로 귀결됨(섹션 6 전반).
- 구체적 불일치 사례: CausalForestDML이 산출한 MarkDown2의 ATE는 +$1,665/주로 보고되었으나 동일한 레버에 대해 DoWhy의 backdoor OLS 추정치는 0에 가까워 보강되지 않음(섹션 4.3, 6.11). MarkDown3는 store-clustered two-way fixed-effects(TWFE) 검사에서 계수가 소멸하거나 반대 방향으로 바뀌어 해당 검증을 통과하지 못함(섹션 6.5).
- 감응성/민감도: EconML 내장 omitted-variable-bias(robustness value) 결과—MarkDown3: 0.8% (유의성 소실에 필요한 최소 대칭적 교란 강도), MarkDown2: 0.0; 5% 가정하의 민감도 구간은 MarkDown3 ≈ [−$4,991, $8,715], MarkDown2 ≈ [−$5,886, $7,833]로 보고되어 비교적 넓음(섹션 7).
- 추가 평가: 골든셋(24문항)과 온라인 트레이스에서 LLM-as-judge 점수는 대체로 높은 faithfulness/ relevance를 보였으나 코드 감사로 실제로 두 개의 툴-레벨 버그(인과 추정 아티팩트 미구현, 의존성 회귀로 인한 도구 고장)가 발견되었고, 이 버그들이 존재하는 동안에도 LLM-as-judge 점수는 거의 변하지 않아(판정 점수가 버그에 민감하지 않음) 자동 판정만으로는 안심할 수 없음을 보여줌(섹션 6.8·6.10). 평균적 프롬프트 인젝션 저항성은 0.95(10문항 적대적 슬라이스)로 보고됨(섹션 3·6.10).

## 한계

- 저자 명시 한계(본문에서 직접 언급한 것) :
-  - 관찰자료에서의 식별은 근본적으로 무교란성(unconfoundedness)과 중첩(overlap)에 의존하므로 미측정 교란(unobserved confounding)을 배제할 수 없음(섹션 7).
-  - SUTVA(단위간 간섭 부재)가 가정되었으나 위반 가능성(부서 간 수요 대체·보완, 매장 간 크로스 쇼핑)이 존재하며 이를 테스트하거나 조정하지 않았음(섹션 7).
-  - TWFE 체크 자체는 반복·시점별 이질적 처치(마크다운의 켜짐/꺼짐, 이질적 효과) 하에서 음수 가중치 문제로 편향될 수 있어 이 체크를 완전한 판결 기준으로 보지 않음(섹션 6.5·7).」「 - 골든셋 및 judge 평가 범위의 한계: 골든셋은 24문항·단일 판정 모델로 제한되며 인간 재심사(골든셋 확장·HITL 보강)는 아직 구현되지 않음(섹션 7).」「 - 데이터 재현성/재료: 논문 코드 저장소는 공개되지만 Kaggle 원자료의 MarkDown1–5 원래는 store–week 그레인이고 본 프로젝트의 department-level 분해는 원천 문서화가 없어 완전히 재현 불가(데이터 가용성 섹션).

## 개발자 관점

- 툴-사용 에이전트를 설계할 때는 LLM 기억에만 의존하지 말고 결정적 세션 상태(SESSION_STATE)를 병행해 범위(scope)를 복원하도록 구현하라(두-티어 메모리).
- LLM을 ‘답변 생성기’와 ‘판정자(judge)’로 동일 모델에 맡기지 말고 독립된 판정 모델을 두어 관찰성 점수의 공유 맹점을 줄여라(섹션 4.5).
- 인과 추정과 식별을 분리하라: 이질적 효과 추정기(예: DML causal forest)와 그래프 기반 식별·재검증(DoWhy) 등 독립적 엔진을 병행해 교차검증/불일치 감시를 구현하라(섹션 3·4.3).
- 툴·추정간 불일치나 이상값을 자동으로 경고·차단하는 거버넌스(예: 툴간 불일치 플래그, 연속형 레버에 대한 합리적 bound 강제, 인간-심사 게이트)를 필수로 넣어라—연속 레버에 현재 bounds=None인 부분은 위험하다(섹션 3.3·5 표1).
- 평가 파이프라인은 코드 감사와 인간 검토를 포함한 ‘폐쇄 루프’로 설계하라: LLM-as-judge는 우선순위 신호일 뿐이며, 골든셋의 지속적 확장과 SME(도메인 전문가) 판정 보강이 필요하다(섹션 6.8·7).

**근거 범위:** 이 분석은 제공된 논문 PDF 본문을 기반으로 작성되었다. 본문에서 명시적으로 보고된 수치(예: 데이터 행·상점·부서 수, MarkDown2 ATE +$1,665/week, robustness values, 민감도 구간, 골든셋 크기, 프롬프트 인젝션 저항성 등)와 저자가 직접 서술한 한계·설계 세부사항을 사용했으며, 본문에 없는 구현·실험 수치나 재현 불가능한 내부 수치(예: 특정 하이퍼파라미터 값, 전체 코드 실행 결과의 세부 로그)는 생성하지 않았다. 일부 항목(예: judge 모델 독립성의 ‘부분적’ 개선)은 본문 진술을 요약한 것으로, 외부 검증이나 추가 자료가 있으면 더 확실히 보강될 수 있다.
