# PLAMI: Efficient Robot Agents for Long-Horizon Manipulation

- **게시일:** 2026-12-14
- **arXiv:** [2612.19034v1](http://arxiv.org/abs/2612.19034v1) · [PDF](https://arxiv.org/pdf/2612.19034v1)
- **저자:** Sara Pieri, Paul Pacaud, Josef Sivic, Shizhe Chen, Cordelia Schmid
- **분야:** cs.RO, cs.AI, cs.CV
- **선정 점수:** 4.47
- **선정 이유:** 최근성 0.4, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.8, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-14 목록으로 돌아가기](../daily/2026-12-14.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. Overview of PLAMI. Our vision-language agent plans subtasks for a frozen VLA, monitors execution through structured reports](../assets/papers/plami-efficient-robot-agents-for-long-horizon-manipulation/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1. Overview of PLAMI. Our vision-language agent plans subtasks for a frozen VLA, monitors execution through structured reports*

![Figure 2. Agentic approaches to robotic manipulation. (a) The agent plans execution through predefined skills or motion planners. (b)](../assets/papers/plami-efficient-robot-agents-for-long-horizon-manipulation/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2. Agentic approaches to robotic manipulation. (a) The agent plans execution through predefined skills or motion planners. (b)*

![Figure 3. Example execution of PLAMI on a composite RoboCasa365 task. After the policy misplaces the strawberry and a retry fails,](../assets/papers/plami-efficient-robot-agents-for-long-horizon-manipulation/figure-3.jpg)

*Figure · 원문 PDF 4쪽 · Figure 3. Example execution of PLAMI on a composite RoboCasa365 task. After the policy misplaces the strawberry and a retry fails,*

<!-- paper-visuals:end -->

## 한 문장 요약

PLAMI는 장기 로봇 조작의 성공률과 추론 효율을 높이기 위해 고정된 VLA 정책에 작업을 위임하고, 에이전트가 실행을 감시하며 실패 시 선택적으로 직접 개입하는 폐루프 프레임워크이다.

## 해결하려는 문제

기존 VLA는 학습된 단일 조작에는 효율적이지만 낯선 기술 조합, 장기 계획, 실패 복구에 취약하다. 범용 에이전트는 계획과 적응에 강하지만 로봇을 직접 제어하면 추론 및 상호작용 비용이 크다. 두 방식을 결합하더라도 관찰이 너무 드물면 실패를 놓치고 너무 잦으면 비용이 증가하며, 일부 기존 시스템은 실제 로봇에서 사용할 수 없는 시뮬레이터 성공 신호에 의존한다. 논문의 연구 질문은 특권 정보 없이 고정된 VLA와 범용 에이전트를 조율해 성공률을 높이면서 추론 오버헤드를 줄이는 방법이다.

## 핵심 기여

- 계획, 감시, 개입을 통합하고 로봇이 접근 가능한 정보만 사용하는 장기 조작용 폐루프 프레임워크를 제안한다.
- 가변 실행 예산을 가진 VLA 호출, 구조화된 실행 보고서, 압축 시각 요약을 결합한 실행 인터페이스를 설계한다.
- 정책 재시도와 깊이 센서 기반 직접 제어를 결합해 실패 복구와 작업 완료를 지원한다.
- 두 시뮬레이션 벤치마크와 실제 UR5 실험 및 구성요소 제거 실험으로 학습된 동작과 에이전트 제어의 상보성을 검증한다.

## 접근 방법

* 에이전트는 자연어 지시, 다중 시점 RGB-D 관측, 로봇의 작업 공간·운동학·그리퍼 명세를 바탕으로 작업을 순서 있는 하위 작업으로 분해한다.
* 각 하위 작업의 지시와 단계 예산을 고정된 VLA에 전달하면 정책이 행동 청크를 생성하고, 예산 소진 또는 연속 청크에서 움직임이 감지되지 않을 때 제어권을 반환한다.
* 인터페이스는 실행 단계, 종료 조건, 규칙으로 식별한 그리퍼 이벤트, 로봇 상태를 보고하고, 시작·종료·이벤트·중간 프레임을 카메라별 행과 시간별 열로 배열한 시각 요약을 제공한다.
* 요약은 기본 8열이며 6~12열로 조절할 수 있다.
* 에이전트는 결과를 성공·진행 중·실패로 판단해 다음 작업으로 이동하거나 실행을 계속하거나 복구한다.
* 실패 시 정책을 최대 두 번 추가 재시도하고, 필요하면 보정된 깊이 영상에서 얻은 3D 좌표와 도달 가능성 확인을 이용해 엔드이펙터와 그리퍼를 직접 제어한다.
* 긴 실행 이력은 장면, 진행 상황, 실패 진단 중심으로 압축한다.
* 실행 중 성공 판정과 종료는 에이전트 관측에 의존하며 시뮬레이터 성공 신호는 평가에만 사용한다.
* 시뮬레이션에는 공개된 VLA 체크포인트를 사용했고, 실제 로봇의 π0.5는 네 작업의 원격 조작 시연으로 미세조정한 뒤 평가 중 고정했다.

## 주요 결과

- RoboCasa365: 50개 작업, 작업당 10회로 평가했다. 전체 성공률은 기반 Xiaomi-Robotics-1 단독 53.8%에서 PLAMI 71.4%로 높아졌다. 미학습 복합 작업은 23.1%에서 54.4%로 상승했다. 논문에 보고된 기존 최고 전체 결과인 Harness VLA는 57.2%였으나 특권 성공 신호와 사전 연습을 사용해 평가 조건이 다르다.
- RoboVoLo: 126개 작업, 작업당 3회 평가에서 π0.5 단독 12.6%, 동일한 정책과 에이전트 모델을 사용한 VoLoAgent 41.8%, PLAMI 55.6%를 기록했다.
- 실제 UR5: 5개 작업당 10회에서 정책 단독 성공률은 12.0%, PLAMI는 94.0%였다. 정책이 학습하지 않은 서랍 작업은 직접 제어로 80.0%를 달성했다. 성공한 47회 중 32회에 직접 개입이 포함됐다.
- RoboCasa365의 15개 작업 제거 실험에서 PLAMI는 성공률 80.0%, 에피소드당 에이전트 추론 비용 2.16달러였다. 동일한 전체 도구를 쓰는 에이전트 단독은 68.0%, 3.35달러였고, 기본 도구만 쓰는 에이전트는 63.3%, 7.75달러였다. 따라서 기본 도구 기준 성공률은 16.7%포인트 높고 비용은 약 3.6배 낮았다.
- 같은 제거 실험에서 직접 제어를 제거하면 성공률이 80.0%에서 52.0%, 시각 검증을 제거하면 74.7%, 구조화 피드백을 제거하면 77.3%로 감소했다. 반대로 시뮬레이터 성공 신호를 제공하고 해당 조건에서 종료하면 93.3%였다. 이는 일반 실행에서 완료 판정이 중요한 병목임을 보여준다.

## 한계

- 저자 명시: 에이전트 추론 지연과 비용이 실용화를 제약한다. 실제 로봇의 평균 실행 시간은 6.5분이며 그중 49%가 에이전트 추론이었다. 시간 집계에는 직접 제어 동작에 대한 운영자 승인 대기가 포함되지 않는다.
- 저자 명시: 부분 관측은 완료 판단을 불확실하게 하고, 깊이 측정 오차와 공간 정합 오류는 직접 제어의 정밀도를 떨어뜨린다. 물체가 도달 범위 밖으로 떨어지는 등 복구할 수 없는 상태도 존재한다.
- 저자 명시: 실제 로봇의 직접 제어 동작은 안전 점검과 별도로 사람의 승인을 요구하므로 완전 자율 배포를 입증하지 않는다.
- 실험 범위에서 확인되는 제약: 실제 실험은 로봇 한 대와 탁상 작업 5개, 작업당 10회에 한정되며 미학습 작업도 1개다. 다른 로봇과 환경으로의 일반화나 성공률의 통계적 불확실성은 이 결과만으로 확정하기 어렵다.

## 개발자 관점

- 재현 시 벤치마크별 정책과 에이전트, 작업 초기화, 단계 예산, 종료 조건을 맞추고 시뮬레이터 성공 신호를 실행 도구에 노출하지 않아야 한다. 특히 15개 작업의 제거 실험 수치를 50개 작업 전체 결과로 해석하면 안 된다.
- 구현 시 최종 이미지 한 장에만 의존하지 말고 종료 원인, 그리퍼 이벤트, 로봇 상태와 시간순 핵심 프레임을 함께 전달해야 한다. 불확실할 때는 이미 완료된 동작을 무작정 재실행하기보다 추가 관측으로 확인하는 설계가 유용하다.
- 직접 개입은 보정된 깊이 영상과 로봇 상태에서 목표 좌표를 얻고, 도달 가능성·접촉·관절 제한 피드백을 활용하도록 구성해야 한다. 깊이 기반 질의를 제거한 실험에서는 성공률이 80.0%에서 76.0%로 낮아졌다.
- 비용 평가에서는 에이전트 API 비용, 정책 실행, 로봇 동작 시간과 사람 승인 대기 시간을 분리해 측정해야 한다. 보고된 에이전트 비용은 API 정가 기준이며 전체 시스템 운영비와 동일하지 않다.
- 실물 배포에는 관절 위치·속도·가속도, 작업 공간, 충돌 제약을 검사하는 독립적인 안전 계층과 승인 절차가 필요하다. 실제 실험에서는 계획기가 안전 제약을 이유로 제안된 동작 18개를 거부했다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트의 본문 1~8쪽과 일부 부록을 근거로 수치와 설정을 확인했다. 추출본에는 중복과 일부 잘린 구간이 있어 제공되지 않은 부록의 세부 구현이나 추가 실험은 확인하지 못했다.
