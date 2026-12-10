# Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work

- **게시일:** 2026-12-10
- **arXiv:** [2612.15352v1](http://arxiv.org/abs/2612.15352v1) · [PDF](https://arxiv.org/pdf/2612.15352v1)
- **저자:** Jiaji Deng, Hao Chen, Yue Wu, Zhaoyang Liu, Bolin Ding
- **분야:** cs.RO, cs.AI
- **선정 점수:** 5.09
- **선정 이유:** 최근성 1.0, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.8, 개발자 관심 0.7, 학술 신호 0.6, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-10 목록으로 돌아가기](../daily/2026-12-10.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Overview of ROBOT DAILY EXAM and headline motors performance. Top & Middle: The six 3D](../assets/papers/robot-daily-exam-benchmarking-self-improving-robot-use-agents-in-daily-work/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Overview of ROBOT DAILY EXAM and headline motors performance. Top & Middle: The six 3D*

![Figure 2: Continuous workday and cross-day self-improvement in ROBOT DAILY EXAM. Left: Ten-workday](../assets/papers/robot-daily-exam-benchmarking-self-improving-robot-use-agents-in-daily-work/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2: Continuous workday and cross-day self-improvement in ROBOT DAILY EXAM. Left: Ten-workday*

![Figure 3: System architecture and user-simulator loop of ROBOT DAILY EXAM. The stateful user simulator](../assets/papers/robot-daily-exam-benchmarking-self-improving-robot-use-agents-in-daily-work/figure-3.jpg)

*Figure · 원문 PDF 6쪽 · Figure 3: System architecture and user-simulator loop of ROBOT DAILY EXAM. The stateful user simulator*

<!-- paper-visuals:end -->

## 한 문장 요약

연속된 10일간 실제 업무 환경을 시뮬레이션하고 상태 유지·대화 피드백·재사용 가능한 작업공간(노트·제어 코드)을 통해 로봇-사용 에이전트의 자체 개선 역량을 평가하는 다중작업·다일(10-day) 벤치마크(Robot Daily Exam, RDE)를 제안하고, 두 가지 제어 모드(motors, nav)와 격리된 물리 검증기를 통해 최첨단 MLLM들을 비교 분석했다.

## 해결하려는 문제

기존의 로보틱스·임베디드 벤치마크들은 대부분 단일 고립 과제 단위로 장기적 업무, 연속된 물리 상태 유지(reset-free state), 비정형 인간 상호작용, 그리고 교차일자(self-day) 자기개선 능력을 평가하지 못한다. 이에 따라 실제 가정·사무실·병원 등에서 배치된 로봇이 겪는 (1) 리셋 없는 물리 상태 누적, (2) 숨겨진 작업장 제약(대화로 점진 발견해야 하는 규칙/성질), (3) 연속 근무일간의 피드백을 코드·노트로 증류해 재사용하는 능력을 측정하는 평가체계가 필요하다는 문제의식에서 출발한다.

## 핵심 기여

- RDE: 6개 현실적 작업장(홈, 오피스, 병동, 도서관, 레스토랑, 슈퍼마켓)에서 하루 10개의 비동기 소작업을 10연속 근무일 동안 수행하게 하는 멀티-데이 벤치마크를 제안. 상태유지 사용자 시뮬레이터와 42개 숨겨진 문맥 항목을 포함하고, 66개 채점 유닛을 물리적 검증기로 채점하도록 설계했다.
- 두 가지 제어 모드 제공: 저수준 모터 제어(motors)와 고수준 네비게이션·포즈 제어(nav)를 통해 제어 추상화 수준이 성능에 미치는 영향을 평가하도록 구성함.
- 교차일자(self-improvement) 평가 메커니즘: 에이전트가 대화 피드백과 물리적 실패를 통해 NOTES.md 및 재사용 가능한 Python 제어 스크립트(skills/*.py)를 작업공간에 저장·개선하여 다음 날 성능에 반영하도록 설계함.
- 실험: 동일 Codex 하니스로 8개 최전선 MLLM을 비교(예: GPT-6.2 Astra, GPT-6.2 Sol 등), 교차일 메모리 보존 및 문맥 공개(ablation) 실험과 사용자 시뮬레이터 검증기 신뢰도 분석을 수행함.

## 접근 방법

* 구성요소 및 절차 요약: (1) 환경: 오픈소스 3D 자산(예: GRScenes, InteriorAgent 등)을 이용해 6개 작업장과 객체·사용자·스케줄을 구성.
* 각 작업장은 하루 3–5개 기간으로 나뉘며 매일 10개의 비동기 소작업이 스케줄됨.
* (2) 상태유지 사용자 시뮬레이터: 각 시뮬레이터 사용자는 개인 페르소나·기간별 스케줄·숨겨진 문맥·교차일 메모리를 보유하고, 물리적 개입(객체 이동, 경로)에 따라 부분관찰·상황적 피드백을 제공하되 검증과 점수화는 격리된 물리 검증기가 담당한다.
* 사용자 대화 응답은 기본적으로 DeepSeek V4.1 Flash로 렌더링된다.
* (3) 제어 모드: nav(맵-프레임 로컬라이즈, 장애물 회피 네비게이션, end-effector 포즈 제어(직선 IK) 제공)와 motors(휠 오도메트리, 원시 관절·기저 속도·그리퍼 명령으로 저수준 폐루프 제어) 두 가지.
* 관찰은 멀티뷰 RGB-D 및 음향 이벤트를 제공.
* (4) 작업공간 지속성: 하루 세션의 대화 이력은 초기화되나 에이전트가 만든 NOTES.md 및 skills/*.py 파일과 사용자 시뮬레이터의 기억은 날을 넘어 지속되어 교차일 학습을 가능하게 함.
* (5) 검증: MuJoCo 기반 물리 시뮬레이션에서 격리된 물리 검증기가 전 지구 상태로 66개 채점 유닛을 평가하여 공식 점수 산출.
* (6) 평가 프로토콜: 각 모델은 각 작업장당 10일(매일 동일 10개 소작업) 연속 실행.
* 추가 ablation: (i) workspace memory 유지 vs. 야간 리셋, (ii) 숨겨진 문맥(Hidden) vs 사전 공개(Disclosed).
* (7) 실험 하드웨어/하니스: 동일 Codex 하니스(기본 시스템 프롬프트, reasoning high), 센서·API는 Appendix C 표에 정의됨.

## 주요 결과

- motors(저수준) 모드 주요 순위: GPT-6.2 Astra 31.7%, GPT-6.2 Sol 31.5%로 선두를 형성; 나머지 6개 모델은 0.3%–6.6% 범위에 머뭄(표 3). 상위 5개 모델은 모두 Days 6–10에서 Days 1–5 대비 Late-period(∆6-10)에서 +1.9%–+6.1%의 교차일 개선을 보임.
- nav(고수준) 모드에서 점수 상승: GPT-6.2 Astra 44.1%, GPT-6.2 Sol 36.0% (표 3). 모드 간 비교에서 고수준 추상화가 전체 점수를 올리지만, 좁은 공간에선 저수준 모터 스크립트가 더 유리한 사례(예: Library, Office) 관찰.
- 교차일 메모리(ablation): Restaurant & Supermarket(nav)에서 workspace 유지(w/ memory)는 리셋(w/o memory) 대비 GPT-6.2 Astra 평균 +2.7% 향상, DeepSeek V4.1 Flash +13.2% 향상(그림 5).
- 문맥 공개(ablation): 초기 Day1에서는 Disclosed(사전 공개)가 유리(예: Astra Day1 +13.6%, DeepSeek +9.1%). 그러나 Days 6–10에서는 Hidden이 더 우수(예: Astra +9.1% 우위, DeepSeek +17.3% 우위), 이는 Hidden 설정이 상호작용 기반의 풍부한 작업공간 누적(파일 수 1.4–1.8×)을 유도했기 때문이라고 저자 분석.
- 사용자 시뮬레이터 검증기 신뢰도: 모델별 평균 순위는 사용자 시뮬레이터 판정과 물리 검증이 매우 높게 상관(r = 0.998, Spearman ρ = 0.976)이지만, 사용자 시뮬레이터는 개별 일차원에서 체계적으로 과대평가함(일별 평균 절대오차 MAE = 6.2%). 특히 고성능 모델(GPT-6.2 Astra/ Sol)은 평균 +11.8% 과대평가됨(그림 7). 저자 결론: 대화 기반 피드백은 학습 신호로 유용하나 공식 채점은 물리 검증기로 분리해야 함.」「실행 효율·비용(표 4): motors에서 물리적으로 완료된 소작업 수 Completed(600 예정 중): Astra 188, Sol 179; nav에서 Astra 269, Sol 214. Drop/Pick(모델의 그립 안정성): motors에서 Astra 0.239, Sol 0.253(낮을수록 안정). API 비용($/Day): motors Astra $24.95/day, Sol $9.79/day — 성능 대비 비용 면에서 Sol은 Astra에 근접한 성능을 더 낮은 비용으로 제공하며, DeepSeek V4.1 Flash는 최저 일일 비용과 최저 $/Completed를 기록하여 비용-성능 파레토 전선을 형성함.

## 한계

- 저자 명시 한계(논문 본문에서 직접 언급됨): (1) 하니스 설계 제약: 모든 모델을 비교하기 위해 일반목적 코딩 하니스(Codex 기본 시스템 프롬프트)를 사용했으며 장기 임베디드 작업에 최적화된 전용 하니스나 로컬 시각 메모리 구조는 실험에서 탐색되지 않음. (2) 시뮬레이션 기반 평가: 현재 결과는 MuJoCo 물리 시뮬레이션에 기반하고 있으며 실제 로봇 평가는 아직 포함되지 않음. (3) 안전·윤리 고려: 논문은 작업장 프라이버시·공간 규범·낙하·파손 통계를 점수화하여 안전성 진단을 장려하지만, 실환경 배포와 관련된 리스크는 별도 연구 필요성을 진술함.
- 추가로 본문에서 확인되는 제약(저자가 직접 명시하지 않았으나 본문에서 합리적으로 추론 가능한 점): (4) 사용자 시뮬레이터 편향 가능성: 사용자 응답을 DeepSeek V4.1 Flash로 렌더링하고 있어 상호작용 신호가 특정 LLM 스타일에 영향을 받을 수 있음(저자도 시뮬레이터가 과대평가한다고 보고). (5) 단일 기본 로봇 플랫폼 기반 평가: 주평가 로봇은 Galaxea R1 Pro이나 하니스는 다른 플랫폼도 지원한다고 명시했으나, 주요 결과는 한 주체·시뮬레이션 설정에 의존함. (6) 모델·하이퍼파라미터 범위: 8개 MLLM을 비교했으나 프롬프트 튜닝·하니스 최적화 없이 실험을 고정하여, 실사용 튜닝에 따른 성능 변화를 반영하지 않음.

## 개발자 관점

- 지속 가능한 작업공간(workspace) 아티팩트(NOTES.md, skills/*.py)를 설계·보존하면 약한 모델일수록 교차일 개선 효과가 크므로 배포 시 코드·노트 지속성을 필수로 고려하라(예: 약한 모델 DeepSeek에서 +13.2% 이득 관찰).
- 대화 기반 피드백은 학습 신호로 활용하되 공식 채점자는 물리적 검증기(ground-truth state)로 분리하라. 사용자 시뮬레이터는 과대평가 경향이 있어 배포 전 물리 검증 필수.
- 제어 인터페이스 설계는 매우 중요: nav(추상화 제공)는 초기 성능을 끌어올리지만 좁은 공간·정밀 조작에서는 맞춤형 저수준 모터 스크립트가 더 유리할 수 있으므로 하니스는 두 모드를 모두 지원해야 함.
- 비용-성능의 실무적 고려: 상위 모델(Astra)은 최고 성능을 주지만 비용이 높음. Sol은 유사 성능을 절반 미만 비용으로 제공해 운영비 최적화에 유리함. 비용 단위를 같이 기록하고 $/Completed 같은 지표를 운영 의사결정에 도입하라.
- 안전·운영 진단 지표(낙하·파손, Drop/Pick, 사용자 불만 로그)를 자동 수집·대시보드화하고, 작업장별 숨겨진 문맥(개인 선호·시간 루틴·물리 성질 등)을 점진적 탐색을 통해 안전하게 확보하도록 설계하라.

**근거 범위:** 이 분석은 사용자에게 제공된 논문 PDF 본문(페이지 1–19 및 부록 A–C 포함)의 텍스트를 근거로 작성했습니다. 수치·비교·실험 조건 등은 본문 표(예: 표 2–4, 표 6–8), 그림(그림 1–8) 및 결과 절(섹션 5–6)의 직접 서술을 인용했습니다. PDF 추출 과정에서 표기·문장 일부가 축약되었을 가능성은 있으나, 본문에 명시된 수치와 저자 설명을 그대로 반영했습니다.
