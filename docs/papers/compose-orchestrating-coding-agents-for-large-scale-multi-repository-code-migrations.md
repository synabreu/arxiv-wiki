# Compose: Orchestrating Coding Agents for Large-Scale Multi-Repository Code Migrations

- **게시일:** 2026-12-06
- **arXiv:** [2612.06202v1](http://arxiv.org/abs/2612.06202v1) · [PDF](https://arxiv.org/pdf/2612.06202v1)
- **저자:** Pantazis Deligiannis, Rahee Ghosh Peshawaria, Gabriela Martinez Sanchez, Galen Hunt
- **분야:** cs.SE
- **선정 점수:** 3.21
- **선정 이유:** 최근성 0.5, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.5, 개발자 관심 0.9, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-06 목록으로 돌아가기](../daily/2026-12-06.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: A transform contract records the user’s migration](../assets/papers/compose-orchestrating-coding-agents-for-large-scale-multi-repository-code-migrations/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: A transform contract records the user’s migration*

![Figure 2: Compose coordinates coding agents to migrate one](../assets/papers/compose-orchestrating-coding-agents-for-large-scale-multi-repository-code-migrations/figure-2.jpg)

*Figure · 원문 PDF 2쪽 · Figure 2: Compose coordinates coding agents to migrate one*

![Figure 3: Migration workflow in Compose. (a) The coordinator schedules workers to transform the target repositories, with one](../assets/papers/compose-orchestrating-coding-agents-for-large-scale-multi-repository-code-migrations/figure-3.jpg)

*Figure · 원문 PDF 3쪽 · Figure 3: Migration workflow in Compose. (a) The coordinator schedules workers to transform the target repositories, with one*

<!-- paper-visuals:end -->

## 한 문장 요약

Compose는 사용자 작성의 구조화된 'transform contract'를 중심으로 다수 저장소에서 LLM 기반 코딩 에이전트를 조정해 저장소별 문맥에 맞게 코드 마이그레이션을 수행하고, AST 기반의 결정론적 편집 그룹화와 LLM 기반 의미적 군집화를 통해 대규모 변경을 리뷰·반복할 수 있게 하는 시스템이다.

## 해결하려는 문제

대규모·다중 저장소 코드 마이그레이션은 플랫폼·의존성·아키텍처 변경으로 반복적으로 발생하지만, 각 팀이 독립적으로 수행하면 동일한 추론·수정·검증 작업이 중복되고 완료 시점이 팀 일정에 의존한다. LLM·코딩 에이전트는 저장소별 문맥에 맞게 수정할 수 있으나, 사용자(또는 중앙팀)는 각 저장소에서 에이전트가 무슨 변경을 했는지, 검증이 통과했는지, 변경이 수용 가능한지(리뷰)를 개별적으로 조정·확인해야 하며, 단순한 저장소별 PR 검토는 여러 저장소에 걸쳐 반복되는 유사 편집을 비교·요약하기 어렵다.

## 핵심 기여

- Compose 시스템 설계: 사용자 지시에서 구조화된 transform contract를 만들고 이를 시드로 다중 저장소에 걸쳐 코딩 에이전트를 조정·관리하는 워크플로우를 제안함.
- Transform contract 사양: goal, scope, requirements, patterns(expected/forbidden/snippets), validations, capabilities의 6개 섹션으로 마이그레이션 의도·검증·제약을 구조화하여 반복 실행·기록 가능하게 함.
- 결정론적 편집 그룹화: 각 캡처된 변경에 대해 Tree-sitter 기반 AST code-shape와 change facts(비교 텍스트)를 이용해 기계적으로 유사한 편집들을 동일 edit group으로 묶는 방법을 제시함(언어 불가시 텍스트 파서 폴백).
- 의미적 군집화 및 리뷰 계층화: edit group들을 LLM에 의해 의미적 클러스터(semantic cluster)로 묶어 계층적 리뷰 뷰를 제공하고, 리뷰 피드백을 다음 반복 실행에 반영하는 순환적 워크플로우를 구현함.
- 대규모 평가: 10개의 과거 오픈소스 마이그레이션(8개 언어)과 내부 SDK 마이그레이션(350개 저장소)을 통해 시스템 동작·그룹화·검증 성과를 실증적으로 평가함.

## 접근 방법

* 아키텍처 및 실행 절차(본문 기준):
* 입력/계약: 사용자는 자연어 지시로 transform contract 작성(Goal, Scope, Requirements, Patterns, Validations, Capabilities).
* 대상 대상목록(.compose.targets.json)에서 타깃 저장소를 선택하고 실행을 승인한다.
* 스케줄링/세션: 변환 코디네이터가 선택된 각 타깃에 대해 작업을 큐에 넣어 최대 동시 N개까지 병렬로 할당.
* 쓰기 범위가 겹치는 대상은 직렬로 처리하여 충돌 방지.
* 각 타깃은 별도의 영속적 에이전트 세션을 할당받아 로컬 문맥을 유지.
* 에이전트 편집 패스: 각 타깃 에이전트는 계약을 시드로 저장소를 검사하고 로컬 문맥에 맞게 편집을 수행.
* 편집은 여러 자동화된 패스(edition pass)로 이루어지며, 각 패스 뒤에 결정론적 연속/중지 룰을 적용해 추가 패스 필요 여부를 판단.
* 증거 캡처 및 검증: 각 편집 패스 후 변경을 Git 패치로 캡처하고(리포지토리·패스 시점 기록), 에이전트의 도구 호출과 검증 명령 및 출력(빌드/테스트 등)을 기록해 계약에 정의된 검증과 매칭.
* 패턴(기대/금지) 매칭과 LLM 기반 평가도 함께 실행하여 보조적 소명 수집.
* 결정론적 편집 그룹화: 변경된 코드 영역을 Tree-sitter로 파싱(가능 시)하여 코드 shape(구문 노드 타입·필드·순서, 리프 텍스트는 별도)과 change facts(정확한 before/after 텍스트·연산종류)를 구성.
* 편집 그룹화 기준은 (1) 정규화된 before/after code shapes 일치, (2) edit kind 일치, (3) 순서화된 change facts 전체 일치, (4) 관련 패턴 발견(식별자·상태·사유) 일치.
* Tree-sitter 미지원 언어는 텍스트 기반 대체.
* 의미적 군집화: 각 edit group에서 대표적 변경 예시(그룹당 최대 5개)를 취합해 LLM에 입력하고, 마이그레이션 목표를 문맥으로 제공하여 관련 edit group들을 의미적 클러스터로 묶음.
* 클러스터에 라벨·설명 생성.
* 부모 클러스터(최대 1단계 상위)는 모든 타깃 실행 종료 후 생성.
* 리뷰 및 반복: 리뷰 UI(캔버스/CLI)에서 계층적 뷰를 제공, 사용자는 semantic cluster, edit group, 개별 발생 위치 단위로 승인(approve) 또는 수정요청(request corrections) 가능.
* 피드백은 다음 승인된 iteration에서 각 타깃 에이전트에 전달되어 재실행에 반영.
* 운영/내구성: 각 타깃 진행 상태·증거·검증결과는 독립적으로 저장되어 중간 실패/중단 시에도 다른 타깃 결과를 유지.
* 실패한 작업은 자동 재시도하지 않고 기록을 남김.
* 배치/병렬화 제어: 클러스터링·군집화는 편집이 계속되는 동안 병렬로 수행하되, 결과를 승인하기 전에 입력이 현재 상태와 일치하는지 검증.
* LLM 요청은 모델 컨텍스트 한계에 따라 배치 분할.
* 정책/능력 제어: contract의 capabilities에 따라 서브에이전트·스킬·MCP 서버를 선택하고 사용하되, MCP는 읽기 전용 등 작업 정책에 따름.

## 주요 결과

- 평가 구성: 10개 과거 오픈소스 마이그레이션(여러 언어)과 내부 parser SDK 마이그레이션(350 리포지토리). 모든 실험은 GPT-6.1 Sol(High reasoning effort)로 실행했다고 본문에 명시됨.
- 오픈소스 마이그레이션(첫 반복 결과): 10건 중 6건은 첫 iteration에서 모든 핵심 요구사항을 충족. 나머지 4건(deck.gl, Kubernetes, Netty, Roslyn)은 일부 요구사항만 충족(예: deck.gl 3/6, Kubernetes 3/5, Netty 3/5, Roslyn 4/5)하며 리뷰 피드백으로 후속 반복에서 완료됨. 연구진은 각 프로젝트의 CI 검증(본문에 명시된 각 프로젝트의 CI 명령들)을 실행했고, 본문에서 "우리가 실행한 모든 체크는 통과했다"고 보고함.
- 오픈소스 편집·그룹화 전체 통계(첫 반복): 27,766개의 추가·삭제된 라인(합계) → 2,826개의 edit groups, 428개의 semantic clusters(평균 약 10라인/그룹, 약 6.6그룹/클러스터). 편집의 반복성 비율은 마이그레이션 종류에 따라 달라짐(예: Podman 89.3%, Kubernetes 83.2%, rust-libp2p 72.0%, deck.gl 71.0%; 낮은 경우 Roslyn 10.4%, Streamlit 22.4%). 예시: Kubernetes는 418 이관된 파일을 129 edit groups로 축소.
- SDK 마이그레이션(350 저장소): 첫 iteration에서 350 타깃 모두에 대해 변경 생성, 66 타깃은 1회 초과 편집 패스; 285/350(81%) 타깃이 빌드 및 코퍼스 회귀(corpus) 체크를 통과. 남은 65개 타깃 중 64개는 코퍼스 테스트 실패(그중 4개는 빌드도 실패), 1개는 코퍼스 타임아웃. 첫 iteration 소요 시간 총 4시간 45분(멀티타깃 마이그레이션 2h50m + 자동 리뷰(편집 그룹화·의미적 군집화) 1h55m) — 준비·수동 리뷰·후속 작업 시간은 제외. 결과로 4,036 편집 발생(occurrences)을 11개의 edit groups로 묶었으며, 상위 7개 그룹이 전체의 99.6%(4,020 occurrences)를 차지함(긴 꼬리: 4개 그룹 합 16 occurrences).
- 리뷰 관련 관찰: Compose의 계층적 뷰는 반복적인 편집을 묶어 리뷰 비용을 줄였고, 각 발생은 캡처된 패치와 연계되어 특정 저장소·리비전의 컨텍스트를 직접 검사 가능. 리뷰 피드백은 후속 iteration에 반영되어 미완료 마이그레이션을 완료시킴(오픈소스 4건과 SDK 사례에서 확인).

## 한계

- 저자가 논문에서 직접 언급한 한계: Compose는 도메인 전문가 사용자에 의존한다 — 계약 작성·정제와 리뷰에서 코드베이스·마이그레이션 전문지식이 필요하며, 계약을 처음부터 완전하게 만들기보다는 반복적으로 정제하도록 설계되어 있음(섹션 6.1). 편집 그룹화가 동일한 구문·사실을 공유한다고 해서 모든 발생이 동일하게 정당화되는 것은 아니며, 대규모 그룹 내에 문맥상 예외가 숨어있을 수 있음(섹션 6.2). 의미적 관련성은 편집 사이의 인과관계(어떤 편집이 다른 편집을 요구했는지)를 자동으로 보장하지 못함(섹션 6.3). 또한 패턴 매칭과 기록된 검증은 행동적 정합성(behavioral correctness)을 자체로 증명하지 못함(본문 여러 부분).
- 본문 실험·설계 기반에서 확인되는 제약(합리적으로 추론 가능한 제한): 계약과 검증은 프로젝트 CI 명령·패턴에 의존하므로 프로젝트별 검증 깊이(단위테스트·통합테스트·시스템테스트 차이)에 따라 보장 수준이 달라짐. Tree-sitter 기반 파싱을 사용하나, 언어별 문법 미지원 시 텍스트 폴백을 사용하므로 구문 정보가 제한된 언어에서는 그룹화·분석 품질이 저하될 가능성 있음. LLM 기반 군집·설명·의사결정(예: 의미적 군집화, 리뷰 요약)은 모델 컨텍스트·배치 정책과 품질에 민감하며, 모델 호출 비용 및 토큰 한계가 대규모 마이그레이션에서 실용성·비용에 영향을 미칠 수 있음(본문에서 배치·컨텍스트 한계 언급). 평가 범위는 10개의 오픈소스 사례와 하나의 내부 SDK 케이스에 국한되어 있어 다른 유형의 마이그레이션·리포지토리 규모·정책 환경에서 일반화에는 한계가 있음.

## 개발자 관점

- 재현·구성: 실험은 transform contract(Goal/Scope/Requirements/Patterns/Validations/Capabilities)를 작성하는 워크플로우 중심이며, 동일한 계약·타깃 선택을 고정한 채 iteration을 재실행할 수 있도록 설계되어 있어 재현 가능. 각 타깃의 변경은 Git 패치로 캡처해 증거를 영속화하므로 리뷰·재생성 재현이 쉽다.
- 파싱·언어 지원: 결정론적 편집 그룹화는 Tree-sitter 구문 정보를 전제로 하므로 대상 언어에 대한 Tree-sitter 문법 확보가 구현상 유리. 미지원 언어는 텍스트 폴백으로 동작하므로 품질 저하 가능성 고려 필요.
- 스케일·병렬화·충돌 제어: 코디네이터는 최대 동시 N 작업과 쓰기 범위 겹침(오버랩) 검사로 병렬성 제어. 배포 시에는 쓰기 범위(예: glob 패턴) 설정이 올바르게 정의되어야 병렬 충돌을 방지할 수 있다.
- 검증 통합: Compose는 에이전트의 도구 호출(빌드/테스트 명령)을 관찰해 계약의 validations과 매칭하므로, 프로젝트의 CI/빌드 스크립트와 검증 명령을 계약에 명시하고 에이전트가 해당 명령을 실행하도록 해야 정확한 검증 증거가 남음.
- 모델·비용·운영: 대규모 클러스터링·편집 생성·리뷰는 LLM 호출과 배치 처리를 필요로 하며, 본문에서 GPT-6.1 Sol(고추론 노력)을 사용했다. 비용·지연(예: SDK 사례 총 4h45m)은 모델 호출 수와 병렬 처리 정책에 민감하므로 실무 배포 시 모델 비용·지연·토큰 제한을 설계에 반영해야 함(클러스터링 배치·요청 분할 명시). 또한 MCP/서브에이전트 사용은 호스트 가용성과 워크스페이스 정책에 의존하므로 운영 환경의 권한·정책을 사전에 정리해야 함(본문의 capabilities 설명).」「리뷰·안전성: Compose는 변경 근거(패치·검증 결과·패턴 평가)를 저장하고 리뷰 캔버스에서 승인/수정 요청을 범위별로 줄 수 있게 함. 하지만 자동 적용 전에는 반드시 도메인 전문가 리뷰를 권장하고, 편집 그룹 내 문맥적 예외를 탐지하기 위한 추가 검사(정적분석·추적된 의존성 검사 등)를 통합하는 것이 안전함."],

**근거 범위:** 논문 PDF 본문 기반 분석입니다. 모든 진술은 제공된 PDF 본문에서 직접 확인 가능한 내용에 근거합니다(표 1, 섹션별 설명, 사례 평가, SDK 마이그레이션 수치 등). 구현의 상세 파라미터(내부 프롬프트 텍스트, 모델 하이퍼파라미터, 운영 임계값, 비용 수치 등)나 PDF에 명시되지 않은 추가 실험 결과는 생성하지 않았습니다.
