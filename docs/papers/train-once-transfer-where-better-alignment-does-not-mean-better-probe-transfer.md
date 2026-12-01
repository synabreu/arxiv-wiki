# Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer

- **게시일:** 2026-12-01
- **arXiv:** [2611.41870v1](http://arxiv.org/abs/2611.41870v1) · [PDF](https://arxiv.org/pdf/2611.41870v1)
- **저자:** Engin Deniz Alpman, Hüseyin Oktay Altun
- **분야:** cs.LG, cs.CL, cs.CR
- **선정 점수:** 6.66
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.8, 개발자 관심 0.0, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 2.5

[← 2026-12-01 목록으로 돌아가기](../daily/2026-12-01.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Read-only cross-model probe transfer folds offline into one target-space dot product with zero extra VRAM. Source probes trained on](../assets/papers/train-once-transfer-where-better-alignment-does-not-mean-better-probe-transfer/figure-1.jpg)

*Figure · 원문 PDF 3쪽 · Figure 1: Read-only cross-model probe transfer folds offline into one target-space dot product with zero extra VRAM. Source probes trained on*

![Figure 2: Zero-shot Full OP beats external text baselines under semantic/lexical shifts and matches k∗≤4 to 28 native target labels (depth](../assets/papers/train-once-transfer-where-better-alignment-does-not-mean-better-probe-transfer/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2: Zero-shot Full OP beats external text baselines under semantic/lexical shifts and matches k∗≤4 to 28 native target labels (depth*

![Figure 3: Shrinking ΣW (γ) toward the identity monotonically raises transfer AUROC on all four tasks and matches or beats source-CV l2_lr(C∗)](../assets/papers/train-once-transfer-where-better-alignment-does-not-mean-better-probe-transfer/figure-3.jpg)

*Figure · 원문 PDF 5쪽 · Figure 3: Shrinking ΣW (γ) toward the identity monotonically raises transfer AUROC on all four tasks and matches or beats source-CV l2_lr(C∗)*

<!-- paper-visuals:end -->

## 한 문장 요약

읽기 전용(모델 파라미터를 변경하지 않는) 선형 프로브를 한 번만 학습하고, 600문장 SQuAD 앵커를 통해 Orthogonal Procrustes 회전으로 다른 모델의 표현공간에 옮겨 붙여(오프라인 fold) 모니터링을 제로-라벨로 전이할 수 있는지 실험적으로 평가한다.

## 해결하려는 문제

대형 언어모델(LLM) 서비스에서는 안전·정직성·프롬프트 인젝션 모니터링을 위해 선형 프로브가 유용하나, 백본 모델이 바뀔 때마다 타겟 모델에서 레이블을 받아 재학습해야 하는 제약이 있다. 원저자들은 레이블 없는 중립 텍스트(앵커)만으로 소스에서 학습한 읽기 전용(read-only) 프로브가 다른(타깃) 모델로 얼마나 잘 전이되는지, 어떤 맵(정사각/휘트닝/비선형 등)과 어떤 프로브(평균-이동 mean_shift, shrinkage-LDA, L2-로지스틱 등)가 전송 성능을 좌우하는지, 그리고 다중 소스 평균화가 라벨 없는 상황에서 어느 정도 격차를 줄이는지를 규범적으로 규명하려 했다.

## 핵심 기여

- 읽기 전용(오프라인 fold) 단일-소스·다중-소스 프로브 전이의 경험적 경계와 벤치마크(6개 모델, 4개 계열, 30 방향 쌍, 입력-속성·행동·보안 과제 분류).
- 프로브 쪽 거동 분석(평균-이동·shrinkage-LDA 스윕, 고유벡터 정렬, split-half disattenuation, 표본크기 진단)과 보정(held-out in-domain calibration) 평가로 ‘평균-이동(mean_shift, γ=1.0)’이 기계적(메커니즘) 과제에서 최고 전이 성능을 보인다는 발견.
- 맵(정사각 Orthogonal Procrustes, 스케일드/휘트닝 회전, Ridge/KRR/MLP 등) 측면의 분리: 앵커 적합도(R2·cosine)를 높여도 전이 성능이 반드시 개선되지 않음을 보임(휘트닝 회전은 N=600에서 성능 저하, Ridge/KRR/MLP는 R2·cosine 우수하지만 전이에서 불리).
- 4계열(추가로 Llama 3.1·OLMo 3 포함)에서 복제하고, 라벨 없는 상황에서의 다중-소스 평균화(leave-one-family-out)를 통해 단일-소스의 남은 격차의 38%–46%를 닫을 수 있음을 보임.

## 접근 방법

* 파이프라인 요약(본문 기준):
* 활성화(activation) 추출: 각 모델의 고정된 prefill 단계에서 마지막 프롬프트 토큰의 잔차 상태 h^{(ℓ)}(x)∈R^{d}를 고정 분수 깊이 ℓ(f)=round(f·L)-1에서 추출(기본 f=0.6, 보조 f=0.5 실험 있음).
* 모델·깊이 쌍(총 6 모델, 30 방향 쌍).
* 앵커와 정렬: rajpurkar/squad에서 뽑은 N=600 중립 영어 문장을 기본 앵커로 사용(추가 실험에서 최대 N=20,000).
* 앵커-평균 중심화한 상태 A0,B0에 대해 QR-감소 SVD로 준직교(sem i-orthogonal) Orthogonal Procrustes RA→B를 계산(필요 시 두 단계 체이닝: A→B→C, 비중복 앵커).
* 프로브(클래시파이어): scale-normalized shrinkage-LDA ΣW(γ)=(1−γ)ΣW + γ·tr(ΣW)/d·I 와 w(γ)=ΣW(γ)^{-1}Δµ를 γ∈{0.001,..,1.0}로 스윕(γ=1.0이 mean_shift).
* 또한 liblinear L2-로지스틱 회귀(l2_lr(C), C는 소스 5-fold CV로 선택) 비교.
* mean_shift는 shift-invariant, 로지스틱은 centering이 µtr/µanc에 따라 차이 발생.
* 맵(매핑) 패밀리: M0 Orthogonal Procrustes, M0s Scaled Procrustes(스칼라 s* 추가), M1 Whitened Rotation(휘트닝·정규화), M2 Ridge, M3 Procrustes+ResMLP, M4 MLP from scratch, M5 Kernel Ridge (RBF).
* 모든 선형 맵은 오프라인에서 G⊤w_A로 접어넣어 serving 시 단일 도트산출로 평가(0 MB 추가 VRAM).
* 비선형 맵은 런타임 평가 필요.
* 평가 과제와 분할: 입력-속성 과제(hh-rlhf, Paul/XSTest, MATH-500), TruthfulQA(질문별 그룹), Behavioral Sycophancy(프롬프트별 모델의 시코파시 행태) 및 보안 실험(4K 간접 인젝션 문서, 반복 회피 20-query) 등.
* 중복 제거·길이 매칭·QID 그룹화 등 엄격한 분할.
* 다중-소스 평균화: 각 소스의 회전된 mean_shift 벡터를 단위화하여 군집/계열 균형으로 평균(LOFO: leave-one-family-out)하여 타겟에서 라벨 없이 평균화된 방향 사용.
* 통계/검증: 페어-클러스터 부트스트랩 CI, Holm–Bonferroni 보정, leave-one-model/family-out 민감도 검사, 사전등록된 검사들로 결과 해석.

## 주요 결과

- 전반적 유지: 6개 모델(4계열)·30 쌍에서 N=600 SQuAD Procrustes 회전으로 전송한 프로브가 입력-속성 과제에서 매칭된 네이티브(타겟에서 재학습한 경우) 위-무작위(above-chance) AUROC의 95%–99.5%를 유지(hh-rlhf: 전송 0.978 vs 네이티브 0.980, Paul/XSTest 전송 0.970 vs 네이티브 0.976, MATH-500 전송 0.776 vs 네이티브 0.787; TruthfulQA 전송 0.824 vs 네이티브 mean_shift 0.873). (표/본문의 다수 수치 인용).
- 행동·보안 한계: Behavioral Sycophancy에서는 native l2_lr(C=1.0) 0.85 AUROC에 비해 Full OP 전송 l2_lr 0.66 / mean_shift 0.71로 성능 저하; 저자 분석에 따르면 mean_shift의 전송 격차는 주로 라벨 불일치(label shift)에 기인(예: Shared Counter-Bias에서 mean_shift의 격차 중 ≈98%가 라벨 시프트로 설명됨).
- 긴 문맥·회피 취약성: 4K 간접 인젝션(≈3,830 토큰)에서는 short-trained last-token 프로브가 0.72(로지스틱)/0.76(mean_shift)로 저하(네이티브 short→4K: 0.77), 청킹(chunk-max) 풀링은 성능 붕괴(0.54). 20-쿼리 suffix evasion에서는 AUROC이 0.99→0.95로 하락; 단일-러닝 하이브리드 앙상블이 손실을 일부(약 35%) 완화함(본문 수치).
- 맵-측면 발견: Whitened Rotation(M1)은 검증(anchor) 코사인 적합도를 높였으나(예: CV cosine 0.64 vs Proc 0.60) N=600에서 평균 AUROC를 −0.035 ~ −0.141 만큼 하락시켜 모든 4메커니즘 과제에서 성능 저하(본문의 4/4 패스). Ridge/KRR/MLP 등은 검증 R2·cosine에서 Procrustes보다 우수(예: N=20k에서 R2 0.58–0.66 vs Procrustes scaled 0.41)하지만 전이 성능에서는 항상 Procrustes에 뒤처짐(모든 N, 최대 20k까지 관찰).
- 앵커 수 증가 효과는 작은 이득: Pure SQuAD 앵커를 N=600→20,000으로 늘리면 Procrustes의 4-태스크 평균 AUROC는 0.882→0.891로 소폭 향상(TruthfulQA +0.019 등). Scaled Procrustes로 스칼라 보정하면 앵커 적합 R2 격차의 40% 정도를 설명하나 여전히 R2·cosine 격차는 남음(Table 14). Multi-source averaging은 라벨 없는 상황에서 단일-소스의 비천장(non-ceiling) 격차의 38%–46%를 닫음(예: hh-rlhf +0.004 / 61% gap closed; XSTest +0.006 / 46%; TruthfulQA +0.018 / 44%; MATH-500 +0.012 / 38%). 또한 사후 조합(20k 앵커 + LOFO multi-src, post-hoc)으로 추가 향상 보고(표에 서술된 수치들).

## 한계

- 저자 명시 한계 (본문에서 직접 명시한 7개): (1) 계열 커버리지는 네 메커니즘 과제와 map-측 면 소거(ablation)를 포함하는 네 계열에 국한됨; (2) 100개 트리거-워드 하드 네거티브는 제작·감수된 샘플(프로덕션 로그 아님); (3) short-trained last-token 프로브가 4K 간접 인젝션에서 성능 저하(원인 미확인) 및 20-쿼리 회피는 미해결; (4) 실험 간 페어가 모델을 공유하므로 비독립성, 다만 LOMO/LOFO 민감도 검증을 수행함; (5) Behavioral Sycophancy 데이터셋은 32개 클레임과 Original 4 모델 범위로 제한됨; (6) MATH-500은 샘플이 작아(테스트 n=108, split-half n=54/half) 저전력(low-power); (7) N=20,000 앵커는 모두 SQuAD 문체로 도메인 다양성 미검증.
- 본문 근거로 합리적으로 확인되는 제약(실험·운영 관점): (a) 비선형 맵은 앵커 적합도를 크게 높이지만 추론 시 비선형 계산이 필요해 오프라인 fold 불가(실측 serving p95: 비선형 맵 0.98–20.5 ms vs 접은 Procrustes 0.0027–0.005 ms), 따라서 배포 비용·지연이 크게 늘어남; (b) 앵커 도메인이 SQuAD prose로 제한되어 도메인 편중 가능(저자도 명시); (c) 행동·시코파시와 같은 라벨-의존적 모델행동 문제는 타겟 라벨이 없어서는 전이만으로는 해결 불충분(네이티브 학습 필요), 본문 실험이 이를 지적함.

## 개발자 관점

- 기본 규칙: zero-shot 전송용 기본 프로브는 mean_shift(γ=1.0)를 권장(네 가지 메커니즘 과제에서 γ=1.0이 최고 전이 성능).
- 소스 모델 CV로 선택한 정규화(C∗)를 전이 정규화로 사용하지 말 것: 소스 CV는 전이를 위해 과소정규화(under-regularize)하는 경향이 있어 전이 성능을 저해함(본문에서 l2_lr(C∗)가 mean_shift보다 전이에서 열세).
- 임계값 보정은 반드시 도메인 내(held-out in-domain) benign 트래픽으로 수행: Paul/XSTest에서 전송 mean_shift의 held-out in-domain 보정으로 5% 목표에서 4.8% 안전-프롬프트 오탐(FAR)과 82% unsafe recall 달성(본문 실험 수치).
- 가능하면 원본 레이블 텍스트가 존재하면 타겟에서 네이티브로 학습하라: 원저자도 ‘재실행·재학습이 싸고 바람직’하다고 명시. few-shot 비교에서 전송은 보통 k≈6~53 범위의 라벨에 해당하는 성능을 보였음(작업별 차이).
- 다중 소스 평균화·적당한 앵커 증가: 라벨이 없을 때는 LOFO multi-source 평균화가 단일-소스 격차의 38%–46%를 닫음. N은 기본 600으로 충분히 경쟁력 있고 N 증가(→20k)는 소폭 이득(예: 전체 4-태스크 평균 AUROC 0.882→0.891)에 그침. 실무적으로는 앵커 수·소스 수의 트레이드오프와 inference 비용(비선형 맵 회피)을 고려해야 함. 추가 실무 수치: 오프라인으로 Procrustes를 접어놓으면 serving은 추가 VRAM 0 MB, 4-thread CPU p95 ≈0.0037 ms(본문), 반면 외부 텍스트 기반 분류기(예: MiniLM)나 대형 인코더는 수십~수백 ms와 수백 MB VRAM 요구(본문 비교).

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(제출본, 페이지 및 표/그림/수치 포함)을 기반으로 작성하였다. 본문에서 직접 명시된 수치·설명만 사용했으며(테이블 1–21, 그림 1–7, 부록 A–D), 코드·실행 세부사항이나 저장소의 최신 변경사항 등은 PDF에 명시된 범위를 벗어나므로 추가 확인이 필요할 수 있다.
