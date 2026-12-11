# AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems

- **게시일:** 2026-12-11
- **arXiv:** [2612.17228v1](http://arxiv.org/abs/2612.17228v1) · [PDF](https://arxiv.org/pdf/2612.17228v1)
- **저자:** Yueli He, Haotai Weng, Aavyan Kapoor, Eugene Wu, Nairen Cao, Qian Xie
- **분야:** cs.LG, cs.AI, cs.MA, cs.SE
- **선정 점수:** 6.48
- **선정 이유:** 최근성 1.0, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 1.1, 학술 신호 0.8, 오픈 웨이트·주요 연구조직 신호 0.6

[← 2026-12-11 목록으로 돌아가기](../daily/2026-12-11.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Single-objective Gittins on HotpotQA. The two curves show the estimated mean token-level F1 over all 200](../assets/papers/agentopt-v02-technical-report-cost-efficient-multi-objective-client-side-optimization-for-llm-agent-systems/figure-1.jpg)

*Figure · 원문 PDF 3쪽 · Figure 1: Single-objective Gittins on HotpotQA. The two curves show the estimated mean token-level F1 over all 200*

![Figure 2: HotpotQA replay with CC-Gittins, the multi-objective mode labeled Gittins in the interface. The 13 recommen-](../assets/papers/agentopt-v02-technical-report-cost-efficient-multi-objective-client-side-optimization-for-llm-agent-systems/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2: HotpotQA replay with CC-Gittins, the multi-objective mode labeled Gittins in the interface. The 13 recommen-*

<!-- paper-visuals:end -->

## 한 문장 요약

AgentOpt v0.2는 평가비용과 배포비용의 결합을 이용하는 Cost-Coupled Gittins(CC-Gittins) 기반 탐색으로 LLM 에이전트 워크플로우의 전체 모델 할당에 대해 품질-비용 Pareto 추천을 제공해 평가비용을 줄이는 클라이언트측 다목표 최적화 도구다.

## 해결하려는 문제

에이전트형 워크플로우에서 각 역할(role)에 모델을 할당할 때 최종 작업 품질과 배포 비용을 모두 비교하려면 완전한 할당(assignment)을 평가해야 한다. 역할 수와 후보 모델 수가 늘어나면 가능한 할당 조합이 기하급수적으로 증가해 완전 평가(모든 할당 × 모든 질문)가 매우 비싸지고 비현실적이다. 이전 v0.1은 단일 목적(quality 또는 가중합) 탐색만 지원해, 개발자가 비용-품질 사이의 명확한 무역오프(예: 예산별 선택)를 직관적으로 얻기 어렵다.

## 핵심 기여

- AgentOpt v0.2 소프트웨어: 모델 호출 추적, 토큰·지연·비용 추정, 탐색 제어(버짓·동시성·캐시·중단·재개)와 대화형 인터페이스를 포함한 프레임워크-중립적 클라이언트측 평가·선택 도구.
- 다목표 Pareto 추천 추가: 작업 품질과 배포 비용을 동시에 고려하는 추천 집합을 반환하도록 기능 확장.
- Cost-Coupled Gittins (CC-Gittins) 알고리즘 제안·적용: 평가비용과 배포비용의 결합(coupling)을 활용해 어떤 할당을 다음에 평가할지 결정하는 비용-감응형 Gittins 인덱스 기반 할당 전략.
- 대규모 오프라인 재생 실험(동반 연구): 8개 벤치마크(역할 2~5개, 최대 1,681개 후보 할당)에 대한 재생으로 제한된 비용 지점에서 Pareto 복원 정확도를 보고(정밀도·재현율 수치 제공) 실무 유효성 입증.
- 재현성·운영성 지원: 대화형 Pareto Explorer, REPRODUCE.md, 결과 업로드/공유·체크포인트 재개 기능 및 실사용 예제 제공.

## 접근 방법

* AgentOpt v0.2는 기존 워크플로우(Agent 클래스)와 평가 데이터, 채점 함수, 역할별 후보 모델 목록을 받아 각 할당(역할→모델 매핑)을 벤치마크 질문 하나에 대해 실행해 점수·토큰·지연을 기록한다.
* 핵심은 ModelSelector와 추적기(tracker): 추적기는 HTTP 모델 호출을 할당·질문 단위로 귀속시키고 입력/출력 토큰·API 지연을 기록해 모델별 가격으로 평가비용과 배포비용(질문당 평균 추정)을 산출한다.
* 탐색 절차는 다음과 같다.
* 1) 모든 할당을 소규모 워밍업 배치로 먼저 평가해 초기 점수·비용 추정치를 얻는다.
* 2) Gittins 인덱스(단일 목적 모드)는 관찰된 점수와 불확실성, 워밍업에서 추정한 질문당 달러 비용(기본 cost_scaling_factor=1e-4로 스케일)과 lambda_cost(비용 패널티)를 반영해 다음 평가할 할당을 선택한다.
* 3) 다목표 모드(CC-Gittins)에서는 한 컨트롤러가 품질을, 다른 컨트롤러가 낮은 배포비용을 각각 추구하며 번갈아가며 할당을 선택하고 두 컨트롤러 모두 각 배치 관찰로부터 추정치를 갱신한다.
* 4) 부분적으로 평가된 할당은 불확실성을 반영해 품질은 보수적으로 하향 조정하고 비용은 상향 조정하여 추천 집합(보수적 추정치 기반 Pareto 전선)을 구성한다.
* 운영적 제어로는 관찰 수 기준 예산(observation_budget_fraction), 평가비용 기준 소프트 달러 한도(max_search_cost_usd), 응답 캐싱, 병렬성(max_concurrent, parallel 옵션), 일시정지/완료/재개 및 체크포인트 재사용 등이 있다.
* 전체 수학적 추정 절차와 일부 세부는 동반 논문(참고 문헌)에서 추가로 설명됨.

## 주요 결과

- 동반 연구의 오프라인 재생: 8개 품질–비용 벤치마크(역할 2~5개, 최대 1,681개 후보 할당)에 대해 평가(완전 행렬은 참조 전선(reference frontier) 정의).
- 표 2(문서)에 보고된 체크포인트별 (10% 및 30%의 완전 평가 비용에 해당) 정밀도·재현율(20개 시드 평균): 예) HotpotQA(후보 100): 10%에서 정밀도 97%, 재현율 58% / 30%에서 정밀도 99%, 재현율 74%. MathQA(100): 10% 정밀도 94% 재현율 51% / 30% 정밀도 96% 재현율 65%. (문서에 Bing Query Logs, BIRD Dev, BIRD Mini-Dev, Restaurant Test/Valid, Stack Overflow 등 다른 벤치마크의 숫자 표로 제시됨).
- 초록·요약 수치: 동반 연구 재생에서 30% 지점의 평균 정밀도 범위는 벤치마크별로 약 82%–100%, 평균 재현율 범위는 65%–100%로 보고됨(논문 본문과 동반 연구에서 집계한 값).
- HotpotQA 사례: 다목표(=CC-Gittins) 재생이 200문항 행렬에서 50% 평가 한도(10,000/20,000 셀)까지 접근했을 때 기록된 평가비용은 $16.6886(전체 완전 평가비용의 26.7%). 선택된 추천(팀 예산 $0.001/query)은 Qwen3 Next 80B A3B 계획자 + gpt-oss-120b 해결사로, 이 조합은 평균 F1 71.83 (0–100 기준), 배포비용 $0.639 per 1,000 queries, 서버측 모델 시간 3.1 s/query였고, 전체 행렬 검증에서 예산 내 조합 중 가장 높은 F1을 가짐.
- 회고적(레트로스펙티브) 분석: 특정 체크포인트(참조 전선의 적절 범위를 덮는 시점)에서 평균 평가비용은 $9.93로 완전 평가비용 $62.58보다 84.1% 절감되었고, 평균 정밀도는 97.66%, 평균 재현율은 64.33%였음(문서 본문 인용).

## 한계

- 저자 언급: v0.2는 (model, harness) 조합 선택을 포함하지 않으며 v0.2.1에서 확장할 계획이라고 명시함(즉, 하네스·실행환경 결합 탐색 미지원).
- 저자 언급: 온라인 검색 중에는 완전 행렬에서 정의되는 참조 전선(full-data reference frontier)을 사용할 수 없어 회고적 평가는 오직 사후(offline) 비교에만 가능함(완전 전선은 검색중 이용 불가).
- 확인된 제약(본문에서 확인 가능): CC-Gittins와 AgentOpt 작동에는 질문당 토큰 사용량 기록과 모델 가격 정보가 필수이며, 패키지가 알지 못하는 모델의 요금은 개발자가 model_prices로 제공해야 함—즉 정확한 토큰-기반 비용 추정에 의존함.
- 확인된 제약: 일부 체크포인트에서 추천이 보수적 추정에도 불구하고 테스트(held-out)에서 지배당할 수 있음. 문서 예로 Restaurant의 held-out 평가에서는 30% 지점에서 평균 정밀도 48%·재현율 67%로, 검색 추천이 테스트 분할에서 항상 최적은 아니었음(본문에서 보고). 이는 검색 데이터 분할·질문 선택에 민감함을 시사함.  


## 개발자 관점

- 대표성 있는 평가 쿼리셋을 사용하라: 검색과 최종 배포 환경에서의 실제 쿼리 분포가 다르면 추천이 배포 성능을 잘 반영하지 못할 수 있으므로 벤치마크는 대표 쿼리로 구성해야 함.
- 토큰 사용량과 모델 가격을 정확히 제공하라: CC-Gittins는 토큰 기반 비용 추정에 의존하므로 모델 요금(model_prices)을 제공하지 않으면 정확한 평가·추천이 어렵다.
- 검색비용(평가비용)와 배포비용을 구분해 예산을 설정하라: max_search_cost_usd(소프트 달러 한도)와 observation_budget_fraction(관찰 수 기준)을 적절히 조합해 워밍업·적응 배치를 고려한 예산 계획을 세워야 함.
- 캐시·병렬성·재개 기능을 활용하되 부작용을 이해하라: 응답 캐시는 동일 응답 재사용으로 검색비용을 낮추지만 원래의 토큰 사용·지연을 재사용하여 배포 추정치에 영향(긍정적 또는 부정적)을 줄 수 있다. 병렬 실행은 경과시간을 단축하지만 비용 계정은 보존됨. 체크포인트 재개로 이미 완료된 평가를 재사용할 수 있음.
- 보수적 추정치를 검토하고 배포 전 검증하라: AgentOpt는 부분평가 할당에 대해 품질을 하향·비용을 상향 조정한 보수 추정치를 제공하므로 추천을 선택할 때 그 수치를 확인하고, 선택 후에는 고정한 할당을 별도 홀드아웃 쿼리로 검증하라(문서 권고).  


**근거 범위:** 이 분석은 제공된 논문 PDF 본문(페이지 1–8)에 근거하여 작성되었으며, 수치·문구는 본문과 그 표·예시에서 직접 추출한 항목만 포함했습니다. 알고리즘의 수학적 세부 추정 절차와 일부 파라미터(정식 유도·전체 코드 수준 구현)는 동반 논문(참조)과 저장소 문서(REPRODUCE.md)에 상세히 설명되어 있어 본문만으로 완전 복원할 수 없는 부분이 있음을 명시합니다.
