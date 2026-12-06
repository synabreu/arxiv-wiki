# DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator

- **게시일:** 2026-12-06
- **arXiv:** [2612.06298v1](http://arxiv.org/abs/2612.06298v1) · [PDF](https://arxiv.org/pdf/2612.06298v1)
- **저자:** Jinbin Bai, Yuanzhi Zhu, Zheng Lu, Aosong Feng, Zijian Zhou, Jason Li, Ming-Hsuan Yang
- **분야:** cs.LG, cs.CV
- **선정 점수:** 3.22
- **선정 이유:** 최근성 0.5, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.9, 개발자 관심 0.6, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-06 목록으로 돌아가기](../daily/2026-12-06.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Comparisons with the teacher. Left: VBench score versus number of function evaluations](../assets/papers/ddmd-v-distilling-uniform-discrete-diffusion-models-into-a-one-step-video-generator/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: Comparisons with the teacher. Left: VBench score versus number of function evaluations*

![Figure 2: Overview of DDMD-V. The one-step student maps a uniform categorical source](../assets/papers/ddmd-v-distilling-uniform-discrete-diffusion-models-into-a-one-step-video-generator/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2: Overview of DDMD-V. The one-step student maps a uniform categorical source*

![Figure 3: Each pair shows frames 0, 10, 19, 29, 38, 48 from a 49-frame 320×512 video generated](../assets/papers/ddmd-v-distilling-uniform-discrete-diffusion-models-into-a-one-step-video-generator/figure-3.jpg)

*Figure · 원문 PDF 8쪽 · Figure 3: Each pair shows frames 0, 10, 19, 29, 38, 48 from a 49-frame 320×512 video generated*

<!-- paper-visuals:end -->

## 한 문장 요약

URSA-1.7B 다중단계 균일(discrete uniform) 이산 확산 비디오 교사 모델을 대상으로, 학생 네트워크가 한 번의 순전파(1-step)로 전체 비디오 토큰 그리드를 생성하도록 온-폴리시 범주 분포 정합과 FSQ 임베딩 기반의 시공간 적대적 정규화를 결합해 증류한 DDMD-V를 제안한다.

## 해결하려는 문제

기존 균일 이산 확산(Uniform discrete diffusion) 기반 비디오 생성(예: URSA)은 고품질 출력을 위해 여러 반복 정제 샘플링 단계(teacher에서 50 샘플 단계, CFG를 분리해 계산하면 NFE=100)를 필요로 하며, 이는 저지연(interactive) 응용에 부적합하다. 비디오에서는 수만 개의 범주형 토큰이 공간적 구조와 시간적 동역학을 단일 예측에서 동시에 성립시켜야 하므로, 반복 정제가 없는 1-step 생성기로 압축하는 것이 특히 어렵다. 본 논문은 이 문제를 해결하여 다중-스텝 교사의 성능을 유지하면서 NFE와 실제 지연을 크게 줄이는 방법을 묻는다.

## 핵심 기여

- 균일 이산 확산 비디오에 대한 최초의(저자 주장) 1-step 증류 프레임워크 DDMD-V 제안, 학생이 단일 순전파로 전체 비디오 토큰 그리드 생성.
- 학생 샘플에서 유도된 중간 상태에 대해 교사의 메트릭 의존 전이 경로(metric-dependent corruption path)를 따라 on-policy 범주 분포 정합(on-policy categorical distribution matching)을 확장·적용하고, 이를 학생 로그잇 방향으로 전이하는 학습 신호 설계.
- 토큰 수준 분포 정합을 보완하기 위해 URSA의 FSQ(Finite Scalar Quantization) 임베딩 공간에서 3D 패치 판별자(시공간 적대적 정규화)를 도입해 다중-토큰의 공간·시간 구성에 대한 학습 신호 제공.
- URSA-1.7B로부터 증류하여 49프레임(320×512)·33,280 토큰 비디오를 1-step으로 생성하는 실증, VBench Total(16차원)에 대해 학생 82.25 vs 50-step 교사 81.75 달성(교사의 conditional/unconditional 분기까지 따져 NFE 100 → 1로 감소).

## 접근 방법

* 모델·표현 및 추론
* 학생 Gθ는 균일 범주형 소스 ξ ∼ Unif([K])^N을 받아 N×K 차원 로그잇 zθ(ξ,c)를 출력하고 softmax로 각 위치의 범주 분포 πθ,n을 정의, 단일 순전파 후 범주형 샘플링으로 전체 토큰 그리드 생성(추론 시 학생만 필요).
* 온-폴리시 범주 분포 정합
* 학생이 생성한 전체 비디오 ˆx ∼ pθ(·\|c)를 샘플하고 교사의 native corruption 경로에서 임의 시점 t를 골라 xt ∼ qt(·\|ˆx)로 재오염(re-corrupt).
* 고정된(동결) 교사 pT(·\|xt,t,c)와 학습 가능한 보조 복원기(auxiliary denoiser) pϕA(·\|xt,t,c)를 같은 xt에서 평가하여 각각 bn과 an을 얻음.
* 보조기는 학생 샘플 ˆx를 재구성하도록 학습(LA = −E log pϕA(ˆx\|xt,t,c))해 학생 분포 변화를 추적; 교사의 bn을 타깃으로 양방향 가중 KL Dη(a,b) = (1−η) DKL(b\|\|a) + η DKL(a\|\|b) (논문 기본값 η=0.5)를 사용해 보조기 로그잇 ℓA에 대한 정확한 도함수 g를 계산(식 12).
* 범주형 샘플링·오염은 비미분 가능하므로 g는 stop-gradient 처리되어 학생 로그잇 zθ에 내적 형태(식 13)로 전이되어 bLDM 손실 방향을 형성.
* 시공간 적대적 정규화(Adversarial)
* 토큰 수준 신호만으로는 다중-토큰 공간·시간 구조를 제약하기에 부족하므로 FSQ 토크나이저의 임베딩 행렬 E∈R^{K×d}을 사용해 각 위치의 '기댓값 임베딩' hf_{θ,n} = Σ_k πθ,n(k) E_k를 정의하여 판별자에 대한 미분 가능한 인터페이스 제공.
* 교사로부터 캐시된 다중-스텝 샘플(캐시 크기 9,600)을 real 예로 사용하고 학생은 동일한 (c, ξ) 쌍으로 평가해 비교.
* real/학생 필드 모두에 대해 동일한 무작위 토큰 교체 A_ω(·)를 적용(교체율 ρ ∼ U(0,0.5), 각 위치 독립)해 판별 안정화.
* 3D 패치 판별자(Dψ)가 임베딩 필드(형상 d×T×H×W, 논문 d=6, T=13, H=40, W=64)에서 지역적 시공간 로그잇을 출력하고 비포화 로지스틱 손실로 판별자 LD 및 학생용 Ladv 계산(식 16).
* 학습 절차 및 하이퍼파라미터
* 전체 목적: LS = bLDM + λadv Ladv (논문에서 실험적 최적 λadv≈0.03 사용).
* 교사 고정, 학생·보조기는 URSA-1.7B 체크포인트로 초기화, 판별자는 무작위 초기화.
* 오염 시간 샘플링 t ∼ U(0.05, 0.65) (중간 영역 중심), 보조기 학생보다 더 자주 업데이트(논문에서 auxiliary:student 업데이트 비율 5:1).
* 다중 미니배치 누적(한 student 업데이트는 80개의 fresh videos 및 40개의 cached teacher pairs를 사용)으로 학습.
* 최적화: 2,000 학생 업데이트 LR=1e-5, 이어 500 정제 업데이트 LR=1e-6; AdamW 등 세부 옵티마이저 설정은 본문 및 App.
* B에 따름.
* 추론
* 입력: 텍스트 조건 c, 균일 소스 ξ; 학생 네트워크 한 번의 순전파로 로그잇 예측→범주 샘플링→토크나이저 디코딩으로 비디오 획득.
* 교사에 필요한 반복 정제 및 추가 CFG 브랜치는 필요 없음.

## 주요 결과

- 대표 성능(VBench, 16-dim protocol, 946 prompts × 5 samples = 4,730 비디오): 학생 DDMD-V VBench Total 82.25 vs URSA(50 steps, teacher) 81.75. (논문 Tab.1, Tab.4).
- NFEs 및 지연: 교사의 conditional+unconditional 분기를 별도 NFE로 셀 때 teacher NFE=100, 학생 NFE=1으로 감소; 단순히 teacher 샘플링을 1-step으로 자른 경우 성능은 크게 저하(teacher 1 step은 VBench Total 58.56).
- 실측 벽시계 시간: H200 단일 GPU, BF16, 배치 1, 49프레임 320×512 클립 전체(텍스트 인코딩+VAE 디코딩 포함) 생성 시간: teacher(50-step) 72.26s vs student 0.93s → 77.7× 단축.
- 추론 처리량: BF16로 H200 한 장에서 초당 50프레임 이상(논문 주장).
- 토큰·표현 규모: 49프레임 320×512 → FSQ latent 13×40×64 = N = 33,280 토큰, 어휘 K = 64,000; 학생은 이 전체 토큰 그리드를 한 번에 생성함(논문 Sec.4.1).

## 한계

- 저자가 명시한 한계: VBench는 완벽한 비디오 품질 척도가 아니며(프레임 단위의 품질·일관성·프롬프트 정합을 주로 측정), 운동의 안정성(stability of motion)이나 등장인물 행동의 논리(logic of character actions) 같은 장기 시간적 속성은 충분히 반영하지 못함. 학생은 정량 지표상 교사와 동등하지만 정성적으로 여전히 교사보다 열등한 면이 있음(논문 결론 및 Limitations 섹션).
- 실험범위·제약(본문에서 합리적으로 확인되는 제약): 증류는 URSA-1.7B(특정 FSQ 토크나이저, 특정 해상도·프레임 수)에서 수행되었으며, 결과는 해당 표현(FSQ), 해상도(320×512)·프레임(49), 및 URSA 교사 특성에 의존함. 다른 토크나이저, 다른 교사 아키텍처나 대규모 영상 파운데이션 모델에 대한 일반화는 본문에서 검증되지 않음.
- 비용 및 인프라 제약: 본 연구의 학습은 8×H200(ZeRO-2) 등 상당한 GPU 자원을 요구하고, 교사 체크포인트·캐시(9,600 비디오) 등 저장·생성 비용이 존재함.

## 개발자 관점

- 재현을 위해 필요 요소: 교사(URSA-1.7B) 체크포인트, 동일 FSQ 토크나이저(임베딩 행렬 E), 교사로 생성한 캐시(논문은 9,600 비디오 사용), 교사 메트릭-의존 corruption 경로 구현을 확보해야 함.
- 학습 전략: 학생 샘플을 교사 경로로 재오염하는 on-policy 분포 정합(학생이 생성한 ˆx → xt ∼ qt(·|ˆx))와 보조기(auxiliary)를 학생보다 더 자주 업데이트(논문에서는 auxiliary:student 5:1)하여 보조기가 학생 분포를 추적하도록 해야 안정적임.
- 적대적 신호 설계: 토큰 샘플 대신 '기댓값 임베딩' hf = Σ π E를 판별자 입력으로 사용하면 판별자 손실이 학생의 분포(logits)로 미분 가능하게 전달됨. 또한 동일한 무작위 토큰 교체(shared token replacement)를 real/학생 양쪽에 적용해 안정화 효과가 있음.
- 핵심 하이퍼파라미터: 오염 시간 범위(t ∼ U(0.05,0.65))에서 '원천(소스) 근처의 강한 오염 상태'를 충분히 포함하는 것이 중요(본문의 ablation: heavy-corrupted coverage가 성능에 결정적임). 적절한 adversarial weight(논문 기본 λadv≈0.03)와 균형 bidirectional KL(η=0.5)가 성능에 유리함.
- 컴퓨팅·배포: 학습은 다수의 H200(논문 환경)와 ZeRO-2가 요구되며 실제 배포 시 학생은 단일 GPU에서 매우 빠른 생성(예: H200 BF16으로 >50 fps)을 제공하므로 저지연 응용에 적합. 다만 VAE 디코딩·텍스트 인코딩 비용도 전체 지연에 포함됨을 고려해야 함.

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(메인 텍스트 및 부록 포함)의 내용만을 근거로 작성되었다. 본문에서 명시된 수치(예: VBench, NFEs, 벽시계 시간, 학습 하이퍼파라미터, 캐시 크기 등)를 그대로 인용했으며, 구현의 더 세부적인 엔지니어링(예: 코드 최적화, 추가 미세조정)은 저자가 공개한 코드 저장소에서 확인해야 한다.
