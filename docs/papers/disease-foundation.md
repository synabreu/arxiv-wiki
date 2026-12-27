# Disease Foundation

- **게시일:** 2026-12-27
- **arXiv:** [2612.41372v1](http://arxiv.org/abs/2612.41372v1) · [PDF](https://arxiv.org/pdf/2612.41372v1)
- **저자:** Pedro R. A. S. Bassi, Szymon Płotka, Wenxuan Li, Fabian Ozga, Ignacy Kolton, Timing Yang, Feng Wang, Arkadiusz Sitek, Ulas Bagci, Jiancheng Yang, Kang Wang, Yang Yang, Alan L. Yuille, Zongwei Zhou
- **분야:** cs.CV
- **선정 점수:** 4.58
- **선정 이유:** 최근성 0.5, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.0, 개발자 관심 0.5, 학술 신호 0.5, 오픈 웨이트·주요 연구조직 신호 1.1

[← 2026-12-27 목록으로 돌아가기](../daily/2026-12-27.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. Disease Foundation learns disease segmentation and language-aligned features directly from radiology reports. (a)](../assets/papers/disease-foundation/figure-1.jpg)

*Figure · 원문 PDF 3쪽 · Figure 1. Disease Foundation learns disease segmentation and language-aligned features directly from radiology reports. (a)*

![Figure 2. Disease Foundation surpasses 7 medical foundation](../assets/papers/disease-foundation/figure-2.jpg)

*Figure · 원문 PDF 7쪽 · Figure 2. Disease Foundation surpasses 7 medical foundation*

![Figure 3. Lightweight prompting makes the use of text-](../assets/papers/disease-foundation/figure-3.jpg)

*Figure · 원문 PDF 9쪽 · Figure 3. Lightweight prompting makes the use of text-*

<!-- paper-visuals:end -->

## 한 문장 요약

Disease Foundation은 희소한 질병 분할 마스크의 의존도를 줄이면서 3D CT의 질병 검출과 위치 파악을 개선하기 위해, 영상의학 판독문을 복셀 수준의 분할 제약으로 변환해 시각-언어 모델을 사전학습한다.

## 해결하려는 문제

기존 의료 영상 시각-언어 모델의 대조학습은 전체 영상과 판독문을 거칠게 정렬하므로, 3D CT에서 극히 작은 영역과 판독문의 몇 단어로만 나타나는 질병을 놓칠 수 있다. 질병 분할은 위치 정보와 해석 가능성을 제공하지만 수작업 마스크가 부족하다. 이 논문은 대규모 판독문에서 추출한 질병의 존재, 장기 위치, 크기와 영상 속성을 이용해 마스크 의존도를 줄인 분할 사전학습이 가능한지를 묻는다.

## 핵심 기여

- 판독문의 질병 정보를 존재·위치·범위·속성 제약으로 변환하여 질병 분할을 학습하는 사전학습 방법을 제안한다.
- 질병명과 표준 의학 용어를 고해상도 3D 영상 특징에 정렬하고, 다양한 크기의 질병을 다루는 질병 조건부 순위 풀링을 제안한다.
- 최대 186,395건의 CT와 판독문으로 학습한 모델을 질병 검출과 여러 다운스트림 과제에서 평가하고, 코드와 가중치 공개를 제시한다.

## 접근 방법

* 학습 전에 제로샷 LLM으로 판독문에서 질병의 존재, 장기 위치, 크기와 속성을 추출하고 BioPortal을 통해 SNOMED 및 RadLex 용어에 연결한다.
* 동의어와 상·하위 개념은 잘못된 음성 페널티를 피하도록 처리한다.
* MedFormer 기반 U-Net형 인코더-디코더가 고해상도 3D 특징을 생성하며, 고정된 Qwen3-Embedding-8B의 텍스트 임베딩을 소형 MLP가 1×1×1 합성곱 커널로 바꿔 질병별 분할 확률을 만든다.
* 존재·위치 손실은 AtlasNet 장기 마스크를 2cm 팽창시킨 영역 밖의 예측을 억제하고, 영역 안의 확률을 질병 조건부 전문가 혼합 순위 풀링으로 집계해 판독문의 존재 여부와 맞춘다.
* 범위 손실은 판독문 측정값에서 추정한 허용 부피 구간에 확률 합과 확률 제곱 합을 모두 맞춰 낮은 확률의 넓은 구름 형태를 억제한다.
* 속성에도 유사한 손실을 적용하며, 질병 마스크가 있는 경우 Dice와 교차엔트로피 손실을 추가한다.
* 추론 시 백본을 한 번 실행하고 질병명 등의 텍스트 프롬프트별 분할과 검출 점수를 산출하며 판독문은 필요하지 않다.
* 선택적 프롬프트 앙상블은 여러 점수를 L2 정규화 로지스틱 회귀로 결합하므로 해당 결합기 학습이 필요하다.

## 주요 결과

- 외부 TestVerse는 CancerVerse의 CT 4,316건, 환자 3,086명, 94개 질병으로 구성된다. 127,496건으로 학습한 모델의 장기별 매크로 평균 AUC는 78.1%, 공개 RADAR는 75.2%였다. 다만 RADAR 평균에는 전립선 질병이 포함되지 않았다.
- 별도의 외부 Merlin 공식 테스트에서 186,395건으로 학습한 모델은 113개 질병에 대해 평균 AUC 89.9%를 기록했고, 약 150만 건으로 학습한 RADAR는 전립선을 제외한 평균 83.8%였다. RADAR가 평가한 110개 질병 중 91개에서 Disease Foundation의 AUC가 더 높았다.
- 동일한 공개 학습 데이터 40,073건을 사용하는 Merlin Plus 테스트 비교에서 통계 분석 표의 평균 AUC는 Disease Foundation 78.6%, 최강 비교 모델 HLIP 64.6%로 14.0%p 차이였다. 이 비교는 36개 질병을 대상으로 하므로 113개 질병 결과와 직접 비교하기 어렵다.
- TestVerse 제거 실험에서 평균 AUC는 전체 모델 78%, 분할 사전학습 제거 54%, 순위 풀링을 최대 풀링으로 대체 60%, 속성과 SNOMED 프롬프트 제거 72%였다. 각 변형은 해당 구성요소를 함께 바꾸므로 단일 요인의 순수 효과로 단정하기 어렵다.
- 통계 분석 표에서 직접 분할 추론의 평균 Dice는 Disease Foundation 30.0%, VoxTell 19.0%였고, 다운스트림 분할 평균 Dice는 각각 44.9%, 최강 비교 모델 nnFoundation 41.3%였다. 다운스트림 분류에서는 RADAR보다 수치상 높았지만 10·30·100샷과 전체 데이터 비교 모두 p가 0.05를 넘었다.

## 한계

- 저자 명시: 판독문 기반 분할은 정밀한 병변 경계를 보장하지 않으며, 정확한 윤곽이 목적이면 분할 마스크를 이용한 추가 학습이 유익하다.
- 저자 명시: 미만성 질환은 판독문에 크기가 없는 경우가 많아 범위 감독이 제한되고, 검출이 정확하더라도 분할 마스크는 불완전할 수 있다.
- 저자 명시: 현재 장기 중심 감독은 복수나 복막암종증 같은 장기 외부 이상을 직접 다루지 않으며, CT에서 보이지 않거나 판독문에 등장하지 않는 질병도 범위 밖이다.
- 저자 명시: 임상 배포 전 대규모 전향적 검증과 판독자 연구가 필요하다. 장기 형태 이상 14종에서는 RADAR의 평균 AUC가 74.8%로 Disease Foundation의 73.1%보다 높았다.

## 개발자 관점

- 재현 시 외부 평가에 쓰는 학습 집합을 구분해야 한다. XL 학습 집합에는 TestVerse의 원천인 CancerVerse가 포함되므로, 저자들은 XL 모델의 외부 검증에 Merlin 공식 테스트를 사용했다.
- 질병 마스크 없이 학습할 수 있어도 장기 마스크와 판독문 구조화 파이프라인은 필요하다. 대상 기관에서 장기 분할 품질과 LLM 추출 오류를 별도로 검증해야 한다. 논문의 추출 F1은 수동 평가 345건에서 94.16%였다.
- 백본을 한 번 실행하고 가벼운 질병별 헤드를 적용하는 구조는 다수 질병 프롬프트에 유리하지만, 3D 백본과 대형 언어 임베딩·판독문 추출 모델의 실제 지연시간과 메모리 비용은 배포 환경에서 측정해야 한다.
- 단일 프롬프트 검출과 학습된 프롬프트 앙상블을 구분해야 한다. 공개 구현은 https://github.com/MrGiovanni/DiseaseFoundation 에 제시되어 있다.
- 임상 사용 전 기관별 외부 검증, 질병별 민감도와 오경보 평가, 임계값 보정 및 판독자 검토가 필요하다. 분할 출력을 확정적인 병변 경계나 독립 진단으로 취급해서는 안 된다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트는 일부 페이지가 반복되고 9쪽 표와 후속 본문 일부가 잘려 있어, 확인 가능한 본문과 부록의 수치만 사용했다. 범위 손실에 관해 본문 6쪽은 미측정 질병의 사전 범위를 언급하지만 부록 C.6은 측정값이 없으면 해당 손실을 적용하지 않는다고 기술해 구현 확인이 필요하다. 비교 평균의 전립선 포함 여부와 통계 검정의 미보정 p값에도 주의해야 한다.
