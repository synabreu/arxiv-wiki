# Teaching Video Agents When and Where to Look with Counterfactual Information Gain

- **게시일:** 2026-12-31
- **arXiv:** [2612.48290v1](http://arxiv.org/abs/2612.48290v1) · [PDF](https://arxiv.org/pdf/2612.48290v1)
- **저자:** Yijie Ding, Yuxiao Qu, Gunjan Dhanuka, Yonatan Bisk, Leena Mathur
- **분야:** cs.CV, cs.LG
- **선정 점수:** 7.14
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.7, 개발자 관심 1.4, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-31 목록으로 돌아가기](../daily/2026-12-31.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Counterfactual Information Gain Policy Optimization (CIGO) teaches video agents when](../assets/papers/teaching-video-agents-when-and-where-to-look-with-counterfactual-information-gain/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Counterfactual Information Gain Policy Optimization (CIGO) teaches video agents when*

![Figure 2: Overview of Counterfactual Information Gain Policy Optimization (CIGO). Given an agent](../assets/papers/teaching-video-agents-when-and-where-to-look-with-counterfactual-information-gain/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2: Overview of Counterfactual Information Gain Policy Optimization (CIGO). Given an agent*

![Figure 3: Number of tool calls over training.](../assets/papers/teaching-video-agents-when-and-where-to-look-with-counterfactual-information-gain/figure-3.jpg)

*Figure · 원문 PDF 9쪽 · Figure 3: Number of tool calls over training.*

<!-- paper-visuals:end -->

## 한 문장 요약

CIGO는 장시간 비디오 에이전트가 언제 어느 구간을 조회할지 학습하도록, 같은 추론 상태에서 직접 답변과 추가 조회를 비교하는 반사실적 정보 이득 기반 강화학습 방법이다.

## 해결하려는 문제

비디오 구간을 추가 조회하면 시각적 증거를 얻을 수 있지만, 프레임으로 인한 토큰 비용이 커지고 무관한 정보가 추론을 방해할 수 있다. 기존의 정답 보상, 정답 구간 일치도 또는 판정 모델 기반 보상은 현재 가진 증거를 고려할 때 추가 조회가 직접 답변보다 얼마나 유익한지 명시적으로 비교하지 않는다. 논문은 제한된 조회 횟수 안에서 추가 증거가 필요한 시점과 가장 유익한 조회 구간을 함께 결정하는 방법을 연구한다.

## 핵심 기여

- 동일한 추론 접두 상태에서 직접 답변과 단일 추가 조회를 비교하고 상대적 정보 이득으로 보상하는 CIGO를 제안한다.
- Qwen3-VL-8B-Thinking을 4,800개 표본으로 지도 미세조정 단계 없이 강화학습한 CIGO-8B를 제시한다.
- 여섯 벤치마크 중 네 개에서 비교 대상 오픈소스 방법의 최고 성능을 보고한다.
- 증거 충분성에 따라 조회 횟수가 달라지고, 조회된 증거의 유용성과 비용 대비 성능이 개선되는 현상을 분석한다.

## 접근 방법

* 입력은 질문과 균일하게 샘플링한 비디오 개요 프레임이다.
* 정책은 매 턴 추론 후 직접 답변하는 STOP 또는 시간 구간을 요청하는 LOOK을 선택한다.
* 학습 시 같은 접두 상태에서 8개 후속 경로를 정책에 따라 자유롭게 샘플링하며, 각 경로에는 추가 조회를 최대 한 번만 허용한다.
* 고정된 참조 모델이 최종 답변 직전 문맥에서 정답에 부여하는 로그확률을 정보 잠재력으로 계산하고, 이를 같은 그룹에서 정규화해 상대 정보 이득으로 사용한다.
* 객관식은 유효 선택지에 대한 정답 확률을, 시간 구간 탐지는 정답 시작·종료 시각의 정수 초 숫자 확률을 사용한다.
* 그룹 정규화된 과제 보상과 정보 보상을 1:0.5로 결합해 토큰 단위 클리핑 GRPO 변형으로 정책을 갱신한다.
* 조회 후 접두 상태를 재생 버퍼에 저장해 이후 턴도 학습한다.
* 추론 시에는 반사실적 경로를 생성하지 않고 학습된 결정을 반복하며 최대 3회 조회한다.
* 초기 정책과 참조 모델은 Qwen3-VL-8B-Thinking이며, 4,800개 학습 표본으로 1에포크 학습한다.

## 주요 결과

- 세 번의 독립 학습 실행 평균에서 CIGO는 Video-MME 68.1±1.1, MLVU 72.7±1.1, LVBench 47.9±1.1, LongVideoBench 63.8±1.2, Video-MMMU 68.4±1.3의 정확도와 Charades-STA 57.5±1.3 mIoU를 기록했다. 도구 없이 평가한 기본 모델보다 각각 0.7, 0.7, 2.8, 1.5, 0.9, 7.6포인트 높았다.
- 비교 대상 오픈소스 방법 중 Video-MME, MLVU, LongVideoBench, Video-MMMU에서 최고 성능을 기록했다. 다만 비교 모델의 초기 프레임 수와 도구 예산은 서로 다르다.
- 여섯 벤치마크 전체에서 조회 0·1·2·3회 비율은 각각 65.6%, 13.6%, 17.3%, 3.6%였다. 반면 표준 롤아웃 기반 GRPO와 IGPO는 각각 94.1%, 92.6%가 정확히 한 번 조회했다.
- LVBench와 ReXTime에서 각각 200개 사례를 분석했을 때, 정보가 부족한 그룹의 평균 조회 횟수는 충분한 그룹 대비 각각 1.33배와 4.41배였다. 정보 충분성은 참조 모델의 개요 단독 및 정답 근거 구간 추가 시 성공률로 분류했다.
- 각 에이전트가 한 번 조회하도록 한 증거 품질 평가에서 CIGO의 참조 모델 성공률 증가는 LVBench 1.7포인트, ReXTime 2.3포인트였고, 정답 근거 구간과의 mIoU는 각각 8.6과 29.4로 비교 모델 중 가장 높았다. 이 분석에서는 에이전트에 최대 256개 개요 프레임을 제공했다.

## 한계

- 저자 관찰: 추론 지연은 대부분의 비교 모델보다 높았다. 기본 Thinking 모델에서 비롯된 긴 생성 텍스트가 주요 원인으로 제시된다.
- 저자 관찰: 정확한 구간을 조회해도 필요한 정보가 오디오에만 있으면 시각 프레임만 사용하는 에이전트가 실패할 수 있다.
- 저자 관찰: 정보 보상을 추론 후가 아니라 조회 직후에 측정한 변형은 여섯 벤치마크 모두에서 기본 CIGO보다 0.4~1.6포인트 높았지만, 무조회 비율은 65.6%에서 12.5%로 낮아졌다. 기본 설정은 정확도보다 선택적 조회를 더 중시한 절충이다.
- 실험 범위상 제약: 주요 학습 실험은 단일 8B 기본 모델과 객관식·시간 구간 탐지 과제에 집중되어 있어 다른 모델 크기, 자유 형식 답변 및 다른 도구 환경으로의 일반화는 확인되지 않았다. 정보 잠재력은 고정 참조 모델의 정답 확률에 의존하므로 증거의 객관적 유용성과 항상 일치한다고 보장되지 않는다. 기본 보상은 조회 후 추가 추론도 포함해 순수한 프레임 효과만을 측정하지 않는다.

## 개발자 관점

- 재현: 공개 코드와 함께 Qwen3-VL-8B-Thinking, 학습률 1×10^-5, 그룹 크기 8, 배치 32, 정보 보상 가중치 0.5, 재생 접두 상태 비율 0.5를 기준으로 시작할 수 있다. 논문 학습에는 RTX PRO 6000 4대와 약 1.5일이 사용됐다.
- 구현: 한 그룹에 STOP과 LOOK이 모두 나타나도록 강제하지 않는다. 추가 조회 예산 위반이나 형식 오류에는 -1의 과제 보상을 주며, 오류 경로의 정보 이득은 0으로 처리한다.
- 데이터: 학습 전에 영상 없이 항상 맞히는 질문과 기본 모델의 8개 롤아웃이 모두 정답이거나 모두 오답인 질문을 제거한다. 이는 학습 신호를 확보하는 절차이지 데이터 오염을 완전히 배제한다는 보장은 아니다.
- 배포·비용: Video-MME에서 개요를 1,024프레임에서 256프레임으로 줄이면 총 처리 토큰은 2.4배 감소했지만 지연은 17%만 줄었다. 입력 프레임뿐 아니라 생성 토큰, 호출 횟수, 실제 지연을 함께 측정해야 한다.
- 안전성·신뢰성: 조회 시간 범위와 호출 예산을 도구 실행 계층에서도 검증하고, 필수 증거가 영상 프레임에 없는 경우를 감지하거나 오디오 처리·불확실성 표시를 추가하는 편이 좋다. 정답처럼 보이는 답변이 실제 조회 근거에 의해 뒷받침되는지도 별도 평가해야 한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 1~29쪽의 추출 텍스트와 표·그림 설명을 사용했으며, 원본 PDF와 코드 실행 결과는 별도로 검증하지 않았다. 벤치마크 간 비교는 초기 프레임 수와 도구 예산이 다른 결과를 포함하므로 성능 차이를 방법만의 효과로 단정하기 어렵다.
