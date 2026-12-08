# Code Any Shape: Feedforward 3D Program Generation from a Single Image

- **게시일:** 2026-12-08
- **arXiv:** [2612.11712v1](http://arxiv.org/abs/2612.11712v1) · [PDF](https://arxiv.org/pdf/2612.11712v1)
- **저자:** Zehan Zheng, Wei Cao, Chenlong Wang, Xingrui Wang, Esther Xu Fei, Jianwen Xie, Yaoyao Liu, Jieneng Chen, Alan Yuille
- **분야:** cs.CV
- **선정 점수:** 5.27
- **선정 이유:** 최근성 1.2, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.6, 개발자 관심 0.8, 학술 신호 0.8, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-08 목록으로 돌아가기](../daily/2026-12-08.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. One language, any shape. Left: shapes from CAS-600K across five domains (mechanical parts, architecture & furniture,](../assets/papers/code-any-shape-feedforward-3d-program-generation-from-a-single-image/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1. One language, any shape. Left: shapes from CAS-600K across five domains (mechanical parts, architecture & furniture,*

![Figure 2. GeoFunc at a glance. Top: the vocabulary of 86 words](../assets/papers/code-any-shape-feedforward-3d-program-generation-from-a-single-image/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2. GeoFunc at a glance. Top: the vocabulary of 86 words*

![Figure 3. CAS-600K: construction and composition. Top: public programs in 12 source formats are translated into GeoFunc, and agents](../assets/papers/code-any-shape-feedforward-3d-program-generation-from-a-single-image/figure-3.jpg)

*Figure · 원문 PDF 4쪽 · Figure 3. CAS-600K: construction and composition. Top: public programs in 12 source formats are translated into GeoFunc, and agents*

<!-- paper-visuals:end -->

## 한 문장 요약

단일 이미지에서 실행 검증 가능한 통합 기하 언어(GeoFunc)로 표현된 3D 프로그램을 한 번의 순전파로 생성하기 위해 대규모 실행검증 데이터(CAS-600K)로 SFT 후 실행-기반 계층적 보상을 이용한 RL로 정렬된 비전·언어 모델(Code-Any-Shape)을 제안한다.

## 해결하려는 문제

기존 단일 이미지→3D 방법들은 보통 밀집한 메시를 복원하거나(편집성 부재), CAD 등 제한된 도메인용 코드 생성에만 특화되어 있거나, 일반 목적 기하 코드를 생성하려면 테스트 시 반복적으로 프로그램을 렌더·비교·수정하는 에이전트(높은 지연·비용)를 사용해야 했다. 본 연구는 이미지-프로그램-3D 기하 간의 시각-기하 정렬(visual–geometric alignment)을 학습해 테스트 시 비용이 매우 낮은 단일 패스(program으로 3D 재구성)를 얻는 문제를 다룬다.

## 핵심 기여

- GeoFunc: Blender 기반의 결정적 실행이 가능한 경량 함수형 기하 언어(총 86개 단어, 11계열)를 설계하여 문법의 정규화(캐노니컬 포맷)와 토큰·연산 효율성을 확보함.
- CAS-600K: 24개 공개 소스 번역(+에이전트 합성)으로 구성한 617K 이미지-3D-코드 삼중쌍 코퍼스(19.8K 카테고리, 386K 프로그램 골격)와 검증된 2K 항목 CAS-Bench 평가분 제공.
- Code-Any-Shape 모델과 학습 파이프라인: Qwen3.5-4B 기반 VLM을 이미지→GeoFunc 프로그램으로 SFT(토큰 CE) 후, 실행-기반 계층적 보상(유효성/실행/기하)과 GSPO(sequence-level RL)로 정렬을 강화하는 2단계 학습법을 제시.
- 실험적 성능·효율성: CAS-Bench에서 단일 이미지로 3D 프로그램을 생성해 Chamfer<0.02 성공률 80.7%를 달성하며(실행률 99.7%), 최첨단 상용 모델(GPT-6 Astra 47.5%)을 큰 차이로 앞서고, 에이전트 기반 방법들과 유사한 정확도를 약 200× 낮은 추론 비용으로 달성함.

## 접근 방법

* (1) 표현: GeoFunc는 pure function 기반의 함수형 기하 언어로 모든 연산이 입력을 변경하지 않고 반환값을 연결해서 구성되며, 숫자·키워드 표기 등을 하나의 캐노니컬 텍스트로 정규화하고 각 단어는 고정된 Blender 연산 조합으로 구현되어 결정적 실행이 가능하다.
* 어휘: 86개 단어, 11 계열.
* (2) 데이터: CAS-600K은 521K 공개 데이터 번역(24 포맷)과 에이전트 합성 96K으로 구성.
* 각 프로그램은 GeoFunc 표준으로 정규화 후 Blender 실행기로 실행·검증(소스 지오메트리에 대해 Chamfer < 0.02만 수용)하고 정해진 카메라에서 렌더링하여 학습 타깃을 만든다.
* (3) 모델·학습: 베이스는 Qwen3.5-4B VLM(비전 인코더+프로젝터+LM).
* Stage I: 전체 파라미터를 SFT(토큰 단위 교차엔트로피)로 학습(3 epoch, batch32, lr=1e-5).
* Stage II: GSPO를 이용한 RL로 기대 보상 J(θ)=E[R(P)]를 최대화.
* 샘플링 K=8, 한 배치 256 이미지, 각 샘플에 대해 계층적 보상 R(P) 적용: 무효(0), 실행 실패(re=0.06), 성공 시 rg=0.1+(1−rg)·g(d)·e^(−ℓ(P)) 형태.
* 기하 보상 g(d)는 Chamfer 거리 d에 대해 로그-선형 스케일과 τ=0.02 이하 보너스(β=0.1), 길이 패널티 ℓ(P)=λ·clip((\|P\|/\|P*\|−ρ)/ρ,0,1)로 과도한 장황화 억제(λ=0.1, ρ=1.5).
* 최적화는 GSPO(그룹화된 샘플의 advantage와 sequence-level clipping)을 사용한다.
* (4) 실행환경: Blender를 샌드박스에서 초기화하여 결정적 실행, 모든 랜덤 시드 고정, 번들된 실행기로 검증과 보상 계산 수행.
* (5) 추론: 단일 패스(온톨로지에 맞춘 프롬프트)로 디코딩(temperature 0.2, top-p 0.95), 일반적 응답은 greedy로도 유사 성능; 필요 시 다중 샘플링으로 성능 향상 가능(베스트-오브-8로 추가 개선).

## 주요 결과

- 데이터셋·리소스: CAS-600K 617,431 image–3D–code triplets(검증된 실행 결과), 19,843 카테고리, GeoFunc 어휘 86개. CAS-Bench 고정 서브셋 2,000개(5도메인 균형).
- CAS-Bench(2,000 항목) 주요 성능(본문 표 기준): Code-Any-Shape 단일 이미지 입력에서 실행률(Exec)=99.7%, 성공률(Succ.; Chamfer<0.02)=80.7%, F@0.02=82.4%, IoU-s.(64^3)=70.0%. 동일 조건에서 GPT-6 Astra: Exec=98.9%, Succ=47.5%, F@0.02=57.9%.
- RL 효과: SFT 모델의 성공률 75.1% → RL 적용 후 80.7%로 +5.6점 상승; 실행률 96.8% → 99.7% 상승. RL은 특히 학습에 없는(‘언시잰’) 프로그램 구조에서 더 큰 이득(구조 미발현 항목에서 +7.6점).
- 코스트·지연: Fig.5/본문 수치로 단일 패스 추론 비용 대략 $0.0027/객체(응답 시간 본문 예: 평균 9s 또는 구현 환경에서 5.7s/객체), 상용 코딩 에이전트(GPT-6 Astra 기반)는 같은 수준 성능을 내기 위해 $0.524~$4.58/객체의 비용과 수 분 이상의 지연이 필요—본문 비교에서 대략 1/197 ~ 1/1,721 배의 비용 우위.
- 외부 벤치: 3DCodeBench(212 카테고리)에서 Code-Any-Shape Chamfer 0.014(리더보드 최선 0.052 대비 우수), CADBench image→CAD IoU 0.752(다음 최고 0.412 대비 우수), BenchCAD IoU-score 0.758(기존 최고 0.747 대비 우수). 본 결과들은 모두 논문 본문 표와 그림에서 직접 보고된 값임. (모든 실패는 0점으로 계산.)

## 한계

- 저자가 명시한 한계: 본 연구는 렌더된 비텍스처(untextured) 단일 객체 이미지로 학습·평가되며 출력은 순수 기하(텍스처·재질·조명 불포함)만 설명한다. 긴 프로그램과 유기체(organic) 형태는 여전히 어려움이 있으며 사진 촬영 이미지, 임의 카메라 자세, 다중 뷰 입력, 복합 장면 등은 향후 작업으로 남아있다.
- 본문에서 확인되는 추가 제약(검증된 한계): 성공률은 지상의 '프로그램 길이'와 '학습 내 구조 존재 여부'에 민감하다—GT 프로그램 길이 ≤128 토큰에서는 성공률 96.3%이나 >2048 토큰에서는 62.9%로 급락한다. 테스트 항목 가운데 72%는 학습에서 보지 못한(구조적으로 새로움) 프로그램 구조이며, 이들에서의 성공률은 전체보다 낮다(학습에서 보지 못한 구조 성공 76.7% vs. 본문에서 보인 학습 구조 91.0%). 또한 일부 입력 사진(실세계 사진)과 분포 외 항목(d ≥ 0.02)에서는 성능이 크게 떨어지고, 학습 데이터와 매우 다른 설계(훈련셋과의 차이)에서는 제한적 일반화가 관찰된다.
- 데이터·라이선스 제한: CAS-600K에 포함된 객체 중 7.9%가 비상업(NC) 라이선스를 가짐; 재사용·배포 시 라이선스 확인이 필요함.

## 개발자 관점

- 데이터·검증 중요성: 이미지↔프로그램↔3D(메시) 정합을 실현하려면 대규모 실행검증된 삼중쌍(본 연구의 경우 Chamfer < 0.02 기준)을 확보하는 파이프라인이 핵심이다. 공개 소스 번역 + 에이전트 합성(3경로) + 실행 기반 필터를 통해 고품질 코퍼스를 구축했다.
- 언어 설계: GeoFunc처럼 기능적이고 캐노니컬한 DSL은 토큰·연산 수를 줄여 모델 학습을 수월하게 하고, Blender의 결정적 조합으로 실행 검증이 가능해진다. 일반적인 Blender Python보다는 GeoFunc 출력이 토큰 수·성공률 측면에서 유리(본문 실험: GeoFunc SFT 성공 75.1% vs Blender Python 69.1%).
- 학습 전략: (a) 토큰 수준 SFT로 먼저 기본적 생성 능력 정립, (b) 실행-기반 계층적(유효성→실행→기하) 보상으로 RL을 적용해 시각-기하 정렬을 학습하는 2단계가 실효성 있음. GSPO 같은 sequence-level 최적화가 샘플 그룹 간 보상 안정화에 유리하다.
- 검증·안전 운영: 프로그램은 실제로 Blender에서 실행되므로 반드시 샌드박스화된 실행기와 시간초과·예외 핸들링을 갖추고, 실행 실패·무한루프·과도히 긴 출력에 대비한 유효성 게이트를 설계해야 함.
- 비용·배포: 단일 패스 모델은 에이전트 기반 반복 방식에 비해 추론 비용이 대폭 낮고(본 논문 수치로 ~200×), 응답 시간도 수초 수준으로 실시간 서비스에 적합하므로 대량 생성·인터랙티브 편집 도구에 유리하다. 반면 학습 시 Blender 실행과 RL 보상 계산에 상당한 오프라인 비용(여러 GPU·Blender 워커)이 소요됨. 샘플링(베스트-오브-k)을 운영에 도입하면 추가 성능 향상이 가능하나 비용/지연 트레이드오프 존재함(베스트-오브-8로 성공률 상한 약 89.5%).

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(본문과 보충자료)의 텍스트에 근거하여 작성했습니다. 제시된 모든 정량값과 하이퍼파라미터(예: 데이터 크기, 성공률, 보상 계수, 학습 설정, 시간·비용 수치 등)는 본문 또는 보충자료에서 직접 인용한 수치입니다. PDF에서 표·그림에 제시된 값들을 사용했으며, 표기되지 않았거나 본문에 명시되지 않은 내부 구현의 세부(예: 정확한 하드웨어 비용 산정 방법의 내부 가정)는 추정하지 않았습니다.
