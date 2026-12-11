# FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning

- **게시일:** 2026-12-11
- **arXiv:** [2612.17241v1](http://arxiv.org/abs/2612.17241v1) · [PDF](https://arxiv.org/pdf/2612.17241v1)
- **저자:** Yi-Chia Chen, Kha Vu Chan, Manh Nguyen, Geremie Yeo, Jacob Morrison, Anna Genevaux, Philip Vonderlind, Sam Bealing, Adam Vawda, Michal Stefanik, Pontus Stenetorp, Simon Frieder
- **분야:** cs.AI
- **선정 점수:** 8.09
- **선정 이유:** 최근성 1.0, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.8, 학술 신호 0.8, 오픈 웨이트·주요 연구조직 신호 2.5

[← 2026-12-11 목록으로 돌아가기](../daily/2026-12-11.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. Role-aware training from the fully open Olmo-3.1-32B-Think base. DeepSeek-V4-Flash supplies offline](../assets/papers/fm-pochi-32b-beyond-open-weights-with-a-fully-open-imo-medalist-llm-to-study-emergent-math-reasoning/figure-1.jpg)

*Figure · 원문 PDF 6쪽 · Figure 1. Role-aware training from the fully open Olmo-3.1-32B-Think base. DeepSeek-V4-Flash supplies offline*

![Figure 2. Proof-search harness with per-call inputs and outputs. Each round produces 𝑁new solutions, each](../assets/papers/fm-pochi-32b-beyond-open-weights-with-a-fully-open-imo-medalist-llm-to-study-emergent-math-reasoning/figure-2.jpg)

*Figure · 원문 PDF 9쪽 · Figure 2. Proof-search harness with per-call inputs and outputs. Each round produces 𝑁new solutions, each*

![Figure 3. Multi-agent on-policy distillation. (a) Schematic timeline, not to scale. Running the full prove–verify–](../assets/papers/fm-pochi-32b-beyond-open-weights-with-a-fully-open-imo-medalist-llm-to-study-emergent-math-reasoning/figure-3.jpg)

*Figure · 원문 PDF 90쪽 · Figure 3. Multi-agent on-policy distillation. (a) Schematic timeline, not to scale. Running the full prove–verify–*

<!-- paper-visuals:end -->

## 한 문장 요약

완전 개방형(가중치·체크포인트·데이터·코드·추론 로그 공개) 32B 언어모델 FM-Pochi-32B를 Olmo-3.1-32B-Think 기반으로 훈련·증류하고, 다역할(on-policy) 전체 어휘(distillation)과 자동 증명 탐색(prover/verifier/refiner/selector)을 결합해 IMO 수준의 자연어 증명 생성에서 동메달 수준 성능(IMO2026 21/42)을 보이며 관련 학습·평가 파이프라인을 전면 공개했다.

## 해결하려는 문제

현행 고성능 수학 추론 결과들은 폐쇄형 모델이나 부분 공개 아티팩트에 의존해 '어떤 구성요소가 성능 향상에 기여했는지'와 '중간 체크포인트·추론 로그·선택된 증명의 재현 가능성'을 엄밀히 규명하기 어려웠다. 본 논문은 완전하게 열려 있는 모델·학습·평가 파이프라인을 제공하여 어떤 학습·추론 요소가 올림피아드 수준 수학적 추론 성능(IMO급) 출현에 기여하는지 연구 가능하게 하는 것을 목표로 한다.

## 핵심 기여

- 완전 공개(가중치·중간 체크포인트·학습데이터·코드·추론 로그·선택된 증명·채점기록·컨테이너화된 추론환경 포함)된 32B 규모 모델 FM-Pochi-32B를 제시하고 IMO2026에서 전문가 채점 기준으로 21/42(동메달 문턱 16/42 초과) 획득을 보고함.
- 온-정책(on-policy) 다역할(full-vocabulary) 증류 절차(학생 롤아웃, 학생→교사 reverse-KL 전체 어휘 분포 정합)와 오프라인 forward-KL 증류, 그리고 SFT를 결합한 학습 파이프라인 설계 및 구현.
- 증명 탐색(harness) 설계: 같은 체크포인트로 prover/verifier/refiner/selector 네 역할을 연속적으로 호출하는 풀-루프 탐색, 검증자 점수 기반 선발·토너먼트 투표 방식, 반복 억제/연속 생성·연장(128k→계속) 등 배포 가능한 추론 파이프라인 공개.
- 학습·추론 아티팩트와 비교 분석 공개: Olmo-3.1-32B-Think 기반 대비 학습·추론 영향 분석, 여러 체크포인트(FM-Pochi-32B-Distill, FM-Pochi-32B-OPD 등) 비교, 그리고 IMO2025(28/42)·다수 최종답안/증명 벤치마크 결과 공개.

## 접근 방법

* 기본 모델과 아키텍처: Olmo-3.1-32B-Think(밀집 32B 매개변수)에서 출발.
* 주요 구성요소는 (1) 토크나이저 이식(tokenizer transplant): DeepSeek 토크나이저를 OMP 방식으로 이식해 학생·교사 간 전체 어휘 정합을 확보, (2) 주의(attention) 싱크(no-op attention logit) 추가로 캘리브레이션 보정, (3) 장문 컨텍스트 확장(YaRN을 통해 65K→128K 토큰 확장), (4) SFT(assistant-only loss)로 약 22.3B packed 토큰의 지도학습 적응, (5) 오프라인 전이(교사→학생 forward-KL 전체 어휘 distillation) — 교사 히든 상태를 sign/Hadamard 회전 및 블록 인트6 양자화로 압축·보관하고 청크 단위로 logits 재구성하여 전체 어휘 손실을 계산, (6) 다역할(on-policy) full-vocabulary distillation(OPD): 풀 보카(reverse-KL, 온-롤아웃)로 학생이 생성한 응답을 롤아웃 정책으로 샘플하여 학생→교사 분포 정합 학습, 롤아웃-트레이너 동기화는 4 트레이너 스텝마다, 길이 캡 상한·불안정 발생 시 중단.
* 증명 탐색(harness): 한 문제에 대해 라운드별로 N개의 초기/정제(prover) 호출, 각 후보에 대해 V개의 verifier 점수(0/0.5/1) 요청, 상위 K 후보를 부모로 최대 R라운드만큼 refiner 호출로 조합·수정, verifier 평균 점수 및 토너먼트(selector)로 최종 선택.
* 반복검출(zlib 기반 압축비)과 DFlash(추측 디코딩), FlashAttention-3 등 최적화된 서빙 스택을 사용.

## 주요 결과

- IMO 2026(주요 완전 6문제 평가, high 예산 설정): FM-Pochi-32B 선정 출력에 대해 전문가 채점 21/42(문제 1, 4, 5에 대해 만점 7점씩 획득). Bronze 기준(16/42) 초과, Silver 기준(23/42) 미만.
- IMO 2025(역사적 평가): 동일 전문가에 의한 사후검토로 FM-Pochi-32B가 28/42(동일 전문가 기준으로 Silver 수준)로 검증됨(문제 1,2,4,5에 만점).
- 체크포인트 비교: FM-Pochi-32B-OPD(초기 OPD 체크포인트) 동일 high 탐색 구성에서 19/42로, FM-Pochi-32B와 차이는 Problem 5의 선택된 증명 유효성에서 기인함(본문과 Appendix G에 선택된 증명 대비·해설 수록).
- 최종답형 벤치마크(평균 다회응답 avg@8): AIME 2025: FM-Pochi-32B 85.42% (FM-Pochi-32B-OPD 88.75%, Olmo-3.1-32B-Think 76.25% 등), AIME 2026: 91.67%, HMMT Feb 2026: 73.86%. (Table 4에 여러 체크포인트·기준 표기)
- 성능 기여 분석: Olmo-3.1-32B-Think 직접 최종답 실험(pass@50) 대비 FM-Pochi-32B가 학습만으로 성능 증가(Olmo pass@50: 23/50 문제, FM-Pochi: 40/50) 보였으며, SFT-only 대안(약 30B 토큰 감독 학습)과 비교했을 때 IMO2026 점수는 동일(21/42)으로 학습 단계 중 어느 단계가 책임인지 단정하기 어렵다고 저자 명시.

## 한계

- 저자가 명시한 한계: FM-Pochi-32B의 IMO2026 점수(21/42)는 여러 폐쇄형 고성능 시스템보다 낮으며, 본 평가와 '공식 IMO 메달'은 동일하지 않음(평가는 전문가 판단 기반의 내부 평가임). 평가자는 프로젝트 기여자이며 공식 IMO 채점표(문제별 표준 마킹 스킴)는 사용할 수 없었음.
- 재현·평가 관련 제약(본문에서 확인되는 한계): (1) 평가는 랜덤성 있는 탐색·샘플링 기반이며 고예산 재실행은 부분적이고 더 높은 예산으로 수행되어 안정성·빈도(예: 21/42가 반복적으로 얼마나 자주 나오는지)에 대한 통계적 추정 불충분, (2) OPD 학습 말기에 불안정성(스텝 225 이후 gradient-norm 급증, 스텝 250 체크포인트에 불안정 징후)으로 추가 학습을 중단했고 그 원인·해결이 논문 내에 완전 해결되어 있지 않음, (3) 일부 체크포인트(예: FM-Pochi-32B-OPD의 P6에 대한 실행 로그)가 불완전하게 공개되어 전(全) 문제에 대한 완전한 추적이 제한적.
- 환경·의존성 한계: 모델 실행은 패치된 런타임(FlashAttention-3, attention-sink 패치 등)과 특정 서빙 설정에 의존하므로 원문에 기재된 대로 동일 환경을 구축하지 않으면 정확한 재현이 되지 않음.
- 통제된 비교 부족: 다른 모델들과의 비교는 예산·데코딩·컨텍스트 길이 등이 매치되지 않은 서술적 비교가 많아 완전한 인과적 귀인(어떤 요소가 성능 향상에 기여했는지)은 불충분함.

## 개발자 관점

- 완전 공개 재현성: 저자들은 가중치·중간체크포인트·학습데이터·추론 로그·선택된 증명·채점기록·컨테이너화된 추론환경을 공개했으므로 연구자가 내부 단계(체크포인트 선택·증명 선택·검증자 동작)를 재검증·확장하기에 유리하다.
- 필수 런타임·토크나이저 고려: 전체 어휘 증류를 위해 교사 토크나이저를 학생에 '이식'했고 attention-sink 패치 및 Fa3(FlashAttention-3) 지원이 필요하다. 따라서 재현을 위해서는 토크나이저 이식 절차와 패치된 런타임을 그대로 적용해야 한다.
- 학습·저장 비용 및 엔지니어링 복잡도: full-vocabulary OPD는 교사 logits/히든 상태 캐싱·압축(회전+int6 블록 양자화)을 요구하며, 131,072-token 궤적 하나가 원시 BF16로는 약 34GB에 상응한다고 명시됨—스토리지·IO·전용 복제본 담당 노드 설계 필요.
- 증명 탐색 하이퍼·예산 민감도: 탐색 파라미터(N,V,K,R,Bsat)를 논문 표(Table 3)대로 구성하면 단일 문제당 검증 호출 수가 최대 수만 건(High 설정: 최대 검증 호출 16,384)까지 올라가므로 실험 비용 산정·스케줄링이 중요함.
- 안전성·검증 파이프라인: 자동 verifier 점수(0/0.5/1)와 토너먼트(selector)로 후보를 고른 뒤 '전문가 인간 채점'으로 교차검증하는 파이프라인은 AI가 제시한 추론을 외부 전문가가 검증하도록 설계해야 실험 신뢰성이 올라감.

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(제공된 페이지 텍스트)을 바탕으로 작성되었음. 표·표제·절(섹션 3–6, 표 1–6, Appendix 인용 부분)에서 직접 확인 가능한 수치와 기술을 주로 사용했다. 다만 일부 세부 구현 수치(예: 전체 학습 비용, 정확한 GPU-시간, 일부 부속 Appendix의 세부 표)는 PDF 추출 범위에 따라 생략되었거나 요약되어 있어 본문에 명시된 정보만을 근거로 정리했고, 확인 불가능한 수치는 추정·추가하지 않았다.
