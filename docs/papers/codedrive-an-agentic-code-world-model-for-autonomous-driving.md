# CodeDrive: An Agentic Code World Model for Autonomous Driving

- **게시일:** 2026-12-31
- **arXiv:** [2612.48247v1](http://arxiv.org/abs/2612.48247v1) · [PDF](https://arxiv.org/pdf/2612.48247v1)
- **저자:** Zengmao Wang, Wei Gao, Shuhan Sheng, Kaicheng Zhang, Run Wang, Qian Zhang, Guoli Wang
- **분야:** cs.CV, cs.AI
- **선정 점수:** 5.72
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.2, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.1

[← 2026-12-31 목록으로 돌아가기](../daily/2026-12-31.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: CodeDrive generates editable videos from driving logs. The 3D proxy encodes object geometry, appearance](../assets/papers/codedrive-an-agentic-code-world-model-for-autonomous-driving/figure-1.jpg)

*Figure · 원문 PDF 4쪽 · Figure 1: CodeDrive generates editable videos from driving logs. The 3D proxy encodes object geometry, appearance*

![Figure 2: Examples from the compact library of low-polygon parametric 3D assets. The top row shows common vehicle](../assets/papers/codedrive-an-agentic-code-world-model-for-autonomous-driving/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2: Examples from the compact library of low-polygon parametric 3D assets. The top row shows common vehicle*

![Figure 3: Multi-view layout optimization. The top row shows the bird’s-eye layout and two camera frusta. Solid blue](../assets/papers/codedrive-an-agentic-code-world-model-for-autonomous-driving/figure-3.jpg)

*Figure · 원문 PDF 7쪽 · Figure 3: Multi-view layout optimization. The top row shows the bird’s-eye layout and two camera frusta. Solid blue*

<!-- paper-visuals:end -->

## 한 문장 요약

CodeDrive는 실제 주행 기록을 편집 가능한 실행형 3D 장면 코드로 재구성하고, 기하학적 피드백과 생성형 렌더러를 결합해 시점·차량 움직임을 바꾼 반사실적 주행 영상을 생성한다.

## 해결하려는 문제

기존 생성형 주행 월드 모델은 영상 품질이 높아도 객체 정체성과 가림 관계를 유지하는 명시적 3D 상태가 부족해 시점 변경이나 개별 객체 편집을 일관되게 제어하기 어렵다. 반면 기존 3D 시뮬레이터는 편집이 정확하지만 사실적인 장면 제작 비용이 높고, NeRF·3D Gaussian Splatting 기반 재구성은 기하와 외관이 결합되어 의미 단위 편집이 어렵다. 논문은 실제 주행 기록에서 저비용으로 편집 가능한 장면을 복원하고, 그 구조를 유지하면서 사실적인 반사실 영상을 만들 수 있는지 탐구한다.

## 핵심 기여

- 객체의 위치·크기·모션을 실행형 장면 코드로 표현하고 외관 합성을 생성형 렌더러에 맡기는 Real-to-Code-to-Real 파이프라인을 제안한다.
- 다중 시점 투영 잔차로 추가 관찰 시점을 선택하고, MLLM의 2D 의미 관찰과 물리 제약 기반 기하 솔버를 결합해 정적 객체 배치를 최적화한다.
- 장면 코드에서 객체 속성·궤적·카메라를 개별 또는 조합 편집하고, 재학습 없이 편집된 프록시 영상을 조건으로 반사실 영상을 생성한다.
- 재구성 정확도와 토큰 사용량, 프록시 조건의 효과, 영상 품질 및 반사실적 시점·자차 궤적 제어를 비교 평가한다.

## 접근 방법

* 입력은 실제 주행 영상과 카메라 보정·포즈, HD 지도, 도로 이용자 궤적이다.
* 차량·건물·나무·도로 등의 저다각형 파라미터 자산을 사용하며, 주석이 있는 도로와 동적 객체는 기록에서 초기화한다.
* MLLM은 정적 객체의 종류·대략적 배치·2D 관찰 영역을 추출하고, 솔버는 깊이 추정과 카메라 기하를 이용해 초기 3D 배치를 만든다.
* 이후 객체별 프레임 간 대응 대신 클래스별 2D 박스 합집합의 다중 시점 IoU를 최적화한다.
* 솔버는 물리 제약 아래 위치·크기 후보를 이산 탐색하고, 투영 잔차가 큰 구간에서 추가 관찰을 수집하며, 누락 객체를 추가한 뒤 소프트 박스 커버리지 손실로 연속 미세 조정한다.
* 최종 장면 코드를 Blender에서 프레임별 프록시 영상으로 렌더링한다.
* 생성형 렌더러는 프록시 영상, 실제 첫 프레임, 텍스트를 조건으로 flow matching 학습을 수행한다.
* 구현은 MiniMax-H3 백본을 고정하고 SolarRenderer의 공개 제어 가중치로 초기화한 rank-384 LoRA를 학습한다.
* 추론에서는 장면 또는 카메라를 편집하고 다시 렌더링한 프록시로 같은 생성 모델을 조건화한다.

## 주요 결과

- 재구성: nuScenes와 Waymo 검증 세트에서 각각 48개 클립을 평가했다. DeepSeek의 동일 초기 배치와 동일 관찰 시점을 사용한 2회 직접 편집 대비 전체 방법의 mBoxIoU는 nuScenes에서 50.65%에서 58.08%로, Waymo에서 46.21%에서 54.76%로 높았다. 클립당 누적 토큰은 각각 142.12K에서 77.97K, 143.77K에서 77.41K로 줄었다. 이 수치는 재시도를 포함한다.
- 구조 조건: nuScenes 검증 150개 장면에서 HD 지도 대신 RGB 프록시를 사용하자 FVD-16이 104.037에서 90.259로 13.2% 낮아졌고, 카메라 ATE는 0.190m에서 0.168m로 감소했다.
- 배치 최적화: 렌더러를 고정한 48개 nuScenes 클립 실험에서 초기 배치 대비 전체 재구성의 생성 영상 mBoxIoU가 62.00%에서 62.88%로 0.88%p 높았다. 이 실험의 렌더러는 nuScenes와 nuPlan으로 공동 학습됐다.
- 표준 영상 생성: nuScenes만으로 미세 조정한 CodeDrive의 FVD-16은 6초 평가에서 69.538, 10초 평가에서 58.842였다. HorizonDrive는 각각 96.033과 98.818이었다. 10초 공통 시점의 ATE는 CodeDrive 0.224m, HorizonDrive 0.333m였다.
- 반사실 제어: nuScenes와 nuPlan으로 공동 미세 조정한 모델의 48개 자차 차선 변경 실험에서 ATE는 0.273m로 HorizonDrive의 0.522m보다 47.7% 낮았다. 카메라 상승 실험의 ATE는 150개 장면에서 0.290m였고, 스케일 보정 기준을 만족한 78개 장면의 상승량 오차는 0.556m였다.

## 한계

- 저자 명시: 클래스별 2D 박스 합집합은 3D 배치를 유일하게 결정하지 못하고, 건물 외관·나무 종류·차량 색상의 충실도도 평가하지 못한다. 야간이나 역광에서 기준 탐지기의 누락도 점수에 영향을 준다.
- 저자 명시: 국소 평지 가정은 복잡한 경사에서 체계적 오차를 유발할 수 있으며, 충돌 검사는 근사 기하와 주석된 궤적에 한정된다. 객체 단위 편집의 시간적 일관성은 향후 평가 과제로 남았다.
- 실험 범위: 정적 객체 재구성의 정량 평가는 건물과 나무에 집중하며, 반사실적 차량 끼어들기는 예시 영상으로 제시된다. 따라서 모든 객체 편집이나 상호작용의 정확도가 정량적으로 입증된 것은 아니다.
- 실험 범위: 직접 편집 비교는 관찰 시점을 동일하게 고정하므로 능동적 프레임 선택만의 기여를 분리하지 못한다. 토큰 수에는 로컬 기하 계산 비용이 포함되지 않는다. 비디오 기준선 간 평가 시작 시점과 학습 데이터도 완전히 같지는 않다.

## 개발자 관점

- 재현 시 실험별 학습 데이터를 구분해야 한다. 표준 영상 생성 비교는 nuScenes 단독 학습이고, 배치 품질과 반사실 제어 실험에는 nuScenes·nuPlan 공동 학습 렌더러가 사용됐다.
- 구현에는 카메라 보정·포즈, HD 지도, 도로 이용자 궤적과 프레임 정렬 데이터가 필요하다. 일반적인 단일 영상만으로 동일 성능이 보장되는 파이프라인은 아니다.
- 본 논문의 주요 설정은 832×480, 12Hz, 124프레임 클립, 추론 30스텝이며, AdamW 학습률은 2×10^-5다. 코드·가중치·데이터는 공개 예정이라고 명시되어 있으므로 실제 배포 가능 여부는 별도 확인해야 한다.
- MLLM에 반복적으로 3D 값을 직접 수정하게 하기보다 2D 관찰을 수집하고 기하 솔버에서 재사용하면 토큰을 줄일 수 있다. 다만 전체 비용 판단에는 로컬 계산 시간, GPU 사용량, 지연시간을 추가 측정해야 한다.
- 프록시 편집 결과가 생성 영상에 얼마나 반영되는지 별도 검증하고, 충돌 검사와 생성 영상의 안전성을 구분해야 한다. 논문의 프록시 물리 제약이나 영상 지표만으로 폐루프 주행 안전성을 보증할 수 없다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 1~18쪽 추출 텍스트의 본문과 부록을 근거로 했다. 수치와 설정은 텍스트에서 확인했지만, 그림의 실제 시각적 품질이나 외부 코드·가중치의 공개 상태는 확인하지 못했다.
