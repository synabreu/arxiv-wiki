# TICK: Self-Grounding from Unlabeled Videos for Open-World Activity Recognition

- **게시일:** 2026-12-18
- **arXiv:** [2612.27717v1](http://arxiv.org/abs/2612.27717v1) · [PDF](https://arxiv.org/pdf/2612.27717v1)
- **저자:** Shanmukha Vellamcheti, Sathyanarayanan N. Aakur
- **분야:** cs.CV
- **선정 점수:** 6.12
- **선정 이유:** 최근성 0.9, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.2, 개발자 관심 0.2, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 2.5

[← 2026-12-18 목록으로 돌아가기](../daily/2026-12-18.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. Right scene, wrong moment. (a) Seven frozen VLMs miss the queried action; all five TICK-adapted backbones identify it](../assets/papers/tick-self-grounding-from-unlabeled-videos-for-open-world-activity-recognition/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1. Right scene, wrong moment. (a) Seven frozen VLMs miss the queried action; all five TICK-adapted backbones identify it*

![Figure 2. TICK overview. The main setting transfers from exocentric Charades videos to egocentric kitchen activities; the same procedure](../assets/papers/tick-self-grounding-from-unlabeled-videos-for-open-world-activity-recognition/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2. TICK overview. The main setting transfers from exocentric Charades videos to egocentric kitchen activities; the same procedure*

![Figure 3. From broad activities to specific actions. Qwen3.5-4B predictions after each TICK stage. (a,b) Selected examples; reward bars](../assets/papers/tick-self-grounding-from-unlabeled-videos-for-open-world-activity-recognition/figure-3.jpg)

*Figure · 원문 PDF 8쪽 · Figure 3. From broad activities to specific actions. Qwen3.5-4B predictions after each TICK stage. (a,b) Selected examples; reward bars*

<!-- paper-visuals:end -->

## 한 문장 요약

TICK은 라벨 없는 영상의 서로 다른 순간을 대조하고 동결된 원본 비전-언어 모델의 자체 평가로 강화학습하여, 미리 정의된 활동 목록 없이 특정 순간의 행동을 생성하도록 학습한다.

## 해결하려는 문제

기존 비전-언어 모델은 자유로운 활동 설명을 생성할 수 있지만, 실제 구간의 행동 대신 장면 전체의 활동이나 시간적으로 인접한 다른 행동을 설명하는 경우가 많다. 후보 활동 목록을 구축하거나 추론 시 여러 가설을 검색하는 방식은 개방성을 제한하거나 추가 연산을 요구한다. 이 논문은 주어진 영상 구간에서 후보 어휘 없이 행동과 대상을 직접 생성하는 완전 개방형 인식 문제를 다루며, 모델이 정답을 직접 생성하지 못하더라도 가설의 시각적 적합도를 순간별로 구별하는 잠재 능력을 자체 학습 신호로 활용할 수 있는지 묻는다.

## 핵심 기여

- 같은 영상의 시간적 대조를 이용하는 라벨 없는 2단계 강화학습 프레임워크를 제안한다. 학습에는 외부 교사나 활동 라벨이 필요 없고, 추론에는 후보 검색이나 재순위화가 필요 없다.
- 동결된 원본 모델의 조건부 생성 가능도와 문맥을 이용한 행동 검증을 각각 Focusing과 Sharpening의 보상으로 사용한다.
- 5개 백본과 4개 학습 데이터 출처에서 1인칭·3인칭 시점 간 제로샷 전이를 평가하고, 활동 인식 외의 시간 이해와 다른 인식 프로토콜로의 전이도 조사한다.

## 접근 방법

* 각 학습 영상을 4개 구간으로 나누고 각 구간에서 겹치지 않는 4초 윈도 하나씩을 표본화한다.
* 목표 윈도의 나머지 3개는 같은 영상의 비교 순간인 kin이다.
* Focusing에서는 정책이 윈도당 16개 설명을 생성하고, 어댑터를 끈 동결 원본 모델이 각 설명의 정답 토큰 로그 가능도를 목표, kin 3개 및 역재생 목표에서 평가한다.
* 가장 높은 음성 점수 하나를 제외한 나머지와 목표 점수의 차이를 보상으로 쓰며, 출력 형식 제약, 회색 프레임 대비 시각 의존성 페널티와 동사 합의 가중치를 추가한다.
* Sharpening에서는 Focusing 정책이 윈도당 10개 설명을 생성한다.
* 동결 모델은 목표 전후 각 2초를 포함한 영상에서 해당 행동이 목표 구간에 나타나는지 Yes/No 토큰 점수로 검증하며, 목표 점수에서 kin의 평균 점수를 뺀 값을 보상으로 쓴다.
* 두 단계 모두 GRPO와 KL 정규화를 사용하며 LoRA 랭크는 16, 스케일은 32다.
* 주 실험의 Qwen3.5-4B는 각각 50회와 70회 업데이트하며, 정책은 윈도당 12프레임을 보고 Sharpening 검증기는 전·중·후 24프레임을 본다.
* 추론에서는 주어진 구간의 12프레임만 사용해 greedy decoding으로 설명 하나를 생성한다.
* 경계 탐지, kin 비교, 검증기 호출은 추론에 포함되지 않는다.

## 주요 결과

- 주 실험은 라벨 없는 3인칭 Charades로 학습하고 EPIC-KITCHENS-100 9,668개 구간, GTEA Gaze 113개 윈도, GTEA Gaze+ 3,288개 윈도에서 평가했다. 5개 백본 모두 세 데이터셋의 AND 점수가 개선됐으며, 백본·데이터셋 조합별 상승 폭은 4.0~22.0%p였다. AND는 PEDANTS, NLI, UR9B가 모두 정답으로 판정한 비율이다.
- Charades로 학습한 Qwen3.5-4B의 EPIC AND는 22.9%에서 35.5%, 공식 Action@1은 20.2%에서 28.1%, Noun@1은 34.3%에서 44.3%로 상승했다. 학습된 4B 모델은 세 1인칭 데이터셋 모두에서 동결된 Qwen3.5-122B-A10B보다 PEDANTS, NLI, UR9B, AND가 높았다. 이는 해당 평가 지표에서의 비교이지 모든 작업에서의 우위를 뜻하지는 않는다.
- 체크포인트 선택용 구간을 제외한 EPIC 평가에서 4B의 AND는 22.8%에서 35.6%, Action@1은 20.1%에서 27.9%로 상승했다. Action@1 증가의 95% 부트스트랩 구간은 7.0~8.6%p다.
- Charades, Charades-Ego, ActivityNet, EgoLife별로 별도 학습한 4B 모델은 1인칭·3인칭 시험 데이터셋을 포함한 20개 출처–데이터셋 조합 모두에서 AND가 상승했다. Charades 학습 모델은 TempCompass 상태 변화 하위 집합에서 71.3%에서 76.9%로 5.6%p 개선됐다.
- EPIC 전체에서 같은 영상의 다른 주석 구간과 일치하는 잘못된 순간 예측은 26.6%에서 19.0%로 감소했다. 짧은 행동 코호트에서는 정답 동사와 대상의 공동 일치가 15.4%에서 26.9%로 증가했다.

## 한계

- 저자 명시: 입력 영상 구간은 주어져 있다고 가정하며, 이벤트 경계 발견과 개방형 행동 설명 생성을 함께 해결하지 않는다.
- 저자 명시: 같은 영상의 대조 순간이 반복 행동, 모호한 상호작용 또는 시간적 변화가 적은 영상에서 충분한 학습 신호를 제공할지는 불분명하다. 자유형 설명의 의미 동등성과 미묘한 행동·대상 차이도 평가하기 어렵다.
- 실험 범위상 제약: 표 1의 전체 평가에는 체크포인트 선택에 사용한 EPIC 1,076개 구간과 GTEA Gaze+ 855개 윈도가 포함된다. 해당 구간을 제외해도 전 백본의 AND 개선은 유지되지만, 전체 표를 완전히 독립적인 테스트 결과로 해석하면 안 된다.
- 실험 범위상 제약: 답변 길이를 맞춘 뒤 EPIC과 GTEA Gaze+의 PEDANTS 차이는 각각 -1.1%p와 +0.6%p로 작아졌다. NLI, UR9B, AND와 EPIC Action@1의 개선은 유지됐으나, PEDANTS의 원래 상승분은 길이 선호의 영향을 받는다. Qwen3.8-27B의 EPIC WUPS도 1.9%p 하락했다. 아울러 학습 예산이 같았던 Charades 라벨 지도학습 비교는 해당 데이터의 거친 라벨 조건에 한정되며, 라벨 없는 학습이 일반적으로 지도학습보다 우월함을 입증하지 않는다.

## 개발자 관점

- 재현 시 본문과 부록의 데이터 분할 및 체크포인트 선택 구간을 구분하고, 선택 구간을 제외한 결과도 보고해야 한다. 4B 기준 Focusing은 100개 영상의 400개 순간, Sharpening은 다른 478개 영상의 1,120개 순간을 사용한다.
- 구현 시 가장 유사한 음성 하나를 제거하고 역재생 음성을 포함하는 Focusing 보상, Sharpening의 목표 대비 kin 검증 점수, 동사 선두 2~5단어 형식 제약을 누락하지 않도록 한다. 검증기의 전후 문맥은 학습 때만 사용한다.
- 배포 시 추론 호출은 구간당 1회지만, 학습에는 다수의 후보 생성과 여러 순간에 대한 동결 모델 평가가 필요하다. 논문은 GPU 시간이나 금전 비용을 제시하지 않으므로 실제 학습 비용은 별도 측정해야 한다.
- 실서비스에는 먼저 활동 구간을 제공하는 별도 경계 탐지 단계가 필요하다. 반복적이거나 변화가 적은 영상에서는 대조 신호를 점검하고, 자유형 출력의 동사와 대상 정확도를 여러 지표와 사람 검토로 확인하는 편이 안전하다.
- 일반 능력 보존은 평가한 벤치마크 범위의 결과다. Charades 학습 4B에서 MMBench, POPE, MMLU 변화는 최대 0.1%p였지만, 이를 모든 도메인이나 안전성 보장으로 확대해서는 안 된다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트의 본문, 표와 부록을 근거로 했으며, 그림의 세부 시각 정보와 실제 코드·체크포인트는 독립적으로 확인하지 못했다. 실험 수치는 논문 보고값이다.
