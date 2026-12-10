# Six Pitfalls in Measuring the Cost of Coding Agents: Evidence from a Cross-provider Study of Code Mode

- **게시일:** 2026-12-10
- **arXiv:** [2612.15434v1](http://arxiv.org/abs/2612.15434v1) · [PDF](https://arxiv.org/pdf/2612.15434v1)
- **저자:** Max Reischl, Alexander Feurer
- **분야:** cs.SE
- **선정 점수:** 5.46
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.6, 개발자 관심 0.9, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-10 목록으로 돌아가기](../daily/2026-12-10.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: The batch-1 effects adjusted on the log scale (percent of native mean, 95% intervals; n = 31 tasks per](../assets/papers/six-pitfalls-in-measuring-the-cost-of-coding-agents-evidence-from-a-cross-provider-study-of-code-mode/figure-1.jpg)

*Figure · 원문 PDF 10쪽 · Figure 1: The batch-1 effects adjusted on the log scale (percent of native mean, 95% intervals; n = 31 tasks per*

![Figure 2: The replication: tasks-b against batch 1 for the four pre-registered providers, both adjusted for execution](../assets/papers/six-pitfalls-in-measuring-the-cost-of-coding-agents-evidence-from-a-cross-provider-study-of-code-mode/figure-2.jpg)

*Figure · 원문 PDF 11쪽 · Figure 2: The replication: tasks-b against batch 1 for the four pre-registered providers, both adjusted for execution*

![Figure 3: Adjacent arm pairs in each model’s cost ranking that are statistically indistinguishable, raw and adjusted](../assets/papers/six-pitfalls-in-measuring-the-cost-of-coding-agents-evidence-from-a-cross-provider-study-of-code-mode/figure-3.jpg)

*Figure · 원문 PDF 12쪽 · Figure 3: Adjacent arm pairs in each model’s cost ranking that are statistically indistinguishable, raw and adjusted*

<!-- paper-visuals:end -->

## 한 문장 요약

프로그래밍 방식(tool-calling)인 code mode가 네이티브 툴 호출보다 비용 효율적인지를, 5개 제공자·6개 모델·여러 하네스와 두 개의 작업 슈트에서 게이트웨이 단위의 청구 로그로 측정하고 여섯 가지 측정상 함정을 정량화했다.

## 해결하려는 문제

기존 에이전트 비용 보고 관행은 토큰 수에 단일 제공자 가격표를 곱하고(종종 프롬프트 캐시를 무시), 하나의 작업집합·하나의 실행으로 결론을 내리는 경우가 많아 제공자 측의 캐시 회계, 캐시 경계 설정, 실행 순서, 품질 차이, 표본 잡음 등으로 인해 비용 비교가 편향되거나 잘못 해석될 위험이 있다. 본 연구는 code mode(프로그램으로 툴을 호출하는 모드)와 native 툴 호출을 비교하면서 이러한 측정상의 선택들이 결과에 미치는 영향을 규명하고자 했다.

## 핵심 기여

- 실제 교차-제공자 실험에서 관찰한 여섯 가지 비용 측정 함정(각 함정의 정량화 포함)을 제시 (§5–§8).
- 각 함정에 대응하는 실무용 체크리스트 제공(§10).
- 게이트웨이에서 제공자별 사용량·캐시 분할을 계측해 청구 기반 비용을 산정한 교차-제공자 측정(6개 모델·5개 제공자·10개 암×2시드 매트릭스)과 사전등록된 재현·재시행 계획 수행.
- 게이트웨이 코드, 실행 기록, 로그 및 분석 코드 공개(재현 가능성 확보) 및 연구 프로토콜 사전등록(23차 수정 기록 포함).

## 접근 방법

* 실험 단위는 '런'이며 과제 단위로 페어드 대조를 수행했다.
* 하네스: 중심 대조는 DeepSeek의 오픈소스 하네스 DSH(버전 0.1.7-rc.2)의 PTC(programmatic tool calling) 대 native 모드(DSH 내 6개 암: native/PTC × context 정책 × terseness).
* 추가로 OpenCode, Cline, OpenHands, Goose 등 외부 하네스 4종을 각각 기본 설정으로 실행했다(총 10 arms).
* 모델·제공자: 6개 모델(DeepSeek V4.1 Flash, GLM-5.3-Flash(Z.ai), Qwen3.8-Flash(Alibaba), gpt-6-luna(OpenAI), Claude Haiku 4.5(Anthropic), Claude Sonnet 5.5(Anthropic))을 사용했고 제공자별 캐시 체계가 서로 달랐다(자동 캐시, 브레이크포인트 주입, Anthropic의 정적+top-level 등, Table 1).
* 작업집합: batch 1은 31개 과제(5층류)로 구성(3,720 계획된 셀), tasks-b는 40개 과제(4,800 계획된 셀)로 사후 복제용으로 작성.
* 측정: 각 하네스↔제공자 요청을 게이트웨이가 중계하며 제공자 자체의 usage 블록(캐시 분할 포함)을 기록; 청구 비용은 게이트웨이 로그의 fresh·created·hit·output 토큰 수와 제공자 가격표를 사용하여 cost_billed = fresh·pmiss + created·pwrite + hit·phit + output·pout로 재도출.
* 검증: 62-run Anthropic 파일럿에서 게이트웨이 계산이 계정 잔액 변화와 0.023%까지 일치.
* 분석: 과제별 페어드 대비를 취하고 태스크 클러스터 부트스트랩(B=200,000)으로 95% CI 산출, 비용 검정은 sign-flip permutation, 해결률은 정확한 McNemar, Holm 보정 적용.
* 실행 순서는 초기 수집에서 고정된 시드 셔플로 운영했고(이로 인한 슬롯 효과 관찰), 중앙 대비에 대해 사후 보정과 카운터밸런스 재수집을 수행했다(§6.1).

## 주요 결과

- 초기(첫 읽기) batch-1 원시 페어드 결과(Table 2): GLM −20.75% [−44.30, −2.79] (PTC가 저렴), DeepSeek +0.13% [−8.90, +9.76], gpt-6-luna +1.20% [−8.42, +11.29], Sonnet +9.51% [−0.08, +18.01], Qwen +30.67% [+10.02, +53.79], Haiku +53.84% [+31.25, +76.73].
- Pitfall 1(토큰량 ≠ 비용): 캐시 회계를 무시하고 모든 입력 토큰을 miss 요율로 가격하면(‘cold’) DeepSeek·gpt-6-luna·Sonnet의 점 추정에서 부호가 반전되며(표 3), 토큰 기반 분석은 일부 모델에서 code mode가 10–21% 저렴하다고 보이나 청구 기반은 NULL 혹은 반대 결과를 준다.
- Pitfall 2(캐시 설정이 치료의 일부): Anthropic에서 캐시 브레이크포인트 위치를 바꾸는 파일럿 A/B에서 동일한 62런 전체 비용이 $34.96→$10.42로 3.4배 싸졌고(PTC 총액 $23.00→$6.69), static breakpoints 상황에서는 PTC의 캐시 히트율 0.0% 대 native 27.6%로 PTC가 92% 더 비쌌다(표 4).
- Pitfall 3(회계 누락·미터 실패): Anthropic의 OpenAI-호환 경로는 캐시 분할을 보고하지 않아 배치-1의 외부 하네스 요청 6,669건(128.1M 입력 토큰)에 캐시 상태가 없었고, 연구팀의 한 비용 도구는 이들을 miss로 가격해 $266.87을 보고한 반면 계정이 실제로 청구한 상한은 $144.33으로 도구가 과다 보고한 사례가 있었다(§5.3, 표 5).
- Pitfall 4(실행 순서 효과): 동일 암 내에서 슬롯에 따라 평균 비용이 1.75–3.82배 변했고(첫 슬롯이 세 모델에서 가장 저렴), 실행순서 보정(슬롯 보정)을 적용하면 batch-1의 GLM −20.8% 유의가 NULL로 바뀌는 등 분류가 달라짐(표 6). 카운터밸런스 재수집(DSH 중심)은 핵심 대비에 대해 재현성 질문을 던졌고, re-run에서 tasks-b에서는 DeepSeek −16.8% [−29.8, −6.3]와 gpt-6-luna −19.0% [−29.0, −9.4]의 절감이 재현되었음(§6.1, 표 7). 원래 batch-1 패턴(예: GLM 음성)은 재현되지 않음.  」 ,

## 한계

- 저자가 명시한 한계:
-  - 코드 모드 비교는 DSH 하네스 내부 구현 하나에서만 수행되어(코드 모드 처리는 DSH에 한정) 결과가 특정 하네스 구현에 의존함(§12).
-  - 모델, 제공자, 캐시 체계가 서로 혼재되어 있어(대부분의 모델이 고유 제공자에 한정) 제공자·모델·캐시 효과를 완전히 분리할 수 없음(Anthropic 내부에서만 분리 가능).
-  - 공유된 실행 순서(초기 수집)로 인한 슬롯 효과가 있으며, 순서 보정은 가정에 의존함; 재수행으로 중앙 대비 일부를 보완했음(§12).','연구·실험범위에서 확인되는 추가 제약:',' - Anthropic의 OpenAI-호환 경로에서 캐시 분할이 누락되어 외부 하네스들의 비용을 온전히 재구성할 수 없었고(결과 일부는 miss-rate 기본값으로 채워져 보고됨), 이는 외부 하네스 행의 단독 비용 보고를 제한함(§5.3).',' - tasks-b에서 Haiku의 행은 계정 한도 도달로 18개 과제(353 분석 셀)만 실행되어 완전한 무작위 표본이 아님(§3.3, Appendix C).',' - 표본 크기와 본문에서 측정한 노이즈 플로어에 비춰 일부 효과의 해상도가 부족하며(예: interleaved A/A의 반폭 11.6%로 ±5%를 해상하려면 약 170 paired tasks 필요), 많은 랭킹 단계가 통계적으로 구분되지 않음(§8.1, §9).

## 개발자 관점

- 비용 산정은 제공자의 사용량 블록(캐시 분할 포함)으로부터 청구 기준(billed)을 계산하고, 'billed'와 'cold-cache'(모든 입력을 miss로 가격) 결과를 나란히 보고할 것(피할 수 없으면 bracket 보고).
- 캐시 경계 및 제공자별 캐시 체계를 실험 조건의 일부로 문서화할 것(자동/선언/브레이크포인트 위치 등). 클라이언트가 자체 브레이크포인트를 선언하는 경우 게이트웨이 주입을 피할 것(§5.2).
- 계산한 비용은 제공자 계정 원장(ledger)과 대조해 검증하고, 캐시 분할이 없으면 도구가 기본값으로 숫자를 채우지 않고 실패하도록 구현할 것(§5.3).
- 실험 설계: 실행 순서를 각 매트릭스·구성별로 독립 무작위화하고(또는 페어드 대비에서는 리드 암을 카운터밸런스), 슬롯을 기록해 슬롯 효과를 모델링할 것(§6.1).
- 품질 통제: 비용만 비교하지 말고 동일 품질(동일 해결 과제)에 대한 비용을 보고할 것(비용/해결 과제), 에이전트가 채점 스위트를 편집하지 못하도록 숨겨진(immutable) 평가 스위트를 사용할 것(§7.1). A/A(인터리브드) 실험으로 노이즈 플로어를 측정해 필요한 과제 수를 산정하고, 부트스트랩 재샘플 수를 충분히 늘려(예: 본문은 B=200,000 사용) 난수 시드 민감성을 제거할 것(§8.1).

**근거 범위:** 분석은 제공된 논문 PDF 본문 전체의 텍스트에 근거해 작성되었음. 표와 본문에 명시된 수치·표현(예: 테이블 1–6, 표 5의 비용 브래킷, 재현·재시행 결과, A/A 반폭 등)을 직접 인용했다. 개발 파일럿의 일부 원시 로그는 체크섬화된 아티팩트에 포함되지 않았고(본문에서 명시), 그 경우 본문에 보고된 요약·보고값을 따랐다. PDF 외부의 아티팩트나 코드 리포지토리는 확인하지 않았으므로 해당 자료에만 존재하는 추가 세부사항은 반영되지 않았음.
