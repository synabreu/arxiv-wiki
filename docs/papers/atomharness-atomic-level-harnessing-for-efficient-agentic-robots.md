# AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots

- **게시일:** 2026-12-15
- **arXiv:** [2612.22959v1](http://arxiv.org/abs/2612.22959v1) · [PDF](https://arxiv.org/pdf/2612.22959v1)
- **저자:** Wenrui Bao, Anh Dao, Chetan Choudhary, Huanrui Yang, Di Wu, Yuzhang Shang
- **분야:** cs.RO, cs.AI, cs.CL
- **선정 점수:** 4.94
- **선정 이유:** 최근성 0.9, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.7, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-15 목록으로 돌아가기](../daily/2026-12-15.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: ATOMHARNESS keeps the robustness of agentic robots at a fraction of their LLM cost. Left: on a](../assets/papers/atomharness-atomic-level-harnessing-for-efficient-agentic-robots/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: ATOMHARNESS keeps the robustness of agentic robots at a fraction of their LLM cost. Left: on a*

![Figure 2: Overview of ATOMHARNESS. Scan: perception turns the scene into instances with measured geometry,](../assets/papers/atomharness-atomic-level-harnessing-for-efficient-agentic-robots/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2: Overview of ATOMHARNESS. Scan: perception turns the scene into instances with measured geometry,*

![Figure 3: Episodes that the VLA alone fails and ATOMHARNESS solves. The border color of a frame shows who](../assets/papers/atomharness-atomic-level-harnessing-for-efficient-agentic-robots/figure-3.jpg)

*Figure · 원문 PDF 8쪽 · Figure 3: Episodes that the VLA alone fails and ATOMHARNESS solves. The border color of a frame shows who*

<!-- paper-visuals:end -->

## 한 문장 요약

AtomHarness는 로봇 조작을 효과를 검증할 수 있는 원자 행동으로 분해하고, 기하학적 제어기와 고정 VLA가 실행하도록 하며 LLM은 계획과 실패 복구에 주로 사용해 에이전트 로봇의 비용을 줄인다.

## 해결하려는 문제

기존 에이전트 로봇은 장면 변화에 대응하기 위해 매 단계 LLM으로 다음 프리미티브와 인자를 선택하므로 호출 비용과 지연이 크며, 일부 방법은 같은 작업의 이전 실행에서 구축한 메모리에도 의존한다. 이 논문은 개별 행동의 목표가 정해진 뒤에도 매 단계 LLM 추론이 필요한지, 그리고 정밀한 자유공간 이동과 접촉 조작을 서로 다른 실행기에 맡겨 강건성을 유지할 수 있는지를 묻는다.

## 핵심 기여

- 조작 작업을 종료 시 물리적 효과를 확인할 수 있는 짧은 원자 행동으로 분해하고, 작업 수준 추론과 저수준 실행을 분리한다.
- LLM 목표 계획, 기하학적 스크립트와 고정 VLA의 행동별 실행, 경계 검증, 실패 시 LLM 에이전트 복구를 결합한 하네스를 제안한다.
- 행동별 비교를 통해 스크립트와 VLA의 접촉 조작 성능이 다름을 보이고, 재시도와 대체 실행을 포함한 핸드오버의 효과를 분석한다.
- 작업별 메모리나 VLA 미세조정 없이 두 시뮬레이션 벤치마크에서 고정 VLA의 성공률을 높이고 LLM 사용량을 비교한다.

## 접근 방법

* 시스템은 스캔·계획·실행·복구의 네 단계로 동작한다.
* 스캔에서는 RGB-D, 카메라 모델과 로봇 상태를 사용하고, 깊이 기반 후보와 SAM 3 마스크로 객체별 ID·3차원 위치·크기를 만든다.
* 계획 LLM은 명령과 ID가 표시된 이미지·객체 크롭·측정표를 받아 좌표나 코드가 없는 목표 술어를 출력한다.
* 고정 규칙이 술어를 이동·정렬·파지·운반·놓기 등의 원자 행동으로 확장하며, 기하학적 계산으로 팔과 경로 등을 정한다.
* LIBERO-PRO에서는 자유공간 이동 등을 스크립트가, 접촉 행동을 주로 VLA가 실행한다.
* 각 행동의 위치 오차, 그리퍼 폭, 물체 상승 또는 지각된 목표 효과를 검사하고, VLA 실패 시 한 번 재시도한 후 가능한 경우 스크립트로 대체한다.
* 선택지가 소진되면 LLM 에이전트가 이미지와 실패 이력을 보고 도구로 복구하며, 반환된 목표 상태도 검증한다.
* RoboTwin 2.0에서는 해당 체크포인트가 원자 수준 명령을 잘 따르지 않아 원자 행동을 스크립트로 실행하고, 처리할 수 없는 작업 등은 VLA에 전체 작업으로 넘긴다.
* VLA는 두 벤치마크 모두 공개 π0.5 체크포인트를 고정한 채 사용한다.

## 주요 결과

- LIBERO-PRO의 80개 작업, 800개 에피소드에서 AtomHarness는 92.0%, 동일한 고정 VLA 단독 실행은 44.0%로 48.0%p 차이였다. 기존 보고된 Harness VLA의 성공률은 92.6%였다.
- RoboTwin 2.0의 도메인 무작위화 설정, 50개 작업과 500개 장면에서 AtomHarness는 62.6%, 동일 VLA 단독 실행은 46.8%로 15.8%p 차이였다. 기존 보고된 Harness VLA는 58.4%였고 ORA는 69.2%였다.
- LIBERO-PRO에서 AtomHarness의 에피소드당 평균 LLM 사용량은 3.4회, 입력 토큰 27.1k개였다. 다른 LLM을 사용한 Harness VLA 재실행의 24.2회, 2.2M개 대비 각각 약 7.1배, 81배 적었다. 동일 LLM을 사용한 Long·위치 교란 부분 비교에서는 9.2회와 76k개 대 29.8회와 2.7M개였다.
- LIBERO-PRO에서 에이전트를 제거하면 성공률이 92.0%에서 86.1%로, VLA까지 제거하면 83.1%로 낮아졌다. RoboTwin 2.0에서는 각각 62.6%, 62.0%, 33.4%였다.
- 별도의 160개 LIBERO-PRO 에피소드에서 전체 시스템의 성공률은 94.4%, 원자 행동 종료 검사를 제거한 변형은 88.8%였다. 검사 제거 시 환경 스텝도 17% 증가했다. 별도 접촉 행동 분석에서 서랍 당기기 첫 시도 통과율은 VLA 8/18, 스크립트 0/28이었다.

## 한계

- 저자 명시: 전체 작업으로 학습된 VLA는 원자 행동을 안정적으로 따르지 못한다. LIBERO-PRO에서는 재시도나 스크립트 대체가 자주 필요하며, RoboTwin 2.0에서는 VLA에 전체 작업만 맡겼다.
- 실험 범위상 제약: 평가는 두 시뮬레이션 벤치마크에 한정되며, 제공된 본문에는 실제 로봇의 안전성이나 성공률 검증이 없다.
- 실험 범위상 제약: 목표 술어와 스크립트가 표현할 수 있는 작업에 적용 범위가 제한된다. RoboTwin 2.0에서는 스크립트가 없는 목표 유형이나 술어 밖의 목표를 포함해 일부 장면을 VLA에 넘겼다.
- 비교 해석상 제약: LIBERO-PRO에서 하네스 구성과 VLA 단독 구성의 스텝 예산이 다르다. 또한 대표적인 7.1배·81배 비용 비교는 다른 LLM을 사용한 Harness VLA 재실행에 대한 것이므로, 성공률과 비용의 차이를 아키텍처만의 효과로 단정하기 어렵다.

## 개발자 관점

- 재현 시 LIBERO-PRO는 800개 에피소드, RoboTwin 2.0은 500개 장면으로 평가하고, 벤치마크별 공개 π0.5 체크포인트와 목표 술어·스텝 예산을 구분해야 한다. LIBERO-PRO의 허용 오차 상자는 학습 시연의 오프라인 통계에서 얻었다.
- 구현 시 LLM 출력은 객체 ID 기반 술어 스키마로 제한하고, 이동 목표와 행동 순서는 기하학 및 고정 규칙으로 계산하는 방식이 모델 호출과 자유도를 줄이는 데 도움이 된다.
- 핸드오버에는 독립적인 효과 검사를 두고 실패 시 재시도·대체 실행·복구 순서를 명시해야 한다. 체크포인트가 원자 명령을 따르는지와 스크립트 이후 상태에서 성능이 저하되는지도 별도로 시험해야 한다.
- 배포 비용은 LLM 토큰만이 아니라 스캔, 모션 계획과 복구까지 포함해 측정해야 한다. LIBERO-PRO에서 전체 에피소드는 평균 82초, 그중 LLM은 22.3초였고, VLA 단독의 중앙값은 15초였다.
- 실제 로봇에 적용할 때는 논문의 상태 검증만을 안전 보장으로 취급하지 말고 충돌 방지, 힘 제한, 비상 정지와 복구 동작의 안전성을 별도로 검증해야 한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트의 본문과 부록을 사용했으며 원본 PDF의 그림 세부사항이나 외부 코드·인용 논문은 별도로 검증하지 않았다. LIBERO-PRO의 π0.5 단독 성공률은 표 1에 50.0%, 저자 자체 구성요소 비교에는 44.0%로 제시되어 있어, 개선 폭에는 동일 에피소드에서 비교한 후자의 수치를 사용했다.
