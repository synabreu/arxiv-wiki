# Raster-200k: Exposing and Bridging the Modality Gap in Visually-Rendered Question Answering

- **게시일:** 2026-12-24
- **arXiv:** [2612.38821v1](http://arxiv.org/abs/2612.38821v1) · [PDF](https://arxiv.org/pdf/2612.38821v1)
- **저자:** Linyi Li, Zhenyuan Chen, Zitang Wang, Ming-Ming Cheng, Xiang Li
- **분야:** cs.CV, cs.CL
- **선정 점수:** 6.47
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.1, 개발자 관심 0.2, 학술 신호 0.9, 오픈 웨이트·주요 연구조직 신호 2.1

[← 2026-12-24 목록으로 돌아가기](../daily/2026-12-24.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. Overview of Raster-200k. (a) Paired overall accuracy when models receive question images alone or with the question text. (b)](../assets/papers/raster-200k-exposing-and-bridging-the-modality-gap-in-visually-rendered-question-answering/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1. Overview of Raster-200k. (a) Paired overall accuracy when models receive question images alone or with the question text. (b)*

![Figure 4. Paired layout comparison on the same 44,369 questions](../assets/papers/raster-200k-exposing-and-bridging-the-modality-gap-in-visually-rendered-question-answering/figure-2.jpg)

*Figure · 원문 PDF 6쪽 · Figure 4. Paired layout comparison on the same 44,369 questions*

![Figure 5. Visual reading in a geometry case. (a) For each of z1 and z8, we show the head with the highest attention mass to question](../assets/papers/raster-200k-exposing-and-bridging-the-modality-gap-in-visually-rendered-question-answering/figure-3.jpg)

*Figure · 원문 PDF 8쪽 · Figure 5. Visual reading in a geometry case. (a) For each of z1 and z8, we show the head with the highest attention mass to question*

<!-- paper-visuals:end -->

## 한 문장 요약

Raster-200k는 이미지로 렌더링된 문제의 읽기·추론 격차를 이중언어 벤치마크로 측정하고, 원문 텍스트를 교사에게만 제공하는 온정책 증류와 연속 잠재 토큰으로 이를 줄인다.

## 해결하려는 문제

기존 문서·차트 질의응답 벤치마크는 시각적 읽기에 집중하고, 광범위한 교과 지식 벤치마크는 문제 텍스트 접근 여부와 페이지 배치를 통제하지 않는다. 기존 픽셀 기반 벤치마크도 주로 영어에 한정된다. 이 연구는 같은 문제에서 이미지 단독 입력과 원문 추가 입력, 단일 문제와 다중 문제 배치를 비교해 시각적 읽기와 문제 해결 사이의 격차를 측정하고, 정답 레이블 없이 그 격차를 줄일 수 있는지 묻는다.

## 핵심 기여

- 13개 공개 출처의 206,889개 문제 레코드를 중국어·영어와 6개 능력 범주로 정리하고, 텍스트 접근 및 페이지 배치를 짝지어 비교할 수 있는 Raster-200k를 구축했다.
- 13개 멀티모달 모델을 평가하고, 원문 텍스트 접근에 따른 정확도 격차와 다중 문제 페이지에서의 성능 저하를 정량화했다.
- 학생의 연속 잠재 읽기와 텍스트 특권 교사의 온정책 역방향 KL 증류를 결합한 정답 레이블 없는 MP-OPD를 제안했다.

## 접근 방법

* 문제 본문, 선택지, 수식, Asymptote 코드와 원본 이미지를 정규화한 뒤 LaTeX 또는 PIL로 렌더링한다.
* 단일 문제 페이지를 기본으로 사용하고, 다중 문제 조건에서는 같은 출처의 문제를 최대 20개 묶어 목표 번호를 지시한다.
* MP-OPD의 학생은 이미지와 지시문을 인코딩한 뒤 마지막 은닉 상태를 다음 입력 임베딩으로 재사용하는 잠재 단계를 기본 8회 수행하고 답변을 샘플링한다.
* 고정된 동일 기반 모델 교사는 같은 이미지·지시문에 원문 문제 텍스트를 추가로 받고, 학생이 생성한 접두사에서 다음 토큰 확률을 평가한다.
* 학습은 샘플 토큰의 학생·교사 로그 확률비를 사용하는 고정 접두사 역방향 KL 대리 손실로 LoRA를 업데이트하며 정답 레이블을 사용하지 않는다.
* 실험에서는 Qwen3-VL-4B-Instruct의 비전 인코더를 고정하고 언어 계층과 입출력에 LoRA를 적용했다.
* 추론에는 교사와 원문 없이 학생, 이미지 및 지시문만 사용한다.

## 주요 결과

- 데이터셋은 일반 질의응답 98,637개, 수학 20,365개, 자연과학 20,673개, 인문사회 13,516개, 전문·응용 28,903개, 일반 시각 이해 24,795개로 구성된다. 전체 수에는 학습·개발·평가 레코드가 함께 포함된다.
- 기본 평가의 67,297개 중 269개를 제외한 67,028개에서 모델 정확도는 MiniCPM-V-2.6의 28.05%부터 Gemini-3.8-Flash의 87.46%까지였다. Qwen3.8-Max는 비용 제약으로 49,255개만 평가해 전체 점수를 직접 비교할 때 주의가 필요하다.
- 동일한 67,028개 문제에서 이미지에 원문을 추가하자 GPT-6-sol은 72.91%에서 89.04%, InternVL3.5-8B는 50.18%에서 65.65%, Qwen3-VL-8B는 47.93%에서 69.97%로 상승했다.
- 동일한 44,369개 문제의 배치 비교에서 Qwen3-VL-8B는 단일 문제 47.80%에서 다중 문제 27.65%로, InternVL3.5-8B는 50.23%에서 23.95%로 하락했다. 이 비교는 8개 출처와 5개 범주를 포함한다.
- 전체 벤치마크에서 Qwen3-VL-4B 기반 모델은 38.29%, MP-OPD 적용 모델은 48.41%로 10.12%p 개선됐다. 별도의 10,983개 소거실험 평가에서는 기반 모델 37.77%, MP-OPD 45.08%, 원문 제공 교사 54.95%였다. 두 개선 폭은 평가 집합이 다르므로 구분해야 한다. 4,983개의 미학습 출처 문제에서는 30.30%에서 35.70%로 상승했다.

## 한계

- 저자 언급: 미학습 출처에서 전이는 범주별로 고르지 않았다. 전문·응용 정확도는 기반 모델 59.19%에서 56.50%로 떨어졌고, 일반 질의응답·자연과학·인문사회에서는 교사와 상당한 격차가 남았다.
- 저자 언급: 비용 제약으로 Qwen3.8-Max의 기본 평가 범위가 다른 12개 모델보다 좁다. 전체 모델 간 공정한 비교에는 부록의 공통 41,929개 문제 결과가 적합하다.
- 실험 범위의 제약: MP-OPD 적응 실험은 Qwen3-VL-4B-Instruct 한 기반 모델에 한정되며, 잠재 토큰 수와 목적 함수의 범주별 효과도 일정하지 않다.
- 실험 범위의 제약: 데이터는 중국어와 영어, 기존 공개 문제 및 정해진 렌더링에 한정된다. 실제 촬영 문서, 다른 언어, 손글씨 또는 다양한 열화 조건에 대한 일반화는 확인되지 않는다. 다중 문제 배치 비교에는 일반 시각 이해 범주도 포함되지 않는다면, 해당 범주의 배치 효과는 이 결과로 판단할 수 없다. 본문상 실제로 해당 범주는 비교에서 제외됐다면이 아니라 제외됐다면이라는 조건 없이 제외됐다면이라고 볼 필요도 없다. 해당 범주는 비교에서 제외됐다면이 아니라 실제로 제외됐다면의 전제인 제외가 명시돼 있다.

## 개발자 관점

- 재현 시 206,889개 전체를 평가 분모로 사용하지 말고 출처·분할·문제 ID를 고정해야 한다. MMLU-Redux의 269개 제외 항목, 빈 응답 오답 처리, 수학 동치 및 SimpleQA 계열의 고정 Qwen3-VL-8B 의미 판정을 함께 재현해야 한다.
- 학습 설정은 3,070문항, 2에포크와 6,140회 업데이트, AdamW 학습률 10^-5, LoRA rank 8·alpha 16·dropout 0이다. 순전파는 BF16, 학습 파라미터와 옵티마이저 상태는 FP32이며 논문은 48GB NVIDIA A40 한 장을 사용했다.
- 훈련용 원문 텍스트가 필요하지만 정답 레이블은 필요하지 않다. 교사에도 이미지를 남겨 텍스트에 없는 도표와 원본 이미지를 참조하게 해야 하며, 배포 시에는 적응된 학생만 필요하다.
- 정확도가 중요하면 이미지 단독과 OCR 또는 원문 텍스트 병행 조건을 같은 문제로 비교하고, 다중 문제 페이지에서는 목표 문제 식별과 해상도·페이지 분할을 별도로 검증하는 편이 좋다.
- 잠재 단계와 교사 추론은 각각 배포 및 학습 계산량을 늘릴 수 있으므로 실제 지연·메모리·비용을 측정해야 한다. 논문은 이를 정량 비교하지 않는다. 원본 데이터의 라이선스와 재배포 조건도 출처별로 확인해야 한다.

**근거 범위:** 논문 PDF 본문 기반 분석이며 제공된 본문과 부록의 추출 텍스트를 사용했다. 코드 실행, 데이터셋 접근, 외부 모델 식별자 및 결과의 독립 검증은 수행하지 않았다.
