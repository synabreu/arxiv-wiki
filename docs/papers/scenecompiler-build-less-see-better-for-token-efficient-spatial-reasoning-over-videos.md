# SceneCompiler: Build Less, See Better for Token-Efficient Spatial Reasoning over Videos

- **게시일:** 2026-12-17
- **arXiv:** [2612.26210v1](http://arxiv.org/abs/2612.26210v1) · [PDF](https://arxiv.org/pdf/2612.26210v1)
- **저자:** Yiming Zhang, Yixiang Hu, Peijun Dong, Shaofeng Zhang, Yuan Liu, Hongjie Zhang, Xue Yang, Zhihang Zhong
- **분야:** cs.CV
- **선정 점수:** 5.53
- **선정 이유:** 최근성 1.0, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.2, 개발자 관심 0.5, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.5

[← 2026-12-17 목록으로 돌아가기](../daily/2026-12-17.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. SceneCompiler resolves relative direction from scattered video observations. For ReVSI case 5728, the question asks](../assets/papers/scenecompiler-build-less-see-better-for-token-efficient-spatial-reasoning-over-videos/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1. SceneCompiler resolves relative direction from scattered video observations. For ReVSI case 5728, the question asks*

![Figure 2. Overview of SceneCompiler. (a) Question-guided sampling and cross-peak grouping consolidate repeated observations into](../assets/papers/scenecompiler-build-less-see-better-for-token-efficient-spatial-reasoning-over-videos/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2. Overview of SceneCompiler. (a) Question-guided sampling and cross-peak grouping consolidate repeated observations into*

![Figure 4. ReVSI score versus token cost per question, with a loga-](../assets/papers/scenecompiler-build-less-see-better-for-token-efficient-spatial-reasoning-over-videos/figure-3.jpg)

*Figure · 원문 PDF 8쪽 · Figure 4. ReVSI score versus token cost per question, with a loga-*

<!-- paper-visuals:end -->

## 한 문장 요약

SceneCompiler는 단안 영상의 공간 질문에 필요한 프레임만 선택해 간략한 3D 장면으로 구성하고, 질문에 적합한 시점으로 렌더링해 VLM의 추론 정확도를 높이면서 토큰 비용을 줄이는 학습 없는 프레임워크다.

## 해결하려는 문제

영상 속 관련 객체는 서로 다른 시점과 카메라 위치에서 나타나므로 공통 3D 좌표계에서 관계를 복원해야 한다. 영상을 촘촘하게 입력하면 중복 프레임으로 토큰 비용이 커지고, 드물게 샘플링하면 핵심 관측이나 시점 간 연결 정보가 빠질 수 있다. 또한 원본 영상의 카메라 궤적만으로는 필요한 관점을 볼 수 없다. 논문은 질문에 필요한 장면만 구성하고 적절한 시점에서 제시하면 정확도와 비용을 동시에 개선할 수 있는지 탐구한다.

## 핵심 기여

- 질문에 등장하는 객체의 검출·추적 결과를 이용해 관측이 잘 보이는 프레임과 주변 프레임을 선택한다.
- 카메라 자세와 객체 관측을 활용해 질문 관련 객체를 공통 좌표계의 실행 가능한 3D 장면으로 구성하고, 질문에 적합한 시점을 선택한다.
- 별도 과제 학습 없이 세 VLM 백본과 두 벤치마크에서 직접 영상 질의응답보다 높은 점수를 얻고, 최고 성능 직접 비교 설정보다 낮은 가중 토큰 비용을 보고한다.

## 접근 방법

* 추론 시 질문 템플릿과 정규식으로 객체 범주와 공간적 역할을 추출한다.
* 2 FPS 후보 프레임에 MM-Grounding-DINO 검출과 Farnebäck 광학 흐름을 적용하고, 같은 범주의 박스를 흐름 예측과 IoU로 연결해 트랙별 최고 신뢰도 관측을 선택한다.
* 재방문한 객체는 DINOv2 외형 특징과 LingBot-MAP의 카메라 자세·희소 3D 표면을 결합해 묶고, VLM으로 범주를 검증한다.
* 재구성 VLM은 선택 영상, 검출 박스, 자세, 표면 앵커를 받아 객체 위치·방향·단순 형상과 관측된 바닥·벽을 JSON으로 기술한다.
* 고정 컴파일러는 이를 검증해 Blender 장면으로 만든다.
* 위쪽 및 비스듬한 후보 시점을 렌더링하고 대상 객체의 최소 가시성, 평균 가시성, 시점 다양성을 기준으로 순위를 매긴다.
* 답변 VLM에는 우선 최상위 뷰를 제공하고 증거가 부족할 때 뷰를 추가한다.
* 객체 크기처럼 세부 형상이 중요한 경우 원본 프레임도 제공한다.
* 모든 모델은 사전 학습된 상태로 사용하며 과제별 학습은 없다.

## 주요 결과

- 평가는 ReVSI의 3분 초과 영상 42개·1,353문항과 MMSI-Video-Bench의 장영상 관련 197문항에서 수행했다. 백본은 GPT-6 Astra, Gemini 3.8 Flash, Qwen3.8-27B이며, 직접 영상 QA는 0.25·0.5·1·2 FPS 균일 샘플링과 비교했다.
- ReVSI에서 각 백본의 최고 성능 직접 QA 대비 SceneCompiler의 점수와 가중 토큰 비용은 GPT 87.66 대 84.86, 35.70k 대 117.74k, Gemini 85.28 대 81.16, 133.72k 대 580.77k, Qwen 60.34 대 57.60, 41.22k 대 84.96k였다. ReVSI 점수는 7개 과제 점수의 비가중 평균이다.
- MMSI에서 최고 성능 직접 QA 대비 정확도와 비용은 GPT 81.73% 대 77.16%, 21.24k 대 63.84k, Gemini 65.99% 대 61.42%, 97.85k 대 433.57k, Qwen 58.38% 대 50.25%, 63.01k 대 96.01k였다. 실패 응답은 오답으로 계산했다.
- ReVSI의 Gemini 비교에서 SceneCompiler는 SpatialClaw와 비슷한 점수인 85.28 대 85.24를 약 1/25의 토큰 비용으로 기록했다. Skill-3D보다는 2.18점 높았고 그 비용의 21.9%를 사용했다. pySpatial은 토큰을 더 적게 썼지만 점수가 34.98점 낮았다.
- ReVSI 제거 실험에서 GPT 전체 점수 87.66은 균일 샘플링 시 81.23, 관측 그룹화 제거 시 81.16, 동일 선택 프레임 직접 QA 시 80.76, 고정 시점 순서 사용 시 83.14로 낮아졌다. 동일 프레임 직접 QA 비교는 재구성과 렌더링의 결합 효과를 측정한다.

## 한계

- 저자가 명시한 제약: 재구성 좌표계에는 미터 단위 보정이 없으므로 절대 거리와 면적은 익숙한 객체를 척도로 추정한다. 단순 형상은 정확한 크기나 세부 외관을 잃을 수 있어 필요할 때 원본 프레임을 병용한다.
- 저자가 명시한 제약: 코드가 공개되지 않은 S-Agent와 S-Agent 2.0은 동일한 부분집합에서 비교하지 못했다. MMSI의 일부 범주는 문항이 1~3개에 불과해 범주별 결론을 내리지 않았다.
- 실험 범위의 제약: 결과는 장영상 부분집합 중심이다. GPT 기준 ReVSI 절대 거리 점수는 최고 직접 QA보다 낮고, MMSI의 객체–장면 관계 점수도 최고 직접 QA보다 낮아 모든 과제에서 개선된 것은 아니다.
- 실험 범위의 제약: 0.25 FPS 직접 QA는 모든 백본에서 SceneCompiler보다 가중 토큰 비용이 낮았다. 논문의 비용 지표는 VLM 입력 토큰과 출력 토큰의 5배를 합산한 값으로, 지각 모델의 연산 비용이나 전체 금전 비용을 직접 측정한 것은 아니다.

## 개발자 관점

- 재현 시 2 FPS 검출, 트래킹 IoU 0.2, 피크당 후보 4프레임, 병합 그룹당 최대 8프레임, 그룹화 임계값 0.5 등 보충자료의 설정을 기준으로 삼아야 한다. 질문 파싱은 범용 VLM 호출이 아니라 고정 템플릿과 정규식에 의존하므로 새 데이터 형식에서는 별도 검증이 필요하다.
- 구현 시 VLM이 실행 코드를 직접 생성하게 하기보다 제한된 JSON 형상을 출력하게 하고, 스키마·양수 치수·인덱스·근거 참조를 검증한 뒤 고정 컴파일러로 변환하는 구조가 안전하다. 논문은 이미지 내 지시도 무시하도록 프롬프트한다.
- 배포 비용은 토큰뿐 아니라 지각 모델과 원격 호출 지연까지 측정해야 한다. 보충자료의 문항당 처리 시간은 LingBot 82.89초, 검출 61.77초, DINOv2 5.06초, 광학 흐름 21.00초이며, VLM 호출 시간은 GPT 191.94초, Gemini 112.52초다. 이는 동일 조건의 직접 QA 지연 비교는 아니다.
- 거리·면적처럼 실제 단위가 중요한 서비스에는 별도 규모 보정이나 외부 센서를 고려해야 한다. 검출 누락, 객체 중복 병합, 잘못된 자세가 최종 장면에 전파될 수 있으므로 원본 프레임과 검증 실패 상태를 함께 보존하는 것이 좋다.
- 정확도와 비용을 선택할 때 0.25 FPS 직접 QA도 후보로 평가해야 한다. 논문의 점진적 답변 방식처럼 불충분한 증거에는 추가 뷰를 요청하고, 후보가 소진되면 무리하게 답하지 않는 정책을 적용할 수 있다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트에는 본문과 보충자료가 포함되어 있다. 보충자료가 언급한 하드웨어의 구체적 사양은 제공된 텍스트에서 확인되지 않는다. 다른 학습 없는 방법과의 정량 비교는 제공된 본문에서 ReVSI 결과가 구체적으로 제시되며, MMSI에 대한 해당 비교의 상세 수치는 확인되지 않는다.
