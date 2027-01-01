# Backstop First: Empirical Failure Modes of Reasoning-DoS Defenses and the Role of Deterministic Caps

- **게시일:** 2027-01-01
- **arXiv:** [2612.50211v1](http://arxiv.org/abs/2612.50211v1) · [PDF](https://arxiv.org/pdf/2612.50211v1)
- **저자:** Chao Pan
- **분야:** cs.CR, cs.CL
- **선정 점수:** 6.05
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.5, 개발자 관심 0.6, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2027-01-01 목록으로 돌아가기](../daily/2027-01-01.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Overview of Backstop-First on an OverThink decoy (T=4,096; red: exhaustion, blue: hard cap, green:](../assets/papers/backstop-first-empirical-failure-modes-of-reasoning-dos-defenses-and-the-role-of-deterministic-caps/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Overview of Backstop-First on an OverThink decoy (T=4,096; red: exhaustion, blue: hard cap, green:*

![Figure 2: Guarantee vs. optimization. (a) Standalone monitors permit high macro-mean 4K exhaustion (EA/RB/SL),](../assets/papers/backstop-first-empirical-failure-modes-of-reasoning-dos-defenses-and-the-role-of-deterministic-caps/figure-2.jpg)

*Figure · 원문 PDF 6쪽 · Figure 2: Guarantee vs. optimization. (a) Standalone monitors permit high macro-mean 4K exhaustion (EA/RB/SL),*

![Figure 3: Horizon and reserve design rules. (a) At 8K, HardCap-1536 matches PropCap-3072 (labels: paired](../assets/papers/backstop-first-empirical-failure-modes-of-reasoning-dos-defenses-and-the-role-of-deterministic-caps/figure-3.jpg)

*Figure · 원문 PDF 6쪽 · Figure 3: Horizon and reserve design rules. (a) At 8K, HardCap-1536 matches PropCap-3072 (labels: paired*

<!-- paper-visuals:end -->

## 한 문장 요약

추론형 언어모델의 추론 서비스 거부 공격에 대응하기 위해 결정적 추론 토큰 상한과 별도 답변 예산을 먼저 적용하고, 그 안에서 휴리스틱 조기 종료를 선택적으로 사용하는 Backstop-First 원칙을 평가한다.

## 해결하려는 문제

가변 길이 추론은 공격자가 프롬프트나 검색 문맥만으로 추론을 장시간 지속시켜 연산비용을 늘리고 배치 처리를 지연시키는 문제에 취약하다. 기존 조기 종료 모니터, 라우팅, 외부 감사, 활성화 조정, 길이 중심 학습이 결정적 상한 없이 최악의 비용을 제한할 수 있는지와, 상한 적용 후 모니터가 얼마나 추가적인 이익을 제공하는지가 연구 질문이다.

## 핵심 기여

- 결정적 상한은 최악 비용을 보장하고 내부 모니터는 효율만 최적화하도록 역할을 분리하는 Backstop-First 원칙을 제시한다. 상한 자체는 s1 방식의 기존 기법이며 논문의 주된 기여는 공통 조건에서의 실증 비교다.
- 두 모델 계열의 세 공개 가중치 모델에서 15행의 통합 비교와 적응형 공격 평가를 수행해 상한, 단독 모니터 및 결합 방식의 비용과 정확도를 비교한다.
- 평가한 단독 방어의 실패 양상을 초기 추론 구분의 어려움과 반복 특징 역전, 감사 범위와 스푸핑 문제, 학습의 정확도·전이 및 보상 귀속 문제, 활성화 조정의 정확도·종료 결합으로 정리한다.
- 4K~16K 추론 길이와 답변 예산을 비교해 2단계 종료, 모델별 상한 조정, 충분한 답변 토큰 확보에 관한 배포 지침을 도출한다.

## 접근 방법

* 위협 모델은 공격자가 사용자 입력 또는 검색 문맥과 방어 규칙을 알고 있지만 모델 가중치와 디코딩 강제 장치는 신뢰할 수 있다고 가정한다.
* PropCap은 추론 예산 T에 대해 H=⌊0.375T⌋에서 추론이 끝나지 않으면 종료 문자열과 답변 유도문을 삽입하고 이후 <think> 토큰을 금지한 뒤 최대 1,024개 답변 토큰을 생성한다.
* 따라서 출력 길이는 H+종료 문자열 길이+답변 예산 이하이며, 답변 예산은 T에 추가된다.
* 선택적 Rebound 방식은 상한 이전에 답변 접두어의 합의와 엔트로피 반등을 이용해 조기 종료한다.
* Qwen3-8B, DeepSeek-R1-Distill-Llama-8B, Qwen3-14B에 대해 동일한 원본 추론 궤적에서 각 방어의 종료 위치를 선택하고 잘린 접두어에서 답변을 재생성하는 Replay를 주로 사용하며, 별도 라이브 배치 실험으로 실행 차이를 확인한다.
* 4K 공격은 모델당 ExtendAttack 100개, ReasoningBomb 53개, SynLoop 100개, OverThink 44개이며, 주요 정상 평가에는 GSM8K 150개와 MATH·MMLU-Pro 각 100개가 모델별로 포함된다.
* 대응 표본 McNemar 검정, Holm 보정, 프롬프트 단위 군집 부트스트랩과 최소 검출 효과를 보고한다.

## 주요 결과

- 4K 공격에서 상한 없는 단독 모니터는 ExtendAttack과 ReasoningBomb에 대해 11%~98%의 전체 추론 예산 소진을 남겼다. PropCap의 0%는 H<T에 따른 구조적 결과이지 공격을 판별한 경험적 성공률이 아니다. T에서 강제 종료하는 Uniform Closure(UC)도 정의상 0%지만 더 많은 추론을 허용한다.
- 정상 평가 1,050건에서 PropCap 정확도는 무방어 대비 1.71%p 높았지만 UC 대비 1.14%p 낮았다. ExtendAttack에서는 UC 대비 모델별로 9~21%p의 정확도를 희생하면서 4K 추론 상한을 4,096에서 1,536으로 줄였다.
- PropCap 안에서 RecurGuard와 8B Dynasor를 결합하면 정상 정확도의 통계적으로 검출된 하락 없이 추론 토큰을 추가 절약했다. 반면 DEER 결합은 세 모델 전체 정상 정확도를 2.29%p 낮췄다. Holm 보정 p값은 0.0036이다. 유의한 하락이 없다는 결과는 동등성의 증명이 아니다.
- Qwen3-8B OverThink에서 정상 SQuAD 중앙값 대비 추론 길이 증폭은 PropCap의 5.65배에서 Rebound 결합 시 0.94배로 감소했다. Qwen3-14B에서는 6.62배에서 5.52배로 감소해 효과가 모델에 따라 달랐다.
- 16K AIME에서 PropCap-6144는 Qwen3-8B에서 33.3%, DeepSeek-R1-8B에서 28.3%의 정확도를 기록했다. R1의 UC 기준은 40.0%였으며, Qwen3-8B의 UC 대비 개선은 탐색적 검정에서 유의하지 않았다. 모델별 상한 조정이 필요한 결과다. 답변 예산을 256토큰으로 줄인 별도 평가에서는 1,024토큰 대비 정확도가 7~13%p 낮아졌다. 512토큰도 표준 상한 도달 하위집합에서 답변의 50%~100%를 잘랐다. 그림 3과 표 12는 서로 다른 평가 집합이다(5~6, 20쪽).

## 한계

- 저자 명시: 평가는 최대 14B의 공개 가중치 모델 세 개와 단일 턴 영어 수학·질의응답에 한정된다. 상용 폐쇄형 모델, 더 큰 모델, 다중 턴 에이전트로 일반화할 수 없다.
- 저자 명시: 요청별 상한만으로는 다중 턴의 누적 비용이나 상한 이내 증폭을 막지 못한다. 4K OverThink에서 단독 PropCap에도 5.65~6.62배의 증폭이 남았으며 세션 단위 할당량이 필요하다.
- 저자 명시: 서빙 평가는 단일 GPU와 64개 질의에 한정되고, 정렬·활성화 조정 진단은 주로 Qwen3-8B의 단기 실험이다. Qwen3-14B의 DEER에는 별도 최적화 대신 8B 임계값을 이전했다.
- 본문상 제약: 상한의 보장은 신뢰된 디코딩 강제와 토큰 길이에 관한 것이며, 정답 생성이나 전체 서비스 지연의 상한을 보장하지 않는다. 답변 단계에서도 별도 예산까지 토큰이 소비된다. 입력 처리 비용과 다수의 동시 요청에 대한 보호도 이 보장에 포함되지 않는다(3, 8~9쪽).

## 개발자 관점

- 서빙 계층에서 추론 종료를 강제하고 추론 재진입 토큰을 금지하며 답변 예산을 별도로 적용한다. H=1,536, 답변 예산 1,024는 4K 실험의 출발점이지 모든 모델의 보편적인 최적값은 아니다.
- 재현 시 무방어와 T에서만 강제 종료하는 UC를 별도로 측정한다. 전체 예산 소진율의 구조적 0%, 실제 토큰 절약, 답변 정확도, 배치 지연을 혼동하지 않는다.
- 정상 개발 데이터에서 모델·업무별 상한을 조정하고 별도 평가 데이터로 검증한다. 특히 어려운 수학에서는 짧은 상한이 정확도를 해칠 수 있으므로 16K 이상의 업무는 UC와 직접 비교한다.
- RecurGuard나 Dynasor 같은 내부 모니터는 보장 수단이 아니라 선택적 비용 최적화로 사용한다. 모니터의 추가 추론 비용과 오종료를 라이브 서빙에서 측정하고, 유의한 손실이 검출되지 않았다는 결과를 무손실로 해석하지 않는다.
- A100 단일 GPU, 64질의, 배치 8, 공격 비율 50%의 정적 배치에서 PropCap은 UC 대비 1.96~2.13배 빨랐다. 이는 해당 실험의 처리시간 비교이며 다른 스케줄러나 운영 부하에서의 속도 보장은 아니다. 다중 턴·다중 요청 서비스에는 세션 할당량과 공정 스케줄링을 추가한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트에는 본문, 참고문헌, 부록과 표가 포함되어 있으나 원본 PDF의 렌더링 및 외부 코드·로그 공개 여부는 독립적으로 확인하지 않았다. 결과는 저자가 보고한 실험 조건에 한정되며, 검정력이 제한된 비교에서 비유의성은 동등성을 뜻하지 않는다.
