# Estimating LLM Serving Latency Near and Beyond the Training Data

- **게시일:** 2026-12-16
- **arXiv:** [2612.25078v1](http://arxiv.org/abs/2612.25078v1) · [PDF](https://arxiv.org/pdf/2612.25078v1)
- **저자:** Yasmin Moslem, John D. Kelleher
- **분야:** cs.PF, cs.DC, cs.LG
- **선정 점수:** 6.55
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.9, 개발자 관심 0.6, 학술 신호 0.6, 오픈 웨이트·주요 연구조직 신호 1.4

[← 2026-12-16 목록으로 돌아가기](../daily/2026-12-16.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Our runs come closer to the bound, and estimates trained on InferenceX overestimate their latency.](../assets/papers/estimating-llm-serving-latency-near-and-beyond-the-training-data/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Our runs come closer to the bound, and estimates trained on InferenceX overestimate their latency.*

![Figure 2: Error grows fastest for gradient boosting and slowest for the calibrated roofline. Median TPOT error](../assets/papers/estimating-llm-serving-latency-near-and-beyond-the-training-data/figure-2.jpg)

*Figure · 원문 PDF 13쪽 · Figure 2: Error grows fastest for gradient boosting and slowest for the calibrated roofline. Median TPOT error*

![Figure 3: GPU family and attention design held out. Median TPOT error (%) for each pair. Darker cells mean larger](../assets/papers/estimating-llm-serving-latency-near-and-beyond-the-training-data/figure-3.jpg)

*Figure · 원문 PDF 14쪽 · Figure 3: GPU family and attention design held out. Median TPOT error (%) for each pair. Darker cells mean larger*

<!-- paper-visuals:end -->

## 한 문장 요약

미측정 GPU·모델의 LLM 서빙 지연을 예측하기 위해 공개 사양 기반 roofline과 학습된 보정 또는 대상 환경의 단일 측정을 결합하고, 학습 분포에서 멀어질 때의 오차를 평가한다.

## 해결하려는 문제

GPU와 모델의 모든 조합을 직접 측정하기에는 비용이 크지만, 기존 측정에서 학습한 지연 예측기는 새로운 하드웨어뿐 아니라 GPU 수, 모델 크기, 서빙 엔진과 커널이 달라질 때도 오차가 커질 수 있다. 논문은 출력 토큰 간 시간인 TPOT의 예측 오차가 미관측 GPU·모델·어텐션 구조와 배포 구성에서 어떻게 변하는지, 유사한 배포의 학습 데이터나 대상 환경의 측정 한 번이 이 오차를 얼마나 줄이는지 묻는다.

## 핵심 기여

- GPU 하나부터 GPU 계열과 어텐션 구조의 동시 제외까지 6단계의 홀드아웃과 5개 배치의 블라인드 테스트로 일반화 성능을 평가한다.
- 8개 어텐션 설계와 Mamba-2 하이브리드, MoE, 병렬 배치 및 디코드 사이의 프리필을 반영하는 TPOT roofline 모델을 제시한다.
- 보정 하이브리드, 효율을 학습한 calibrated roofline과 여러 기준선을 비교하여 학습 데이터와 대상 배포의 유사성에 따른 방법 선택 지침을 제시한다.
- 11종 GPU와 13개 모델에 대한 측정 866건의 ServeRoofline-Bench, InferenceX 설정 감사 자료, 예측 결과 및 추정 도구 ServeRoofline을 공개한다.

## 접근 방법

* 입력은 GPU의 최고 연산 성능·메모리 대역폭·용량·연결 대역폭, 모델 설정과 서빙 설정이다.
* Roofline은 디코드와 프리필 각각의 연산 시간과 메모리 시간 중 큰 값에 GPU 간 통신 시간을 더하고, 디코드 단계 사이에 발생하는 다른 요청의 프리필을 반영한다.
* Calibrated roofline은 연산·메모리·통신 효율과 오버헤드를 측정 TPOT에 맞춰 학습한다.
* 보정 하이브리드는 XGBoost로 측정 TPOT와 roofline TPOT의 로그 비율을 학습하고 추론 시 roofline에 예측 보정 계수를 곱한다.
* InferenceX 3,286건에서 중첩 교차검증을 수행하고, 별도 측정은 배치별로 평가한 뒤에만 학습에 추가한다.
* 단일 측정 방식은 GPU·GPU 수·모델별 1k 입력/1k 출력, 동시성 8의 실행 오차로 예측을 재조정하며, 해당 보정 실행은 평가에서 제외한다.

## 주요 결과

- InferenceX에서 GPU 하나를 제외한 교차검증의 중앙 절대 백분율 오차는 보정 하이브리드 11.7%, 직접 하이브리드 12.4%, 보정 없는 roofline 68.5%였다. GPU 계열과 어텐션 구조를 함께 제외하면 보정 하이브리드의 오차는 27.5%였다.
- Roofline 시간 대비 측정 TPOT의 비율이 70%를 넘는 실행은 InferenceX 3,286건 중 2%, 자체 측정 주요 실행 545건 중 59%였다. 이는 두 데이터의 배포 효율 분포가 다름을 보여준다.
- 학습에 없는 RTX 4090·L4·RTX 5090의 배치 3 평가 45건에서 InferenceX만으로 학습한 보정 하이브리드의 중앙 오차는 63.0%였고 96%를 과대예측했다. 자체 측정 530건을 학습에 추가하면 11.5%였으며, 보정 없는 roofline은 17.6%, 단일 측정으로 재조정한 roofline은 5.5%였다. 이 배치의 모델들은 추가된 학습 데이터에 포함되어 있었다.
- 학습에 없는 4개 모델 계열의 NVIDIA 평가 35건에서 보정 하이브리드는 자체 측정 추가 전 55.5%, 추가 후 10.4%였고, 단일 측정으로 재조정한 roofline은 3.8%였다.
- 배치 4의 AMD MI350X에서 단일 측정으로 재조정한 roofline의 중앙 오차는 기본 커널 23.3%, AITER 커널 21.7%였다. 반면 NVIDIA 블라인드 테스트별 중앙 오차는 모두 7% 미만이었다. 이는 개별 모델이나 모든 실행의 오차가 7% 미만이라는 뜻은 아니다. SGLang의 Gemma 4에서는 같은 엔진의 단일 측정으로 재조정해도 roofline 중앙 오차가 47.9%였다. 논문은 이 설정에서 KV 캐시 용량을 과대 가정했다고 설명한다. 자기 측정을 학습에 추가하면 InferenceX 홀드아웃 6수준 중 3수준에서 오차가 유의하게 낮아졌지만, 최신 세대 수준에서는 25.4%에서 28.1%로 높아졌다.

## 한계

- 저자 명시: Roofline은 단계 전체를 하나의 연산·메모리 한계로 취급하고 all-reduce의 고정 지연을 생략하므로 특히 GPU 수가 많을 때 느슨한 경계가 된다.
- 저자 명시: 주 예측 대상은 실행별 중앙 TPOT이다. 첫 토큰 지연은 큐잉과 스케줄링의 영향을 크게 받으며, 별도 보조 분석에서 대기열이 생기는 실행의 TTFT 중앙 오차는 모든 방법에서 66%를 넘었다.
- 저자 명시: 단일 측정 보정은 대상 GPU뿐 아니라 GPU 수와 모델에 맞춰 수행한다. 2·4개 H100 평가에서 동일 GPU 수의 측정으로 보정한 roofline 오차는 6.2%였지만, GPU 1개 측정을 빌리면 25.6%였다.
- 실험 범위상 제약: InferenceX 분석은 단일 노드·단일 턴·비투기 디코딩 실행으로 제한되며, 자체 벤치마크의 AMD 하드웨어는 MI350X 한 종류다. 다른 배포 조건과 GPU에 정확도가 그대로 적용된다고 볼 수 없다.

## 개발자 관점

- 미측정 배포의 초기 산정에는 ServeRoofline을 사용하되, 학습 데이터에 목표 GPU 수·모델 크기·엔진과 유사한 실행이 있는지 먼저 확인한다. InferenceX만으로 학습한 보정은 소수 GPU 배포에서 지연을 크게 과대예측할 수 있다.
- 대상 하드웨어를 잠시 사용할 수 있다면 같은 GPU 수·모델·엔진으로 1k/1k, 동시성 8 실행을 측정하고 별도 부하 설정에서 보정 결과를 검증한다. 모델별·GPU 수별 측정 비용이 필요하므로 GPU당 측정 한 번으로 일반화하지 않는다.
- 재현 시 벤치마크 표시 이름만 신뢰하지 말고 실제 가중치 정밀도, KV 캐시 정밀도, 메모리 비율과 병렬 배치를 감사한다. 논문도 코드 레시피와 서버 로그로 실행 설정을 확인했다.
- 용량 계획이나 서비스 수준 목표에 중앙 오차만 적용하지 않는다. 모델별·고부하·긴 컨텍스트의 꼬리 오차와 TTFT를 별도로 측정하고, 특히 AMD 및 다른 엔진·커널에서는 안전 여유를 둔다.
- 공개 데이터와 예측을 이용해 자체 추정기를 같은 홀드아웃으로 평가한다. 도구는 https://github.com/ymoslem/ServeRoofline 에 있고, 벤치마크는 https://hf.co/datasets/ymoslem/ServeRoofline-Bench 에 있다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트에는 페이지 중복과 일부 본문·부록 누락이 있어, 확인 가능한 방법 설명과 그림·표의 수치만 사용했다. 특히 결과 본문의 일부와 전체 한계 절은 확인할 수 없어 저자 명시 한계와 실험 범위에서 확인되는 제약을 구분했다.
