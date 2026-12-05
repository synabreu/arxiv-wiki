# Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours

- **게시일:** 2026-12-05
- **arXiv:** [2612.06312v1](http://arxiv.org/abs/2612.06312v1) · [PDF](https://arxiv.org/pdf/2612.06312v1)
- **저자:** Jerry Xiong, Ying Shen, Ismini Lourentzou
- **분야:** cs.CV, cs.AI
- **선정 점수:** 3.93
- **선정 이유:** 최근성 0.7, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.0, 개발자 관심 0.9, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-05 목록으로 돌아가기](../daily/2026-12-05.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Autoencoder architecture. During training, the encoder deterministically produces a single latent frame zt](../assets/papers/training-expressive-video-diffusion-world-models-from-scratch-in-under-50-gpu-hours/figure-1.jpg)

*Figure · 원문 PDF 4쪽 · Figure 1: Autoencoder architecture. During training, the encoder deterministically produces a single latent frame zt*

![Figure 3: Example rollouts. Each row shows an autoregressive rollout conditioned on identical starting frames and](../assets/papers/training-expressive-video-diffusion-world-models-from-scratch-in-under-50-gpu-hours/figure-2.jpg)

*Figure · 원문 PDF 8쪽 · Figure 3: Example rollouts. Each row shows an autoregressive rollout conditioned on identical starting frames and*

![Figure 4: Additional rollouts in forest and cave scenes. From top to bottom, the four examples show a scene with](../assets/papers/training-expressive-video-diffusion-world-models-from-scratch-in-under-50-gpu-hours/figure-3.jpg)

*Figure · 원문 PDF 16쪽 · Figure 4: Additional rollouts in forest and cave scenes. From top to bottom, the four examples show a scene with*

<!-- paper-visuals:end -->

## 한 문장 요약

마인크래프트 환경에서 동작 조건(action-conditioned) 비디오 확산(world) 모델을 4×시간·32×공간으로 크게 압축한 잠재공간과 픽셀(조건부) 확산 디코더, 마스킹 기반 인과(prediction) 모듈을 결합해 단일 GH200에서 총 학습 시간 <50 GPU시간으로 학습 가능한 고품질 세계모델(WDDQ)을 제시한다.

## 해결하려는 문제

최근 비디오 확산 기반 세계모델은 높은 화질과 표현력을 보이지만 학습 비용이 매우 커서(예: Open-Sora 2.0의 약 99,800 H200 시간) 오픈 리서치 접근성과 환경적·계산적 비용이 크게 제한된다. 본논문은 '적은 계산 자원으로(단일 GH200, <50 GPU시간)부터-스크래치 학습'이 가능한, 시각적 충실도와 행동 제어성(action-controllability)을 유지하는 비디오 확산 세계모델 훈련법을 제시하는 것을 연구 질문으로 삼았다.

## 핵심 기여

- WDDQ라는 계산 효율적 비디오 확산 세계모델 학습 레시피 제시(단일 GH200 기준 총 학습시간 <50 GPU시간).
- 4× temporal, 32× spatial 압축 및 32 채널(또는 128채널) 잠재공간을 사용하고 픽셀(조건부) 확산 디코더로 복원하는 고압축 비디오 오토인코더 설계.
- 행동 조건화된 인과적 예측기(predictor)와 예측치에 조건화된 공간 전용(diffuser) 확산기(diffusion decoder)를 분리한 '분리 가능한(separable) 세계모델' 아키텍처 설계 및 예측기에 VideoMAE 스타일 튜브 마스킹 적용으로 학습 효율 개선.
- 예측기 출력은 그라디언트를 차단(detach)하고 확산기에는 detached prediction을 조건으로 주어 학습·메모리 효율성과 제어성 균형을 확보한 학습 절차.
- 마인크래프트 VPT 데이터셋(고품질 8.x/10.x 약 500시간 부분집합)에서 기존 공개 모델(Open Oasis, MineWorld)보다 낮은 FVD 및 우수한 행동 컨트롤 성능을 달성함을 실험적으로 입증. 

## 접근 방법

* 아키텍처·학습 절차(본문 기준):
* 오토인코더: 입력 4프레임(xt..xt+3)을 하나의 잠재 zt(형상: 12×20×C, C=32 또는 128)로 인코딩(4× 시간 압축, 총 32× 공간 다운샘플링).
* 잠재는 per-channel RMS 정규화(및 Lreg)로 용량 제한.
* 디코더는 픽셀 확산 모델로, 노이즈된 현재 프레임과 이전 깨끗한 프레임을 함께 입력받아 한 프레임(인덱스 i∈{0..3})을 복원하도록 학습.
* 디코더는 노이즈 수준 σ와 인덱스 정보로 AdaRMSNorm을 통해 조건화.
* 잠재 재샘플링(인터랙티브 지연 완화): 한 청크 내에서 같은 초기 노이즈 ε로 매번 샘플링을 시작해 중간 관측을 즉시 제공하되, 마지막 리샘플링 결과만 컨텍스트로 커밋.
* 세계모델(월드모델): 두 구성요소로 분리됨.
* (1) 인과적 마스킹 예측기(Predictor): 과거 잠재들(z<t)과 행동청크(A<t)를 입력받아 다음 잠재 ẑt를 MSE로 예측.
* 구조는 TRecViT 계열로 spatial-only attention과 GDN(temporal linear recurrent) 블록 교차.
* 입력 토큰 수를 줄이기 위해 VideoMAE 스타일 튜브 마스킹(토큰의 절반을 드롭), 마스킹된 위치에는 학습 가능한 마스크 토큰을 마지막 레이어 직전에 재삽입해 공간별 예측 생성.
* (2) 공간 전용 디퓨저(Diffuser): 타임 축 혼합없이 각 잠재 프레임에 독립적 공간적 확산(정류류(rectified flow) 기반)을 수행.
* 디퓨저는 noised latent zσ_t와 predictor의 detached output ẑt, 행동 토큰 및 noise level σ를 입력으로 velocity(ˆvσ_t)를 예측하는 MSE 손실로 학습.
* 예측기 파라미터에는 디퓨저 그라디언트를 전달하지 않아(detach) 메모리/학습 분리 가능성 확보.
* 행동 임베딩: 키보드(18D 바이너리), 클릭(2D), 마우스(2D, Fourier feature 256→512→선형투영)로 토크나이즈.
* 청크 내 4개의 행동을 시간별 가중치로 채널별 스케일 후 평균해 AdaRMSNorm 모듈에 사용.
* 행동 토큰(16개)을 관측 토큰에 이어붙여 입력.
* 옵티마이저/학습 설정: 오토인코더는 NorMuon+AdamW 조합, 100k 스텝, 배치 4(비디오), 오토인코더 학습 <16시간(GH200).
* 세계모델은 200k 스텝, 배치 1, 시퀀스 길이 128 latent frames(약 25s 컨텍스트), 학습 <24시간(GH200).
* 디코더 샘플링은 Euler K=10(월드모델), 오토인코더 디코더 K=8 사용.

## 주요 결과

- 데이터셋: VPT 기반 마인크래프트 데이터셋 중 고품질 8.x/10.x 버전 약 500시간 사용(저장·시간 제약으로 전체 2500시간 중 일부만 사용).
- 오토인코더(표 1): WDDQ-AE c128(4×32×32, C=128, 전체 압축 96×)은 rFID@5K=1.197, rKDD@1K=0.046로 비교대상(Open Oasis VAE rFID 2.198, rKDD 0.103; HunyuanVideo1.5 VAE rFID 3.952, rKDD 0.256)보다 재구성 지표가 개선됨. WDDQ-AE c32(4×32×32, C=32, 압축 384×)는 rFID@5K=2.485, rKDD@1K=0.114로 압축을 늘려 잠재의 diffusability를 개선한 설계임.
- 세계모델(표 2): WDDQ는 AE 파라미터 138M, WM 파라미터 696M, 해상도 640×360에서 FPS 8.81, FVD=63.4. 비교: Open Oasis(229M, 608M, 640×360) FVD=365.1, FPS=9.60; MineWorld(146M, 1.229B, 384×224) FVD=104.9, FPS=3.59. 즉 WDDQ가 FVD 기준 MineWorld 대비 39.6% 개선, Oasis 대비 82.6% 개선을 보고함.
- 행동 제어성(표 3): WDDQ는 대부분의 이산 행동 그룹에서 최고 F1 점수(예: 앞으로/뒤로 0.895, 좌/우 0.852, 공격 0.933 등)를 기록했고 마우스 L1 오차는 0.261로 MineWorld(0.534)에 비해 51.1% 감소.
- 시간·자원: 오토인코더 <16 GH200시간, 세계모델 <24 GH200시간으로 합계 <40 GH200시간(논문 기준 <50 GPU시간 예제 충족). 실험에 사용한 학습 스텝: AE 100k, WM 200k. FLOPs(표4): WDDQ 훈련 추정 1.85×10^19, 추론(프레임 당) 1.27×10^12; MineWorld 추정 훈련 비용 하한은 248 EFLOPs(논문에서 MineWorld의 공개 정보로 계산한 추정치)로 WDDQ가 약 <=8% FLOPs로 주장됨(추정 전제 조건 있음).

## 한계

- 저자 명시 한계: (1) 생성물은 여전히 완벽하지 않으며 대규모에서 더 높은 차원 잠재공간이 시각적 충실도를 개선할 수 있음. (2) 장시점(long-horizon) 일관성 유지 방법은 향후 연구 과제로 남음.
- 본 분석에서 본 실험적 제약·확인 가능한 한계: (1) 데이터 절편만 사용(원본 VPT 약 2500시간 중 고품질 8.x/10.x 약 500시간만 사용)하였으므로 전체 데이터 다양성·일반화 영향이 제한될 수 있음(논문도 저장·시간 제약으로 명시). (2) 일부 비교(훈련 FLOPs, 학습시간)는 공개되지 않은 베이스라인의 미공개 설정에 대한 보수적 가정에 의존한 추정에 기반하므로 절대적 비교 한계가 존재함(논문도 MineWorld의 글로벌 배치 등 가정 명시). (3) 행동 제어성 평가는 VPT의 IDM을 주로 사용하며, VLM 판정과 약 85% 일치로 검증했으나 라벨·평가 노이즈 가능성 존재. (4) 구현·재현을 위해 GH200이 사용되었고 특정 최적화(NorMuon, modded-NanoGPT 설정, torch.compile 최적화 등)에 의존하므로 동일한 하드웨어/소프트웨어 환경이 없으면 재현 비용이 증가할 수 있음.

## 개발자 관점

- 재현 가능성: 논문 부록에 AE·WM의 거의 상세한 하이퍼파라미터(블록 수, 채널, 학습률, 옵티마이저, 스텝 수 등)와 데이터 전처리(데이터 정제·세션 연결 등) 기술이 있어 재현에 필요한 핵심 설정은 제공됨. 다만 일부 성능 비교(다른 공개 모델의 정확한 학습 설정)는 추정에 의존함으로 재현 시 주의 필요.
- 효율적 설계 요지: (1) 잠재공간을 더 작게(C=32) 만들면 모델화(ease of modeling)·학습 효율이 올라가며(더 낮은 FLOPs), (2) 픽셀 확산 디코더를 통해 고압축 잠재로도 시각적 충실도를 회복할 수 있음, (3) 예측기와 디퓨저를 분리하고 예측기 출력은 detach해 디퓨저에만 전달하면 메모리·학습 유연성 확보 가능.
- 실용적 구현 팁: VideoMAE 스타일 튜브 마스킹으로 토큰 수를 절반으로 줄여 FLOPs·메모리 절감, GDN으로 시계열 연산을 효율화, AdaRMSNorm으로 행동·노이즈 레벨 조건화를 적용, 그리고 인퍼런스 병목을 줄이기 위해 K/V 캐싱·RoPE 사전계산·torch.compile 최적화를 고려할 것(논문에서 Oasis 샘플링 최적화 언급).
- 비용·배포: 단일 GH200에서 전체 파이프라인(오토인코더 + 세계모델)을 <50 GPU시간으로 학습 가능한 점은 복제·오픈소스 연구에 유리. 다만 인퍼런스(예: FVD-우수성 달성한 WDDQ)는 8.81 FPS로 실시간 상호작용에 근접하지만, 실제 인터랙티브 시스템에서는 하드웨어·배치 최적화가 필요.
- 안전성·평가: 행동 컨트롤 평가는 IDM 기반 자동화 지표와 VLM 기반 인간유사 판정(논문에서 85% 일치)으로 검증되었으나, 행동-결과의 안전성/일관성(예: 시뮬레이터 상태와의 정확한 정합성)에 대해서는 추가 인간·환경 기반 검증 권장.

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(주요 본문과 부록 포함)을 직접 근거로 작성되었다. 표·숫자(예: rFID, rKDD, FVD, FPS, F1, L1, 학습 스텝·시간, FLOPs 추정)는 본문 표와 서술에서 추출하였다. 다만 베이스라인(특히 MineWorld)의 정확한 학습 설정이 공개되지 않아 논문이 사용한 FLOPs 비교는 원문에서 밝힌 가정에 기반한 추정이며, 본 요약에서는 원문 표기와 가정들을 그대로 명시했다. 구현 세부(예: 일부 최적화 튜닝 값, 하드웨어 특이성)는 부록에 상세히 나와 있으나, 다른 하드웨어/프레임워크에서 동일 성능을 얻기 위해서는 추가 엔지니어링이 필요할 수 있다.
