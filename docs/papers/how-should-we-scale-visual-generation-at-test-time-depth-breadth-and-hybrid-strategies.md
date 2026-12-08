# How Should We Scale Visual Generation at Test Time? Depth, Breadth, and Hybrid Strategies

- **게시일:** 2026-12-08
- **arXiv:** [2612.11710v1](http://arxiv.org/abs/2612.11710v1) · [PDF](https://arxiv.org/pdf/2612.11710v1)
- **저자:** Shantanu Jaiswal, Mihir Prabhudesai, Nikash Bhardwaj, Zheyang Qin, Amir Zadeh, Chuan Li, Katerina Fragkiadaki, Deepak Pathak
- **분야:** cs.CV, cs.AI, cs.LG, cs.RO
- **선정 점수:** 5.67
- **선정 이유:** 최근성 1.2, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.1, 개발자 관심 0.3, 학술 신호 0.6, 오픈 웨이트·주요 연구조직 신호 1.5

[← 2026-12-08 목록으로 돌아가기](../daily/2026-12-08.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Different test-time scaling strategies for visual generation under a given compute](../assets/papers/how-should-we-scale-visual-generation-at-test-time-depth-breadth-and-hybrid-strategies/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Different test-time scaling strategies for visual generation under a given compute*

![Figure 3: Stratified budget × complexity on ConceptMix: each strategy’s full-solve rate minus](../assets/papers/how-should-we-scale-visual-generation-at-test-time-depth-breadth-and-hybrid-strategies/figure-2.jpg)

*Figure · 원문 PDF 6쪽 · Figure 3: Stratified budget × complexity on ConceptMix: each strategy’s full-solve rate minus*

![Figure 4: Hybrid success cases. Green and red frames mark outputs that do and do not satisfy the](../assets/papers/how-should-we-scale-visual-generation-at-test-time-depth-breadth-and-hybrid-strategies/figure-3.jpg)

*Figure · 원문 PDF 7쪽 · Figure 4: Hybrid success cases. Green and red frames mark outputs that do and do not satisfy the*

<!-- paper-visuals:end -->

## 한 문장 요약

컴포지셔널 텍스트→이미지 생성에서 고정된 테스트타임 예산 하에 계산(Depth vs Breadth)을 어떻게 배분해야 하는지 체계적으로 비교하고, 병렬 탐색·단계적 구성·반복적 정제(및 하이브리드) 정책과 적응형 라우팅의 장단점을 실험적으로 규명하여 실무적 가이드라인을 제시한다.

## 해결하려는 문제

주어진 테스트타임 예산(컴퓨트·지연·처리량 제약) 하에서 시각 생성기의 출력이 프롬프트 제약(객체·개수·공간·속성·관계 등)을 만족하도록 테스트타임에 추가 계산을 어떻게 배분해야 하는지 불명확하다. 기존 방식들(샘플러 단계 증가, 단순 병렬 샘플링, step-by-step 구성, 반복적 정제)은 서로 다른 장단점(정답률, 대기시간, 처리량, 비용, 이미지 품질)을 가지며, 언제 어떤 전략이 우선되는지, 이들을 어떻게 조합·적응시켜야 최선의 비용–정확도 트레이드오프를 얻는지에 대한 통합적 이해가 부족하다.

## 핵심 기여

- 매치된 예산 조건 하에서 샘플러-깊이(denoising step) 확대, 병렬 샘플링, 단계별 구성(step-by-step), 반복적 정제(iterative refinement), 그리고 다양한 하이브리드 정책을 체계적으로 비교하는 평가 프레임워크와 진단(지연·처리량·이미지-제너레이터 FLOPs·비용·시각적 품질을 포함).
- 여러 하이브리드 설계(P-IR, P-SS-IR 등)를 제안·비교하여 병렬 탐색( breadth )과 구성·정제( depth )의 보완관계를 밝히고, 고정 예산 하에서 대부분의 경우 하이브리드가 가장 좋은 비용-정확도 균형을 제공함을 실증.
- 소형 오픈-웨이트 스택(Qwen-Image-2.1-Turbo 8-step + Inkling 2 Mini)을 사용한 하이브리드 정책으로 상용·최신 폐쇄형 제너레이터들과의 프롬프트 준수 비교를 수행하여, 특정 설정에서는 더 낮은 비용으로 동등하거나 우수한 성능을 달성함을 보고(예: GenEval2, T2I-CoReBench).
- 프롬프트·예산 조건화된 경량 라우터를 학습(교사 레이블: 오라클 할당)해 고정 하이브리드 대비 평균 이미지-제너레이터 계산을 약 18.4% 절감하면서 성능 손실을 1 포인트 이내로 억제하는 기초적 증명(프로토타입)을 제시.

## 접근 방법

* 논문은 테스트타임 정책을 문제로 정식화하고(정책 π(x;Bmax) → 최종 이미지 yπ(x)) 다섯 가지 전략군을 정의했다: (1) sampler-depth scaling(한 궤적 내 denoising 반복수 증가), (2) parallel sampling(P 독립 샘플 생성 후 VLM(verifier)로 최고 선택), (3) step-by-step construction(LLM 기반 플래너가 프롬프트를 하위 목표로 분해하고 각 단계마다 에디터(E)를 적용해 순차 구성), (4) iterative refinement(초기 전체 이미지 생성 후 critic C가 편집 지시를 만들고 이미지 에디터 E로 반복 수정, 각 단계 V로 평가), (5) hybrid breadth–depth (예: P-IR: P 병렬 시드 각각을 I번 정제, P-SS-IR 등 다중 변형).
* 평가축으로 이미지-제너레이터 FLOPs(또는 API 비용), 지연시간(critical path), 처리량(고정 병렬 자원 가정), 프롬프트 복잡도 κ(x)를 사용했다.
* 실험에서는 ConceptMix 및 T2I-CompBench(및 GenEval2, T2I-CoReBench)에서 프롬프트 복잡도(제약 수/카테고리)를 변형해 여러 전략의 성능을 비교했고, 플래너/검증자/비평가로는 Inkling 2 Mini, Qwen3.x 계열, 그리고 상용 VLM(예: GPT-4o, Gemini-2.5-Pro 등)을 상황에 따라 사용했다.
* 오라클 기반 라벨(a*)을 생성해 Qwen3.5-기반 초기화된 경량 라우터ρθ를 지도학습(fine-tune)하여 예산·프롬프트에 조건화된 정책 선택을 수행했다.
* 비용 비교에서 I2I(이미지→이미지) 편집의 FLOPs가 T2I(텍스트→이미지)보다 약 1.75× 비쌌음을 직접 계측하여(예: 1982.7 vs 1131.9 TFLOPs) 분석에 반영했다.

## 주요 결과

- 전반적 패턴: 저예산·단순 프롬프트에서는 병렬 샘플링이 강력한 베이스라인이나, 프롬프트 복잡도(객체·공간·숫자·관계 등 제약 증가)가 커질수록 병렬만으로는 동일한 의미적 오류가 반복되어 비효율적이 되며 반복적 정제·하이브리드가 우세해짐(Finding 1, Fig.2–3).
- 샘플-카테고리 분해: 정제 기반(반복적 정제·하이브리드)은 공간·3D 공간·숫자성(numeracy)·형상·크기·복합 카테고리에서 병렬 대비 큰 성능 향상을 보였고(color/texture와 같은 외형 속성에는 병렬이 경쟁력 있게 작용)(Fig.5).
- step-by-step vs iterative: 단계적 구성은 초기 오류를 줄이나(단순 단계 생성의 장점), 반복적 정제는 발생한 오류를 더 높은 비율로 수리(repair rate)하여 최종 잔여 오류가 더 적었음(예: B=16에서 per-step repair 34.5% vs 23.7%, Fig.8).
- 하이브리드(P-SS-IR 등) 비교: 낮은 예산(B=4)에서는 구성 포함 하이브리드와 단일-stream SS-IR이 근접했으나(B=4 차이 수 포인트), 고예산(B=16)에서는 P-SS-IR(병렬 스트림 + 구성 + 정제)가 가장 높은 전체-정답률(full-solve rate)을 보여 하이브리드가 확장성에서 유리함(Fig.9).
- 실전 비교(오픈 스택): 소형 오픈 스택(Qwen-Image-2.1-Turbo 8-step + Inkling 2 Mini)에서 P-SS-IR을 적용한 결과 주요 실험치: GenEval2에서 하이브리드 최고점 82.5가 GPT-Image-2.6(flare)의 80.2보다 높음; T2I-CoReBench에서는 하이브리드 87.9가 GPT-Image-2.6의 82.3보다 높고 Nano Banana 2/Pro(리더보드 값) 88.2에 근접 또는 동등한 성능을 더 낮은 비용으로 달성(본문·App. Table 15). 구체적 비용: 특정 설정에서 하이브리드가 A6000 기준으로 프롬프트당 비용을 35–71% 절감(저자가 계산한 범위). 자세한 비용·스루풋·지연·FLOPs 매핑은 본문 Table 15, Fig.10에 제시됨.」「경량 라우터 성능: 라우터는 고정 하이브리드 대비 평균 이미지-제너레이터 계산을 18.4% 절감하면서(full-solve rate) 1 포인트 이내 성능 차이를 유지하는 프로토타입 결과를 보였음(Fig.11).

## 한계

- 저자가 명시한 한계: 반복적 정제의 성능은 검증자(verifier)·비평가(critic)·에디터(편집기)의 신뢰성에 크게 의존하며, 검증자가 위반을 놓치거나(undetected violations) 에디터가 지시대로 편집하지 못하면 정제는 포화하거나 역효과(이미 만족한 제약의 파괴)를 낼 수 있음(본문 Sec.4.6, Fig.12·15·16).
- 실험 범위·재현 관련(본문에서 확인되는 제약): 비교는 특정 생성기·검증자·에디터 스택과 설정에 묶여 있음(Qwen-Image 계열, Inkling 2 Mini, 일부 폐쇄형 API 결과는 업체 제공 값 또는 리더보드 수치에 의존). 비용 계산은 A6000 임대 가격(저자 산정, 2026-12-07 시점 복수 소스 평균)에 기반하므로 실제 배포 환경·가격 변동에 따라 숫자는 달라질 수 있음(App. Table 15).
- 방법적 한계(저자가 언급·본문에서 합리적으로 확인되는 한계): step-by-step 접근은 LLM의 단계적 추론과 달리 초반의 시각적 선택(프레이밍·구도·스케일)이 이후 편집을 제약해 일관된 개선을 보장하지 않음. 또한 라우터는 논문 수준에서 지도학습으로 학습된 소규모 프로토타입이며, 더 큰 규모/강화학습으로 개선 여지가 큼(저자 명시).

## 개발자 관점

- 배포 목표(지연시간·처리량·비용·정확도)별로 정책을 맞추어야 함: 짧은 지연·높은 처리량이 중요하면 병렬 샘플링(I=1, P large)을 우선, 복합적 컴포지셔널 정확도가 목표면 반복적 정제·하이브리드를 고려하라(Finding 5).
- 실운영에서는 검증자·비평가(모델 기반 judge)의 신뢰성을 사전에 평가·모니터링해야 함—정제 루프는 검증자 오류에 매우 민감하므로 검증자 성능 저하 시 조기 중단·재시도·대체 경로를 설계하라(예: 검증자 동시 앙상블 또는 인간 검토 플래그).
- I2I 편집 비용은 T2I 생성보다 유의미하게 높음(실험에서 약 1.75×). 따라서 편집을 많이 쓰는 정책은 FLOPs·비용·지연 측면의 상호작용을 사전에 프로파일링하고 예산을 책정하라(논문은 실제 TFLOPs 측정을 제시).
- 하이브리드 설계 권장: 병렬 스트림으로 탐색하다가 각 스트림에서 단계적 구성+검증자 기반 정제를 시행(P-SS-IR 계열)이 고정 예산에서 가장 안정적 성능을 보였음. 구성 단계에서 후보 샘플링을 병렬화하면(SS-P) 구성 품질 향상에 도움되나 편집 단계에서는 독립 시드가 더 다양성을 줌(DoB 약점).
- 적응형 라우팅 도입 고려: 프롬프트·예산 조건화된 경량 라우터로 쉬운 프롬프트에는 적은 계산, 어려운 프롬프트에는 하이브리드를 할당하여 평균 비용 절감 가능(논문은 18.4% 절감 예시). 라우터는 오라클 레이블(가장 좋은 정책을 실행한 결과)로 지도학습해 시작하되, 장기적으로 RL 등으로 확장 검토.

**근거 범위:** 이 분석은 제출된 논문 PDF 본문과 부록에서 직접 인용·요약해 작성하였다. 본문과 부록의 표·그림(예: App. Table 15, Fig.2–11, Fig.23–28)에서 수치와 사례를 추출했으며, 일부 표 형식·레이아웃은 PDF 추출 과정에서 혼동될 수 있어 비용 관련 수치(달러/프롬프트 등)는 본문·부록에 제시된 표를 기준으로 명시된 값만을 사용했다. 본문에 명시되지 않은 하드웨어·환경별 상세값(예: 정확한 API 요금 변동, 특정 서버 설정)은 재구성하지 않았고, 라우터 관련 수치는 논문이 보고한 프로토타입 결과를 그대로 기술했다.
