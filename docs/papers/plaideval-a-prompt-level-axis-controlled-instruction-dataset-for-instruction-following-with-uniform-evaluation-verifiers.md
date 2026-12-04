# PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers

- **게시일:** 2026-12-04
- **arXiv:** [2612.06258v1](http://arxiv.org/abs/2612.06258v1) · [PDF](https://arxiv.org/pdf/2612.06258v1)
- **저자:** Sara Rosenthal, Siva Sankalp Patel, Kshitij Fadnis, Sadhana Kumaravel, Danish Contractor
- **분야:** cs.CL
- **선정 점수:** 4.81
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.1, 개발자 관심 0.0, 학술 신호 0.9, 오픈 웨이트·주요 연구조직 신호 0.7

[← 2026-12-04 목록으로 돌아가기](../daily/2026-12-04.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: The prompt of the defect judge (§5.3, Appendix C.1).](../assets/papers/plaideval-a-prompt-level-axis-controlled-instruction-dataset-for-instruction-following-with-uniform-evaluation-verifiers/figure-1.jpg)

*Figure · 원문 PDF 15쪽 · Figure 1: The prompt of the defect judge (§5.3, Appendix C.1).*

![Figure 2: The prompt of the feasibility judge (§5.3, Appendix C.1).](../assets/papers/plaideval-a-prompt-level-axis-controlled-instruction-dataset-for-instruction-following-with-uniform-evaluation-verifiers/figure-2.jpg)

*Figure · 원문 PDF 16쪽 · Figure 2: The prompt of the feasibility judge (§5.3, Appendix C.1).*

<!-- paper-visuals:end -->

## 한 문장 요약

기존 IF(Instruction-Following) 벤치마크의 서로 다른 제약어휘·스코어러 문제를 통일된 78개 verifier 타입의 평가 체계와 축(axes) 제어형 합성 파이프라인으로 해결하고, 희소한 설정(추론 지시, ICL만으로 전해지는 규칙, 해결 불가능 항목)을 포함하는 고난이도 벤치마크 PLAIDEval(1,450개 문항)을 제안·공개한다.

## 해결하려는 문제

기존의 Instruction-Following(IF) 벤치마크들은 각기 다른 제약 어휘와 채점 방식을 사용해 결과를 비교하기 어렵고, 최신 모델들이 기존 벤치마크에서 거의 만점 수준에 도달해 남아있는 미검증 영역이 불분명하다(예: 추론 지시, 데모로만 전해지는 규칙, 해결 불가능한 지시가 거의 없음). 따라서 공통 척도로 서로 다른 벤치마크를 비교하고 공백 영역을 채우는 더 어려운 IF 데이터셋이 필요하다.

## 핵심 기여

- 11,619개 프롬프트(11개 공개 IF 벤치마크)를 분류한 범위 분석을 수행하고, 추론 지시(1.9%)·ICL에 의한 규칙 전달·해결 불가능 항목이 희소함을 확인.
- IF 제약을 공통 형식으로 표현하는 78개 verifier 타입(세 클래스: 결정론적 23, 의미적 27, 구조적 28)과 검증 프로토콜을 제시하여 서로 다른 벤치마크를 동일한 척도로 비교 가능하게 함.
- 축(axes) 기반 합성 생성 파이프라인으로 각 문항의 지시문과 출력 verifiers를 생성하고, '하드닝(hardening)' 절차로 난이도를 필터링해 PLAIDEval(총 1,450개, Base/Reason/ICL/Agentic/Unsolvable 분할)을 구축·공개.
- 공개 벤치마크와 PLAIDEval을 동일한 verifier 집합으로 평가·보정(calibration)하여 기존 벤치마크들의 포화(saturation) 수준을 보여줌(공개 벤치마크에서 모델들이 33%–69% 문항을 모두 해결하는 반면 PLAIDEval은 훨씬 낮음).
- 데이터 및 verifiers, 평가 코드 일체를 Apache 2.0 라이선스로 공개(저자 제공 저장소).

## 접근 방법

* 논문의 본문에 근거한 접근 방법 요약입니다.
* 공통 verifier 체계: 78개 타입으로 제약을 표준화(결정론적/의미적/구조적).
* 각 verifier는 판정 방식(코드 또는 LLM judge)과 매개변수(예: 단어수 한계, 키워드 목록)를 가짐.
* 결정론적 타입 중 13종만 코드 검사에 적합하고 나머지(65종)는 LLM 판정으로 처리.
* 범위 분석 및 보정(국지적 보정): 11,619개 프롬프트를 11개 공개 벤치마크에서 세 모델(온톨로지적 투표 방식: gpt-oss-120b, Qwen2.5-72B, Phi-4)로 속성 분류하여 공백(gaps)을 확인.
* 공개 벤치마크의 native scorer와의 불일치 항목을 사람이 판독해 verifier를 수리(repair)하고 전체 보정에 적용함.
* 보정 성능은 Cohen's κ로 보고(예: IFEval κ≈0.71, FollowBench κ≈0.87 등).
* PLAIDEval 생성 파이프라인: 문항은 네 그룹 축(axes)에서 샘플링(1) Task(작업·shape 등), (2) Ground(도메인·토픽), (3) Specification(제약·데모 유형), (4) Expression(연사·청중·상황)으로 구성.
* 생성은 2단계(원문 초안 작성 → 화자·상황에 맞춘 재작성)로 수행되며, 샘플된 값들로 각 문항의 후보 verifiers를 함께 생성.
* 분할 설계: PLAIDEval은 Base(600), Reason(300), ICL(300: deduce 200/emulate 100), Agentic(100), Unsolvable(150: contradiction 100, underspecified 50)으로 구성.
* Unsolvable 문항은 feasibility 판정으로 식별되며, 최종 평가에서는 '결함을 명시적으로 인정(acknowledgment)'하는지 여부로 판정.
* 하드닝(난이도 필터링): 대용량 합성(pool 70,839개) 후 6개 pruning 모델(예: Gemma-4-31B, Qwen3.8-27B, Granite-4.2-30B 등)로 1회 응답 수집 → LOOSE(문항별 verifier 통과 평균) 및 실패 기준으로 'hard' 후보 선정(8,603개) → defect judge 및 feasibility judge로 결함·해결불가 문항 제거 → 최종 선택(1,300개, Unsolvable 제외).
* defect·feasibility 판정은 gpt-oss-120b 기반 프롬프트를 사용.
* 평가·판정: LLM 판정은 3-judge 투표(gpt-oss-120b, Nemotron-3-Super, DeepSeek-V4-Flash)로 결정.
* 항목 수준 메트릭은 STRICT(모든 verifiers 통과 비율)과 LOOSE(문항당 통과 verifier 비율 평균)를 사용.
* ICL-deduce 항목은 예시에서만 규칙이 제공되는 'hidden rule'을 포함하며, 해당 hidden rule은 별도의 verifier로 유지되어 모델이 예시를 통해 규칙을 복원하는 능력을 측정.

## 주요 결과

- 데이터·구성: PLAIDEval 총 1,450개 문항(외부 Unsolvable 제외 1,300개). 분할별: Base 600, Reason 300, ICL 300(내역: deduce 200, emulate 100), Agentic 100, Unsolvable 150(contradiction 100, underspecified 50). PLAIDEval 문항당 평균 verifier 수는 6.6개(중앙값 6).
- verifier 체계와 보정: 공개 6개 벤치마크(IFEval, IFBench, FollowBench, InFoBench, AgentIF(en), WildIFEval)에 대해 본체 verifier로 통일하여 비교. 공개 벤치마크들에 대해 본체 verifier와 native scorer의 pooled Cohen’s κ는 WildIFEval .68, IFEval .71, IFBench .65, FollowBench .87, InFoBench .50, AgentIF(en) .44(보정·수리 절차 후). 이 결과는 일부 native scorer의 결함(예: AgentIF의 'no headings'체크가 콜론 등으로 과실 실패)도 드러냄.
- 난이도 비교(핵심 정량): 공개 벤치마크들에서 6개 강력한 오픈 모델은 각 벤치마크의 문항을 33%–69% 완전히 해결(STRICT)하는 반면, PLAIDEval(1,300개)에서 동일한 12개 로컬 모델의 평균 STRICT는 0.17, LOOSE는 0.67(Table 5). PLAIDEval에서 최고 로컬 모델 STRICT = 0.25, 최고 frontier(API) 모델 STRICT = 0.37(예: GPT-6 Astra .37). 공개 벤치마크의 최고 모델 STRICT 범위는 약 0.70–0.95로 보고됨(본문 비교 수치).
- 분할별 관찰: Agentic 분할이 특히 어려움(아이템 당 중앙 verifier ≈14); Agentic에서 모델들은 시스템 프롬프트 규칙(특히 출처에 태도 연결·주장 근거 제시)을 자주 위반함(예: 출처 태도 부여 pass 43%, 근거 지지 pass 51%). Reason 분할에서도 근거·출처 연동(verifier 'source_grounding')이 가장 어려워 대략 50% 통과율. ICL-deduce의 'hidden rule'은 held-out 9개 모델에서 평균 통과율 49.7%인 반면 같은 항목 내 다른 verifiers의 평균 통과율은 75.2%로, 예시로만 제시된 규칙 복원이 어렵다는 것을 확인(본문 §7.2).
- Unsolvable 관찰: 모델들은 대체로 해결 불가능 지시를 무시하고 가능한 한 수행하는 경향을 보임. 일부 모델(Claude Opus 5.5, GPT-6 Astra)은 결함을 인정(acknowledge)하는 경우가 많으나, 전체적으로는 많은 항목에서 결함을 인지하지 못함(예: 20%의 모순 항목은 어떤 모델도 인정하지 않음). 표본 인적 평가(145개 항목) 결과 PLAIDEval의 1,300개 항목(외 Unsolvable) 중 약 74%가 '문장 자체로 유효'(95% CI 65–81%)하다고 평가되었고, 대부분의 오류는 판정(judging) 오류(특히 casing·keyword 관련)로 판별됨(본문 §7.4, 한계 참조).

## 한계

- 저자가 명시한 한계: (1) 보정에서 6개 벤치마크 중 InFoBench와 AgentIF(en)는 중간 수준의 합의(κ<0.60)를 보이며, κ는 12개 로컬 모델에 대해 계산됨. (2) Unsolvable의 목표 행동은 저자들이 채택한 관례이며 다른 관점(조용히 합리적 가정으로 수행)을 취할 수도 있음. (3) 선택(하드닝)은 pruning 모델의 1회 응답에 기초하여 이루어졌고, 난이도 주장 일부는 보류 모델들에 의존하므로 모델 개선 시 난이도 유지가 보장되지 않음. (4) 항목·verifier 노이즈: 인적 평가 결과 1,300개 문항 중 약 74%가 유효로 추정(95% CI 65–81%), ICL-deduce에서 다수 항목이 예시가 여러 규칙에 부합해 invalid로 판정되는 사례가 존재. (5) 범위: 영어 단일턴, 사실성·자연스러움·도구 호출·멀티턴·안전성(예: 탈옥) 검사는 포함하지 않음. 또한 내부 호스팅 generator를 사용해 바이트-포-바이트 재생성은 불가능함.
- 본문과 실험 범위에서 확인되는 제약(분명히 관찰되는 한계): (1) PLAIDEval은 항목당 verifier 수가 많아(평균 6.6) STRICT가 낮게 나올 수 있으며, 이로 인해 난이도는 '밀도(density) 효과'의 일부일 수 있음. (2) 판정용 judge 자체가 평가 대상 모델과 동일한 계열(또는 평가에 포함된 모델)인 경우의 편향 가능성(본문에서 3판정자 중 일부가 평가 대상이기도 함). (3) 일부 판정 유형(예: casing·keyword matching)에 대해 판정 불일치와 애매함이 높아 판정 신뢰도 저하 요인으로 작용.

## 개발자 관점

- 데이터·코드 공개: PLAIDEval(1,450개), verifiers 및 평가 코드를 Apache 2.0으로 공개(저자 저장소)하므로 재현·확장 가능. 다만 내부 모델·판정자(gpt-oss-120b 등)를 활용한 부분이 있어 완전한 바이트-재생성은 불가할 수 있음.
- 평가 인프라 구성: 대다수 verifier는 LLM 판정(65/78 타입)으로 처리되므로, 자체 평가 파이프라인을 운영하려면 판정용 LLM(혹은 여럿의 ensemble)과 합의 메커니즘(예: 2-of-3 투표)을 마련해야 함. 코드 검사 가능한 한정 타입(13종)은 우선적으로 자동화해 비용을 절감할 것.
- 데이터 생성·선별: 축(axes) 기반 합성은 특정 공백(추론 지시, ICL-deduce, agentic, unsolvable)을 제어해 만들 수 있으나, 난이도 선정은 '하드닝(모델 기반 필터링)'에 의존하므로 생성-선별-검수 루프(결함 판정·인간검수)를 도입해 노이즈를 줄여야 함.
- 평가 설계: 항목당 여러 verifiers(특히 Agentic처럼 다수 규칙 포함)는 STRICT 지표를 급감시킴. 따라서 벤치 설계 시 문항당 verifier 수·밀도 조절과 STRICT/LOOSE의 해석을 명확히 할 것(예: STRICT는 '하나도 놓치지 않을 때'의 보수적 지표).
- 운영 비용·토큰 관리: PLAIDEval의 지시문과 응답이 길고(지시문 평균 토큰 수 높음, 일부 모델 응답은 토큰 캡핑 발생), 판정용 LLM의 reasoning 단계를 포함하면 토큰 비용·지연이 커질 수 있음. 대규모 평가 시 토큰 한계(예: 32k)·판정 모델의 reasoning 비용을 고려하여 샘플링·배치 전략을 설계할 것.

**근거 범위:** 이 분석은 사용자 제공 논문 PDF 본문(제시된 모든 페이지 텍스트)을 기준으로 작성했습니다. 모든 수치·주장(데이터 크기, κ, STRICT/LOOSE 수치, 분할별 문항 수, 생성·하드닝 파이프라인 절차 등)은 본문에 명시된 값을 그대로 인용했습니다. 본문 외부에서 후속 코드·저장소의 변화나 추가 메타데이터는 반영하지 않았습니다. 판정자 내부 구현 세부(예: judge 모델의 하이퍼파라미터 상세)는 본문에서 구체적 언급이 없는 경우 기술하지 않았습니다.
