# Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices

- **게시일:** 2026-12-25
- **arXiv:** [2612.40754v1](http://arxiv.org/abs/2612.40754v1) · [PDF](https://arxiv.org/pdf/2612.40754v1)
- **저자:** Sneha Deshmukh
- **분야:** cs.CL, cs.LG
- **선정 점수:** 6.93
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.6, 개발자 관심 0.2, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 2.7

[← 2026-12-25 목록으로 돌아가기](../daily/2026-12-25.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Plans made from a two-minute probe hold on an unseen laptop. Pre-registered test on an Apple M2 with](../assets/papers/probe-predict-plan-hardware-aware-test-time-scaling-on-personal-devices/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Plans made from a two-minute probe hold on an unseen laptop. Pre-registered test on an Apple M2 with*

![Figure 2: On a laptop, k parallel samples cost far less than k](../assets/papers/probe-predict-plan-hardware-aware-test-time-scaling-on-personal-devices/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2: On a laptop, k parallel samples cost far less than k*

![Figure 3: At equal time, a larger model or longer reasoning beats voting. Accuracy against laptop seconds per](../assets/papers/probe-predict-plan-hardware-aware-test-time-scaling-on-personal-devices/figure-3.jpg)

*Figure · 원문 PDF 6쪽 · Figure 3: At equal time, a larger model or longer reasoning beats voting. Accuracy against laptop seconds per*

<!-- paper-visuals:end -->

## 한 문장 요약

개인용 기기에서 추론 시간 예산을 효과적으로 배분하기 위해, 디코딩 비용 모델과 약 2분의 하드웨어 프로브로 기기별 모델·추론 길이·샘플 수를 선택하는 방법을 제안한다.

## 해결하려는 문제

기존 Kinetics식 비용 모델은 대규모 배치 서빙에서 요청 간에 가중치 읽기 비용이 공유된다고 보고 이를 제외한다. 그러나 개인용 노트북에서는 디코딩 단계마다 가중치 읽기가 큰 비용을 차지해 시간 예측과 전략 선택이 달라질 수 있다. 논문은 로컬 기기에서 모델 크기, 추론 길이, 병렬 샘플링 중 무엇이 같은 시간에 더 정확한지, 그리고 기준 기기의 측정을 다른 기기로 전이해 시간 제한을 지키는 계획을 세울 수 있는지 묻는다.

## 핵심 기여

- Apple Silicon 노트북에서 테스트 시점 연산 배분을 측정해, 병렬 샘플의 상대 비용과 같은 시간에서의 정확도 순위를 분석한다.
- 공유 가중치 읽기, 샘플별 작업, 어텐션 캐시 읽기를 분리한 단계별 비용 모델과 약 2분의 기기 프로브를 제안한다.
- 사전에 고정한 규칙과 미사용 기기·문제에 대한 평가로 속도 예측과 시간 예산 계획의 전이 가능성을 검증한다.

## 접근 방법

* 기준 기기는 48GB 메모리와 20코어 GPU를 갖춘 M5 Pro이며, MLX 0.32.3과 mlx-lm 0.32.0을 사용한다.
* Qwen3 0.6B~14B, DeepSeek-R1-Distill 1.5B~14B 및 Qwen3-4B의 양자화 변형을 평가하며, 대부분은 4비트 가중치를 사용한다.
* 각 문제에서 긴 추론을 생성한 뒤 2K·4K 토큰 지점에서 잘라 답변을 강제해 짧은 예산을 평가한다.
* 비용 모델은 배치 샘플 수 b와 문맥 길이 L에 대해 t(b,L)=a+cb+κbL/1000으로 한 디코딩 단계의 시간을 표현한다.
* 계수는 문맥 1K~16K, 샘플 1~16개에서 64토큰 생성 시간을 측정해 최소제곱으로 맞추며, 모델별 보정 계수도 사용한다.
* 대상 기기의 프로브는 메모리 대역폭, FP16 행렬곱 처리량, 배치 1·8의 4비트 행렬-벡터 연산 시간을 측정한다.
* 주 방식인 버전 2는 대역폭과 4비트 연산 시간 비율로 기준 계수를 전이한다.
* 플래너는 기준 기기에서 얻은 정확도 표와 대상 기기의 예측 시간을 이용해 시간 제한에 들어가는 구성 중 정확도가 가장 높은 것을 고른다.
* 새 신경망을 학습하는 방식은 아니다.

## 주요 결과

- hard-100의 11개 구성에서 측정된 출력 길이와 비용 모델로 계산한 8개 병렬 샘플의 비용은 단일 샘플의 2.74~6.06배였다. 단순 Kinetics식 계산은 8배다.
- MATH-500에서 약 38초 기준 Qwen3-4B 단일 샘플·4K 추론은 85.9%, Qwen3-1.7B의 4개 샘플 투표·4K 추론은 77.2%였다. 이 시간은 출력 길이와 비용 모델로 계산한 디코딩 시간이다.
- GPQA-Diamond에서 약 48초 기준 Qwen3-4B 단일 샘플·4K는 41.4%, Qwen3-1.7B 4개 투표·4K는 29.5%였다. Qwen3-4B·8K의 단일 샘플, 4개 투표, 완벽한 검증기를 가정한 4개 샘플 커버리지는 각각 45.8%, 46.5%, 59.6%였다.
- 미사용 M4 Pro, 8GB M2, 16코어 M5 Pro에서 버전 2의 단계별 속도 평균 절대 오차는 각각 7.7%, 18.8%, 7.5%였다. 같은 기기의 대역폭 루프라인 오차는 30.6%, 40.5%, 25.7%였다. 다만 16코어 M5 Pro에서는 기준 기기와 속도가 같다고 가정한 오차가 6.2%로 더 낮았다.
- 사전 등록된 8GB M2의 미사용 MATH-500 문제 20개 평가에서 제안 플래너의 평균 총 시간은 60·120·240초 제한에 대해 각각 40.7·89.1·172.7초였다. Kinetics식 선택은 앞의 두 제한에서 각각 48.5%, 43.9% 초과했다. 240초 비교는 5문제만 실행해 결론적이지 않았다.

## 한계

- 저자 명시: 모든 기기는 Apple Silicon과 MLX를 사용하며 다른 GPU·런타임은 검증하지 않았다. 모델은 최대 14B이고 벤치마크도 수학·과학 문제에 한정된다.
- 저자 명시: 전이 평가는 자원봉사 기기 4대에 그치며 그중 M1은 버전 2 설계에 사용됐다. 일부 모델·양자화 실험은 어려운 문제 30개만 포함하고 AIME은 총 60문제다.
- 저자 명시: 엔드투엔드 평가는 주로 문제 20개에 기반하며 시간 제한 충족은 문제별 보장이 아니라 평균 기준이다. 120초 계획에서도 20문제 중 하나는 138초가 걸렸다.
- 저자 명시: 비용 모델은 프롬프트 처리와 최종 답변 강제 시간을 생략한다. M2에서 예측 총 시간과 실측 총 시간의 1.5% 이내 차이는 디코딩 시간 과대예측 13~17%와 생략된 시간의 상쇄에 일부 기인한다. 8GB 기기에서 프로브는 보수적으로 동작해 정확도를 희생하기도 한다. 희소 어텐션은 평가하지 않았다. 또한 기기 간 정확도 동일성을 가정하며 이를 좁은 오차 범위로 검증하지는 못했다. 표 2는 8GB 기기에서 합성 측정 설정 두 개를 제외한다. 이를 포함하면 M2의 제한 초과율이 MATH-500에서 11.7%, GPQA에서 28.3%로 높아진다.

## 개발자 관점

- 배포 기기에서 대역폭과 실제 4비트 소배치 연산을 측정해 비용 모델을 보정한다. FP16 최대 처리량이나 기기별 단일 속도 배율만으로는 디코딩 비용을 안정적으로 예측하기 어렵다.
- 검증기가 없는 Qwen3 유사 설정에서는 병렬 투표를 기본값으로 삼기보다, 메모리와 시간 예산 안에서 더 큰 모델이나 긴 추론을 먼저 비교한다. 다만 DeepSeek-R1-Distill-1.5B에서는 투표 이득이 더 커 모델별 검증이 필요하다.
- 커버리지는 완벽한 검증기를 가정한 상한이지 실제 투표 정확도가 아니다. 검증기 도입 시 검증 비용과 오류까지 포함해 실제 총 시간 대비 정확도를 측정한다.
- 실서비스에서는 디코딩뿐 아니라 프롬프트 처리, 답변 강제, 스케줄링 및 메모리 부족 영향을 계측하고 여유 시간을 둔다. 평균 지연 충족을 개별 요청의 기한 보장이나 안전성 보장으로 해석하지 않는다.
- 8GB 기기에서는 속도 이전에 모델과 KV 캐시가 메모리에 들어가는지 확인한다. 논문의 최대 추정 사용량 55% 규칙은 해당 실험의 선택 기준이지 모든 기기에 검증된 보편적 안전 한계가 아니다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트의 본문·표·그림 설명과 부록을 근거로 했으며, 원본 PDF의 시각적 요소와 공개 저장소의 로그·코드는 별도로 검증하지 않았다.
