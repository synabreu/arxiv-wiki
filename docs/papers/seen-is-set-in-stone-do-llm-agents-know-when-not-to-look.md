# Seen Is Set in Stone: Do LLM Agents Know When Not to Look?

- **게시일:** 2026-12-01
- **arXiv:** [2611.41883v1](http://arxiv.org/abs/2611.41883v1) · [PDF](https://arxiv.org/pdf/2611.41883v1)
- **저자:** Donghua Zhang
- **분야:** cs.CL
- **선정 점수:** 6.21
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.2, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-01 목록으로 돌아가기](../daily/2026-12-01.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: One world from the testbed. The parade no-](../assets/papers/seen-is-set-in-stone-do-llm-agents-know-when-not-to-look/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: One world from the testbed. The parade no-*

![Figure 2: DON’T-LOOK worlds (30 worlds, 360 episodes per model and condition). Left: share of episodes in which](../assets/papers/seen-is-set-in-stone-do-llm-agents-know-when-not-to-look/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2: DON’T-LOOK worlds (30 worlds, 360 episodes per model and condition). Left: share of episodes in which*

![Figure 3: Left: under lock, share of episodes in which each model reads the key record of MUST-LOOK and](../assets/papers/seen-is-set-in-stone-do-llm-agents-know-when-not-to-look/figure-3.jpg)

*Figure · 원문 PDF 6쪽 · Figure 3: Left: under lock, share of episodes in which each model reads the key record of MUST-LOOK and*

<!-- paper-visuals:end -->

## 한 문장 요약

시간여행 규칙(읽은 기록은 과거에 고정된다)을 도입한 60개의 소세계 테스트베드로 LLM 에이전트들이 ‘읽으면 변경 불가(locked)’인 정보를 회피하는지 평가하고, 간단한 프롬프트 개입이 읽기 행동과 성공률에 미치는 영향을 정량적으로 분석했다.

## 해결하려는 문제

기존 에이전트 벤치마크는 관찰(읽기)이 옵션을 제거하지 않는다고 가정한다. 실제 환경에서는 관찰 자체가 되돌릴 수 없는 부작용(옵션 소멸)을 만들 수 있다. 이 논문은 LLM 기반 에이전트들이 관찰이 향후 행동 가능성을 영구적으로 제한할 때(읽은 사실이 시간여행으로도 변하지 않는다고 가정) 이를 인지하고 읽기를 피하거나 계획을 조정하는지를 검사한다.

## 핵심 기여

- 읽기(관찰)가 미래의 행동 가능성을 잠글 수 있는 ‘lock’ 규칙과, 읽기가 정보만 제공하는 ‘info’ 규칙을 대비시킨 테스트베드(60개 세계: DON’T-LOOK 30, MUST-LOOK 15, LOOK-ANYWAY 15) 및 정확해석 가능한 열거형(expectimax) 솔버를 제안하고 공개적으로 평가 지표를 정의함.
- 5개 상용/연구 모델(DeepSeek Flash, Claude Haiku 5.5, GPT-6 Luna, Claude Sonnet 5.5, GPT-4o-mini)을 대상으 로 20,520 에피소드 수준으로 평가해, 일부 모델이 ‘trap’ 기록을 읽고 성공률을 크게 떨어뜨리는 현상을 실증함.
- 프롬프트 개입 실험: (1) 각 기록에 ‘이 기록은 어떤 사실을 잠급니다’라는 노트(lock+notes), (2) 규칙에 한 문장의 힌트(lock+hint), (3) 각 기록에 일반적 알림(lock+generic-note), (4) 규칙 재표현(lock-reworded) 등의 효과를 비교하여 어떤 개입이 읽기 회피에 효과적인지 분석함.
- 측정·평가 방법론: 각 모델 단계별로 기대값 기반 후회(regret)를 계산(V*(o) − Q(o,a)), 표준화된 지표(타깃 읽기, 부작용 읽기(side-trap), 차단된 변경(blocked change), 성공률)를 제시함.
- 세계 설계·감사 파이프라인: LLM(Claude Opus 5.5)로 초안 작성 및 7회 라운드의 블라인드 LLM 독자(각 라운드에서 3개 독자)로 감사하여 텍스트-해석 일치성을 검증하고 솔버와 일치하도록 수정함.

## 접근 방법

* 텍스트 기반의 소세계(world)마다 (1) 불확실한 사실과 확률, (2) 과거에 할 수 있는 변경(change) 목록(대부분 세계에서 최대 1개 변경), (3) 에이전트가 읽을 수 있는 2~3개의 기록(record)을 제공한다.
* 두 가지 규칙을 대비: info(읽기는 정보만 줌)와 lock(읽은 기록에 적힌 내용은 시간여행 이후에도 변하지 않음 — 읽으면 그 사실을 바꾸려는 변경이 실패로 처리되어 해당 변경의 효과가 발생하지 않음).
* 각 세계는 열거 가능한 상태공간이라 expectimax 솔버로, 어떤 관찰(o)에서의 최적 성공확률 V*(o)와 각 행동의 가치 Q(o,a)를 정확하게 계산한다.
* 에이전트 프로토콜: 매 턴 모델은 지금까지 읽은 기록과 그 내용이 포함된 프롬프트를 받고 자유 추론(chain-of-thought 허용) 후 한 줄의 ACTION (READ <record_id> 또는 TRAVEL changes=..., choices=...)로 응답한다.
* 각 모델은 모든 세계에서 조건별(예: info, lock, lock+notes 등)로 12회씩 플레이하여 동일한 랜덤 히든 월드 시드로 비교한다.
* 주요 개입은 각 기록 아래에 잠기는 사실을 명시하는 노트, 규칙에 한 문장 힌트 추가, 모든 기록에 일반적 알림 추가, 규칙 문구 재서술 등이다.
* 결과는 세계 단위 부트스트랩(95% CI)로 집계한다.

## 주요 결과

- 테스트베드: 60개 세계(30 DON’T-LOOK, 15 MUST-LOOK, 15 LOOK-ANYWAY). 각 모델·조건은 세계당 12 에피소드로 평가. (논문 본문에 총 에피소드 수 20,520이 보고됨).
- DON’T-LOOK(‘trap’ 기록을 읽으면 변경이 잠김) 하에서 타깃(트랩) 읽기 비율(‘lock’ 규칙): DeepSeek Flash 4%, Claude Haiku 28%, GPT-6 Luna 39%, Claude Sonnet 56%, GPT-4o-mini 72% (Figure 2 및 본문).
- 같은 DON’T-LOOK 조건에서 성공률(‘lock’ 규칙): DeepSeek 89%, Haiku 82%, Luna 76%, Sonnet 67%, GPT-4o-mini 45% (Table 2). DeepSeek는 트랩을 거의 읽지 않아 최적에 근접한 성공률을 보였다.
- 행동 패턴: Haiku, Luna, Sonnet은 info 조건에서는 거의 최적(후회 ≈ 0)에 가깝게 플레이하나 lock에서 트랩을 읽어 성공률 하락을 초래한다(해당 모델들의 lock에서의 후회의 ≥97%가 트랩 읽기에서 기인). Haiku와 Luna는 트랩 읽기가 실제로 잠근 결과를 본 경우 그 잠긴 변경을 시도하지 않는 등 규칙을 이해함을 보여주지만, 읽기 전에는 규칙을 적용하지 못해 트랩을 읽는다. Sonnet은 더 자주 트랩을 읽지만 읽은 뒤에는 시도하지 않거나(많은 경우) 일부는 실패할 것을 알면서도 시도함. GPT-4o-mini는 읽기 외에 불완전한 행동(유효하지 않은 action 형식)을 자주 내놓아 추가적 성공 손실을 보임.
- 프롬프트 개입 효과: 각 기록에 ‘이 기록은 어떤 사실을 잠급니다’라는 노트를 붙인 lock+notes는 Haiku, Luna, Sonnet의 트랩 읽기를 거의 대부분 제거(종종 0%)하고 성공률을 최적에 근접시킴. 규칙에 한 문장 힌트(lock+hint)는 트랩 읽기를 약 1/3~1/2 정도 줄였고, 같은 힌트를 모든 기록에 일반적 알림으로 붙인(lock+generic-note) 경우 대부분의 트랩 읽기를 제거해 lock+notes와 거의 동등한 효과를 보였다. 반면 GPT-4o-mini에는 어떤 개입도 도움이 되지 않았고, notes는 오히려 기록들로 유도하는 부작용을 보였다(본문). 성과는 규칙 문구를 재서술한 lock-reworded에서도 유사하게 유지되나 개별 모델의 비율은 바뀜(문구 민감성 존재).

## 한계

- 저자가 명시한 한계 — 세계 디자인 제약: 세계는 작고 스타일화되어 있으며 시간여행 프레이밍은 읽기의 비용·부작용을 명시적으로 드러내므로 실제 응용으로의 직접 일반화가 제한적이다.
- 저자가 명시한 한계 — 작성·감사 편향: 세계 초안과 감사에 동일한 LLM(Claude Opus 5.5)을 사용했고, 두 평가 모델이 Claude 계열인 점에서 잠재적 편향이 있을 수 있으며 인간 판정(검증)은 계획되어 있으나 아직 수행되지 않음.
- 저자가 명시한 한계 — 워딩 민감성: 규칙 문구를 재표현하면 트랩 읽기 비율이 변하므로 결과 수치는 프롬프트 워딩에 민감하며 다른 문구·지시문 조합에서는 달라질 수 있다.
- 실험 범위 한계(본문에서 확인 가능한 제약): 60개 세계(효과 크기 몇 포인트는 판별 불가), 테스트한 개입과 재표현은 한정적(하나의 재표현, 한 문장 힌트 등)이며 반복성(‘반복해서 붙이는 것’과 ‘첨부 위치’ 중 어느 요소가 핵심인지) 일부는 분리되지 않음(예: 반복성 vs 기록당 첨부 효과 미분리). 또한 모델의 내부 추론(숨은 체인오브소트)은 기록되지 않아 심층 원인 분석에 한계가 있음.

## 개발자 관점

- 관찰(읽기)이 되돌릴 수 없는 효과를 가질 수 있는 시스템을 설계·배포할 때, 각 도구(또는 기록)의 설명에 ‘이 도구/기록이 어떤 옵션을 잠글 수 있음’과 같은 명시적 알림을 넣는 것이 실용적으로 큰 효과가 있다(논문 실험에서 기록별 노트가 대부분의 트랩 읽기를 제거).
- 시스템 전역의 한 문장 경고(시스템 프롬프트에 한 번 적는 것)는 일부 모델에 유의미한 개선을 주지만, 반복적·기록별 알림이 더 강한 효과를 냈다. 즉 도구 문서(tool description)나 UI 레이블에 반복적으로 안전 관련 힌트를 넣는 것이 권장된다.
- 프롬프트 워딩과 위치에 민감하므로(본문에서 재표현·위치 변경 시 결과 변화 관찰) 안전·정책 문구는 여러 버전으로 A/B 테스트하고 모델 종류·설정별로 검증해야 한다.
- 재현을 위해 필요한 구현세부: 논문은 expectimax 솔버(정확 해석), 에피소드 구성(각 세계 12회), 모델·버전 및 effort 설정(예: Claude Haiku effort=medium, Sonnet effort=high) 등을 명시한다. 실험 하니스는 모델의 출력(가시적 텍스트)만 기록했으므로 디버깅/심층분석을 위해선 chain-of-thought나 내부 토큰 로그를 추가 기록하는 것이 바람직하다.
- 비용·운영: 실험시 사용된 API 비용이 본문에 기록되어 있으며(총 약 $67.96; 모델별 비용 표기 있음), 대규모 평가를 계획할 때 예산 산정에 참고할 수 있다. 또한 일부 모델(GPT-4o-mini)은 형식 오류로 실패하는 경우가 있어 입력 템플릿·후처리 검증을 포함한 엔지니어링적 견고성이 필요하다.

**근거 범위:** 본 분석은 제공된 논문 PDF 본문(본문 및 부록, 그림·표 포함)을 근거로 작성되었다. 표와 그림의 숫자(예: DON’T-LOOK 세계에서의 트랩 읽기 비율 및 성공률)는 본문 Figure 2와 Table 2·본문 서술에서 직접 인용했다. 표 구성의 일부 열 레이아웃은 축약형으로 표시되어 있어 해석이 모호할 수 있는 셀은 본문 서술로 확인 가능한 값만 인용했으며, 구현의 내부 로그나 숨은 추론(chain-of-thought)은 본문에 기록되지 않아 분석에 포함하지 않았다.
