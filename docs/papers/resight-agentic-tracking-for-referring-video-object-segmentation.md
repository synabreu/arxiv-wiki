# ReSight: Agentic Tracking for Referring Video Object Segmentation

- **게시일:** 2026-12-16
- **arXiv:** [2612.25148v1](http://arxiv.org/abs/2612.25148v1) · [PDF](https://arxiv.org/pdf/2612.25148v1)
- **저자:** Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Seyedarmin Azizi
- **분야:** cs.CV, cs.AI
- **선정 점수:** 5.11
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.7, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-16 목록으로 돌아가기](../daily/2026-12-16.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. ReSight agentic loop. A model-agnostic multimodal agent reads causal visual evidence and written notes, chooses a tracking](../assets/papers/resight-agentic-tracking-for-referring-video-object-segmentation/figure-1.jpg)

*Figure · 원문 PDF 3쪽 · Figure 1. ReSight agentic loop. A model-agnostic multimodal agent reads causal visual evidence and written notes, chooses a tracking*

![Figure 2. Three recorded agent trajectories: (a) mask refinement, (b) target reselection, and (c) reacquisition after occlusion. Badges show](../assets/papers/resight-agentic-tracking-for-referring-video-object-segmentation/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2. Three recorded agent trajectories: (a) mask refinement, (b) target reselection, and (c) reacquisition after occlusion. Badges show*

![Figure 3. Five failure modes, with time progressing from left to right and original expressions. F denotes the frame index.](../assets/papers/resight-agentic-tracking-for-referring-video-object-segmentation/figure-3.jpg)

*Figure · 원문 PDF 7쪽 · Figure 3. Five failure modes, with time progressing from left to right and original expressions. F denotes the frame index.*

<!-- paper-visuals:end -->

## 한 문장 요약

ReSight는 자연어로 지정된 비디오 객체의 동일성을 순차적으로 유지하기 위해 멀티모달 언어 모델이 분할 추적기, 수정 가능한 메모리, 적응형 재검사 도구를 사용하는 학습 없는 에이전트 프레임워크다.

## 해결하려는 문제

기존 추적기는 가림, 퇴장과 재등장, 유사 객체 간 상호작용 중 그럴듯한 마스크로 잘못된 객체를 계속 추적할 수 있다. 전체 비디오의 증거를 미리 사용하는 에이전트 방식은 순차 입력 환경에 그대로 적용하기 어렵고, 고정 간격의 온라인 검사는 현재 예측 마스크나 이전 메모를 활용하지 않을 수 있다. 논문은 미래 프레임이나 정답 주석 없이 현재까지의 증거만으로 객체 선택을 재고하고 다음 검사 시점을 결정하면 추적 성능이 개선되는지 묻는다.

## 핵심 기여

- 멀티모달 에이전트, SAM 2.1 추적, 편집 가능한 텍스트 메모리를 결합한 태스크별 추가 학습 없는 순차 RVOS 프레임워크를 제안한다.
- 에이전트가 마스크를 확인하고 객체를 재선택하거나 부재로 표시하며 다음 검사 시점을 적응적으로 정하는 절차를 제안한다.
- ReasonVOS, MeViS, Long-RVOS 평가와 통제 실험을 통해 초기 선택 이후의 개입 및 검사 정책을 분석한다.

## 접근 방법

* 각 검사에서 에이전트는 원래 표현, 현재 RGB 프레임과 예측 마스크, 이전 검사 및 중간 프레임, 저장된 참조 크롭, 텍스트 메모리를 받는다.
* 객체별로 초기화, 마스크 수정, 재선택, 유지, 부재, 불확실 중 행동을 고르고 메모리와 다음 검사 인덱스를 반환한다.
* 공간 수정에는 객체당 양성·음성 점을 각각 최대 3개 사용하며, 점 수정 후 같은 프레임을 최대 한 번 더 검토할 수 있다.
* 검사 사이에는 SAM 2.1 Hiera Large가 매 프레임 마스크를 전파하고, 여러 대상의 출력은 합집합으로 결합한다.
* 메모리는 정체성 단서, 관찰, 방해 객체, 불확실성, 탐색 계획을 담는 전체 교체형 Markdown이다.
* 추론은 현재와 과거 관찰만 사용하며 이미 출력한 예측을 수정하지 않는다.
* 주요 벤치마크는 GPT-6 Luna API와 SAM 2.1을 사용하고, 별도 통제 실험은 로컬 Qwen3-VL-8B-Instruct를 사용한다.

## 주요 결과

- 주요 벤치마크에서 ReSight의 J&F는 ReasonVOS 79.6%, MeViS 88.1%, Long-RVOS 77.1%다. Long-RVOS의 시간 IoU는 80.5%, 시공간 IoU는 64.7%다.
- 동일한 Luna를 사용한 저자들의 온라인 CoT-RVS 재현 결과는 ReasonVOS 57.7%, MeViS 54.8% J&F다. 언어 모델은 같지만 도구와 호출 허용 조건은 다르다. 발표된 AgentRVOS 수치는 각각 75.5%, 73.1%다.
- Qwen 통제 실험에서 동일한 첫 프레임 결정을 전파만 한 경우 대비 이후 개입을 허용한 전체 루프는 ReasonVOS 91개 영상에서 31.0%에서 38.5%로 7.5%포인트 개선됐다. 대응 95% 신뢰구간은 [2.7, 12.7]이다. MeViS 50개 영상의 개선은 2.0%포인트이며 신뢰구간은 [−4.3, 8.5]다.
- 보충 실험에서 ReasonVOS 전체 458개 표현의 이후 개입 효과는 8.2%포인트이며 95% 신뢰구간은 [4.1, 12.4]다. 초기 마스크가 양호한 하위 집단에서는 평균 효과가 −5.9%포인트로, 개입이 항상 유익하지는 않았다.
- Long-RVOS의 호출 상한 없는 별도 부분집합에서 적응형 검사는 55.5% J&F와 영상당 평균 23.9회 호출을 기록했다. 매 프레임 검사는 48.6%, 328.9회였다. 호출 상한 8회와 32회의 다른 코호트에서는 적응형 검사가 고정 간격보다 우월하다고 확인되지 않았다.

## 한계

- 저자 지적: 이른 잘못된 선택, 유사 객체 간 정체성 혼동, 부재·재등장 판단 오류가 발생한다. 한 사례에서는 시간 IoU가 100%여도 잘못된 인물을 추적해 J&F가 47.0%에 그쳤다.
- 저자 지적: 메모리와 참조 크롭도 모델의 과거 예측이므로 오류를 독립적으로 검증하지 못한다. Long-RVOS에서 메모리의 평균 효과는 +3.1%포인트였지만 95% 신뢰구간 [−2.3, 8.5]은 0을 포함했으며, 같은 프레임 재검토의 효과도 불확실했다.
- 실험 범위상 제약: 주요 벤치마크 비교는 모델과 도구, 호출 조건이 서로 다른 발표 수치를 포함하므로 전체 성능 차이를 특정 구성요소의 효과로 해석할 수 없다.
- 실험 범위상 제약: 순차적으로 관찰하지만 전체 프레임 수를 미리 제공받으며, 이미 출력한 마스크는 소급 수정하지 못한다. 따라서 길이를 모르는 무한 스트림이나 오프라인 사후 보정 환경의 성능은 별도로 확인해야 한다.

## 개발자 관점

- 재현 시 벤치마크용 Luna 설정과 Qwen 통제 실험을 구분해야 한다. 공통 추적기는 SAM 2.1 Hiera Large, 내부 해상도 1024, float32이며 Qwen 실험은 greedy 디코딩을 사용한다.
- 구현 시 트랙 활성 상태와 마스크 비어 있음 여부를 구분하고, 행동·점 좌표·다음 검사 인덱스를 검증해야 한다. Luna 컨트롤러는 유효하지 않은 결정에서 실행을 중단하지만 Qwen 실험은 잘못된 편집을 걸러내는 별도 보호 로직을 사용한다.
- 배포 시 검사 간격에 최대 상한이나 자동 안전 검사가 없다는 점을 고려해야 한다. 잘못된 선택이 오래 지속되지 않도록 서비스 요구에 맞는 감시·복구 정책을 추가하고 그 성능 영향을 별도로 측정할 필요가 있다.
- 비용 평가에는 같은 프레임 재검토와 실패 요청을 포함한 실제 API 호출을 세야 한다. 호출 수 감소가 입력·출력 길이 차이 때문에 지연 시간이나 에너지 감소로 비례해서 이어진다고 가정해서는 안 된다.
- 안전성과 견고성을 위해 영상 속 텍스트는 명령이 아닌 장면 내용으로 취급하고, 원래 사용자 표현을 모델이 작성한 메모보다 우선해야 한다. 메모와 참조 크롭은 확정된 정체성이 아닌 오류 가능 증거로 다뤄야 한다.

**근거 범위:** 논문 PDF 본문 기반 분석이며 제공된 본문과 보충자료의 추출 텍스트를 사용했다. 그림은 추출된 설명과 수치로 확인했으며, 코드 실행이나 외부 벤치마크 결과의 독립 검증은 수행하지 않았다. 논문은 코드 공개를 출판 시점의 계획으로 명시한다.
