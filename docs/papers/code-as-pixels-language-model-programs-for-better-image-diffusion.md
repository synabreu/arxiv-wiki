# Code as Pixels: Language Model Programs for Better Image Diffusion

- **게시일:** 2026-12-11
- **arXiv:** [2612.17346v1](http://arxiv.org/abs/2612.17346v1) · [PDF](https://arxiv.org/pdf/2612.17346v1)
- **저자:** Hongyang Du, Yunfei Xie, Cheng Wan, Xiaoyan Cong, Shihang Gui, Shitian Zhao, Vitor Guizilini, Chen Wei, Junjie Ye, Yue Wang
- **분야:** cs.CV
- **선정 점수:** 5.55
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.8, 개발자 관심 0.9, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.5

[← 2026-12-11 목록으로 돌아가기](../daily/2026-12-11.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. Code as Pixels pairs pixel-space Python edits with frozen diffusion denoising. Left and middle, a vision-language agent](../assets/papers/code-as-pixels-language-model-programs-for-better-image-diffusion/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1. Code as Pixels pairs pixel-space Python edits with frozen diffusion denoising. Left and middle, a vision-language agent*

![Figure 2. Language-model interfaces for image synthesis. (a)](../assets/papers/code-as-pixels-language-model-programs-for-better-image-diffusion/figure-2.jpg)

*Figure · 원문 PDF 2쪽 · Figure 2. Language-model interfaces for image synthesis. (a)*

![Figure 3. One pixel-code loop across generation and editing. Vertical position shows noise level σ. Text-to-image generation pauses](../assets/papers/code-as-pixels-language-model-programs-for-better-image-diffusion/figure-3.jpg)

*Figure · 원문 PDF 3쪽 · Figure 3. One pixel-code loop across generation and editing. Vertical position shows noise level σ. Text-to-image generation pauses*

<!-- paper-visuals:end -->

## 한 문장 요약

Code as Pixels는 중간 디노이징 단계에서 자동으로 디코드한 픽셀 초안을 비전-언어 코딩 에이전트가 Python으로 편집하고, 편집된 영역만 재인코드해 마스킹된 흐름-매칭(또는 확산) 복원(v_λ)을 수행함으로써 정확한 구조 제어와 자연스러운 질감을 동시에 제공하는 학습-불필요( training-free )한 이미지 생성·편집 프레임워크이다.

## 해결하려는 문제

현대 확산/플로우-매칭 기반 이미지 생성기는 픽셀 수준의 정확한 제약(정확한 글자·숫자·개수·좌표 등)을 자연어 프롬프트만으로 만족시키기 어렵다. 기존의 잠재공간 편집(역전·속도 편집·어텐션 조작)은 잠재표현의 얽힘으로 인해 국소 편집을 고립시키기 어렵고, 반복 편집 시 드리프트가 누적된다. 반면 순수 코드 렌더러는 도식·레이아웃에는 정확하지만 자연 이미지의 질감·조명 사전(prior)이 부족하다. 텍스트 기반 에이전트는 텍스트로만 재조건화하므로 매번 전체 이미지를 재샘플링해 불필요한 변경을 초래한다. 연구 질문은 '픽셀 공간에서 프로그래밍적(Deterministic) 제어를 도입하고, 변경된 영역만을 고정된(frozen) 확산/플로우 모델로 보정하면 학습 없이도 텍스트-대응성과 편집 안정성을 개선할 수 있는가?' 이다.

## 핵심 기여

- 픽셀-공간 코드 제어 프레임워크(Code as Pixels)를 제시하여 Python 편집으로 구조적·이산적 제약(문자, 개수, 좌표 등)을 정확히 만족시키고, 편집된 영역만 고정된(flow-matching/확산) 모델로 복원해 자연스러운 질감을 합성하도록 함.
- 텍스트-이미지 생성과 이미지 편집을 단일 루프(중간 디코드 → 코드 편집 → 마스크 생성 → 지역 재인코딩·마스킹된 denoising → 시각적 정제)로 통일하여 파인튜닝 없이 단일턴·다중턴(드리프트-무효) 편집을 지원함.
- SDEdit와 FlowEdit를 연결하는 통일된 편집 속도(v_λ) 정의(식 2)를 도입해 source 보존과 구조 변경 강도를 λ로 제어하도록 함.
- 비학습( training-free ) 방식으로 네 개의 공개-weight 백본(FLUX.1-dev, Qwen-Image, LongCat-Image, MiniMax-H3-Image)과 14개 벤치마크에서 성능을 개선하거나 최상위 성능을 달성함(예: GEditBench v2 1위, 텍스트-이미지 7개 벤치 중 6개에서 오픈소스 SOTA).
- 테스트-타임 스케일링(다중 궤적 교차-검증, 자기-비판 reflexion, 장기 꼬리 보정)을 통해 동일한 고정 렌더러에서 성능을 점진적으로 향상시키고, 공개-weight 모델로서 상용/비공개 모델과 경쟁하거나 능가함.

## 접근 방법

* 파이프라인(요약): (1) 중간 샘플링 단계 k에서 현재 잠재 x^(k)와 모델 속도 v_θ로부터 일-스텝 클린 잠재 추정 ˆx0^(k)와 대응 노이즈 ˆϵ^(k)를 계산(식 1).
* (2) 디코더로 ˆx0^(k)를 변환해 픽셀 초안 Iin을 확보하고, 비전-언어 코딩 에이전트(GPT-6.2 Sol 사용)를 호출해 Python 스크립트로 픽셀 편집을 실행하고 편집 초안 Iedit를 생성한다.
* (3) Iedit와 Iin의 절대 RGB 차이를 임계(기본 2/255)로 임계화하고 팽창(생성: 8px, 편집: 16px) 후 페더링해 픽셀 마스크를 만들고, 이를 8×로 다운샘플된 잠재 그리드에 맥스-풀링해 이진 잠재 마스크 m을 얻는다.
* (4) 동일한 가우시안 노이즈 ϵ를 사용해 소스 및 초안의 노이즈화된 잠재를 구성하고(식 3, β로 내부 초기화 비중 조절), 편집 유형별로 λ∈[0,1]을 선택해 통일된 편집 속도 v_λ를 정의(식 2).
* v_λ는 λ=0에서 SDEdit(큰 구조 변화 허용), λ=1에서 FlowEdit(소스 보존)으로 연속적으로 전이한다.
* (5) 마스크 m 내부만 v_λ로부터 σ_k→0로 적분(마스킹된 복원).
* 각 적분 스텝에서 비마스크 영역은 원래의 노이즈화된 소스 잠재로 리셋(식 4).
* σ=0에서 디코더로 복원한 결과를 페더 마스크로 합성해 최종 이미지 생성.
* (6) 시각적 정제 루프: 에이전트는 최대 3라운드(조기종료, 하이퍼파라미터 조정(σ_k, λ, β, guidance, spatial scope), 코드 수정, 사후 코드 수정)로 결과를 평가·수정한다.
* 작업별 적용: 텍스트→이미지 생성은 중간 억류(step k)에서 ˆx0^(k)를 디코드해 편집, 편집 재인코딩 후 λ=0으로 재개; 이미지 편집은 입력 이미지를 Iin으로 시작하여 ϵ 샘플링, λ 조정; 다중 세션은 이전 출력으로 다음 입력을 연속 적용.

## 주요 결과

- 광범위 벤치마크: 14개 공개 벤치(텍스트-이미지 7개, 단일턴 편집 4개, 다중세션 편집 3개)에서 평가. 텍스트-이미지: Code as Pixels는 7개 벤치 중 6개에서 오픈소스 SOTA를 달성. 예: Qwen-Image의 7-벤치 평균을 69.9 → 79.9로 개선(논문 본문). (Table B) CaP(Qwen-Image) 평균 79.88, CaP(FLUX.1-dev) 74.86 등.
- 편집 벤치(GEditBench v2 등): CaP(MiniMax-H3, 단일 3라운드) 1109.6 Elo로 Nano-Banana-2(1089.8) 및 GPT-Image-2(1085.4)를 앞섬; 테스트-타임 스케일링(TTS)으로 CaP(MiniMax-H3,TTS) 1134.1 Elo로 Nano-Banana-3(1133.6)을 근소하게 능가(표와 본문 수치). (Table 1, Table I)
- 추론적·추론집중 편집(RISEBench++): 단일 라운드 CaP(MiniMax-H3) 42.0% 정확도, TTS로 42.5%로 보고(논문 본문) — 같은 계열 공개 모델은 14% 미만. 코드 초안만(디퓨전 없이)도 추론형 편집에서는 경쟁력 있음(예: 코드 편집만 31.6%로 Nano-Banana-2의 29.8%를 앞섬), 그러나 코드만 출력은 사진에서 평면·붙여넣기 느낌을 줌.
- 다중 세션 편집(LME-Bench 10턴): 단일턴 학습 기반 편집 모델은 0%–7%로 붕괴하는 반면(본문), CaP는 고정된 MiniMax-H3에서 최종 턴 성공률 96%, Qwen-Image에서 98%로 높은 보존성 유지(표 G). MSE-Bench 5턴에서 MiniMax-H3는 34% → 96%로 개선.
- 구성요소별 효과: 코드 편집(구조적 정확성)과 지역 디퓨전(질감 합성)은 상호보완적. 코드만은 질감이 부족하나 구조적 정확도 제공, 마스킹된 지역 디노이징으로 인간 평가(예: GEdit-Bench v1 Human 점수) 대폭 향상(본문, Table 2).

## 한계

- 저자 명시 한계: (1) 외부 비전-언어 코딩 에이전트 호출과 다중 라운드 루프는 단일 디노이즈 패스보다 레이턴시 및 계산 비용이 증가한다. (2) 편집 정확도는 에이전트의 복잡·어수선한 장면에서의 시각적 그라운딩 능력에 의존하며, 본 파이프라인은 정적 2D 이미지만 다루고 비디오·3D는 지원하지 않는다.
- 추론 가능한 추가 제약(논문 본문으로부터 합리적으로 확인되는 점): (3) 성능은 고성능의 고정 렌더러(예: MiniMax-H3-Image)와 신뢰성 있는 코딩 에이전트에 크게 의존하므로, 약한 백본이나 약한 에이전트에서 성능·정밀도 저하가 발생할 수 있다. (4) 마스크 생성(절대 RGB 차 임계값 2/255, 팽창 크기 등)과 VAE 인코더/디코더의 재구성 한계가 편집 경계·시맨틱 보존에 영향을 줄 수 있다. (5) 테스트-타임 스케일링(다중 궤적·반성 등)은 성능을 높이나 추가적인 비용·복잡성·검증(교차-검증 비전언어기 사용)을 유발한다.

## 개발자 관점

- 재현·구성요소: 에이전트는 GPT-6.2 Sol(본문 사용)으로 구현됐으며 Python(PIL, NumPy, OpenCV)로 픽셀 편집을 실행한다. 마스크 구성은 평균 절대 RGB 차 > 2/255, 팽창(생성 8px·편집 16px), 8× 다운샘플링 잠재에 max-pool로 이진화한다(본문 Appendix B.1의 구현 세부값).
- 중간 정지 단계와 재인코딩: 텍스트→이미지에서는 50-step 모델의 경우 step k∈{15,25,34,42}에서 ˆx0^(k)를 디코드해 코드 편집을 수행하고 재인코딩 후 마스킹된 복원을 재개한다(6-step MiniMax에서는 steps 2–5 사용). 이 파이프라인은 '중간 디코드 → 편집 → 재인코드' 흐름을 반드시 구현해야 한다.
- 하이퍼파라미터 및 제어: 에이전트는 (σ_k, λ, β), guidance scale, spatial scope(마스크 혹은 전장), rendering mode(코드 출력 vs flow denoising)을 per-image로 설정한다. λ는 SDEdit↔FlowEdit의 소스 보존/강도 균형이다(식 2).
- 성능-비용 트레이드오프: 테스트-타임 스케일링(다중 궤적 K=3, 자기-비판 reflexion, 장기 꼬리 보정)은 성능을 추가로 끌어올리지만 계산·검증·시스템 복잡도를 크게 증가시키므로 제품화 시에는 조기중단·경험중심 증류(distillation)를 통해 비용을 줄여야 한다는 점을 고려하라.
- 안전성과 배포: 외부 VLM과의 다중 API 호출은 비용·지연·거절(안전) 가능성을 수반한다. 또한 에이전트가 직접 픽셀을 편집하므로 악의적/유해한 편집을 막기 위한 정책·필터링이 필요하다. 실시간·대규모 서비스에는 편집 궤적을 수집해 학습·증류하는 전략이 필요하다.

**근거 범위:** 본 분석은 사용자 제공 논문 PDF 본문(본문과 부록 포함)에서 직접 추출한 정보에 기반한다. 수치와 설정(예: 마스크 임계 2/255, 팽창 8/16px, 중간 디코드 단계, 벤치마크 성적, Elo 및 정확도 수치 등)은 논문 본문·표·부록의 기재를 그대로 인용했다. 논문에 기술된 외부(비공개) 모델의 참조 성능은 저자가 보고한 값에 따랐으며, 코드를 실행해 재현하거나 외부 API 응답을 독립 검증한 것은 아니다. 에이전트 내부 프롬프트, 세부 코드 템플릿, 일부 시스템 파라미터의 추가 미세조정은 본문에 상세히 기재되지 않아 본 분석에서 추정·보완하지 않았다.
