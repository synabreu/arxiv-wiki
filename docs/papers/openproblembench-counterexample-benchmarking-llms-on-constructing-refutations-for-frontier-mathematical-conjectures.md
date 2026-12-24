# OpenProblemBench: Counterexample Benchmarking LLMs on Constructing Refutations for Frontier Mathematical Conjectures

- **게시일:** 2026-12-24
- **arXiv:** [2612.38824v1](http://arxiv.org/abs/2612.38824v1) · [PDF](https://arxiv.org/pdf/2612.38824v1)
- **저자:** Tianning Xiao, Zhiyi Li, Sihan Hu, Ruisi Wang, Youjin Deng, Kun Chen
- **분야:** cs.AI, cs.LG
- **선정 점수:** 5.87
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.5, 개발자 관심 0.0, 학술 신호 0.8, 오픈 웨이트·주요 연구조직 신호 2.5

[← 2026-12-24 목록으로 돌아가기](../daily/2026-12-24.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. Single-attempt counterexample discovery on OPB-CE-OPEN across four base models (percentages over full pool sizes of 86](../assets/papers/openproblembench-counterexample-benchmarking-llms-on-constructing-refutations-for-frontier-mathematical-conjectures/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1. Single-attempt counterexample discovery on OPB-CE-OPEN across four base models (percentages over full pool sizes of 86*

![Figure 2. Single-attempt counterexample discovery across the 12 refuted Fields-Medalist-associated conjectures in OPB-CE-OPEN.](../assets/papers/openproblembench-counterexample-benchmarking-llms-on-constructing-refutations-for-frontier-mathematical-conjectures/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2. Single-attempt counterexample discovery across the 12 refuted Fields-Medalist-associated conjectures in OPB-CE-OPEN.*

![Figure 3. Two complementary mechanisms for certifying frontier counterexamples in OPB-CE-OPEN. (a) ALG-3 (Rational Descent](../assets/papers/openproblembench-counterexample-benchmarking-llms-on-constructing-refutations-for-frontier-mathematical-conjectures/figure-3.jpg)

*Figure · 원문 PDF 5쪽 · Figure 3. Two complementary mechanisms for certifying frontier counterexamples in OPB-CE-OPEN. (a) ALG-3 (Rational Descent*

<!-- paper-visuals:end -->

## 한 문장 요약

이 논문은 미해결 수학 추측에 대한 LLM의 연구 역량을 평가하기 위해 반례 구성 벤치마크와 자동 판정 절차를 제안하고, 검증된 반례 풀이를 이용한 거부 샘플링 미세조정의 효과를 측정한다.

## 해결하려는 문제

기존의 정답 공개형 수학 벤치마크는 미해결 연구 문제의 발견 능력을 평가하기 어렵고, 자연어 증명 평가는 전문 심사 비용이 크다. 형식 증명은 라이브러리 지원 범위와 원래 명제의 충실한 형식화에 제약이 있으며, 사전 작성된 프로그램 검증기는 적용 대상이 좁다. 저자들은 반례의 명시성, 가정 충족 여부, 결론 위반 여부를 검사하면 연구 수준의 추측을 평가할 수 있는지, 그리고 검증된 반례 풀이로 모델 성능을 개선할 수 있는지를 연구한다.

## 핵심 기여

- 필즈상 수상자와 연관된 미해결 추측 86개와 일반 문헌에서 무작위 표본 추출한 100개로 OPB-CE-Open을 구성하고, 사전에 반례 존재를 가정하지 않는 단일 시도 평가를 제안한다.
- 기존 모델이 반례를 찾은 문제 중 Hard 12개와 Medium 18개를 골라, 다중 시도 및 모델 학습 효과를 비교하는 OPB-CE-30을 구성한다.
- 평가 세트 밖의 미해결 추측에서 수집한 검증 통과 풀이 궤적으로 DeepSeek-V4.1-Flash-1017을 미세조정하여 Gewu-W를 만들고, 수학 및 과학 코딩 벤치마크의 성능 변화를 보고한다.
- 서로 다른 추론 모델을 판정자로 사용한 일치도 실험과 대수·매듭이론 사례를 통해 자동 평가의 안정성과 반례 검증 방식을 조사한다.

## 접근 방법

* 각 추측을 정의, 배경, 참고문헌과 명시적인 반박 대상 문제를 포함한 Harbor 작업으로 표준화한다.
* 풀이 모델은 최대 추론 설정에서 Python과 웹 검색을 사용할 수 있으며, OPB-CE-Open은 문제당 1회, OPB-CE-30은 4회 독립 실행한다.
* 시간 초과나 최종 제출 누락은 0점이다.
* 사전 저장된 정답 없이 자동 추론 판정자가 문제에 대해 제출물을 블라인드 평가하고, 객체의 명시성·가정 충족·결론 위반을 기준으로 이진 판정을 내린다.
* OPB-CE-30에서는 4회 시도의 평균 성공률 Avg@1과 적어도 한 번 성공한 문제 비율 Best@4를 보고한다.
* 학습 단계에서는 평가 문제와 분리된 다른 추측에 대해 문헌 검색, 문제 축소, 후보 구성, Python/SymPy 검증을 포함한 전체 궤적을 수집하고, 검증을 통과한 궤적만으로 기반 모델을 거부 샘플링 미세조정한다.
* 논문은 별도의 신규 모델 아키텍처를 설명하지 않는다.

## 주요 결과

- OPB-CE-Open의 필즈상 연관 86문제에서 GPT-6.1 Sol은 12개(14.0%), Qwen 4 Max는 5개(5.8%), DeepSeek-V4.1-Flash-1017과 GLM-5.3은 각각 4개(4.7%)의 반례를 인정받았다. 나머지 세 모델의 성공 문제는 모두 Sol의 12문제에 포함되었다.
- 일반 문헌 표본 100문제에서는 Sol이 31개, Qwen과 DeepSeek가 각각 25개, GLM이 24개를 해결했으며, 네 모델의 합집합은 32개였다.
- OPB-CE-30에서 Sol의 Avg@1과 Best@4는 각각 89.17%와 96.67%(29/30)였다. 비교 모델의 범위는 각각 45.00~55.83%와 70.00~76.67%였다.
- Gewu-W는 기반 DeepSeek 대비 OPB-CE-30 전체 Avg@1을 45.00%에서 50.83%로, Best@4를 70.00%(21/30)에서 86.67%(26/30)로 높였다. Hard Best@4는 58.33%(7/12)에서 83.33%(10/12)로 올랐지만, Hard Avg@1 증가는 39.58%에서 41.67%로 2.08%p였다.
- 영역 외 평가에서 MathArena APEX 2025 Avg@1은 66.67%에서 77.08%, Best@4는 91.67%에서 100.00%로 올랐다. SciCode-Verified Avg@1은 83.59%에서 89.06%로 올랐으나 Best@4는 98.44%에서 96.88%로 낮아졌다. LongBench v2 단일 시도 정확도는 69.53%로 같았다.

## 한계

- 저자 명시: OPB-CE-Open에서 해결되지 않은 추측은 참일 수도, 거짓이지만 모델이 반례를 찾지 못한 것일 수도 있다. 따라서 발견률은 거짓 추측 비율의 하한으로만 해석해야 한다.
- 저자 명시: 웹 문헌 접근을 허용하므로 점수는 주어진 명제에 대한 종단 간 반박 능력을 측정하며, 학습 데이터 독립성이나 반례의 역사적 최초 발견을 보장하지 않는다.
- 저자 명시: 자연어 판정은 오류 가능성이 있으며 Lean 커널 검증과 다르다. 또한 명제의 양화사와 관례가 달라지면 평가에서 인정된 반례가 더 강한 변형까지 반박하지는 않는다.
- 저자 명시: 장시간 다중 시도에는 상당한 계산 비용이 들며, OPB-CE-30의 정수론·논리와 Hard 물리·해석 영역은 대표성이 제한된다. Hard 물리 문제는 0개이고 Hard 해석 문제는 1개다. 분야 및 난도 분류는 표 1 기준이다.

## 개발자 관점

- 재현 시 Harbor 작업, 최대 추론 설정, Python·웹 검색 허용 여부, 문제당 시도 횟수와 시간 초과 처리 방식을 함께 고정해야 한다. 데이터셋 주소는 https://huggingface.co/datasets/ontovira/OpenProblemBench-Counterexample 이고 모델 카드는 https://huggingface.co/ontovira/Gewu-W 이다.
- 단일 시도 신뢰도와 여러 시도의 문제 커버리지를 분리해 보고해야 한다. Gewu-W의 Hard Best@4 개선은 컸지만 Hard Avg@1 개선은 작았으므로, 단일 응답 제품에서 같은 크기의 향상을 기대해서는 안 된다.
- 반례 제출물은 명시적 객체, 가정 충족 근거, 결론 위반 근거를 구분해 저장하고 가능한 계산은 독립적으로 재실행하는 편이 좋다. 자동 판정 통과를 정식 수학적 인증이나 배포 안전성의 증거로 취급해서는 안 된다.
- 판정자 간 일치는 정답 정확도의 직접 측정이 아니다. 논문에서 228개 제출물에 대한 판정자 쌍별 일치율은 91.67~96.05%였으므로, 중요한 발견에는 독립 전문가 검토나 형식 검증을 추가해야 한다.
- 비용 산정에는 문제당 최대 추론 호출, 네 번의 독립 시도, 검색·코드 실행과 판정 호출을 포함해야 한다. 논문은 Medium에서 평균 시도 시간이 55.7% 줄었다고 보고하지만, 절대 비용이나 실행 시간은 제공하지 않는다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 1~11쪽 추출 텍스트의 본문, 표, 그림 설명과 부록을 사용했다. 학습 궤적 수, 미세조정 하이퍼파라미터, 정확한 예산과 무작위 표본 추출 절차는 제공 텍스트에서 확인되지 않는다. 판정 일치도는 두 풀이 모델의 제출물 228개에 대한 실험이며, 독립적인 정답 검증을 뜻하지 않는다. 논문과 인용된 연구의 실재 여부는 제공 텍스트 밖에서 별도로 확인하지 않았다.
