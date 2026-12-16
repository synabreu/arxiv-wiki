# Theta: A Foundation Model of Neural Networks

- **게시일:** 2026-12-16
- **arXiv:** [2612.25075v1](http://arxiv.org/abs/2612.25075v1) · [PDF](https://arxiv.org/pdf/2612.25075v1)
- **저자:** Boris Knyazev, Urban Lutz, Damian Falk, David Jin, Aron Asefaw, Léo Meynent, Moritz Grävinghoff, Tobias Ettling, Konstantinos Tzevelekakis, Rico Städeli, Damian Borth
- **분야:** cs.LG, cs.AI, cs.CL, cs.CV, cs.NE
- **선정 점수:** 5.25
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.5, 개발자 관심 0.2, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 2.1

[← 2026-12-16 목록으로 돌아가기](../daily/2026-12-16.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. Theta’s initial capabilities, after pretraining with a reconstruction objective only. (a) Embed: the nearest](../assets/papers/theta-a-foundation-model-of-neural-networks/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1. Theta’s initial capabilities, after pretraining with a reconstruction objective only. (a) Embed: the nearest*

![Figure 2. Theta’s architecture and the two signals that condition it. The encoder compresses every 256-weight token into](../assets/papers/theta-a-foundation-model-of-neural-networks/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2. Theta’s architecture and the two signals that condition it. The encoder compresses every 256-weight token into*

![Figure 3. Weight tokenization. Each neuron (row of a weight matrix) is cut into 256-dimensional weight tokens. The](../assets/papers/theta-a-foundation-model-of-neural-networks/figure-3.jpg)

*Figure · 원문 PDF 5쪽 · Figure 3. Weight tokenization. Each neuron (row of a weight matrix) is cut into 256-dimensional weight tokens. The*

<!-- paper-visuals:end -->

## 한 문장 요약

Theta는 다양한 신경망의 가중치를 직접 학습해 모델을 검색·복원·최적화할 수 있는 잠재공간을 구축하는 트랜스포머 오토인코더다.

## 해결하려는 문제

기존 가중치 공간 학습은 제한된 모델 동물원이나 특정 구조에 집중하는 경우가 많았고, 범용 LLM으로 가중치를 텍스트로 읽고 수정하는 방식은 가중치당 약 2개 토큰이 필요해 대형 모델에 적용하기 어렵다. 이 연구는 공개된 이질적인 신경망의 가중치를 대규모로 비지도 학습하면, 별도 과제별 학습 없이 모델의 임베딩·복원·최적화에 쓸 수 있는 미분 가능한 표현을 얻을 수 있는지 묻는다.

## 핵심 기여

- 256개 가중치 토큰을 128차원 잠재변수로 압축하는 트랜스포머 변분 오토인코더와 텐서 이름·형태를 활용하는 위치 임베딩 LAPE를 제안한다.
- 허깅페이스의 약 323만 저장소에서 품질·안전·라이선스를 기준으로 텍스트, 비전, 비전-언어 및 기타 분야의 모델 5만 개를 선별한다.
- 약 1,700억 가중치 토큰으로 Theta-200M, 1B, 3B를 사전학습하고 모델 크기와 학습 토큰 수의 효과를 비교한다.
- 과제별 추가 학습 없이 모델 검색, 가중치 복원과 잠재변수 정제, 잠재공간에서의 과제 최적화를 실험한다.
- 세 모델과 코드 예제, 평가용 모델 동물원을 공개한다고 보고한다.

## 접근 방법

* 각 가중치 행렬을 뉴런의 입력 가중치가 유지되도록 행 단위로 나누어 256개 값의 토큰으로 만들고, 부족한 부분은 0으로 채운다.
* 인코더와 디코더는 한 번에 2,048개 토큰을 처리하며, 더 긴 모델은 윈도별로 처리한다.
* 인코더는 토큰마다 128차원 가우시안 잠재변수를 예측한다.
* 양쪽 스택은 행·열 위치와 텐서 이름·형태의 텍스트 임베딩인 LAPE를 사용하며, 디코더는 모델 설명 임베딩으로도 조건화되지만 학습 샘플의 10%에서는 설명을 생략한다.
* 학습 목적은 배치 통계로 표준화한 가중치의 재구성 오차와 가우시안 사전분포에 대한 KL 항의 합이다.
* 각 모델은 8×H100 노드에서 8만 단계, 약 1,680억 토큰을 학습했다.
* 평가에서는 설명 없이 디코딩하며, 복원 정제는 고정된 디코더를 통과하는 잠재변수를 원본 가중치와의 오차로 최적화한다.
* 과제 최적화는 초기 가중치를 보존하는 재매개변수화에서 잠재변수에 Adam을 적용하고, 선택적으로 잠재 토큰의 노름을 가우시안 사전분포의 껍질 근처로 제한한다.

## 주요 결과

- 학습 모델 5만 개의 평균 임베딩을 대상으로 최근접 이웃을 검색했을 때 Theta-3B의 도메인 일치율은 94.3%, 모델 계열 일치율은 90.9%였다. 원시 가중치 토큰 평균의 기준값은 각각 89.5%, 86.0%였다.
- CIFAR-10·100과 ImageNet의 비전 모델 6개에서 원본 평균 top-1 정확도는 77.7%였다. Theta-3B 복원은 55.0%, 원본 가중치만 이용한 잠재변수 정제 10단계 후에는 65.3%, 200단계 후에는 69.8%였다. BatchNorm 모델은 별도의 비라벨 이미지 배치로 통계를 재계산했다.
- ImageNet ResNet-50은 Theta-3B로 복원 시 60.4%, 정제 10단계 후 67.4%였으며 원본은 76.3%였다. ImageNet ViT-S는 각각 0.8%, 30.6%로 원본 79.4%에 크게 못 미쳤다.
- 학습에 포함되지 않은 LM1B용 775만 파라미터 GPT-2형 모델의 다음 토큰 손실은 원본 4.75, Theta-3B 복원 후 6.49, 정제 10단계 후 5.75였다.
- CIFAR-10의 14,666개 가중치 CNN에서 10개 시드 중앙값 기준 66% 정확도에 도달하는 데 기본 Adam은 7,934단계, 튜닝된 Adam은 5,804단계, NiNo는 3,542단계, 껍질 제약을 적용한 Theta-200M은 2,822단계가 필요했다. 이는 기본 Adam 대비 2.81배 적은 단계이지 실시간 속도 향상이 아니다. Tiny ViT와 Higgs MLP를 포함한 3개 과제의 속도비 기하평균은 해당 Theta 설정 1.58배, NiNo 1.37배였다. 과제별 기준 Adam은 동일하지 않다. (본문 표 5, 14쪽).

## 한계

- 저자 명시: 복원은 손실이 크고 압축률은 2배에 불과하다. 일부 모델은 특히 복원이 어려우며 BatchNorm 통계 재계산에 비라벨 데이터가 필요하다.
- 저자 명시: 기능 평가는 주로 수천만 파라미터 이하 모델에 한정된다. 수십억 파라미터 모델의 과제 성능과 잠재 최적화는 검증하지 않았고, 윈도 간 문맥도 사용하지 않는다.
- 저자 명시: 현재 구현에서 잠재 최적화 한 단계는 H100에서 일반 Adam보다 5~35배 오래 걸린다. 성능 이득은 과제와 학습률에 따라 불균일하며, 껍질 제약 일정은 제한된 과제에서 선택했다.
- 저자 명시: 복원 결과는 단일 실행이고, ImageNet 체크포인트 3개는 학습에 포함됐을 수 있다. 프롬프트 기반 모델 생성, 편집, 병합, 증류와 가중치 순열에 대한 불변성은 평가하지 않았다. 안전·라이선스 검사는 저장소의 자체 기재에 의존한다. (본문 7절, 16–17쪽).

## 개발자 관점

- 재현 시 토큰화의 행별 패딩, 텐서 이름·형태 LAPE, 2,048토큰 윈도, 정제 Adam 학습률 0.05와 10단계 설정을 함께 맞추고 BatchNorm 통계를 비라벨 데이터로 재계산해야 한다.
- 검색 기능은 원시 가중치 평균도 높은 기준 성능을 보이므로 이를 대조군으로 삼고, 같은 기반 모델의 파인튜닝 계열이 검색 결과를 지배하는지 별도로 점검하는 편이 좋다.
- 복원 모델을 배포용 원본 대체물로 가정하지 말고 대상 과제의 정확도와 모델별 실패를 검증해야 한다. 2배는 토큰 값의 차원 축소율이며 패딩과 메타데이터 등을 포함한 실제 저장 절감률과 동일하다고 볼 수 없다.
- 최적화 도입 여부는 단계 수가 아니라 실제 경과 시간, GPU 메모리와 비용으로 판단해야 한다. 작은 CNN 실험에서도 패딩 때문에 학습하는 잠재값이 16,128개로 원본 가중치 14,666개보다 많았다.
- 공개 체크포인트 사용 전 원본 모델의 라이선스와 출처, 안전성을 별도로 검토해야 한다. 모델 카드 기반 자동 심사는 허위 기재나 숨겨진 위험을 완전히 제거하지 못한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 본문과 부록의 실험 설정 및 표를 확인했으며, 논문의 공개 자료와 실제 코드 실행 결과는 외부에서 독립적으로 검증하지 않았다. 정량 결과는 논문에서 보고한 값이다.
