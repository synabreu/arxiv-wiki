# The Intelligence Control Plane: Optimizing Intelligence per Joule and per Dollar for Agentic Tasks

- **게시일:** 2026-12-29
- **arXiv:** [2612.42955v1](http://arxiv.org/abs/2612.42955v1) · [PDF](https://arxiv.org/pdf/2612.42955v1)
- **저자:** Jon Saad-Falcon, Avanika Narayan, Catherine Deng, Ravenor Davion, Elliot Slusky, Amirreza Zeinali, Matthew Hart, John Hennessy, Azalia Mirhoseini, Christopher Ré
- **분야:** cs.CL, cs.DC, cs.LG
- **선정 점수:** 4.90
- **선정 이유:** 최근성 0.5, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.0, 개발자 관심 0.6, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-29 목록으로 돌아가기](../daily/2026-12-29.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Intelligence Control Plane (ICP) overview. Left: an Intelligence System binds a](../assets/papers/the-intelligence-control-plane-optimizing-intelligence-per-joule-and-per-dollar-for-agentic-tasks/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Intelligence Control Plane (ICP) overview. Left: an Intelligence System binds a*

![Figure 2: The three axes of the Intelligence Control Plane, and the coordinates this](../assets/papers/the-intelligence-control-plane-optimizing-intelligence-per-joule-and-per-dollar-for-agentic-tasks/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2: The three axes of the Intelligence Control Plane, and the coordinates this*

![Figure 3: The four orchestration policies differ in what π is allowed to read, and when.](../assets/papers/the-intelligence-control-plane-optimizing-intelligence-per-joule-and-per-dollar-for-agentic-tasks/figure-3.jpg)

*Figure · 원문 PDF 5쪽 · Figure 3: The four orchestration policies differ in what π is allowed to read, and when.*

<!-- paper-visuals:end -->

## 한 문장 요약

이 논문은 에이전트 작업의 정확도 요구를 충족하면서 비용이나 에너지를 최소화하기 위해 모델·미들웨어·하드웨어를 함께 선택하고, 로컬 실행 결과에 따라 더 강한 모델로 단계적으로 넘기는 전략을 평가한다.

## 해결하려는 문제

기존의 쿼리당 가격과 모델 순위는 여러 모델 호출과 도구 실행, 실패한 시도를 포함하는 에이전트 작업의 전체 비용을 반영하지 못한다. 특히 후속 모델로 넘어가는 작업은 평균보다 어려워 출력 토큰을 1.7~2.1배 소비하며, 실제 배포에서는 정답 여부를 직접 알 수 없고 동시 실행 작업 간 에너지도 나누어 계산해야 한다. 연구 질문은 주어진 정확도 목표와 소유·배포 조건 아래 어떤 모델, 미들웨어, 기계의 조합이 전체 작업에 드는 달러 또는 줄을 최소화하는가이다.

## 핵심 기여

- 모델, 미들웨어, 기계의 공동 선택 공간을 Intelligence Control Plane으로 정의하고, 그 안의 구체적인 실행 구성을 Intelligence System으로 정리했다.
- TerminalBench V2.1의 18개 모델 계층과 추가 벤치마크를 대상으로 정확도, 비용, 토큰, 측정 가능한 에너지와 지연시간을 비교하는 작업 단위 회계 방식을 제시했다.
- 로컬 모델의 실행 기록을 바탕으로 관찰된 실패만 후속 모델로 넘기는 전략을 평가하고, 정확도·비용·외부 제공자 전송 비율의 절충을 보였다.
- 정확도 목표와 하드웨어 소유 또는 임대 기준에 따라 최저 비용 구성이 달라지며, 고정된 모델 조합보다 재선택 가능한 전략이 중요함을 보였다.

## 접근 방법

* 서비스 수준 요구사항을 만족하는 후보 시스템 중 전체 자원 사용량을 최소화한다.
* 주요 구성은 Qwen3.8-27B를 128GB MacBook Pro M5 Max에서 Q4_0 양자화와 다중 토큰 예측으로 실행하고, 오류·시간 초과·로컬 실행 기록 판정기가 실패로 판단한 작업을 소유한 H200 8개의 GLM-5.3, 필요하면 GPT-6 Astra API로 넘긴다.
* 후속 단계는 이전 실행 기록이 아니라 원래 작업을 새로 받으며, 버려진 선행 작업까지 비용에 포함한다.
* 주 벤치마크인 TerminalBench V2.1은 89개 작업 전체를 Harbor Terminus 2로 5회 실행하고, SWE-bench Verified 500개, GAIA 165개, Terminal-Bench 4.0 66개 작업을 추가 비교한다.
* 전력은 50ms 간격으로 측정해 벽면 전력 기준 에너지로 적분하고 동시 작업에 배분한다.
* 소유 비용은 전력 단가 0.0871달러/kWh의 한계비용으로, 임대 기준은 H200 시간당 4.29달러와 데스크 기기의 3년·가동률 50% 상각 가정으로 계산한다.
* 정확도 제약 아래 총자원을 비교하며, 표의 달러/작업은 성공한 작업만이 아닌 전체 시도 작업당 값이다.

## 주요 결과

- TerminalBench V2.1에서 3단계 로컬 우선 시스템은 정확도 86.3%±5.9%p, 소유 기준 작업당 0.078달러를 기록했다. 작업의 75.1%는 노트북에서 종료되고 7.6%가 외부 제공자까지 도달했다. 외부에 공개된 Claude Fable 5.1 기준점은 91.4%, 작업당 4.15달러로, 정확도는 5.1%p 높고 작업당 비용은 약 53배였다.
- 같은 벤치마크에서 GPT-6 Astra 단독은 정확도 89.4%, 작업당 0.450달러였다. 3단계 시스템과의 정확도 차이는 3.1%p이며, 이 차이의 대응 95% 구간은 [-1.8, 8.1]%p였다. 임대 기준에서는 3단계 시스템이 작업당 0.887달러로 올라가 단독 제공자 모델보다 불리해질 수 있다.
- SWE-bench Verified에서 로컬 우선은 정확도 83.2%, 작업당 0.102달러였고, GLM-5.3부터 시작하면 86.3%, 0.253달러였다. GAIA에서는 각각 74.9%, 0.048달러와 84.8%, 0.133달러로, 로컬의 조용한 오답을 판별하기 어려워 로컬 우선의 정확도 손실이 컸다.
- Terminal-Bench 4.0에서 로컬 모델 단독 정확도는 5.6%에 그쳤다. GLM-5.3에서 시작해 GPT-6 Astra로 넘기는 구성은 정확도 60.0%, 작업당 3.79달러였으며, Astra 단독의 59.6%, 5.46달러와 비교됐다.
- TerminalBench V2.1의 전체 445개 채점 시도에서 오류·시간 제한·실행 기록을 결합한 신호의 실패 분리 AUC는 0.90이었다. 정상적으로 끝난 시도만 보면 실행 기록 판정기는 AUC 0.884였고, 프롬프트 기반 신호는 0.42~0.55였다. 111번의 에스컬레이션 중 32번은 이미 맞힌 시도였다. GAIA의 결합 신호 AUC는 0.60이었다. (§3.3, 표 4). 다른 모집단에서 계산된 0.90과 0.884를 직접 같은 값으로 취급해서는 안 된다.

## 한계

- 저자 명시: 폐쇄형 제공자는 작업별 에너지를 공개하지 않으므로, 해당 단계를 포함한 3단계 시스템의 종단 간 줄 사용량과 폐쇄형 모델 대비 에너지 우열은 알 수 없다.
- 저자 명시: 소유 기준의 한계비용에는 이미 구입한 하드웨어의 취득비가 빠진다. 저트래픽 배포에서는 이 기준이 실제 투자 의사결정에 충분하지 않다.
- 저자 명시: 대표 구성을 선택한 작업 집합에서 성능도 보고했다. 89개 작업을 2,000회 반분한 분석에서 선택된 구성의 선택 구간과 보류 구간 정확도 차이는 1.4%p였다. 이전 40개 조합 그리드에는 별도 보류 집합이 없다.
- 저자 명시: 보안 상태와 프라이버시 속성은 측정하지 않았고, SLA에 따라 구성을 자동 선택하는 계층도 구현하지 않았다. 로컬 실행 비율만으로 보안이나 프라이버시 보장을 주장할 수 없다. (§부록 D, F). 측정한 후보 공간도 전체 가능한 구성의 일부다. (§1, 부록 F). 에너지·정확도 구간은 기본적으로 표본 변동을 나타내며 모든 기계 파라미터 불확실성을 포함하지 않는다. (§부록 F). 임대·소유 비용 비교는 특정 가격과 가동률 가정에 의존한다. (§2.3). 정상 완료된 오답이 많은 작업에서는 실패 신호의 성능이 떨어진다. (§3.1, §3.3). 추가 벤치마크의 결과가 모든 에이전트 워크로드로 일반화됨을 입증하지는 않는다.

## 개발자 관점

- 정확도 하한, 허용 지연, 데이터 이동 조건과 최적화할 비용을 먼저 정의한 뒤 모델·서빙 설정·기계를 함께 선택한다. 가격과 모델이 바뀌면 구성을 다시 평가한다.
- 각 시도의 모델 호출, 도구 호출, 실패, 재시도, 버려진 결과를 추적하고 성공률과 시도당 비용을 함께 기록한다. 성공 작업당 비용이나 에너지는 전체 소비를 성공 건수로 나누어 별도로 보고한다.
- 로컬 우선 전략을 적용하기 전에 실제 워크로드에서 오류·시간 초과·실행 기록 판정의 실패 재현율과 잘못된 에스컬레이션을 검증한다. 정상 종료된 오답이 많거나 로컬 성공률이 낮으면 더 강한 첫 단계를 고려한다.
- 하드웨어의 한계 전력비와 구입·임대·가동률을 포함한 비용을 분리해 계산한다. 배치와 동시성이 에너지 효율을 바꿀 수 있으므로 실제 부하에서 측정한다.
- 재현 시 모델 체크포인트, 양자화, 하네스, 추론 엔진 및 파서·컨텍스트 길이 설정을 고정한다. 본문 부록의 사례에서는 단일 서빙 설정 차이가 정확도를 7.2~27.0%p 바꿨다. 선택용 작업과 최종 평가용 작업도 분리하는 편이 좋다. 외부 전송 전 데이터 정책을 별도로 점검한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트에는 본문 1~10쪽과 일부 부록이 포함되지만 중복·절단이 있으며, 방법의 상세 출처를 담은 부록 B 전체는 확인할 수 없다. 수치는 제공된 본문과 표에서 확인한 값이며 논문과 외부 기준점의 독립적 검증은 수행하지 않았다.
