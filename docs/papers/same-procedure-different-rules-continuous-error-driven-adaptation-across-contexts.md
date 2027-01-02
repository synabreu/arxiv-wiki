# Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across Contexts

- **게시일:** 2027-01-02
- **arXiv:** [2612.51092v1](http://arxiv.org/abs/2612.51092v1) · [PDF](https://arxiv.org/pdf/2612.51092v1)
- **저자:** Haozheng Du, Emily Lu, Hangfeng He
- **분야:** cs.AI
- **선정 점수:** 5.39
- **선정 이유:** 최근성 0.7, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.2, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.1

[← 2027-01-02 목록으로 돌아가기](../daily/2027-01-02.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. How local rules determine the reference output.](../assets/papers/same-procedure-different-rules-continuous-error-driven-adaptation-across-contexts/figure-1.jpg)

*Figure · 원문 PDF 4쪽 · Figure 1. How local rules determine the reference output.*

![Figure 2. SERG architecture and dataflow. Planning selects the policy-specific subgraph. The linked repair strategies guide](../assets/papers/same-procedure-different-rules-continuous-error-driven-adaptation-across-contexts/figure-2.jpg)

*Figure · 원문 PDF 6쪽 · Figure 2. SERG architecture and dataflow. Planning selects the policy-specific subgraph. The linked repair strategies guide*

![Figure 3. Structure of the two knowledge graphs. In type](../assets/papers/same-procedure-different-rules-continuous-error-driven-adaptation-across-contexts/figure-3.jpg)

*Figure · 원문 PDF 7쪽 · Figure 3. Structure of the two knowledge graphs. In type*

<!-- paper-visuals:end -->

## 한 문장 요약

이 논문은 조직마다 다른 정책을 지키면서 공통 업무 절차를 재사용하는 문제를 해결하기 위해, 업무 그래프와 오류·수정 그래프를 이용해 모델 가중치 변경 없이 맥락별 수정 경험을 축적하는 SERG를 제안한다.

## 해결하려는 문제

동일한 업무라도 조직별 정책이 다르므로 한 조직에서 성공한 수정이 다른 조직에서는 규정 위반이 될 수 있다. 기존 경험 축적형 에이전트는 주로 작업 관련성에 따라 기억을 검색하므로, 수정이 검증된 맥락과 그 적용 범위를 명시적으로 구분하기 어렵다. 논문은 SERG가 조직별 정책 충돌에 대응하고, 외부 벤치마크에도 효과가 있으며, 추가 경험으로 미지의 작업 성능을 개선하는지 평가한다.

## 핵심 기여

- 수정 방법뿐 아니라 그 수정이 적용되는 맥락의 범위도 경험에서 판단해야 하는 문제를 범위 지정 절차 학습으로 정의한다.
- 업무 구조와 맥락이 기록된 오류·수정 경험을 두 지식 그래프로 관리하는 학습 없는 교정 계층 SERG를 제안한다.
- 공통 업무와 조직별 상충 정책을 통제하여 평가하는 합성 벤치마크 OrgWorld-Ledger와 OrgWorld-AdOps를 구축한다.
- 세 모델에서 OrgWorld 성능과 정책 준수 개선을, 두 모델에서 외부 벤치마크 성능과 추가 경험의 효과를 평가한다.

## 접근 방법

* Workflow KG는 실행 단계·전이·정책 규칙을 표현하고 문서와 작업 자료로 초기화한다.
* 플래너는 현재 작업에 맞는 활성 부분 그래프를 선택하며, 누락된 단계는 제안하되 검증 전에는 해당 작업에만 둔다.
* 처음에는 비어 있는 Error–Fix KG가 오류 유형과 발생 맥락, 원인, 수정, 실패한 시도 및 결과를 기록한다.
* 준비 단계에서는 실행 검사와 벤치마크 채점 모두를 통과한 수정만 검증된 수정으로 연결하고, 오프라인 추상화기가 유형별 원인과 성공한 조치를 요약한다.
* 테스트 시 원시 준비 단계 사례는 제공하지 않고 요약을 제공하며, LLM 판정기가 현재 증거에 비추어 재사용 가능성을 판단한다.
* 단계별 가드는 기계적 검사와 증거 기반 LLM 판정을 결합하고, 실패 시 제한된 재생성·역추적·재계획을 수행한다.
* 성공적인 탐색에서 발견한 단계와 전이는 별도 업데이터가 업무 그래프에 반영할 수 있다.
* 기본 모델의 가중치는 고정되며, 각 테스트 인스턴스는 동일한 초기 그래프 스냅샷에서 독립적으로 실행된다.

## 주요 결과

- OrgWorld-Ledger는 생성된 500개 중 180개를 사용하며 학습·개발·테스트가 각각 30·30·120개이다. 회사와 시나리오는 분리하되 5개 업무군은 모든 분할에 포함한다. OrgWorld-AdOps는 20개 캠페인을 5·5·10개로 분할하며 테스트의 14,741개 셀을 채점한다.
- OrgWorld-Ledger에서 Gemma·Luna·Sonnet의 더 강한 기본 또는 퓨샷 기준선은 각각 12.5%·29.2%·40.0%이고 SERG는 24.2%·33.3%·49.2%이다. AdOps의 캠페인별 평균 셀 정확도는 각각 24.5%·44.7%·71.3%에서 39.5%·52.5%·77.0%로 상승한다.
- Ledger에서 현지 정책이 기본 절차를 덮어쓰는 23건의 준수 건수는 퓨샷 대비 Luna가 0건에서 12건, Sonnet이 2건에서 17건으로 증가한다.
- AppWorld Test-Challenge의 168개 테스트 작업에서 퓨샷 대비 Luna는 29.8%에서 53.6%, Sonnet은 47.6%에서 60.1%로 상승한다. SpreadsheetBench 2의 테스트 100건에서 기본 SWE-agent 대비 전체 작업 통과율은 Luna가 29.0%에서 34.0%, Sonnet이 32.0%에서 37.0%로 상승한다.
- 학습 데이터에 개발 데이터 경험을 추가하면 OrgWorld의 6개 모델·벤치마크 조합 중 5개가 개선되고 1개는 동률이다. 수정 추상화를 제거하면 평가한 두 모델 모두에서 네 벤치마크의 성능이 하락하며, 가장 큰 하락은 Sonnet의 Ledger 성공률 49.2%에서 30.8%이다. 업무 그래프 업데이트의 효과는 일관적이지 않다.

## 한계

- 저자 언급: 합성 조직은 규칙의 실제 범위를 통제할 수 있지만 현실성, 레이블 정확성, 다양성 및 생성 모델 계열에 대한 편향 우려가 있다.
- 저자 언급: 실행 검사를 통과한 수정도 다른 맥락에 적용되면 오류를 일으킬 수 있다. 실제 사례에서 가드가 올바른 추출을 잘못 거부한 뒤 수정하여 AdOps 점수가 18/18에서 12/18로 하락했다.
- 실험 범위: 준비 단계의 검증된 수정은 벤치마크 채점기의 정답 판정을 이용해 선별한다. 정답 채점기가 없는 실제 배포에서 동일한 품질의 수정 저장소를 확보할 수 있는지는 입증되지 않았다.
- 실험 범위: 테스트 인스턴스는 동일한 초기 스냅샷에서 독립 실행되므로, 테스트 작업 간 경험을 계속 전달하는 장기 온라인 배포나 망각을 직접 검증하지 않았다. 개발 경험 추가의 효과도 외부 벤치마크의 모든 지표에서 단조 증가하지는 않았다. 예를 들어 AppWorld Normal에서 Sonnet의 점수는 0.6%p 하락했다. 또한 퓨샷 기준선과 달리 SERG는 개발 분할 실행 경험까지 활용하므로 전체 교정 계층의 비교와 개별 구성 요소의 효과를 구분해야 한다. 논문은 이 구분을 위해 별도의 제거 실험을 제공한다.

## 개발자 관점

- 재현 시 Ledger는 조직과 시나리오를 모두 분리하고, AdOps는 캠페인별 셀 정확도를 계산한 뒤 캠페인에 동일한 가중치를 적용해야 한다. 가중 평균 셀 정확도와 혼동하면 안 된다.
- 수정 기록에는 오류 유형뿐 아니라 조직, 근거, 실행 단계, 성공·실패한 조치를 함께 남기고, 검색된 교훈을 무조건 적용하지 말고 현재 정책 증거와 대조해야 한다.
- API 성공 응답만으로 업무 성공을 판정하지 말고 생성된 객체를 다시 읽어 요청과 계획에 맞는지 검사해야 한다. 논문의 송장 사례에서는 모든 API가 HTTP 200을 반환했지만 계획한 품목 분리가 누락됐다.
- 비용 평가에는 테스트뿐 아니라 경험 수집과 그래프 구축 비용을 포함해야 한다. OrgWorld에서는 SERG가 퓨샷보다 테스트 토큰을 적게 썼지만, 일반적으로 기본 에이전트보다는 많이 썼다. SpreadsheetBench 2에서는 기본 대비 테스트 토큰이 Luna 약 14.5%, Sonnet 약 10.2% 증가했다.
- 재무 등 중요한 변경 작업에는 대상 확인, 권한 승인, 독립 검증과 사람의 감독을 추가해야 한다. 단계 가드의 수용은 운영상 판단이지 최종 정답이나 정책 준수의 보증이 아니다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 1~19쪽의 추출 텍스트와 표·부록을 근거로 했으며 외부 원문이나 구현을 독립 검증하지 않았다. 그림으로만 표시된 일부 준비 단계 토큰의 정확한 수치는 추출 텍스트에서 판독하기 어려워 제시하지 않았다.
