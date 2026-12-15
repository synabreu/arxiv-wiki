# Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents

- **게시일:** 2026-12-15
- **arXiv:** [2612.22791v1](http://arxiv.org/abs/2612.22791v1) · [PDF](https://arxiv.org/pdf/2612.22791v1)
- **저자:** Xiaojun Wu, Cehao Yang, Chengjin Xu, Jia Li, Jian Guo
- **분야:** cs.RO, cs.LG
- **선정 점수:** 4.46
- **선정 이유:** 최근성 0.9, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.4, 개발자 관심 0.2, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-15 목록으로 돌아가기](../daily/2026-12-15.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Overview of Bayesian-RUA. Conventional RUAs treat 3D perception outputs as exact point estimates](../assets/papers/bayesian-rua-posterior-guided-epistemic-control-across-robot-use-agents/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Overview of Bayesian-RUA. Conventional RUAs treat 3D perception outputs as exact point estimates*

![Figure 2: Bayesian-RUA Architecture. Top (Phase 1): Multi-view RGB-D frames feed a zero-step 1D inlier–](../assets/papers/bayesian-rua-posterior-guided-epistemic-control-across-robot-use-agents/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2: Bayesian-RUA Architecture. Top (Phase 1): Multi-view RGB-D frames feed a zero-step 1D inlier–*

![Figure 3: Three-Scale Progression on LIBERO-PRO (Fast-RUA 4B / 9B / 27B-RL). Grouped bars show 3-seed](../assets/papers/bayesian-rua-posterior-guided-epistemic-control-across-robot-use-agents/figure-3.jpg)

*Figure · 원문 PDF 9쪽 · Figure 3: Three-Scale Progression on LIBERO-PRO (Fast-RUA 4B / 9B / 27B-RL). Grouped bars show 3-seed*

<!-- paper-visuals:end -->

## 한 문장 요약

Bayesian-RUA는 RGB-D 오차와 반복 파지 실패에 취약한 로봇 사용 에이전트를 위해 사후분포 기반 보정·실패 진단·능동 관찰·파지 탐색 계층과 선택적 정책 후학습을 제안한다.

## 해결하려는 문제

기존 로봇 사용 에이전트는 깊이 역투영과 실행 결과를 정확한 점 추정치로 취급해 깊이 편향, 센서 잡음, 마스크 누락이 발생하면 잘못된 좌표로 빈 파지를 반복할 수 있다. 논문은 시뮬레이터 정답이나 에피소드 재시작 없이 불확실성을 추정·활용해 복구할 수 있는지, 그 제어 계층을 다른 에이전트에 이식하거나 정책에 내재화할 수 있는지를 다룬다.

## 핵심 기여

- 깊이 편향, 다섯 가지 물리적 실패 원인, 국소 파지 보상면을 에피소드 내 신념 상태로 표현하는 제어 구조를 제안했다.
- 추가 학습 없이 다중 시점 깊이 보정, 실패 모드 추적, 실패 조건부 능동 관찰, GP-UCB 파지 탐색과 재계획을 수행하는 Phase 1을 구성했다.
- 신념 요약인 [BayesState]와 역방향 KL 정규화, 반복 실패 힌지 손실을 결합한 선택적 LoRA 후학습 B-AWR을 제안했다.
- Fast-RUA의 세 모델 크기와 두 시뮬레이션 벤치마크를 평가하고, 동일한 Phase 1 핵심부를 PyRUA-Lean에 이식했다.
- 보정 오차, 진단 및 반복 실패 후회, 신념과 정책 간 격차를 분해하고, 명시된 가정 아래 보정 집중도와 반복 탈출 등에 관한 이론적 주장을 제시했다.

## 접근 방법

* Phase 1은 보정된 RGB-D 카메라와 실행 피드백을 얇은 어댑터로 연결한다.
* 첫 동작 전 두 시점의 기하·색상 일관성을 이용해 -8~+8cm 범위를 2mm 간격으로 탐색하고 이상치 혼합모형으로 깊이 편향을 추정한다.
* 이후 관측된 실패 증거로 정상·깊이 편향·가림·파지 오프셋·운동학적 차단의 확률을 갱신한다.
* 실패 조건이 충족되면 정보 이득과 비용을 비교해 손목 카메라 관찰이나 국소 GP-UCB 파지 탐색을 선택하고, 반복 실패 시 재계획을 요청한다.
* Phase 2는 도구 응답에 [BayesState]를 추가하고 성공 궤적의 advantage 가중 모방, 반복 실패에 대한 힌지 손실, 기준 정책과의 역방향 KL 정규화로 LoRA를 학습한다.
* 4B·9B는 9B의 Phase 1 궤적 133개, 27B-RL은 자체 궤적 142개를 사용하며 학습 시드와 평가 시드를 분리했다.

## 주요 결과

- Fast-RUA LIBERO-PRO의 27B-RL Hard-Drift 24쌍에서 성공률은 기준 45.8%, Phase 1 70.8%, Phase 2 79.2%였다. Phase 2는 기준 대비 9승 1패, p=0.0215였으며 평균 턴은 16.4에서 10.4로 줄었다. Clean 48쌍에서는 기준과 Phase 2 모두 70.8%, 0승 0패였다.
- 4B Hard-Drift 24쌍에서 성공률은 25.0%에서 Phase 1 66.7%, Phase 2 70.8%로 올랐다. Phase 2의 기준 대비 차이는 +45.8%p, 11승 0패, p=0.0010이었다. 4B Phase 2는 Clean에서 27B-RL 기준선과 같은 70.8%, 열화 조건 통합에서는 69.4%로 27B-RL 기준선의 58.3%보다 11.1%p 높았다.
- 9B에서는 개선이 일관되지 않았다. Noisy 성공률은 기준 58.3%에서 Phase 2 56.2%로 낮았고, 열화 조건 통합도 56.9%에서 59.7%로 증가했으나 p=0.8238이었다.
- Step-0 보정은 995개 Bayesian 에피소드 집계에서 약 37~45ms가 걸렸고 시뮬레이션 스텝을 소비하지 않았다. 벤치마크·조건별 평균 절대오차는 1.0~1.8mm였다.
- PyRUA-Lean의 108개 대응 실험 전체에서 성공률은 25.9%에서 35.2%로 올랐다. 이 중 3D 파지·배치 54쌍에서는 44.4%에서 64.8%로 증가했으며 17승 6패, p=0.0347이었다. 해당 결과는 추가 학습 없는 Phase 1 이식 결과다.

## 한계

- 저자 명시: 모든 실험은 센서 교란을 주입한 MuJoCo 시뮬레이션이며 실제 로봇, 양팔 및 다지 조작 검증이 없다. 제어 계층은 고주파 힘·촉각 제어를 대체하지 않는다.
- 저자 명시: RoboCasa에서는 이동 기반 도달성과 관절 물체 조작이 병목이었다. 전체 8개 과제의 성공률은 Clean에서 12.5%에서 8.3%로 낮아졌고 Hard-Drift에서는 양쪽 모두 8.3%였다.
- 저자 명시: Phase 2는 제한된 오프라인 궤적으로 학습했으며 신념 조건부 온라인 강화학습은 검증하지 않았다.
- 실험 범위상 제약: Noisy와 Hard-Drift는 깊이 편향, 잡음, 마스크 누락을 동시에 바꾸므로 주 결과만으로 개별 교란에 대한 기여를 분리하기 어렵다. Hard-Drift의 모델별 평가도 24쌍으로 작다. PyRUA의 유의한 +20.4%p는 전체가 아닌 3D 파지·배치 하위집합 결과다. 본문 그림 1의 4B Phase 1 Hard-Drift 수치 70.8%는 표 1의 66.7%와 다르다.

## 개발자 관점

- 먼저 보정된 다중 카메라 프레임, RGB-D 역투영 훅, 실행 결과와 자기수용성 피드백을 노출하는 어댑터를 구축한다. 카메라 간 충분한 시차와 공통 가시 영역이 없거나 편향이 탐색 범위를 벗어나면 보정 가정이 깨질 수 있다.
- 능동 관찰은 무조건 실행하지 말고 실패 증거와 남은 스텝 예산으로 제한한다. 9B 실험에서 선제적 탐침은 Clean 성공률을 8.3%p 낮췄다.
- 재현 시 동일 과제·초기 상태·시드·센서 교란을 짝지어 비교하고 학습·평가 시드를 분리한다. 성공률뿐 아니라 승패, 정확 McNemar 검정, 턴, 실제 경과 시간과 보정 오차를 함께 기록한다.
- Phase 1은 추가 학습이 없지만 카메라 처리와 어댑터 구현 비용이 있다. 선택적 Phase 2 실험은 16개의 96GB HBM 가속기 클러스터에서 수행됐으므로 소규모 하드웨어의 학습 비용은 별도 측정해야 한다.
- 실제 배포에서는 재계획 신호나 사후확률을 안전 보장으로 취급하지 않는다. 저자가 권고한 토크 제한, 작업공간 제한, 비상 정지를 별도로 적용하고 가정 밖의 센서 고장을 시험한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 1~23쪽 추출 텍스트를 사용했으며 코드 실행과 원본 로그는 독립적으로 검증하지 않았다. 논문은 1,992를 paired episodes라고 표현하지만 구성 수치는 1,992개 개별 에피소드로 합산되며, 보정 집계의 995개 Bayesian 에피소드와 정확히 대응하지 않는다. 이론적 보장은 논문의 명시적 가정 아래 저자가 주장한 것으로, 실제 환경에서의 무조건적 성능 보장은 아니다.
