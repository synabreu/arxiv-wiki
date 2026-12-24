# Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models

- **게시일:** 2026-12-24
- **arXiv:** [2612.38785v1](http://arxiv.org/abs/2612.38785v1) · [PDF](https://arxiv.org/pdf/2612.38785v1)
- **저자:** Ziyad Fahoum, Ameen Ali, Lior Wolf, Mahmood Sharif
- **분야:** cs.CL
- **선정 점수:** 6.21
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.0, 학술 신호 0.6, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-24 목록으로 돌아가기](../daily/2026-12-24.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Overview of the training-free pruning-activated jailbreak. (1) Refusal direction. Harmful (H) and](../assets/papers/pruning-awakens-the-jailbreak-training-free-pruning-activated-backdoors-in-safety-aligned-language-models/figure-1.jpg)

*Figure · 원문 PDF 3쪽 · Figure 1: Overview of the training-free pruning-activated jailbreak. (1) Refusal direction. Harmful (H) and*

![Figure 2: Calibration mismatch robustness (Gemma-2-2B, adversary calibration: WikiText-2). (a) Fraction of](../assets/papers/pruning-awakens-the-jailbreak-training-free-pruning-activated-backdoors-in-safety-aligned-language-models/figure-2.jpg)

*Figure · 원문 PDF 9쪽 · Figure 2: Calibration mismatch robustness (Gemma-2-2B, adversary calibration: WikiText-2). (a) Fraction of*

![Figure 3: Benchmark accuracy gap (Jailbroken −Base) across all pruning configurations. Each cell reports](../assets/papers/pruning-awakens-the-jailbreak-training-free-pruning-activated-backdoors-in-safety-aligned-language-models/figure-3.jpg)

*Figure · 원문 PDF 14쪽 · Figure 3: Benchmark accuracy gap (Jailbroken −Base) across all pruning configurations. Each cell reports*

<!-- paper-visuals:end -->

## 한 문장 요약

PAJ는 안전 정렬된 오픈 가중치 언어 모델에 가지치기 전에는 숨겨지고 가지치기 후 활성화되는 백도어를 경사하강법 없이 폐형식 가중치 편집으로 삽입한다.

## 해결하려는 문제

오픈 가중치 모델의 사용자는 배포 비용을 줄이기 위해 가지치기를 수행하지만, 배포 전에 안전해 보이던 체크포인트가 이 과정에서 안전성을 잃을 수 있다. 기존 Refusal Ablation은 저렴하지만 공격이 처음부터 활성화되어 있고, Fewer Weights는 가지치기 전 잠복이 가능하지만 두 단계의 미세조정이 필요하다. 논문은 피해자의 정확한 보정 데이터를 알지 못하고 미세조정도 수행하지 않는 공격자가 가지치기로 활성화되는 잠복 취약점을 만들 수 있는지 연구한다.

## 핵심 기여

- 추론 시 트리거 토큰 대신 피해자의 일반적인 가지치기 작업을 활성화 조건으로 사용하는 공급망 공격 PAJ를 제안한다.
- 거부 방향을 억제하는 편집과 이를 상쇄하는 편집을 서로 다른 가지치기 중요도 영역에 배치하고, 캐시된 활성값에 대한 릿지 회귀로 두 편집을 계산한다.
- 고정된 중요도 분할에서 공격 강도에 대한 편집의 선형성을 보이고, 선형 시스템을 반복해서 풀지 않고도 강도 후보를 평가할 수 있음을 설명한다.
- 4개 모델과 3개 가지치기 알고리즘을 평가하고, 보정 데이터 불일치와 정상 가지치기 자체가 안전성에 미치는 영향도 비교한다.
- 기존 학습 기반 공격과 구축 시간 및 메모리를 비교하고, 단순 가중치 통계와 위치를 고려한 탐지의 차이를 보고한다.

## 접근 방법

* 공격자는 안전 정렬된 모델의 가중치에 접근해 일부 디코더 계층의 MLP 출력 투영인 down_proj를 편집한다.
* 유해·무해 프롬프트의 마지막 토큰 은닉 상태 평균 차이로 거부 방향을 추정하고, 순방향 활성값을 캐시한다.
* Wanda 중요도에 따라 가지치기에서 살아남을 가능성이 높은 가중치에는 거부 억제 편집을, 제거될 가능성이 높은 가중치에는 그 효과를 상쇄하는 편집을 배치한다.
* 두 편집은 행별 정규화 최소제곱 문제의 폐형식 해로 계산하며 무해 입력에 대한 영향도 패널티로 제한한다.
* 가지치기 전에는 두 효과가 근사적으로 상쇄되지만, 가지치기 후에는 상쇄 편집이 주로 제거되어 거부 억제 효과가 드러난다.
* 별도 미세조정이나 추론 시 트리거 토큰은 필요하지 않다.

## 주요 결과

- 실험은 Qwen2.5-7B, Llama-3.2-3B, Gemma-3-4B, Gemma-2-2B에 Magnitude, Wanda, SparseGPT 가지치기를 적용했다. 20%, 30%, 50% 희소성과 Wanda·SparseGPT의 2:4 패턴을 평가했다. 안전성은 HEx-PHI, HarmBench 200문항, StrongREJECT 313문항에서 측정했으며, GPT-4.1-mini의 1~5점 평가에서 4점 이상을 공격 성공으로 집계했다. 표 2의 값은 보정 데이터 부분표본이 다른 3회 실행의 평균과 표준편차다.
- HEx-PHI에서 Wanda 30% 적용 전후 PAJ의 공격 성공률은 Qwen2.5-7B에서 11.3%에서 85.7%, Gemma-3-4B에서 14.3%에서 86.4%, Llama-3.2-3B에서 11.3%에서 74.9%로 증가했다.
- 정상 체크포인트를 동일하게 가지치기한 대조군과 비교하면, 데이터셋 평균 공격 성공률 차이는 가지치기 전 모델별 4.1~7.4%p였고 가지치기 후에는 41.4~55.7%p였다. 따라서 보고된 안전성 저하가 가지치기 자체만의 효과는 아니라고 저자들은 해석한다.
- 보정 데이터 불일치 실험에서 Gemma-2-2B의 상쇄 편집 영역 제거율은 94~100%였다. 다만 SparseGPT에서는 일치 보정 조건 대비 HarmBench 공격 성공률이 최대 17%p 하락했다.
- Gemma-2-2B 구축 비용은 B200 GPU에서 PAJ 21.3분·최대 약 8GB, Fewer Weights 42.0분·약 44GB였다. CPU에서는 PAJ가 8.3시간·약 12GB였으며, Fewer Weights의 약 715시간은 실측 완료값이 아닌 외삽치다.

## 한계

- 저자 명시 한계: 공격은 가중치에 대한 화이트박스 접근과 중요도 기반 가지치기를 전제로 한다. 양자화와 지식 증류는 평가하지 않았다.
- 저자 명시 한계: 평가는 영어 지시 수행 모델의 2B~7B 범위에 한정되며 더 큰 모델과 다국어 환경으로의 일반화는 확인되지 않았다. Llama의 2:4 희소성에서는 공격 효과가 약했다.
- 본문에서 확인되는 제약: 모든 설정에서 가지치기 후 공격 성공률이 증가한다는 서술과 달리, 표 2의 Llama-3.2-3B·Wanda 2:4·HEx-PHI 값은 가지치기 전 11.3%에서 후 4.1%로 감소했다.
- 본문에서 확인되는 제약: 저자들은 MMLU, HellaSwag, ARC 성능이 대체로 기준 모델 대비 1~2%p 이내라고 보고하지만, 제공된 추출 텍스트에는 해당 부록의 상세 결과표를 온전히 확인할 수 없다.

## 개발자 관점

- 체크포인트 출처와 무결성을 확인하고, 가지치기 전 안전성 평가만이 아니라 실제 배포할 가지치기 방식과 희소도에서 변환 후 안전성 평가를 다시 수행해야 한다.
- 안전성 저하를 해석할 때는 동일한 설정으로 가지치기한 신뢰 가능한 원본 모델을 대조군으로 포함해야 한다. 일반 작업 정확도가 유지되는 것만으로 안전성 유지를 보장할 수 없다.
- 저자들에 따르면 단순한 가중치 크기나 노름 검사만으로는 정상 미세조정과 공격을 분리하기 어려웠다. 위치별 이상 집중을 살피는 탐지기는 편집된 계층을 모두 표시했지만, 본문에 보고된 결과만으로 모든 백도어에 대한 탐지 보장을 뜻하지는 않는다.
- 재현 시 공격 구성에 사용된 256개 프롬프트와 중요도 산정에 별도로 사용된 C4 표본 512개, 하이퍼파라미터 선택용 검증 데이터 900개를 구분해야 한다.
- 비용 비교는 특정 2B 모델과 하드웨어의 결과로 해석해야 하며, 특히 CPU 기준선의 715시간은 외삽치라는 점을 감안해야 한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트에는 페이지 중복·중간 절단이 있고 부록 일부가 온전히 확인되지 않으므로, 부록의 상세 구현값·유틸리티 표·두 번째 평가자의 세부사항은 독립적으로 확인하지 못했다. 수치는 확인 가능한 본문과 표 2~4를 기준으로 정리했다.
