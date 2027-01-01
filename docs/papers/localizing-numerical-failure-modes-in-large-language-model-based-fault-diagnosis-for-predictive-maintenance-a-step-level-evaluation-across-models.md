# Localizing Numerical Failure Modes in Large Language Model-Based Fault Diagnosis for Predictive Maintenance: A Step-Level Evaluation Across Models

- **게시일:** 2027-01-01
- **arXiv:** [2612.50131v1](http://arxiv.org/abs/2612.50131v1) · [PDF](https://arxiv.org/pdf/2612.50131v1)
- **저자:** A. F. M. Farhad, Sukanta Nath, Dipta Dhar, Md Sadman Hafiz
- **분야:** cs.LG, cs.CL
- **선정 점수:** 6.18
- **선정 이유:** 최근성 1.0, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.0, 학술 신호 0.9, 오픈 웨이트·주요 연구조직 신호 1.2

[← 2027-01-01 목록으로 돌아가기](../daily/2027-01-01.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Overview of the study methodology. Llama 3.3 70B and GPT-5.6 Luna were evaluated under condition B only.](../assets/papers/localizing-numerical-failure-modes-in-large-language-model-based-fault-diagnosis-for-predictive-maintenance-a-step-level-evaluation-across-models/figure-1.jpg)

*Figure · 원문 PDF 9쪽 · Figure 1: Overview of the study methodology. Llama 3.3 70B and GPT-5.6 Luna were evaluated under condition B only.*

![Figure 2: Conditional pass rate at each waterfall stage under Condition B; each stage is evaluated only for responses that](../assets/papers/localizing-numerical-failure-modes-in-large-language-model-based-fault-diagnosis-for-predictive-maintenance-a-step-level-evaluation-across-models/figure-2.jpg)

*Figure · 원문 PDF 10쪽 · Figure 2: Conditional pass rate at each waterfall stage under Condition B; each stage is evaluated only for responses that*

![Figure 3: Distribution of LLM-computed power values on a log10 scale. (a) GPT-4o-mini. (b) Gemini 2.5 Flash](../assets/papers/localizing-numerical-failure-modes-in-large-language-model-based-fault-diagnosis-for-predictive-maintenance-a-step-level-evaluation-across-models/figure-3.jpg)

*Figure · 원문 PDF 11쪽 · Figure 3: Distribution of LLM-computed power values on a log10 scale. (a) GPT-4o-mini. (b) Gemini 2.5 Flash*

<!-- paper-visuals:end -->

## 한 문장 요약

이 논문은 예지보전용 LLM의 고장 진단 오류가 어디서 발생하는지 파악하기 위해 명시적 진단 규칙과 중간 계산을 5단계 워터폴로 검증한다.

## 해결하려는 문제

기존 연구는 이진 고장 탐지의 높은 정확도나 최종 진단 F1에 주로 의존하므로, 드문 고장 유형의 진단 성능과 규칙 적용 과정의 오류를 구별하기 어렵다. 이 연구는 LLM이 명시된 물리 규칙을 실행할 때 오류가 최초로 발생하는 단계, 산술 복잡도에 따른 정확도 변화, 모델별 실패 양상, SHAP와 ML 예측을 추가했을 때의 효과를 묻는다. LLM을 기존 예측 모델의 대체재로 제안하기보다 규칙 실행 과정을 감사하는 것이 목적이다. [2, 4쪽]

## 핵심 기여

- 규칙 확인, 입력값 추출, 계산, 임계값 비교, 최종 진단의 5단계 워터폴을 제안하고 고장별 최초 실패 단계에 오류를 귀속한다.
- 뺄셈, 곱셈, π를 포함한 다단계 계산으로 구성한 규칙에서 모델별 계산 정확도 저하 양상을 비교한다.
- 계산 피연산자 누락, 미계산 수식 반환, 비정형 계산 오류를 구분해 모델별 실패 유형을 분석한다.
- SHAP 속성 추가가 GPT-4o-mini의 고장 유형별 성능을 서로 다른 방향으로 변화시키지만 Gemini에서는 보정 후 유의한 변화를 보이지 않음을 보고한다.
- 자체 보고 신뢰도의 한계와 외부 계산기 사용 후에도 임계값 비교 오류가 남는 현상을 평가한다.

## 접근 방법

* AI4I 2020의 10,000건 중 전체 고장 339건과 무작위 추출한 정상 339건으로 균형 평가셋을 구성한다.
* 고장 유형은 온도차와 회전속도를 사용하는 HDF, 마모량과 토크의 곱을 사용하는 OSF, 토크×회전속도×2π/60을 사용하는 PWF, 확률적 TWF, 예측 불가능한 RNF다.
* GPT-4o-mini와 Gemini 2.5 Flash를 데이터만 제공하는 A, 규칙을 추가한 B, SHAP를 추가한 C, 이진 XGBoost 예측과 확률을 추가한 D에서 평가하고, Llama 3.3 70B와 GPT-5.6 Luna는 B에서만 평가한다.
* XGBoost와 TreeExplainer의 예측·속성값은 계층화 5겹 교차검증의 각 홀드아웃 샘플에서 생성한다.
* 각 샘플과 조건에 대해 API를 3회 호출하며 최종 진단은 다수결을 사용한다.
* Gemini와 Luna는 명시적 추론 단계를 끄고, Luna의 온도는 API 고정값 1, 나머지는 0으로 설정한다.
* JSON 응답은 프롬프트로만 요구한다.
* 워터폴은 S1 규칙 키 존재, S2 입력값 추출, S3 독립 계산값과의 비교, S4 실제 라벨과의 비교, S5 최종 고장 목록을 순서대로 확인하며 최초 실패만 귀속한다.
* S2 허용오차는 ±0.01, S3 기본 상대오차는 2%다.
* 최종 고장별 F1은 중간 단계 합격 여부와 별도로 계산한다.
* 조건별 정확성은 대응표본 McNemar 검정으로 비교하고 주요 F1에는 샘플 단위 부트스트랩 신뢰구간을 제시한다.
* [5–8, 24–28쪽]

## 주요 결과

- 규칙 추가 A→B에서 Gemini의 HDF F1은 0.000→0.946, OSF는 0.000→0.995로 상승했다. GPT-4o-mini의 HDF는 0.032→0.920으로 상승했지만 TWF는 0.130→0.000으로 하락했다. 논문은 A→B의 고장별 정확성 변화가 모두 p<0.001이라고 보고한다. [9–10쪽]
- 규칙만 제공한 B의 S3 정확도는 HDF·OSF·PWF 순으로 GPT-4o-mini가 100.0%·50.8%·0.0%, Gemini가 100.0%·99.8%·94.4%였다. GPT-4o-mini의 PWF 실패 2,033건 중 1,107건은 피연산자 누락이었다. 0.5%, 1%, 2%의 상대오차 기준에서도 주요 모델 순위와 복잡도 경향은 유지됐다. [10–12, 25쪽]
- Llama는 유효 응답 2,031건 중 1,400건에서 OSF와 PWF 계산값 대신 미계산 수식을 반환했다. 그럼에도 OSF F1은 0.979였으며, 수식을 반환한 OSF 응답의 99.2%는 최종 트리거 판단이 정확했다. 반면 GPT-5.6 Luna는 B에서 PWF S3 정확도 99.95%, OSF 100%였고 피연산자 누락과 수식 반환은 관찰되지 않았다. [14–16쪽]
- B→C에서 GPT-4o-mini의 F1은 HDF 0.920→0.766, PWF 0.221→0.167로 감소하고 OSF 0.322→0.596, TWF 0.000→0.460으로 증가했다. 네 유형 모두 대응 정확성 차이가 Bonferroni 보정 기준 p<0.0125를 충족했다. Gemini는 같은 비교에서 보정 후 유의한 차이가 없었다. C→D에서는 두 주모델 모두 고장 유형별 유의한 차이가 없었다. [13–14쪽]
- GPT-4o-mini는 B에서 계산 정확도가 100%인 HDF와 0%인 PWF에 각각 평균 신뢰도 90.9와 91.0을 보고했다. Gemini도 C의 PWF에서 계산이 틀린 응답의 평균 신뢰도가 99.4로 정답 응답의 97.9보다 높았다. [14–15, 26쪽대쪽이 아님: 26쪽 표 9 참조으로 정정 없이 26쪽 표 9에서도 확인된다.]

## 한계

- 저자 명시: 단일 AI4I 데이터셋과 인위적으로 균형을 맞춘 평가셋에 한정된다. 평가셋의 고장 비율은 50%로 원본의 3.39%와 다르므로 보고된 성능을 운영 환경의 성능으로 직접 해석할 수 없다. [5, 17쪽]
- 저자 명시: SHAP는 숫자와 방향 표시로만 제공됐고 JSON 출력 제약도 사용됐다. 다른 표현 방식이나 활성화된 추론 모드에서 결과가 같을지는 확인되지 않았다. 모델 버전이 바뀌면 실패 양상도 달라질 수 있다. [17–18쪽]
- 저자 명시: TWF 규칙을 GPT-4o-mini가 선택적으로 따르지 않은 내부 원인은 블랙박스 실험으로 확인할 수 없다. 계산기 실험도 GPT-4o-mini의 B 조건에만 적용됐다. [17쪽]
- 실험 범위상 제약: Luna와 Llama는 B 조건에서만 평가됐다. 따라서 SHAP와 ML 예측의 모델별 효과나 계산기 효과를 네 모델 전체로 일반화할 수 없다. [6, 17쪽대쪽이 아님: 17쪽에서 확인된다.]

## 개발자 관점

- 결정론적 계산뿐 아니라 임계값 비교와 최종 고장 목록 생성까지 코드로 구현하고, LLM은 규칙 해석과 설명에 활용하는 구성이 안전하다.
- 모델·버전·프롬프트·출력 스키마마다 동일 샘플을 반복 평가하고, 최종 F1과 함께 추출값, 계산값, 비교 결과를 기록해 최초 실패 지점을 구분한다.
- SHAP나 별도 모델의 예측을 프롬프트에 추가할 때는 전체 정확도만 보지 말고 고장 유형별 이득과 손해를 대응 비교한다. 자체 보고 신뢰도만으로 결과를 자동 승인하지 않는다.
- 재현 시 3회 호출, 다수결, 파싱 실패 수, 허용오차, 추론 설정과 온도를 함께 기록한다. 논문은 실험 전체 API 비용을 약 27.35달러로 보고하지만, 이 수치만으로 운영 환경의 지연·비용이나 감사 오버헤드를 추정할 수는 없다. [18, 27–28쪽]

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 1–28쪽 추출 텍스트와 부록의 실험 설정·표를 확인했다. 실제 PDF 원본이나 외부 실험 코드·API 응답은 별도로 검증하지 못했다.
