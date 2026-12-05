# Not Every Token Deserves Softmax

- **게시일:** 2026-12-05
- **arXiv:** [2612.06276v1](http://arxiv.org/abs/2612.06276v1) · [PDF](https://arxiv.org/pdf/2612.06276v1)
- **저자:** Aviv Bick, Arshia Afzal, Roger Waleffe, Aakash Lahoti, Mostofa Patwary, Mohammad Shoeybi, Bryan Catanzaro, Eric P. Xing, Albert Gu
- **분야:** cs.LG
- **선정 점수:** 3.63
- **선정 이유:** 최근성 0.7, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.9, 개발자 관심 0.7, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-05 목록으로 돌아가기](../daily/2026-12-05.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Ark routes each token to one of two memories. (a) The routed readout for five tokens with routing](../assets/papers/not-every-token-deserves-softmax/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Ark routes each token to one of two memories. (a) The routed readout for five tokens with routing*

![Figure 3: Router approximation loss. The softmax teacher 𝑃exp](../assets/papers/not-every-token-deserves-softmax/figure-2.jpg)

*Figure · 원문 PDF 7쪽 · Figure 3: Router approximation loss. The softmax teacher 𝑃exp*

![Figure 4: Ark mixer. Each kernel has its own nor-](../assets/papers/not-every-token-deserves-softmax/figure-3.jpg)

*Figure · 원문 PDF 7쪽 · Figure 4: Ark mixer. Each kernel has its own nor-*

<!-- paper-visuals:end -->

## 한 문장 요약

입력 토큰마다 소프트맥스(지수) 또는 선형 커널을 선택해 중요한 토큰만 KV 캐시에 보관하고 나머지는 고정 크기 순환 상태로 압축하여 메모리를 크게 줄이면서 Transformer 및 하이브리드 성능을 유지하는 Attention Routing Kernels(Ark)를 제안한다.

## 해결하려는 문제

기존의 자기회귀 모델들은 유사도 커널이 고정되어 있다. Softmax(지수) 기반은 정밀한 토큰 회수를 위해 모든 과거 토큰을 KV 캐시에 저장해 컨텍스트 길이에 따라 메모리가 선형으로 증가하고, 선형(팩터라이즈) 기반은 과거를 고정 크기 순환 상태로 요약해 메모리는 상수지만 개별 토큰을 정확히 회복할 수 없어 회상 능력이 제한된다. 최근 하이브리드들은 층 단위로 두 방식을 섞지만 그 분할이 거칠어(레이어 전부가 한 방식) 불필요한 메모리 사용과 비효율이 남는다. 논문은 '어떤 토큰만 정확한(softmax) 연산을 받을 것인가'를 토큰 단위로 학습적으로 결정할 수 있는가를 연구 문제로 삼는다.

## 핵심 기여

- 토큰-단위 커널 라우팅(Per-entry kernel routing): 각 층·KV그룹·토큰별로 라우터가 지수(softmax) 또는 선형 커널을 선택해 필요한 토큰만 KV 캐시에 유지하고 나머지를 순환 상태로 압축하도록 하는 Ark 블록을 제시함.
- 라우터 교육 목표 설계: 전체(decayed) softmax 분포를 교사(teacher)로 삼아, 소수의 샘플 쿼리들에 대해 라우팅으로 생성한 혼합 분포가 교사와 KL을 최소화하도록 하고, 시퀀스 당 압축(예: KV 보유 비율) 목표를 만족시키는 예산 손실을 추가해 라우터를 학습함.
- 효율적인 연산 알고리즘: (1) 지수 분기는 유지된(retained) 키들만 모아 'packed attention'으로 수행해 pairwise 비용을 |R|에 비례시키고, (2) 선형 분기는 로그-공간의 청크화(chunkwise) 순환(recursion)으로 구현해 수치 안정성과 병렬성을 유지하며 라우팅된 항목은 키를 마스킹해 처리함. 두 분기는 로그-스케일 분모를 이용해 안전하게 병합됨.
- 전범위 실험 검증: 400M–2B 파라미터 범위에서 Ark는 Transformer와 강력한 GLA/GDN 기반 하이브리드와 경쟁력 있는 언어모델·회상(recall) 성능을 보이면서 Transformer 대비 약 10% 수준의 메모리만 사용하고 하이브리드 대비 25–53% 적은 메모리를 사용함.
- 구현·배포적 기여: Triton으로 구현된 packed-attention 및 log-space chunkwise recurrence 커널, 라우터 학습(샘플 쿼리 |Q|=10 권장), 디코딩 시 KV 캐시와 고정 크기 순환 상태 결합 등 실전 적용 가능한 설계와 측정(예: 64K 컨텍스트에서 2B 모델이 GLA 대비 1.8×, FlashAttention-4 대비 3.8× 빠름)을 제시함.

## 접근 방법

* 아키텍처: Ark 블록은 입력에서 (i) 값(v), (ii) 라우터 점수(˜r), (iii) 시간 감쇠 게이트(f), (iv) 분기별 쿼리·키(기본 프로젝션 + 선형 분기용 QK-LoRA 보정)를 계산한다.
* 라우터는 각 토큰의 표현만 보고 층·KV그룹별로 이 토큰을 지수 커널(=KV 캐시에 유지)으로 남길지 또는 선형 커널(=순환 상태에 축적)으로 압축할지 이진 결정(임계값 τ)한다.
* 알고리즘/연산: 한 번 라우팅이 고정되면 지수 분기는 보존된(retained) 키들만 모아 위치(원래 인덱스)·누적 로그-감쇠(𝐿(p)) 등을 메타데이터로 저장한 뒤 packed attention(온라인 softmax, 타일 건너뛰기 등)으로 계산한다.
* 선형 분기는 시퀀스를 청크(크기 C)로 나눠 청크 내 병렬 연산과 청크 간 상태 스캔을 수행하는 로그-스페이스 청크화 순환을 사용한다(유지된 키는 키 로그-피쳐를 −∞로 마스킹).
* 두 분기는 각자 정규화된 출력과 로그-분모(log-mass)를 반환하고, 이 로그-분모들로 softmax(로그 공간) 가중치를 계산해 최종 출력을 병합한다.
* 학습·라운터 훈련: 라우터는 (a) approximation loss: 샘플된 쿼리 집합 Q(논문 기본 \|Q\|=10)에서 전체 decayed softmax(교사)와 라우팅 혼합 분포(eP) 사이의 KL을 최소화하고(라우터 관련 파라미터만 업데이트), (b) budget loss: 시퀀스별로 전체 레이어·KV그룹을 합쳐 선형(압축) 비율이 목표 c*_lin 이상이 되도록 부족분을 제곱 손실로 페널티로 적용한다.
* 페널티 가중치 λ_budget은 EMA 기반으로 단계별로 적응적으로 업데이트된다(식 9).
* 추론: 각 새 토큰에서 라우터 이진 결정을 적용해 r_t=1이면 KV 캐시에 append(키/값/원위치/누적 로그-감쇠 저장), r_t=0이면 순환 상태를 업데이트(평균·로그-질량을 Merge로 갱신).
* 디코딩 시 저장해야 할 것은 고정 크기 순환 상태(𝑑_k×𝑑_v 평균 행렬 + 𝑑_k 로그-질량)와 KV 캐시의 보존된 항목들이다.

## 주요 결과

- 메모리 절감: 표(Table 1)에서 세 가지 스케일(≈400M, ≈800M, ≈2B) 전반에 Ark는 Transformer에 비해 KV 저장 요소 수를 약 10% 수준으로 줄임(예: 2B: Transformer total 234.9M → Ark total 25.3M numel), 하이브리드(예: GLA/GDN) 대비 25–53% 적은 저장량을 보고함.
- 성능(회상·QA 등): 400M–2B 범위에서 Ark는 언어모델링(perplexity)과 다양한 회상(recall) 벤치마크에서 Transformer·GLA·GDN 하이브리드와 경쟁력 있는 성능을 보였음(논문 Table 1–4 참조). 예: 2B 모델군에서 Ark는 여러 RULER/BABILong/NIAH 계열 태스크에서 종합적으로 하이브리드와 유사하거나 우수한 성능을 보이는 경우가 많음(세부 수치는 본문 표 참조).
- 디코딩 속도: Ark의 작은 메모리 발자국으로 장문 디코딩이 빨라짐. 논문에서 64K 컨텍스트 기준 2B Ark 모델은 GLA 하이브리드보다 1.8× 빠르고 FlashAttention-4(풀 어텐션)보다 3.8× 빠르다고 보고함.
- 라우터 학습 효율: 라우터의 approximation loss는 시퀀스당 한 개의 샘플 쿼리(|Q|=1)부터 작동하나, 실험상 |Q|=10이 기본이며 |Q|≥1이면 성능 편차가 작고 |Q|=0이면 라우터가 거의 모든 항목을 압축해 회상이 붕괴함.
- 실험 설정: 모델들은 SlimPajama 데이터셋(학습 토큰 수: 15B for 400M, 32B for 800M, 200B for 2B)으로 학습되었고, Ark 기본 목표는 KV 보유율 c*_KV=0.1(즉 선형 분기 90%)로 설정됨.

## 한계

- 저자가 직접 언급한 한계: (1) Ark는 가장 어려운 장거리 'needle' 회상 태스크에서 일부 구성(예: GDN 1:6)이 우수한 경우가 있으며, 저자들은 이것이 Ark의 단일 스칼라 감쇠(scalar gate) 설계가 아니라 GDN의 더 정교한 감쇠(채널별 decay 또는 delta-rule) 때문일 가능성이 있다고 밝힘. (2) 라우터 예산 제약은 훈련 시 소프트 페널티로만 적용되어(EMA로 λ_budget 조정) 추론 시 하드 캡이 없으므로 worst-case 메모리 보장이 없음을 언급함.
- 본문에서 합리적으로 확인되는 한계: (3) 라우터는 토큰 작성 시점의 토큰 표현만으로 미래 쿼리를 예측해 결정을 내리므로(인과적 제약), 복잡한 장기 의존성이나 미래 맥락에 따라 회상 필요성이 달라지는 경우 적절히 판단하지 못할 수 있음(본문 설계 이유로 명시되었음). (4) Ark의 성능은 감쇠 메커니즘(단일 스칼라 게이트)·피처 맵(예: 1+ELU)·청크 크기 C·LoRA 설정 등 여러 설계 선택에 민감하며, 최적의 조합은 태스크·규모에 따라 달라질 수 있음(본문에 상세한 절차적 ablation이 있으나 범용성 보장은 아님). (5) 실험은 SlimPajama로 학습된 모델들에 대해 보고되었으므로 다른 코퍼스·도메인에서의 일반화는 추가 검증이 필요함.

## 개발자 관점

- 재현/구현 핵심 요소: 라우터는 층·KV그룹별로 1×d 선형층(σ 출력)으로 구현되며, 연산 중에는 하드 임계(τ)로 결정하되 학습은 연속 점수(˜r)로 KL 기반의 approximation loss와 budget loss를 통해 진행한다. Straight-through estimator를 사용해 전방 하드 라우팅과 역방향 근사(1−˜r)로 그라디언트를 흐르게 함.
- Triton 커널 요구사항: 지수 분기에는 'packed attention'을 위한 메타데이터(원위치 p_n, 쿼리별 causal frontier |R(t)|, 전체 retained count, 각 retained 위치의 누적 로그-감쇠 L(p))를 만드는 prefix-scan과 타일별 causal 마스킹을 지원하는 Triton 구현이 필요. 선형 분기는 로그-공간 청크화 구현과 청크 요약/스캔/경계 readout을 안정적으로 수행하는 커널이 필요함.
- 수치 안정성·로그 공간 처리: 지수적인 누적 감쇠와 긴 컨텍스트에서의 overflow/underflow를 막기 위해 각 분기는 로그-분모(log-mass)를 추적하고 병합 시 로그-스케일에서 softmax(로그)로 가중치를 계산해 출력 결합. 선형 분기에서는 masked key feature를 −∞로 설정해 보존된 키를 제외함.
- 하이퍼파라미터 권장치·훈련 팁: 기본 목표는 KV 보유율 c*_KV=0.1(즉 선형 쪽 90%)이며, 라우터 approximation 샘플 쿼리 수 |Q|=10이 저렴하면서 효과적이다. λ_budget는 EMA 기반으로 adaptive하게 업데이트(식 9)해야 목표 압축률을 유지함.
- 배포·운영 시 이득과 고려사항: 디코딩 메모리(영속적 상태) = 고정 크기 순환 상태(𝑑_k×𝑑_v mean + 𝑑_k log-mass) + KV 캐시(보존된 항목 수에 비례). 논문의 이상화된 메모리 접근 모델에 따르면 (d_k=d_v=128, ρ=0.1)일 때 Ark가 풀 어텐션보다 이점이 발생하는 평균 컨텍스트 길이는 약 136 토큰으로 계산됨; 장문 생성(수만 토큰)에서 속도·메모리 이득이 뚜렷함. 또한 라우터의 예산은 훈련 중에만 보장되므로 실서비스에서는 worst-case 메모리 상한을 별도 정책으로 관리할 필요가 있음.

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(제공된 텍스트 블록과 표·알고리즘·수식)을 근거로 작성했습니다. 본문에서 명시된 식(예: 라우터 손실식, 예산 업데이트 식), 알고리즘(Alg.1–8), 테이블(특히 Table 1–4, 16)이 주요 근거입니다. PDF 텍스트에 일부 중복·절단 표기가 있었고(같은 섹션이 반복되어 보이는 부분), 표의 수치와 문장들은 본문에서 직접 인용했으며 확인 불가능한 내부 구현 세부(예: Triton 튜닝 파라미터, 정확한 청크 크기 C 설정 값 등)는 본문에 명시된 경우만 포함했습니다. 따라서 수치·결과는 본문 표와 기술을 기준으로 신뢰하지만, 추가적인 코드·실험 재현은 공개 코드 레포지토리(논문에서 제공됨)와 원저자 자료를 병행 확인할 것을 권합니다.
