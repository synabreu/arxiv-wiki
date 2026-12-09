# Are Correct Causal Answers Decodable Even When Model Behavior Is Weak?

- **게시일:** 2026-12-09
- **arXiv:** [2612.13667v1](http://arxiv.org/abs/2612.13667v1) · [PDF](https://arxiv.org/pdf/2612.13667v1)
- **저자:** Mina Mikhael
- **분야:** cs.LG, cs.CL
- **선정 점수:** 5.73
- **선정 이유:** 최근성 1.2, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.5, 개발자 관심 0.0, 학술 신호 0.6, 오픈 웨이트·주요 연구조직 신호 2.5

[← 2026-12-09 목록으로 돌아가기](../daily/2026-12-09.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Hypothesis-end probes exceed behavior, the hypothesis-end text control, and premise-end](../assets/papers/are-correct-causal-answers-decodable-even-when-model-behavior-is-weak/figure-1.jpg)

*Figure · 원문 PDF 4쪽 · Figure 1: Hypothesis-end probes exceed behavior, the hypothesis-end text control, and premise-end*

![Figure 2: Hypothesis-end balanced accuracy by the causal relation asked about in the hypothesis. n+](../assets/papers/are-correct-causal-answers-decodable-even-when-model-behavior-is-weak/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2: Hypothesis-end balanced accuracy by the causal relation asked about in the hypothesis. n+*

<!-- paper-visuals:end -->

## 한 문장 요약

Corr2Cause의 관찰적 독립성 입력에 대해, Llama-3.1-8B-Instruct와 Qwen2.5-7B-Instruct의 최종층 은닉 상태에서 선형 분류기가 정답(Yes/No)을 고정된 예제 4,000개로 학습해 높은 정확도로 복원할 수 있음을 보이며, 이는 모델의 출력 행동이 거의 무작위일 때에도 참답이 내부에 디코드 가능함을 입증한다.

## 해결하려는 문제

기존 평가는 주로 모델의 출력(행동)에만 의존해 인과 질문에 대한 실패를 보고한다. 그러나 출력 실패가 모델 내부에 답의 표현이 없기 때문인지, 내부 표현을 출력 행동으로 전환하지 못해서인지 구별되지 않는다. 본 논문은 ‘모델 행동이 약할 때(correct causal answer를 맞히지 못할 때)도 최종층 은닉 상태에 정답이 선형적으로 디코드 가능한지’라는 질문을 탐구한다.

## 핵심 기여

- 최종층 은닉 상태에서의 정답의 선형 디코더 가용성을 Corr2Cause 벤치마크에서 실험적으로 입증함(두 개의 instruction-tuned 모델 대상).
- 세 위치( premise-end, hypothesis-end, last prompt token )의 최종층 상태를 비교해, hypothesis-end에서 정답이 가장 잘 디코드된다는 사실을 규명함.
- 텍스트 기반 TF–IDF 대조를 포함해, 선형 probe가 텍스트 정보만으로 얻을 수 있는 성능을 유의미하게 초과함을 보였음(프로브가 단순 텍스트 신호 이상을 이용함을 시사).
- 모델 행동(모델 출력)과 내부 표현(선형 디코더 성능) 사이의 해석 가능한 분리(dissociation)를 정량적으로 제시함.

## 접근 방법

* 데이터: 공식 Corr2Cause 데이터셋을 사용하고, 훈련샘플로 4,000개(라벨 균형: 각 라벨 2,000개, 유지된 relation-label 조합별 최대 400개)를 선택함.
* 검증집합 899개, 테스트 968개(음성 788, 양성 180).유지된 인과 관계: collider, confounder, non-child descendant, non-parent ancestor, parent( child 관계는 양성 예 없음으로 제외 ).모델: Llama-3.1-8B-Instruct(최종층 차원 4096)와 Qwen2.5-7B-Instruct(최종층 차원 3584), instruction-tuned된 고정(frozen) 모델들을 사용.입력/출력 읽기: 프롬프트는 가설이 반드시 참인지(Yes/No)만 묻도록 구성.
* 마지막 토큰의 다음-토큰 로그잇 z_Y, z_N로 강제선택 행동 p(Y)=exp(z_Y)/(exp(z_Y)+exp(z_N))로 계산해 모델 행동을 결정함.은닉 상태 추출: 각 예제에 대해 최종층에서 premise-end(전제 끝 토큰), hypothesis-end(가설 끝 토큰), last prompt token(마지막 프롬프트 토큰) 세 위치의 전체 은닉 벡터를 추출.선형 프로브: 각 위치별로 StandardScaler로 정규화한 뒤 L2 정규화 로지스틱 회귀(전체 은닉 차원 사용)를 학습해 Corr2Cause 정답(y)을 예측.평가: 불균형 라벨을 고려해 주 지표로 balanced accuracy(BAcc)를 사용했고, 추가로 ordinary accuracy와 AUROC을 보고함.
* 95% 신뢰구간은 relation 및 라벨을 층화(stratified)하여 2,000회 부트스트랩으로 산출.대조: hypothesis-end 시점의 텍스트만으로 학습한 TF–IDF + 로지스틱 회귀를 텍스트-대조(baseline)로 사용해 비교.

## 주요 결과

- 데이터 분할: 훈련 4,000, 검증 899, 테스트 968(음성 788, 양성 180).
- 모델 행동: Llama는 테스트에서 모든 항목에 대해 'No'를 예측해 ordinary accuracy 81.4%지만 balanced accuracy 50.0%이며 AUROC 0.520 (95% CI [0.494,0.544]). Qwen은 테스트에서 'Yes'를 87개 예측해 balanced accuracy 53.0% (95% CI [0.506,0.554])이고 AUROC 0.609 (95% CI [0.589,0.629]).
- 가설 끝(hypothesis-end) 선형 프로브: Llama에서 balanced accuracy 91.2% (검증 90.5%), Qwen에서 88.3% (검증 88.0%). 이 성능은 두 모델의 출력 행동을 크게 상회함(예: Llama 대비 +41.2 pp [38.9,43.4]; Qwen 대비 +35.3 pp [31.8,38.8]).
- 프롬프트 마지막 토큰 프로브: Llama BAcc 77.5% (95% CI [0.743,0.807]), Qwen BAcc 82.7% (95% CI [0.823,0.875])로, 이 위치에서 추출한 벡터에 대해 선형 분류기로도 모델의 직접적인 logits 대비 유의미히 더 좋은 성능을 보였음(각각 모델 readout 대비 +27.5 및 +31.9 pp).
- 전제 끝(premise-end) 프로브: Llama 55.1% 및 Qwen 55.2% BAcc로, 가설을 읽기 전 상태에서는 정답을 충분히 예측할 수 없음을 보임(가설-end로의 증가량: 각각 +36.2 및 +33.2 pp).」「TF–IDF 대조: hypothesis-end TF–IDF 기반 로지스틱 분류기는 BAcc 74.9%로 프로브보다 낮음. hypothesis-end 프로브는 TF–IDF보다 Llama에서 +16.3 pp [12.5,20.1], Qwen에서 +13.4 pp [9.3,17.4] 우수함.

## 한계

- 저자가 명시한 한계: 1) 은닉 상태에서 정보가 선형 디코드 가능하다고 해서 모델이 '내부적 인과표상(internal causal representations)'을 갖는다는 증거는 아님. 2) 관찰적(probing) 분석만 수행했으며 은닉 표현에 개입(intervention)을 가해 행동 변화를 확인하지 않음. 3) 분석은 오직 최종층과 선형 프로브에 국한되어 있어 더 깊은 층·비선형 탐색을 포함하지 않음. 4) 두 가지 유사한 크기의 모델과 단일 벤치마크(Corr2Cause)에 대해서만 실험을 수행함(일반화 제한).
- developer_takeaways[재현성·구현·배포·비용·안전성] / 구체적 시사점:
- 재현성: 필요한 구성요소는 Corr2Cause 데이터, Llama-3.1-8B-Instruct 및 Qwen2.5-7B-Instruct 체크포인트, 은닉 상태 추출을 위한 토크나이저/모델 인터페이스(세 위치별 토큰 인덱싱), StandardScaler 및 L2 로지스틱 회귀(전체 은닉 차원 4096/3584), TF–IDF baseline, 층화(stratified) 부트스트랩(2,000회)이다.
- 구현 세부: 프롬프트 마지막 토큰의 다음-토큰 로그잇(z_Y, z_N)을 사용한 forced-choice 판정식(논문 Eq.1)을 구현해야 하며, "Yes"와 "No"가 단일 토큰인지 모델 토크나이저에서 확인해 동일한 토큰을 사용해야 함. 은닉 벡터 추출 시 토큰 경계(예: premise-end, hypothesis-end)를 정확히 매핑해야 결과가 재현 가능하다. 로지스틱 회귀는 전체 은닉 차원을 입력으로, StandardScaler로 정규화 후 L2 패널티로 학습한다(정확한 C 값 등 하이퍼파라미터는 논문에 상세 명시 없음).」「비용·운영: 대상 모델들이 약 7–8B 매개변수 규모로 비교적 경량이어서 많은 수의 인퍼런스(∼5k 예제 수준)와 정규화된 피처로 선형 분류기를 학습하는 비용은 컸던 대규모 모델보다 낮음. 은닉 상태 추출·저장 시 메모리(특히 차원 4096)와 I/O 비용을 고려해야 함.」「안전성·해석 주의: 정답의 선형 디코드 가능성은 모델이 그 정답을 '이용'하거나 '신뢰할 수 있음'을 뜻하지 않으므로, 실서비스에서 선형 readout을 곧바로 동작으로 대체하거나 모델의 지식 수준을 과대평가하지 말 것. 디코더를 이용한 자동 보정은 추가적인 개입 실험(예: amnesic probing, causal intervention)으로 행동 변화를 검증해야 함.

## 개발자 관점

- 재현성: Corr2Cause 데이터와 동일한 훈련/검증/테스트 분할 규칙(훈련 4,000, 검증 899, 테스트 968) 및 relation-별 샘플링(각 relation-label 조합 최대 400개)을 따를 것.
- 은닉 추출: premise-end, hypothesis-end, last prompt token의 정확한 토큰 인덱싱과 'Yes'/'No'가 단일 토큰인지 확인해야 동일한 logits를 얻을 수 있음.
- 프로브 학습: 전체 최종층 차원(4096/3584)에 대해 StandardScaler 후 L2 로지스틱 회귀 사용; 하이퍼파라미터(C)는 논문에 명시되지 않아 검증 세트로 튜닝 권장.
- 평가·통계: 주 평가지표는 balanced accuracy이며, relation·label로 층화한 2,000회 부트스트랩으로 95% 신뢰구간을 산출하면 논문 결과와 일관성 있게 비교 가능.
- 배포·비용: 모델 크기가 7–8B로 비교적 비용 부담이 낮으나 대량 은닉 추출 시 저장·메모리 비용 고려 필요. 선형 프로브는 경량이어서 실시간 적용은 가능하나, 행동 변경을 보장하지 않음.

**근거 범위:** 이 분석은 제공된 논문 PDF 본문 전체(페이지 1–7)의 텍스트에 근거하여 작성되었음. 표(Table 2)의 일부 열이 PDF 추출 과정에서 줄바꿈/열 정렬로 가독성이 떨어지는 형태로 나열되어 있어, 본문 설명(본문의 수치 인용 문장)을 우선하여 숫자를 해석·요약했습니다. 표 형식의 일부 항목(특정 열의 정렬)은 원문 PDF를 직접 확인하면 더 명확해질 수 있습니다.
