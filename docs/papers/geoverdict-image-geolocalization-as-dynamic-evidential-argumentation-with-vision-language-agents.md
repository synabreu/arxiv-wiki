# GeoVerdict: Image Geolocalization as Dynamic Evidential Argumentation with Vision-Language Agents

- **게시일:** 2026-12-17
- **arXiv:** [2612.26261v1](http://arxiv.org/abs/2612.26261v1) · [PDF](https://arxiv.org/pdf/2612.26261v1)
- **저자:** Hongling Pan, Ruoxuan Wang, Hao Tong, Yuhui Lin, Yuhang Zhao, Kaidong Wu, Xiang Jing, Ying Zhang
- **분야:** cs.MA, cs.CV
- **선정 점수:** 5.05
- **선정 이유:** 최근성 1.0, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.3, 개발자 관심 0.9, 학술 신호 0.8, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-17 목록으로 돌아가기](../daily/2026-12-17.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: A real reasoning trajectory of GeoVerdict. Direct prompting follows the Hunan-cuisine sign to Changsha, 909 km](../assets/papers/geoverdict-image-geolocalization-as-dynamic-evidential-argumentation-with-vision-language-agents/figure-1.jpg)

*Figure · 원문 PDF 3쪽 · Figure 1: A real reasoning trajectory of GeoVerdict. Direct prompting follows the Hunan-cuisine sign to Changsha, 909 km*

![Figure 1: Accuracy as a function of the geodesic distance threshold through the 2500 km evaluation threshold (piecewise-logarithmic axis)](../assets/papers/geoverdict-image-geolocalization-as-dynamic-evidential-argumentation-with-vision-language-agents/figure-2.jpg)

*Figure · 원문 PDF 10쪽 · Figure 1: Accuracy as a function of the geodesic distance threshold through the 2500 km evaluation threshold (piecewise-logarithmic axis)*

![Figure 2: Paired per-image analysis against direct prompting with the same Qwen backbone. (a) Geodesic errors on an equal-quarter piecewise-](../assets/papers/geoverdict-image-geolocalization-as-dynamic-evidential-argumentation-with-vision-language-agents/figure-3.jpg)

*Figure · 원문 PDF 11쪽 · Figure 2: Paired per-image analysis against direct prompting with the same Qwen backbone. (a) Geodesic errors on an equal-quarter piecewise-*

<!-- paper-visuals:end -->

## 한 문장 요약

GeoVerdict는 랜드마크가 없는 사진의 촬영지를 추론하기 위해 시각 단서와 위치 후보의 지지·반박 관계를 그래프로 관리하고, VLM 에이전트가 충돌을 해소하며 결론을 수정하는 학습 없는 프레임워크다.

## 해결하려는 문제

기존 VLM의 단일 추론은 작은 단서를 놓치거나 눈에 띄는 단서에 일찍 고정되어 상충 증거를 충분히 비교하지 못할 수 있다. 기존 검색·분류 방식과 자유 형식 에이전트 추론도 어떤 관찰이 어느 후보를 지지하거나 반박하는지 명시적으로 추적하고 이전 결정을 되돌리기 어렵다. 연구 질문은 작은 이미지 단서를 능동적으로 수집하고, 충돌 증거를 판정하며, 새로운 반증에 따라 계층적 위치 후보를 철회하는 과정이 위치 추정을 개선하는지다.

## 핵심 기여

- 이미지 위치 추정을 관찰과 후보 사이의 지지·반박·우선순위를 지속적으로 재평가하는 동적 증거 논증 문제로 정식화했다.
- 학습 없이 VLM 에이전트와 결정적 그래프 진단을 결합하는 뉴로심볼릭 프레임워크를 제안했다. 후보 상태와 계층적 결론을 그래프 갱신 때마다 재계산한다.
- 중국의 랜드마크 없는 사진 400장으로 구성된 GeoVerdict-Bench를 구축했다. 각 사진에는 상충하거나 오해를 유발하는 단서, GPS 좌표와 5단계 행정구역 라벨이 포함된다.
- 동일 백본 직접 질의, 위치 추정 전용 방법 및 구성요소 제거 실험을 통해 성능과 각 구성요소의 효과를 평가했다.

## 접근 방법

* 동일 백본 VLM에 네 역할을 부여한다.
* Scout는 이미지 영역을 확대해 단위 관찰을 추출하고, Locator는 위치 후보와 증거 연결을 생성하며, Critic은 충돌하는 관찰 또는 후보의 우선순위를 판단한다.
* Supervisor는 그래프 진단이 허용한 행동 중 다음 행동을 선택한다.
* 초기에는 전체 이미지로 국가·성급 후보를 제안하고 YOLO로 후보 영역을 찾아 기본 5개 영역을 확대한다.
* 이후 필요하면 특정 후보를 구분하는 영역을 다시 검사하고 웹·지도 검색을 수행한다.
* 인지 상태 그래프(CSG)는 관찰과 위치 가설을 노드로, 지지·반박·우선순위·계층 상속을 간선으로 기록한다.
* 결정적 엔진은 갱신마다 가설의 활성·약화·기각 상태를 계산하고, 우선순위 순환, 증거 충돌, 후보 동률, 하위 위치 구체화 필요를 순서대로 진단한다.
* 새 반증이 우세해지면 기존 상위 후보와 그 하위 경로를 다시 검토한다.
* 감사는 잘못되었거나 후보 구분력이 없는 간선을 비활성화한다.
* 미해결 문제가 없고 국가부터 특정 지점까지 6단계의 유일한 후보 연쇄가 형성된 경우에만 정식 판정을 반환하며, 증거 또는 라운드 예산이 부족하면 해당 상태를 표시한다.
* 이 보장은 기록된 주장에 대한 구조적 보장이지 사실성 보장이 아니다.
* 태스크별 학습은 없으며 기본 추론 예산은 이미지당 10라운드다.

## 주요 결과

- GeoVerdict-Bench는 중국 29개 성급 및 141개 지급 행정구역의 400장으로 구성된다. 모든 방법을 전체 이미지에 평가하고 정답 좌표로부터 1·25·200·750·2,500km 이내 비율을 측정했다.
- Qwen 백본에서 GeoVerdict의 Acc@1km는 5.75%(23/400)로 직접 질의 0.50%(2/400)의 11.5배였다. 최강 전용 비교 기준 GeoVista는 1.75%(7/400)였다. 표의 반올림 값은 각각 5.8%, 0.5%, 1.8%다.
- Qwen 기반 GeoVerdict의 Acc@25km와 Acc@200km는 36.5%, 61.8%였고, 직접 질의는 21.8%, 40.8%였다. 동일 이미지 비교에서 314/400장(78.5%)의 거리 오차가 줄었으며 중앙값 오차 비율은 직접 질의 대비 1.67배 개선됐다.
- Doubao 백본에서는 Acc@1km가 직접 질의 3.5%에서 GeoVerdict 9.8%로 올랐다. 별도 MAPBench-V2의 무작위 100장에서도 Qwen은 5%에서 22%, Doubao는 14%에서 30%로 올랐다.
- Qwen 제거 실험에서 Acc@1km는 전체 5.8% 대비 초기 영역 확대 제거 시 2.3%, 구조화 상태 제거 시 4.5%, 역추적 제거 시 2.0%, 외부 검색 제거 시 1.5%, 의미적 감사 제거 시 2.8%였다. 무작위 합법 행동 선택은 1.3%였다. 구조화 상태 제거 실험은 이슈 기반 스케줄링도 함께 바뀌므로 그래프 표현만의 순수 효과는 아니다.

## 한계

- 저자 명시: 이미지당 평균 토큰 사용량이 Qwen 133만 개, Doubao 166만 개로 높으며, 판정 품질은 백본의 시각 인식과 판단 능력에 제한된다.
- 저자 명시: 웹·지도 도구의 보존된 6,872개 기록에는 Tuxun 정답·토론 URL이 없었지만 제공자 결과 페이지는 보존하지 않아, 기록 수준을 넘어 검색 결과 오염이 없었다고 보장할 수 없다.
- 실험 범위: 주 벤치마크는 중국 사진 400장에 한정된다. 다른 분포의 전이 평가는 MAPBench-V2 100장으로, 세계 전역과 다양한 촬영 조건에 대한 일반화를 확정하기 어렵다.
- 실험에서 드러난 제약: Qwen 실행 400건 중 정식 판정은 68건이고 320건은 예산 제한으로 종료됐다. 1km 정확도도 5.75%이므로 개선이 곧 정밀 위치 추정의 높은 성공률을 뜻하지 않는다. 저자의 오류 분석에서 200km 초과 오류 153건 중 130건은 미해결 이슈가 남은 채 예산을 소진했다. 이는 주된 병목을 보여주지만 모든 실패 원인이 잘못된 증거 판정이 아니라고 입증하지는 않는다. 그래프의 구조적 보장도 에이전트가 생성한 관찰과 우선순위의 사실성을 보장하지 않는다. 표본 간선 600개 중 593개가 사실상 정확하다는 감사 결과 역시 전체 추론의 정확성을 뜻하지 않는다. 기본 영역 수 K=5는 같은 벤치마크에서 K=3, 5, 7을 비교해 선택했으므로 해당 수치에는 설정 선택의 영향이 있을 수 있다.

## 개발자 관점

- 재현 시 동일 백본의 직접 질의와 비교하고, 최대 10라운드, 초기 영역 5개, temperature 0, 호출당 최대 16,000 출력 토큰을 맞춘다. 검출기는 논문 부록의 YOLOv8n yolov8n.pt다.
- 구현에서는 관찰과 후보를 별도 노드로 두고 간선별 근거, 활성화 여부, 출처를 저장한다. 그래프 갱신 후 후보 상태와 우선순위 순환을 재계산하고, 상위 후보가 바뀌면 하위 후보를 재검토해야 한다.
- 결정적 진단과 행동 선택을 구분한다. Supervisor는 정해진 합법 행동 중 선택하며, 단순 무작위 선택은 성능을 크게 떨어뜨렸다. 의미적 감사도 별도로 구현하고 비용을 계측해야 한다.
- 배포 시 정식 판정, 증거 부족, 예산 소진을 구분해 반환하고, 좌표뿐 아니라 근거 그래프와 검색 출처를 제공한다. 정식 판정이라는 표시를 사실 검증이나 높은 위치 정확도의 보증으로 사용하지 않는다.
- 이미지당 백만 단위 토큰과 외부 검색 의존성을 고려해 호출량·지연·검색 비용을 측정하고, 정확도가 필요한 사례에 선택적으로 적용한다. 위치 추정은 사생활 침해나 추적에 악용될 수 있으므로 접근 권한, 이미지 및 검색 로그 보존, 민감 위치 노출을 통제한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트의 본문과 일부 부록·재현 설정을 근거로 했으며, 코드와 외부 검색 결과를 독립 실행하거나 검증하지 않았다. 본문은 초기 관찰이 후보 비의존적이라고 설명하지만, 부록의 실제 단계 인터페이스에는 일부 슬라이스 작업에 후보가 문맥으로 제공된다고 명시되어 있어 구현 시 입력 범위를 확인할 필요가 있다. 증명 원문과 제공되지 않은 PDF 부분은 독립적으로 확인하지 못했다.
