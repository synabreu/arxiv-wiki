# UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization

- **게시일:** 2026-12-07
- **arXiv:** [2612.07926v1](http://arxiv.org/abs/2612.07926v1) · [PDF](https://arxiv.org/pdf/2612.07926v1)
- **저자:** Xinyu Guo, Zelin Zhao, Cassie S. Mitchell, Yongxin Chen
- **분야:** cs.AI
- **선정 점수:** 4.81
- **선정 이유:** 최근성 0.5, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.5, 학술 신호 0.9, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-07 목록으로 돌아가기](../daily/2026-12-07.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: The UnderPar pipeline. Preprocessing edits each proof by rule, with no model. In the golf](../assets/papers/underpar-a-budget-capped-llm-agent-harness-for-lean-proof-optimization/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: The UnderPar pipeline. Preprocessing edits each proof by rule, with no model. In the golf*

![Figure 2: Delta conversations. Left: the full prompt repeats the turn message. Middle: the delta](../assets/papers/underpar-a-budget-capped-llm-agent-harness-for-lean-proof-optimization/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2: Delta conversations. Left: the full prompt repeats the turn message. Middle: the delta*

![Figure 3: A call by turn of the agent session, with the full prompt and with delta conversations (same](../assets/papers/underpar-a-budget-capped-llm-agent-harness-for-lean-proof-optimization/figure-3.jpg)

*Figure · 원문 PDF 8쪽 · Figure 3: A call by turn of the agent session, with the full prompt and with delta conversations (same*

<!-- paper-visuals:end -->

## 한 문장 요약

UnderPar는 OpenRouter/Claude Opus 5.5 예산(문제당 US$3) 제약 하에서 Lean 4 증명들의 길이와 elaboration(heartbeat) 비용을 줄이되 명제는 보존하도록, 델타 대화 재사용, 모델 호출 없이 동작하는 규칙 기반 탐색, 코퍼스별 특화 에이전트 조합으로 증명을 최적화하는 에이전트 하니스다.

## 해결하려는 문제

자동화된 증명 리팩터링에서 대형 언어모델(LLM)을 에이전트로 쓸 때 모델 호출 비용이 크고 반복 컨텍스트가 입력 비용을 증가시키며, 또 모델 호출 없이도 얻을 수 있는 단순 편집 기회들이 존재한다. 연구 질문은 '문제당 고정된 저예산(US$3) 안에서 증명의 문장을 보존하면서 길이(token 수)와 elaboration 비용(heartbeats)을 유의미하게 줄일 수 있는 실용적 파이프라인을 어떻게 설계하나'이다.

## 핵심 기여

- 델타 대화(delta conversation) 설계와 비용-측정: 대화의 불변 접두(prefix)를 캐시로 재사용하고 각 턴에서 추가된 정보만 append하여 공급자 청구를 줄이는 기법을 도입하고 실측으로 비용/토큰 이득을 보고함.
- 규칙 기반(rule-based) 검색/전처리: 모델을 호출하지 않고 8개 편집 계열(예: 타입 제거, 폼 교체, 블록 닫기 등)을 순차적으로 적용해 컴파일과 점수 개선이 나는 편집만 채택함으로써 모델 예산을 절약함.
- 코퍼스별(category-specialized) 에이전트 구성: 6개 코퍼스별로 단계, 에이전트의 초점(foci), 프롬프트 우선순위 등을 달리해 문제군 특화 성능 향상을 도모함.
- 지출(ledger) 제어와 예약 메커니즘: 모델 호출 전 보수적 예약(reservation)과 출력 토큰 한도 축소로 문제당 US$3 예산을 엄격히 지키는 메커니즘을 설계·적용함.
- 공개 재현성: 코드와 환경 고정(Lean 트리, 파이썬/패키지 고정 등), fake OpenRouter 테스트 스텁 등으로 유료 모델 없이 파이프라인을 점검할 수 있게 함.

## 접근 방법

* UnderPar 파이프라인은 (1) 전처리: 주석·공백 제거와 규칙 기반 검색(rule-based search)을 먼저 돌려 모델 호출 없이 증명을 축소·개선하고, (2) 골프 단계(golf step): 세 종류의 에이전트(속도/length/로컬 등 초점)를 병렬로 운용해 Claude Opus 5.5에 후보 패치를 요청하며 각 턴은 예약(ledger)에 의해 문제별 남은 예산을 확인한 뒤 전송하고, (3) 판정(Lean gate): 후보가 측정된(toolchain) 트리에서 컴파일되고 지역 점수(local score)가 올라야 승격(promote)시키는 절차로 구성된다.
* 주요 세부: 델타 대화는 각 세션에서 처음 보낸 불변 프롬프트 접두를 캐시로 남기고 이후 턴은 추가 정보(마지막 결과·변경된 current best·노트·예산 라인)만 append해 공급자 캐시 읽기 비용을 활용한다.
* 규칙 기반 검색은 8개 편집 계열을 라운드 방식으로 제안·필터·병합하며 컴파일·점수 기준으로 보존한다.
* 모델 관련 설정은 Claude Opus 5.5 단일 모델만 사용(Thinking adaptive, effort high/medium, max_tokens 16,000 → near-cap 축소), 모든 모델 호출은 OpenRouter의 청구 단가(입력 US$4/M, 출력 US$20/M, 캐시 쓰기 US$5/M, 캐시 읽기 US$0.2/M)에 따라 사전 예약 및 사후 정산한다.

## 주요 결과

- 제출 성과: 제출물(47개 보고 런 + 이전 런 13개 합산)은 리더보드 합산 점수 84.71%를 달성(길이 감소 74.04%, heartbeat 감소 80.08%, zero-shot 100%)했다고 보고함(초록 및 본문).
- 모델 지출: 47문제에 대해 총 1,250 모델 호출, OpenRouter 리스트 가격 기준 총비용 US$116.96, 문제당 평균 US$2.49, 최대 US$2.86로 모든 문제가 US$3 한도 내에 있었음(섹션 3, 부록 A).
- 델타 대화 측정: 동일 47문제의 연속 실행 비교에서 평균 입력 토큰은 턴당 16,152 → 20,096(+24%)로 증가했으나 평균 입력 비용은 3.04 → 2.75 미센트로 약 10% 감소. 표준 요율로 청구된 uncached 입력 토큰은 턴당 5,793 → 175로 크게 감소(섹션 5.1, 표 4).
- 규칙 기반 전처리 효과: 전처리(정리 + 규칙 검색)는 모델 호출 전에도 47문제 중 44문제를 개선했고, 전체 평균 로컬 점수를 33.17 → 39.76으로 끌어올림. 전처리로 토큰 평균 -12.1%, heartbeats 평균 -7.6% 감소(섹션 5.2, 표 7).
- 규칙 편집별 통계(단일-편집 후보 컴파일 158,682건): 'type'(stated type 제거) 편집은 2,153건 컴파일 중 43.7%가 개선(941건)으로 높은 효율을 보였고, 'form' 19.0%(3,029건), 'block'은 컴파일 수(55,869건)는 많았으나 개선은 18건(0.03%)으로 낮음(부록 D, 표 10). 전체 규칙 검색으로 모델 호출 없이도 평균 점수 약 +6.6점(33.17→39.76) 향상 보고됨(본문).   
    
    

## 한계

- 저자 명시 한계: 비결정성(non-determinism) — 모델 샘플링·병렬 승격 순서·컴파일 타임아웃·heartbeat 측정 편차 등으로 재실행 결과가 라인단위로 달라질 수 있으며, 전체 벤치마크의 점수 분산을 완전히 재측정하지 않았음(섹션 4).
- 저자 언급된 비교 제약: 델타 대화의 비용 비교는 같은 47문제의 연속 실행을 사용했지만 'thinking 설정'과 'long-proof effort 규칙' 등 다른 변경도 있어 델타 대화 효과만 완전히 분리해 측정하지 못함(섹션 5.1).
- 실험적/범위 한계(본문 근거로 합리적 확인 가능): 규칙 기반 편집·전처리는 원본 코퍼스에서 빈도 기반으로 선택한 closers·편집 규칙에 의존하므로 다른 도메인·스타일의 증명에 일반화 성능이 불확실함(부록 D에서 카테고리별 리스트 선택 근거).
- 검증 한계: 카테고리별 에이전트 구성은 18문제(각 카테고리 3문제) 실험에서 효과 차이를 보였지만, 선택된 최적 변형을 실제 미지의 문제에 일반화할 때의 성능은 본문에서 보유-검증(held-out)으로 평가되지 않았음(섹션 5.3).

## 개발자 관점

- 비용 제어: multi-turn 대화형 에이전트를 운영할 때 프롬프트 접두를 공급자 캐시에 맞춰 불변으로 유지하고 매 턴은 추가 정보만 append(델타 대화)하면 표준 입력(uncached)으로 청구되는 토큰을 대폭 줄여 모델 비용을 절약할 수 있음(섹션 1.3, 5.1, 표 4).
- 모델 없는 개선 기회 우선 적용: 규칙 기반 전처리와 자동 편집(간단한 텍스트 편집 패밀리)을 먼저 돌려 모델 예산을 가장 가치있는 후보 탐색에 집중시키면 비용 대비 효율이 좋아진다(전처리로 47문제 중 44개 개선, 평균 점수 +6.59, 섹션 1.5·5.2).
- 예산 강제화 패턴: 호출 전 보수적 예약(reservation)과 남은 예산에 따라 출력 토큰 상한을 축소하는 방식으로 문제당 고정 예산을 엄격하게 지킬 수 있음(섹션 1.4, 식(4),(5)).
- 카테고리 특화의 실용성: 코퍼스별 단계 구성·에이전트 초점·프롬프트 우선순위를 조정하면 카테고리별 평균에서 최대 10.8포인트 차이가 발생하므로 도메인별 튜닝이 비용 효율적일 수 있음(섹션 1.6·5.3, 표 5).
- 재현성·운영 팁: 코드와 환경을 고정하고(Lean 트리 커밋, Python/패키지 고정), fake OpenRouter 스텁을 제공하면 유료 모델 없이도 파이프라인 로직과 Lean 컴파일 체인을 검증할 수 있음(섹션 4). 또한 컴파일 중심 파이프라인은 병렬 컴파일 자원(예: 본 논문: 골프 단계 wall-clock 약 3.5시간 on 112 cores, 전처리 compile 예산은 카테고리별로 대략 '중앙값에 대해 코어시간 4시간' 규모로 설계됨)을 충분히 고려해야 함(섹션 4·1.5).

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(본문 및 부록)을 직접 인용·요약하여 작성되었습니다. 수치는 본문 표와 본문 문장(섹션 1–5, 부록 A–F)의 보고 값을 그대로 사용했습니다. 외부 리포지토리 상태, 리더보드 실시간 값, 또는 PDF에 포함되지 않은 추가 로그는 확인하지 못했습니다. 덧붙여 델타 대화의 비용 비교는 저자도 지적했듯 다른 설정 변경과 함께 이루어져 있어 '델타 대화 효과만의 완전 분리'는 본문에서 제공된 실험으로 완전히 검증되지 않았음을 명시합니다.
