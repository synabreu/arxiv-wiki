# RelaySpec: Adapting Frozen Speculative Drafters With Linear Maps

- **게시일:** 2026-12-30
- **arXiv:** [2612.46444v1](http://arxiv.org/abs/2612.46444v1) · [PDF](https://arxiv.org/pdf/2612.46444v1)
- **저자:** Aryama V Murthy, Yashas Kotre, Mukund Hebbar, Maneesh Kumar Singh, Priyesh Shukla
- **분야:** cs.LG, cs.AI, eess.SY
- **선정 점수:** 4.69
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.8, 개발자 관심 0.5, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-30 목록으로 돌아가기](../daily/2026-12-30.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: RelaySpec overview. (a) A feature-conditioned drafter trained for one target degrades](../assets/papers/relayspec-adapting-frozen-speculative-drafters-with-linear-maps/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: RelaySpec overview. (a) A feature-conditioned drafter trained for one target degrades*

![Figure 2: Single-request speedups on 128 prompts per workload. RelaySpec bars average three fits](../assets/papers/relayspec-adapting-frozen-speculative-drafters-with-linear-maps/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2: Single-request speedups on 128 prompts per workload. RelaySpec bars average three fits*

![Figure 3: Supervision scaling (single-request). The left and middle panels vary training examples](../assets/papers/relayspec-adapting-frozen-speculative-drafters-with-linear-maps/figure-3.jpg)

*Figure · 원문 PDF 8쪽 · Figure 3: Supervision scaling (single-request). The left and middle panels vary training examples*

<!-- paper-visuals:end -->

## 한 문장 요약

RelaySpec은 타깃 모델이 바뀌어도 기존 추측 디코딩 drafter를 재사용하도록, drafter와 타깃을 고정한 채 타깃 은닉 특징에 적용할 선형 맵만 학습하는 방법이다.

## 해결하려는 문제

DFlash와 EAGLE-3처럼 타깃의 중간 은닉 상태를 사용하는 drafter는 학습 당시 타깃의 특징 공간에 결합된다. 타깃에 LoRA를 적용하면 특징과 생성 분포가 바뀌고, 다른 크기나 계열의 모델로 교체하면 특징 차원이나 토크나이저도 달라질 수 있다. 새 타깃마다 drafter를 재학습하면 학습·유지보수 비용이 증가한다. 이 논문은 기존 drafter의 트랜스포머를 고정한 채 입력 특징만 적응시켜 새 타깃에서 높은 처리량을 얻을 수 있는지 묻는다.

## 핵심 기여

- 특징 스트림별 선형 맵만 학습하고 이를 기존 융합 투영에 병합하는 입력 전용 적응 방법을 제안한다.
- LoRA 타깃에는 토큰 기반 AUF 손실을, 다른 모델로의 전이에는 원래 타깃의 특징과 융합 문맥을 복원하는 손실을 적용한다.
- Qwen3 모델 크기 간 및 Qwen3에서 Llama 계열로의 전이를 평가하고, 하나의 혼합 데이터 학습으로 여러 작업을 지원할 가능성을 보인다.
- DFlash와 EAGLE-3, 두 GPU 아키텍처, 여러 타깃이 하나의 고정 drafter를 공유하는 vLLM 서빙에서 방법을 평가한다.
- 선형 맵과 동일 차원 융합 투영 직접 갱신의 등가성, 손실 함수, 폐형식 최소제곱 해법 및 비선형 맵을 비교한다.

## 접근 방법

* DFlash의 다섯 타깃 특징 스트림에 각각 편향 없는 선형 맵 Wi를 둔다.
* 기존 융합 블록이 Fi이면 문맥은 RMSNorm(ΣFiWihi)로 계산한다.
* 추론 전 FiWi를 합쳐 단일 융합 투영으로 내보내므로 별도 선형 계층을 실행할 필요는 없지만, 새 타깃의 특징 폭에 따라 투영 크기는 달라진다.
* LoRA 타깃에서는 맵을 항등행렬로 초기화하고, 타깃이 생성한 응답에서 앵커를 표본 추출하여 첫 오답까지 감독하는 AUF 손실로 학습한다.
* 다른 모델로 전이할 때는 새 타깃이 생성한 같은 텍스트를 원래 타깃과 새 타깃에 입력하고, 스트림별 특징과 융합 문맥의 정규화 제곱 오차를 함께 최소화한다.
* 원래 타깃은 이 학습 단계에서만 필요하다.
* 토크나이저가 다르면 공통 텍스트 접두사에서 특징을 정렬하고 추론 시 텍스트 수준 브리지를 쓴다.
* 기본 학습 설정은 LoRA의 경우 4,096개 생성 궤적에 대해 1에포크, 궤적당 최대 32개 앵커이며, 모델 간 전이는 16,384개 궤적에 대해 3에포크와 토큰 위치 25% 감독이다.
* EAGLE-3에는 세 개의 맵을 적용한다.
* 기본 단일 요청 평가는 L40S 한 대, BF16, 작업별 보류 프롬프트 128개, 출력 상한 2,048토큰을 사용한다.

## 주요 결과

- 탐욕 디코딩에서 LoRA 타깃 5개에 대한 DFlash 처리량은 적응 전 대비 평균 1.40배, 개별적으로 1.05~2.09배였다. 별도 두 타깃인 NACHA와 의료 응답에서는 각각 2.42배와 1.36배였다. 온도 1 표본추출에서도 5개 타깃의 개선은 1.04~1.72배였다.
- 동일 도메인 데이터로 학습한 Qwen3-4B drafter의 Qwen3-8B 전이는 탐욕 디코딩에서 해당 타깃 전용 drafter 처리량의 93.6~99.9%였다. 반대 방향은 88.2~96.5%였다.
- 수학·코드·대화 혼합 궤적 16,384개로 학습한 Qwen3-8B 전이 맵은 480개 프롬프트의 Spec-Bench에서 전용 drafter의 99.4% 처리량을 달성했다. 자기회귀 디코딩 대비 속도는 RelaySpec 2.49배, 전용 drafter 2.51배였다.
- Qwen3-4B drafter를 Llama3.1-8B로 전이한 혼합 학습 결과는 Spec-Bench에서 자기회귀 대비 1.83배였지만, Llama 전용 drafter 처리량의 70.5%였다.
- Qwen3-4B LoRA 타깃 3개를 대상으로 한 비교에서 적응 전 DFlash 대비 처리량 향상의 조화평균은 RelaySpec 1.433배, AUF를 사용한 SD2 1.406배, AUF를 사용한 OmniDraft 1.366배였다. 학습 파라미터는 각각 32.8M, 626.6M, 9.2M이었다. 작업별 순위는 동일하지 않았다. EAGLE-3의 세 LoRA 타깃에서는 적응 전 대비 1.47~2.05배였다. 이어 Qwen3-4B에서 Qwen3-8B로 전이했을 때는 Qwen3-8B 전용 EAGLE-3 처리량의 103~108%였다.

## 한계

- 저자 명시: 관련 모델용으로 이미 학습된 drafter가 필요하다. 평가 대상은 최대 8B 파라미터와 LoRA 미세조정으로 제한되며 전체 파라미터 미세조정은 평가하지 않았다.
- 저자 명시: 모델 계열 간 전이가 가장 어렵다. Qwen3에서 Llama로 전이할 때 같은 계열 전이보다 전용 drafter와의 처리량 격차가 컸다.
- 실험 범위상 제약: 학습 데이터의 도메인이 중요하다. Qwen3-8B 전이에서 수학 데이터만 사용한 맵은 LiveCodeBench와 Chat에서 전용 drafter 처리량의 각각 83.9%, 89.7%였다.
- 실험 범위상 제약: 주요 반복 실험은 서로 겹칠 수 있는 세 학습 부분집합을 사용하고 최적화 시드는 고정했다. 보고된 표준편차는 모든 무작위 요인에 대한 불확실성을 나타내지 않는다. 일부 평가 프롬프트는 방법 개발에도 사용됐으나, 저자는 별도 신규 프롬프트 평가를 추가했다.

## 개발자 관점

- 구현: 기존 drafter의 특징 추출 레이어와 융합 블록을 확인하고 타깃별 맵을 FiWi로 사전 병합한다. 동일 폭이고 융합 블록이 가역인 경우 직접 융합 투영을 갱신하는 방식도 같은 표현력을 가진다.
- 학습: LoRA 타깃에는 항등 초기화와 AUF, 모델 교체에는 같은 텍스트에 대한 쌍별 특징 복원을 우선 검토한다. 배포 작업이 다양하면 수학·코드·대화 혼합 데이터와 실제 보류 워크로드로 도메인 일반화를 측정한다.
- 비용: 두 L40S에서 맵 학습만의 평균 시간은 LoRA 4.6분, 모델 간 전이 18.0분이다. 데이터 생성과 특징 추출까지 포함한 측정 사례는 KiCad LoRA 2.89 GPU시간, Qwen3-8B 전이 5.04 GPU시간이므로 학습 시간만으로 전체 비용을 추정하면 안 된다.
- 배포: vLLM에서 Qwen3-4B, 그 NanoCoder LoRA, Qwen3-8B가 하나의 고정 drafter를 공유했을 때 동시 클라이언트 1~32개에서 집계 처리량이 자기회귀 대비 2.91~3.83배였다. 타깃별 병합 투영과 요청 라우팅을 관리해야 하며, 이 수치는 Transformers 단일 요청 수치와 직접 비교하지 않는다.
- 안전성과 검증: 올바른 수용·보정 규칙은 타깃의 출력 분포를 보존하지만, 성능 향상 자체가 모델의 안전성이나 답변 품질을 개선한다는 뜻은 아니다. 표본추출과 서로 다른 토크나이저를 사용하는 배포에서는 브리지와 검증 구현을 별도로 테스트한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트의 본문과 부록 28쪽을 근거로 했으며 외부 자료나 실험 재현으로 수치를 독립 검증하지 않았다. 속도 비율은 타깃, 디코딩 설정, 학습 도메인과 비교 기준에 따라 달라진다.
