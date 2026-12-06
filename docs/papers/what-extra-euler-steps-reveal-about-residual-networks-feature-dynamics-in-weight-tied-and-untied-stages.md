# What Extra Euler Steps Reveal About Residual Networks: Feature Dynamics in Weight-Tied and Untied Stages

- **게시일:** 2026-12-06
- **arXiv:** [2612.06303v1](http://arxiv.org/abs/2612.06303v1) · [PDF](https://arxiv.org/pdf/2612.06303v1)
- **저자:** Jaume Ivars Grimalt
- **분야:** cs.LG
- **선정 점수:** 3.17
- **선정 이유:** 최근성 0.5, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.9, 개발자 관심 0.5, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-06 목록으로 돌아가기](../daily/2026-12-06.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. Stage-3 feature trajectories of a weight-tied ConvNeXt (left; 100 applications of the shared block with ∆t=0.09) and a standard](../assets/papers/what-extra-euler-steps-reveal-about-residual-networks-feature-dynamics-in-weight-tied-and-untied-stages/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1. Stage-3 feature trajectories of a weight-tied ConvNeXt (left; 100 applications of the shared block with ∆t=0.09) and a standard*

![Figure 2. Left: top-1 against repetitions R (solid: Euler; dashed: RK4), with ∆t=1/R so that T=n is kept (weight-tied: nR applications](../assets/papers/what-extra-euler-steps-reveal-about-residual-networks-feature-dynamics-in-weight-tied-and-untied-stages/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2. Left: top-1 against repetitions R (solid: Euler; dashed: RK4), with ∆t=1/R so that T=n is kept (weight-tied: nR applications*

![Figure 3. Stage-3 kinematics over T=9 (R=100, Euler ∆t=0.01; two dominant channels removed; mean and P5–P95 over N=500).](../assets/papers/what-extra-euler-steps-reveal-about-residual-networks-feature-dynamics-in-weight-tied-and-untied-stages/figure-3.jpg)

*Figure · 원문 PDF 6쪽 · Figure 3. Stage-3 kinematics over T=9 (R=100, Euler ∆t=0.01; two dominant channels removed; mean and P5–P95 over N=500).*

<!-- paper-visuals:end -->

## 한 문장 요약

학습된 잔차(Residual) 네트워크의 각 블록을 추론 시 R번 반복(∆t=1/R)해 연속적 경로를 정밀화하여, 한 단계 단위 블록들이 하나의 ODE로 동작하는지(자율 흐름)와 블록 간 전환(스위치 흐름)을 기하학적·계량적으로 규명한다.

## 해결하려는 문제

잔차 블록의 업데이트 xi+1 = xi + f_i(xi)는 명시적 오일러 한 스텝과 동일한 형태이나, 학습된 잔차 네트워크가 깊이 방향의 연속적 ODE 적분자(integrator)로 동작하는지, 또는 각 블록이 독립적인 한-스텝 ODE(스위치 시스템)로 동작하는지 불명확하다. 또한 블록 가중치를 깊이에 대해 매끄럽게 보간해도 동일한 흐름을 얻는지, 가중치 공유(weight tying)가 표현 수송(transport)과 언제든지(anytime) 추론 성능에 어떤 영향을 미치는지 실증적으로 파악할 필요가 있다.

## 핵심 기여

- 학습된 잔차 스테이지를 재학습 없이 추론 단계에서 블록별로 R번(∆t=1/R) 반복 적용해 ‘정밀화(refinement)’된 경로를 프로브로 사용함을 제안하고, 이 방법으로 스테이지가 블록별 하나의 ODE들의 합성(스위치 흐름)인지 단일 ODE인지 규명함(Section 3).
- 블록 증분들의 Gram 행렬 기반(기저 불변) 운송 통계(직진성(straightness) 분해, 생존(survival) 지표 등)를 제시해, ConvNeXt에서 각 블록이 거의 직교하는 방향을 쓰고 이후 블록이 그것을 되돌리지 않음을 보임(Section 4.3).
- 가중치 공유(weight tying)가 동일 스테이지를 자율적(autonomous) 단일 흐름으로 바꾸며, 파라미터 수를 크게 줄이면서(예: −34%)도 1.40 top-1 포인트 손해만 발생시키는 등 성능-자율성(trade-off)을 실험적으로 규명함(Sections 4.1, 5).

## 접근 방법

* 데이터셋·아키텍처: ImageNet-1k에서 ConvNeXt-T, Swin-T, ResNet-50/101의 stage-3(심층 잔차 블록이 몰린 스테이지)을 중심으로 실험함.
* 정밀화(Refinement): 각 블록의 잔차 fi(x)=blocki(x)−x를 하나의 단위 깊이(일단위 depth)에서 통합된 필드로 읽고, 원래 학습된 '수평(호라이즌) T = n'은 유지하면서 각 블록을 R번 반복 적용하고 스텝 크기를 ∆t=1/R로 줄여 Euler(및 Midpoint, RK4)로 적분함(x_T = x0 + sum_i sum_{r=0}^{R−1} ∆t fi(x_{i+r∆t})).
* 비교 실험: R을 늘려 연속한 극한을 관찰하고, ∆t를 키워 훈련된 호라이즌을 벗겼을 때(예: 블록 반복하되 ∆t=1 유지) 성능 변화를 측정.
* 기하학적 통계: 각 블록 증분 ∆x_k = x_{k+1}−x_k의 Gram 행렬 G_{jk}=⟨∆x_j,∆x_k⟩을 계산해 기저(orthogonal) 불변 통계(연속 코사인, straightness 분해: d/C · C/L, 생존 s_k = sum_{j>k} G_{kj}/G_{kk}, 정렬(align) 등)를 사용해 운송 특성 분석.
* 가중치 공유 실험: stage-3의 9개 블록을 하나의 블록으로 묶어 9회(또는 27회) 적용해 학습(논문은 동일한 학습 레시피로 300 에폭, LR 1e−3, batch 1024 등 상세 조건 제공)하고 비교.
* 프리즘: 프로브는 재학습하지 않음; 기하 통계 계산 시 거대한 채널(최대 두 채널)은 모든 모델에서 지표를 왜곡하므로 기하 통계에서 제외(전방전파 자체는 변경하지 않음).

## 주요 결과

- 정밀화의 연속 극한은 실용적이다: ConvNeXt-T, Swin-T, ResNet-50/101에서 R=128(∆t≈0.008)로 정밀화하면 ImageNet top-1 손실은 모델별로 −0.92(ConvNeXt-T), −0.76(Swin-T), −0.91(ResNet-50), −0.62(ResNet-101) 포인트 수준으로 1점 미만(표 1). Euler, Midpoint, RK4는 충분히 작은 ∆t에서 같은 극한에 수렴함(부록 C,D).
- 호라이즌(T)이 중요하고 해상도(∆t)는 덜 민감함: 블록을 반복하되 ∆t=1로 유지(즉 T를 키움)는 모든 모델을 붕괴시킴(예: 큰 단계로 반복하면 top-1이 0.08–1.03%로 급감; Section 3.2).
- 스위치 흐름 실증(untied ConvNeXt-T stage-3): 9개 블록이 거의 서로 직교에 가까운 방향을 기록함(연속 블록 코사인 평균 ≈0.13; 무작위 동등 세기 보정 블록은 0.00; 표 3). 각 블록의 생존 지표 s_k ≥ −0.01(모든 이미지·블록), 반대(opposed) 분수 E=0에 수렴—즉 이후 블록이 앞 블록을 지우지 않음(Section 4.3). 블록 경계에서의 회전 각도 평균 ≈82°(77°–87°). straightness(전체)는 untied≈0.47, 랜덤≈0.33, tied≈0.70–0.77(정밀화 시 증가).
- 가중치 공유(Weight tying) 효과: ConvNeXt-T stage-3를 하나의 공유 블록 9회 적용해 학습한 경우 파라미터가 28.59M→18.97M로 −34%가 되며 top-1은 81.76→80.36으로 −1.40 포인트 손실(두 번 학습한 두 실행 평균, Section 4.1). 같은 파라미터로 적용 횟수를 27로 늘려(추가 깊이) 학습한 모델은 80.26%로 9-스텝 공유 모델과 거의 같아(깊이가 동일 가중치의 대체재가 아님), 즉 손실은 '자율성(autonomy)'의 비용으로 보임.
- 동결된(decoder를 재학습하지 않은) 뒤단으로 접두(prefix)를 판독하면 tied 모델이 훨씬 일찍 읽히는 특성: tied t=3에서 frozen decoder top-1 72.2% vs untied 32.5%; t=5에서는 78.9% vs 70.2%(Section 5). 이는 tied 스테이지가 동일 필드로 더 빨리 디코더의 작동 영역에 진입함을 시사함(학습된 헤드의 읽기 가능성 측정).

## 한계

- 저자가 명시한 한계: 연구는 ImageNet-1k 분류와 주로 ConvNeXt stage-3에 집중되어 있어 다른 데이터셋·다른 스테이지·언어모델 일반화는 미검증임(Section 6). tied와 untied ConvNeXt-T는 동일 레시피로 각 2회만 학습해(두 실행) 정확도 차이의 분산 추정이 거칠음(Section 6). 일부 추가 실험(예: D=27, all-stages tied)은 단일 실행만 보고됨. 결과는 관찰적(상관)이며 1.40 포인트의 원인에 대한 인과적 증명은 없음(저자 표기).
- 본문에서 합리적으로 확인되는 제한: 기하 통계 계산에서 두 개의 거대한(major) 채널과 Swin의 코너 토큰을 제거했으므로, 이 전처리가 결과 해석에 영향이 있음(Section 4.2, H). ResNet의 경우 합산 후(ReLU) 적용되는 구조 때문에 음의 역전(reversal)이 관찰되는데, 그 원인이 post-sum ReLU인지 명확히 검증하지 않았음(Section J). 또한 다수 측정은 한 체크포인트 또는 단일 실행에 의존하므로 실행 간 변동을 더 많이 평가해야 함(부록 B).

## 개발자 관점

- 정밀화(probe)는 재학습이 필요 없고 구현이 단순함: 각 블록을 R번 적용하며 스텝 크기를 ∆t=1/R로 줄이면 됨(코드 공개: 깃허브 참조). 이로써 훈련된 호라이즌 T를 보존하며 해상도만 올려 경로를 관찰할 수 있음(Section 3).
- 실무적 팁: 기하 통계(운송 분석)는 블록 증분 ∆x_k만 필요하고 기저 불변성이 있으나, 채널 차원에서의 거대한(major) 활성화가 통계를 왜곡하므로(ConvNeXt, Swin) 상위 1–2채널 또는 코너 토큰을 제외하고 계산할 것(Section 4.2,H).
- 컴퓨팅·성능 트레이드오프: R을 크게(예:R=128) 해도 ImageNet top-1 손실은 대부분 <1 pt이므로 정밀분석용으로 실용적이나, 블록을 단순 반복(∆t=1)해 호라이즌을 벗기면 모델은 붕괴하므로(0.08–1.03%까지 하락) 주의해야 함(Section 3.2).
- 설계 시 유의점: 가중치의 깊이 방향 선형 보간(예: bilinear interpolation between consecutive block weights)은 성능을 크게 해치므로(7.7–23.3점 손실) 블록의 가중치는 permutation-symmetric하지 않음을 고려하여 직접 보간을 피해야 함(Section G).
- 모델 경량화 전략: stage 내 블록 공유는 파라미터 절감(예: −34%)과 함께 anytime 성질(동결된 디코더로 초기에 읽음)을 제공하지만 약 1.40 top-1 포인트 손해를 보았음. 단일 필드를 더 많이 반복해 깊이를 늘리는 것은(동일 파라미터로) 이 손해를 회복하지 못하므로(예: 27회 적용으로도 회복 실패), 실무적으로는 공유+시간 인코딩(또는 블록에 t 조건화) 방식이 필요할 수 있음(Section 4.1, 5).

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(초록, 본문, 부록 포함)의 텍스트를 직접 근거로 작성했다. 모든 수치·실험 조건은 본문 및 부록에 명시된 값을 사용했으며, 저자가 단일 실행으로 보고한 결과(예: 일부 tied/all-stages 학습 결과)는 본문 표기대로 표기했다. 인과적 결론(예: 1.40포인트 손해의 정확한 메커니즘)은 저자가 명시적으로 주장하지 않았으므로 관찰적 해석으로 표기했다.
