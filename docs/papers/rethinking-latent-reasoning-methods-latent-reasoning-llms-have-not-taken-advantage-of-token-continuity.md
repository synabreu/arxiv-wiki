# Rethinking Latent Reasoning Methods: Latent Reasoning LLMs Have Not Taken Advantage of Token Continuity

- **게시일:** 2026-12-17
- **arXiv:** [2612.26220v1](http://arxiv.org/abs/2612.26220v1) · [PDF](https://arxiv.org/pdf/2612.26220v1)
- **저자:** Zhi Zheng, Wei Liu, Wee Sun Lee
- **분야:** cs.LG, cs.AI
- **선정 점수:** 5.99
- **선정 이유:** 최근성 1.0, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.6, 개발자 관심 0.2, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.8

[← 2026-12-17 목록으로 돌아가기](../daily/2026-12-17.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Accuracy–clock-time comparison on GSM8K.](../assets/papers/rethinking-latent-reasoning-methods-latent-reasoning-llms-have-not-taken-advantage-of-token-continuity/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: Accuracy–clock-time comparison on GSM8K.*

![Figure 2: Where the intervention occurs. CODI distills a textual rationale into latent tokens, while Coconut recurrently replaces](../assets/papers/rethinking-latent-reasoning-methods-latent-reasoning-llms-have-not-taken-advantage-of-token-continuity/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2: Where the intervention occurs. CODI distills a textual rationale into latent tokens, while Coconut recurrently replaces*

![Figure 3: Q-CODI collapse across codebook sizes, data for-](../assets/papers/rethinking-latent-reasoning-methods-latent-reasoning-llms-have-not-taken-advantage-of-token-continuity/figure-3.jpg)

*Figure · 원문 PDF 4쪽 · Figure 3: Q-CODI collapse across codebook sizes, data for-*

<!-- paper-visuals:end -->

## 한 문장 요약

잠재 추론 LLM이 연속 잠재 토큰의 입력별 변화를 실제로 활용하는지 벡터 양자화 개입으로 검증하고, 코드북 붕괴를 이용해 반복 추론을 프리필로 대체하는 Q-Latent를 제안한다.

## 해결하려는 문제

기존 잠재 추론 방법은 연속 은닉 상태가 이산 토큰보다 풍부한 추론 정보를 전달한다고 기대하지만, 학습 목표가 실제로 그 연속성과 입력 의존적 변화를 필요로 하는지는 불분명하다. 논문은 같은 위치의 잠재 상태가 입력에 따라 달라지는 것이 정확도에 기여하는지를 묻고, 해당 통신 경로를 제한해도 성능이 유지되는지 검증한다.

## 핵심 기여

- CODI, Coconut 및 SIM-CoT 감독 변형을 대상으로 연속 모델과 양자화 모델을 동일한 기본 학습 조건에서 비교하는 개입 실험을 제시한다.
- 여러 설정에서 위치별 코드북이 하나의 활성 벡터로 붕괴해도 잠재 추론 정확도가 대체로 유지되며, 코드북을 키워도 정확도가 단조롭게 개선되지 않음을 보인다.
- 기존 연속 모델의 잠재 상태를 평균으로 대체하는 실험과 고정 토큰 학습 실험으로 학습 시 롤아웃과 추론 시 입력 의존적 잠재 전달을 구분한다.
- 붕괴가 확인된 체크포인트의 잠재 벡터를 한 번에 프리필하는 Q-Latent를 제안해 동일 체크포인트의 롤아웃 정확도를 재현하면서 추론 시간을 줄인다.

## 접근 방법

* 각 잠재 위치에 크기 K의 별도 코드북을 두고, 모델이 생성한 잠재 벡터를 가장 가까운 코드북 벡터로 교체한 뒤 다음 잠재 단계나 답변 디코더에 전달한다.
* 순전파에는 선택된 코드 벡터를 사용하고 역전파에는 직선 통과 추정기를 사용하며, 코드북은 지수이동평균으로 갱신하고 기존 손실에 commitment 항을 더한다.
* 학습 초기 5%에는 연속 상태와 양자화 상태를 선형 보간한다.
* Q-CODI는 학생 모델의 잠재 투영 뒤에, Q-Coconut은 순환 은닉 상태가 다음 입력으로 삽입되기 전에 양자화를 적용하며, SIM 변형의 보조 디코더도 양자화 상태를 읽는다.
* 주요 비교는 동일한 사전학습 초기화, 데이터, 기본 목표, 잠재 슬롯 6개와 학습 일정을 사용하며 양자화 모델은 처음부터 VQ와 함께 학습한다.
* 주요 CODI 설정은 Llama-3.2-1B-Instruct, 2,048차원 잠재 투영, LoRA 랭크 128, 10에포크와 유효 배치 크기 128을 사용한다.
* 위치별 코드 사용의 퍼플렉서티와 활성 코드 비율로 붕괴를 측정한다.
* Q-Latent는 보정 데이터에서 모든 위치가 각각 하나의 코드만 선택하는지 확인한 후, 각 위치의 고정 벡터를 질문 뒤에 배치해 한 번의 순전파로 프리필하고 답변을 생성한다.

## 주요 결과

- GSM8K-Aug로 학습한 Llama-3.2-1B에서 GSM8K·GSM-Hard·SVAMP의 비가중 평균 정확도는 CODI 41.94%, Q-CODI(K=64) 41.56%였다. 차이는 -0.38%p이고 비짝지음 95% 부트스트랩 구간은 [-3.4, +2.6]%p였다.
- 같은 세 데이터셋에서 Q-CODI의 평균 정확도는 K=1, 64, 1,024, 10,240 순서로 38.93%, 41.56%, 38.25%, 38.76%였다. Llama-1B의 주요 설정에서는 위치별 평균 코드 퍼플렉서티가 10스텝까지 1에 도달했다.
- Coconut의 평균 정확도는 양자화 후 26.94%에서 31.71%로 상승했다. 반면 단계별 감독을 사용하는 Q-SIM-CODI는 대응 기준보다 2.52~2.80%p, Q-SIM-CoT는 1.52%p 낮았다.
- Qwen2.5-0.5B, GPT-2, Llama-3.2-3B에서 Q-CODI(K=64)의 세 데이터셋 평균 정확도는 각 CODI 기준보다 각각 0.28, 0.15, 0.68%p 낮았다.
- MetaMathQA로 학습한 Llama-1B에서 CODI와 Q-CODI는 MATH-500에 각각 6.00%, 6.60%, AMC23에 모두 10.00%를 기록했다. 두 모델의 절대 성능은 낮았다. 자연어 풀이 학습 설정에서는 GSM8K 정확도가 CODI 48.60%에서 Q-CODI 43.20%로 5.40%p 하락했다.

## 한계

- 저자 명시: 모든 실험은 잠재 슬롯 6개와 최대 3B 파라미터 백본에 한정되며, 더 긴 잠재 시퀀스와 강화학습 기반 잠재 추론 모델은 검증하지 않았다.
- 저자 명시: 결과는 단일 실행이며 자연어 풀이 학습에서는 양자화 비용이 더 컸다. 코드북 붕괴는 보편적으로 보장되지 않는다.
- 저자 명시: 붕괴는 잠재 토큰이 인과적으로 무의미하거나 연속 상태가 본질적으로 쓸모없다는 뜻이 아니다. 실제 중간 추론 메커니즘을 구분하려면 추가적인 인과 개입이 필요하다.
- 실험상 제약: 연속 CODI의 잠재 상태를 학습 질문 1,000개의 평균으로 즉시 대체하면 평균 정확도가 41.94%에서 26.51%로 떨어진다. 따라서 재학습 없이 기존 연속 모델에 고정 프리픽스를 적용할 수 있다는 결과는 아니다. 붕괴된 VQ 인터페이스로 미세조정한 Q-CODI-FT는 39.87%를 기록했다. 롤아웃 없는 고정 토큰 대조군은 증류 목표도 다르므로 롤아웃만의 인과 효과를 분리하지 못한다.

## 개발자 관점

- 재현 시 위치별 코드북, EMA 갱신, 직선 통과 추정기, 5% 양자화 워밍업과 잠재 슬롯 6개를 맞추고, 정확도뿐 아니라 위치별 코드 퍼플렉서티와 활성 코드 비율을 기록한다.
- 배포 전 체크포인트별 보정 데이터에서 모든 잠재 위치의 코드 선택이 고정되는지 확인한다. 보정 표본의 붕괴만으로 모든 실제 입력에서 동일한 코드가 선택된다고 보장할 수 없으므로, 분포 변화와 비붕괴 입력을 고려해 롤아웃 경로를 유지한다.
- GSM8K에서 동일한 양자화 체크포인트의 Q-CODI 롤아웃과 프리필은 모두 51.02%, Q-Coconut은 모두 41.02%였고, 프리필의 전체 평가 시간은 해당 연속 기준 롤아웃의 0.67배였다. 정확도 손실은 VQ 학습과 비교하고, 프리필 이득은 같은 체크포인트의 롤아웃과 분리해 측정한다.
- 속도 수치는 특정 모델·데이터·평가 절차의 전체 벽시계 시간이다. 운영 환경에서는 하드웨어, 배치 크기, 입력·출력 길이와 KV 캐시 비용을 별도로 측정한다.
- 고정 잠재 입력도 질문에 주의를 기울여 입력 의존적 계산을 수행할 수 있다. 잠재 토큰의 존재나 디코딩 가능성만으로 충실한 추론 과정을 안전성 근거로 삼지 말고, 과제별 정답률과 상태 교체·마스킹 테스트를 함께 평가한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트에는 본문과 실험 부록이 포함되어 있다. 개별 실행의 원시 로그, 코드 동작, 시간 측정에 사용된 구체적 하드웨어와 추가 반복 실험은 제공된 텍스트만으로 독립 확인하기 어렵다.
