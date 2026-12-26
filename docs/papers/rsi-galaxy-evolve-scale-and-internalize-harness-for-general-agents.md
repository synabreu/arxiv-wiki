# RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

- **게시일:** 2026-12-26
- **arXiv:** [2612.41368v1](http://arxiv.org/abs/2612.41368v1) · [PDF](https://arxiv.org/pdf/2612.41368v1)
- **저자:** Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, Lele Yang, Chunyang Li, Xikai Liu, Xiaohui Chen, Bin Wen, Tingting Gao
- **분야:** cs.AI
- **선정 점수:** 6.79
- **선정 이유:** 최근성 0.7, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 1.1, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-26 목록으로 돌아가기](../daily/2026-12-26.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Overview of RSI-Galaxy. Left (Evolve): Per-task evolution of five policy modules atop a Fixed Main](../assets/papers/rsi-galaxy-evolve-scale-and-internalize-harness-for-general-agents/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: Overview of RSI-Galaxy. Left (Evolve): Per-task evolution of five policy modules atop a Fixed Main*

![Figure 2: Task-specific Auto-Harness Loop. The Generator drafts a five-module harness over a fixed main loop](../assets/papers/rsi-galaxy-evolve-scale-and-internalize-harness-for-general-agents/figure-2.jpg)

*Figure · 원문 PDF 6쪽 · Figure 2: Task-specific Auto-Harness Loop. The Generator drafts a five-module harness over a fixed main loop*

![Figure 3: Breadth of the RSI-Task Galaxy. Outer ring: 1,000+ MCP services across 12 named domains plus](../assets/papers/rsi-galaxy-evolve-scale-and-internalize-harness-for-general-agents/figure-3.jpg)

*Figure · 원문 PDF 8쪽 · Figure 3: Breadth of the RSI-Task Galaxy. Outer ring: 1,000+ MCP services across 12 named domains plus*

<!-- paper-visuals:end -->

## 한 문장 요약

RSI-Galaxy는 장기 도구 사용 에이전트의 신뢰성을 높이기 위해 작업별 하네스를 반복 개선하고, 대규모 성공 궤적을 단일 범용 모델에 지도 미세조정으로 내재화한다.

## 해결하려는 문제

고정 하네스는 작업마다 다른 계획 깊이, 도구 구성, 상태 보존, 변경 안전성 요구를 동시에 만족하기 어렵다. 기존 하네스 진화는 벤치마크 전체에 공유되는 스캐폴드를 최적화하거나 특정 런타임에 종속되는 경우가 많고, 하네스 스케일링은 유한한 수작업 구성에 제한된다. 논문은 작업별 하네스를 수천 개 환경에서 진화시켜 정적 재시도로 풀지 못하는 사례를 해결하고, 그 실행 행동을 작업별 하네스 없이도 작동하는 하나의 범용 에이전트에 전달할 수 있는지를 묻는다(2~3쪽).

## 핵심 기여

- 고정 실행 루프 위에서 Prompt, Plan, Tool, Memory, Compact 정책을 선택적으로 수정하는 작업별 하네스 진화 구조를 제안한다(5~7쪽).
- 1,000개 이상의 오픈소스 MCP 서비스와 10,000개 이상의 작업으로 Task Galaxy를 구축하고, 작업별 진화 결과를 Harness Galaxy로 축적한다(8~9쪽).
- 분류된 하네스 7,245개에서 5개 모듈 전략의 결합 7,185종을 관찰해, 개별 전략의 재사용과 조합 수준의 다양성을 함께 보고한다(9쪽).
- 성공한 작업별 실행 궤적을 지도 미세조정하여 맞춤 하네스 없이 평가되는 단일 모델에 실행 행동을 내재화한다(9~10쪽).
- ReAct와 Codex에서의 테스트 시점 진화, 다른 모델로의 하네스 이전, 학습 단계 내재화를 세 벤치마크에서 평가한다(10~18쪽).

## 접근 방법

* Evolve 단계에서는 도구 호출, 권한 집행, 컨텍스트 압축 트리거 등 런타임 메커니즘을 Fixed Main Loop에 고정한다.
* Generator가 작업과 공개 도구 스키마로 초기 정책을 만들고, 실행 실패 시 읽기 전용 Analyst가 공개 실행 기록과 스칼라 점수로 원인을 진단하면 Evolver가 관련 모듈을 수정한다.
* 후보는 최대 5회 정식 수정되며, 사전 검사에서 발견한 오류의 수정은 이 횟수에 포함되지 않는다.
* 생성·실행·채점·분석·수정은 각각 격리되고, 비공개 채점기에서는 점수만 반환된다.
* Scale 단계에서는 재설정 가능한 MCP 환경에서 작업·참조 해법·채점기를 생성하고 재현성, MCP 필요성, 난이도를 검사한 뒤 작업별 진화를 병렬 수행한다.
* Internalize 단계에서는 만점 궤적을 Qwen3.6-27B의 SFT 데이터로 사용한다.
* 테스트 시점 진화 실험은 별도 초기 생성 없이 기존 ReAct 또는 Codex에서 출발하며, 내재화 모델 평가에서는 수집에 사용한 작업별 하네스를 제거한다(5~10, 12~13쪽).

## 주요 결과

- 테스트 시점 진화: DeepSeek-V4.1-Flash-1017과 ReAct에서 AutomationBench 완전 통과율은 60.00%에서 66.33%, MCPMark Verified는 85.04%에서 90.55%, SkillsBench 평균 보상은 75.61에서 80.40으로 상승했다. Codex의 세 벤치마크 평균 상승폭은 4.48%p였다. 작업 수는 각각 600개, 127개, 87개이며, 선택한 하네스를 새 샌드박스에서 작업당 한 번 재실행한 결과다(10~11쪽).
- 모델 간 이전: DeepSeek에서 진화시킨 ReAct 하네스를 추가 수정 없이 다른 모델에 적용했을 때 세 벤치마크 평균이 GLM-5.3-Flash에서 65.64에서 71.53으로, Qwen4-35B-A3B에서 62.99에서 70.41로 상승했다. 이는 같은 작업의 하네스를 다른 모델에 이전한 결과다(11~12쪽).
- 학습 작업 풀: 생성된 초기 하네스 h0의 완전 통과 커버리지는 52.4%, 최대 5회 수정 후 누적 커버리지는 79.5%였다. 같은 풀의 정적 하네스 최대 4회 재시도는 47.8%였으며, 정적 재시도 4회에 모두 실패한 작업군 중 진화로 65.4%를 해결했다(13쪽).
- 수집 효율: 두 방법 모두 성공한 동일 작업에서 최초 성공 궤적만 비교하면, 중앙값 보조자 턴은 40회에서 24회, 도구 호출은 85회에서 69회, SFT 궤적 길이는 155.9k에서 126.6k 토큰으로 줄었다. 실패한 재시도와 진화 오버헤드는 제외한 수치다(13~14쪽).
- 내재화: 정적 성공 궤적과 정적 4회 실패 후 진화로 복구한 궤적을 결합한 Hybrid 모델은 정적 Pass@4 학습 대비 MCPMark 79.53 대 73.23, AutomationBench 52.33 대 47.17, SkillsBench 62.92 대 49.26을 기록했다. 세 점수의 평균은 64.93 대 56.55였다. 모두 진화 궤적으로 구성한 Full은 각각 77.95, 47.17, 57.83이었다(14~15쪽).

## 한계

- 저자 명시: 세부 난이도 구간 중 MCPMark Hard는 12개, SkillsBench Mid와 Hard는 각각 20개와 23개여서 구간별 백분율을 표본 수와 함께 해석해야 한다(11쪽).
- 저자 명시: Full 모델은 AutomationBench의 api_fetch 인터페이스에서 직접 MCP식 도구명을 환각하는 과적합을 보였다. 논문은 이를 23개 작업, 240회 호출로 보고한다(18쪽).
- 실험 범위상 제약: 테스트 시점 진화는 동일 작업에 대한 반복 실행과 비공개 채점기의 스칼라 피드백을 사용한다. 따라서 해당 점수는 채점기나 안전한 초기 상태 재설정이 없는 일회성 운영 환경의 성능을 직접 입증하지 않는다(6~7, 10쪽).
- 실험 범위상 제약: 정적 기준은 최대 4회 시도, 진화 방식은 초기 후보와 최대 5회 수정으로 구성되며 사전 검사도 허용된다. 커버리지와 성공 궤적 효율만으로 총 계산비용 대비 우위를 판단할 수 없다(7, 13~14쪽). 또한 벤치마크 재실행은 작업당 1회이므로 반복 실행 변동성이 충분히 드러나지 않는다(10쪽).

## 개발자 관점

- 구현 시 실행·권한·로그 수집 루프와 수정 가능한 작업 정책을 분리하고, 계획·보조 도구·메모리는 작업에 필요할 때만 켜는 구조를 고려한다.
- 생성 도구는 제출 전 스키마 및 실행 테스트를 거치게 하고, 채점기·정답·비공개 테스트는 별도 격리 영역에 둔다. 스칼라 점수만 공개하더라도 동일 작업에 대한 적응 신호라는 점은 남는다.
- 재현 시 테스트 시점 진화와 SFT 내재화를 구분하고, SkillsBench 평균 보상과 다른 두 벤치마크의 완전 통과율을 혼동하지 않는다. 외부 리더보드 점수는 하네스와 평가 조건이 달라 직접 비교하지 않는다.
- 비용 평가에는 성공 궤적의 턴과 토큰뿐 아니라 실패한 롤아웃, 분석·수정 호출, 사전 검사, 샌드박스 운영을 포함한다.
- 배포 전 실제 도구 스키마에 대한 환각, 반복 호출, 변경 후 read-back, 오류 복구와 단계 제한 초과를 별도로 점검한다. 논문의 Hybrid 구성처럼 기존 인터페이스 궤적과 어려운 작업 복구 궤적의 혼합도 검토할 수 있다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 1~23쪽 추출 텍스트의 방법, 실험, 표와 부록을 근거로 했으며, 원본 PDF와 코드·데이터는 별도로 확인하지 않았다. 본문에 없는 총 연산 비용, 반복 실험의 분산, 구현 세부사항은 확인할 수 없다.
