# Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents

- **게시일:** 2026-12-02
- **arXiv:** [2612.02456v1](http://arxiv.org/abs/2612.02456v1) · [PDF](https://arxiv.org/pdf/2612.02456v1)
- **저자:** John Lau, Ziheng Tan, Chenyu Lu, Sing Wing Shu, Ben Fei, Qiushi Sun, Hao Zhu, Qifeng Chen
- **분야:** cs.AI
- **선정 점수:** 5.76
- **선정 이유:** 최근성 0.9, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.9, 학술 신호 0.9, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-02 목록으로 돌아가기](../daily/2026-12-02.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. Evidence acquisition within a specified site. Agents need to locate and inspect evidence from documents, audio/video, 3D assets,](../assets/papers/knowing-where-is-not-enough-evaluating-multimodal-evidence-acquisition-in-search-agents/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1. Evidence acquisition within a specified site. Agents need to locate and inspect evidence from documents, audio/video, 3D assets,*

![Figure 2. Benchmark construction. Expert A selects probes, drafts question–answer (Q&A) pairs, progressively verifies answers with](../assets/papers/knowing-where-is-not-enough-evaluating-multimodal-evidence-acquisition-in-search-agents/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2. Benchmark construction. Expert A selects probes, drafts question–answer (Q&A) pairs, progressively verifies answers with*

![Figure 3. Content distribution in InSite-Bench. Bars show task counts across 25 subcategories, organized into four content groups. Group](../assets/papers/knowing-where-is-not-enough-evaluating-multimodal-evidence-acquisition-in-search-agents/figure-3.jpg)

*Figure · 원문 PDF 4쪽 · Figure 3. Content distribution in InSite-Bench. Bars show task counts across 25 subcategories, organized into four content groups. Group*

<!-- paper-visuals:end -->

## 한 문장 요약

InSite-Bench라는 145개 실제 웹사이트·802개 과제로 구성된 벤치마크를 도입하고, 시작 URL과 사이트 범위를 고정한 상태에서 LLM 기반 에이전트들의 멀티모달 증거 획득(fetch) 능력을 도구·하니스별로 정량·궤적 분석하여 ‘알고 있는 위치에 도달한 것’이 곧 충분한 증거 획득을 보장하지 않음을 규명한다.

## 해결하려는 문제

기존의 에이전트형 검색 평가(엔드투엔드)는 출처 탐색(source discovery)과 출처 내 증거 획득(evidence acquisition)을 결합해 측정하므로, 출처까지는 도달했으나 필요한 뷰(view)나 순간(moment)을 관찰하지 못해 정답을 내지 못하는 실패를 진단하기 어렵다. 멀티모달·인터랙티브한 웹 자원(비디오의 특정 구간, 3D 자산의 특정 뷰, 대시보드의 필터 조작 등)에서 ‘어떤 관찰을 취득했는가’와 ‘관찰 커버리지’가 결과에 미치는 영향을 분리해 평가할 필요가 있다.

## 핵심 기여

- InSite-Bench: 시작 URL과 사이트 범위를 명시하는 설정으로 멀티모달·인터랙티브한 출처 내 증거 획득을 연구할 수 있게 하는 802개 과제(145개 사이트) 벤치마크를 구축함.
- 대표적 LLM과 에이전트 하니스(Claude Code, Codex, OpenCode, Pi 등)를 대상으로 도구·스킬·하니스 조합별 성능(정답률·비용·실행시간)을 벤치마킹함.
- 선택한 실행 궤적(trajectories)을 정성적으로 분석해, 에이전트들이 올바른 리소스에 도달해도 잘못된 증거를 선택하거나(증거 선택 오류), 관찰 커버리지가 불충분해 실패하는 사례를 규명함.
- 도구/스킬 별 소거(ablation) 실험(예: Web Fetch, Bash, browser-use, 멀티모달 보조 스킬)을 통해 어떤 접근이 증거 획득을 실질적으로 돕는지 평가함.
- 구성 워크플로우(전문가 A의 프로브 발굴·질문 초안·점진적 에이전트 보조 검증, 전문가 B의 독립 검토)를 제시해 과제의 정당성·재현성을 확보함.

## 접근 방법

* 각 과제는 (질문 q, 시작 URL u0, 허용 증거 출처 S)로 정의된다.
* 에이전트는 하니스 H가 제공하는 도구(예: Bash, Web Fetch, browser-use 스킬 등)를 통해 반복적으로 행동(at)을 선택하고 관찰(ot)을 받아 ΦH로 모델 입력 ˜ot로 변환한 뒤 최종 답을 <answer> 태그로 제출한다.
* 평가 지표는 정규화된 정확도 기반의 Exact Match(EM)와 GPT-5.6-Terra 기반 LLM-judged accuracy(유효한 비일치 답안에 대한 의미판단)이다.
* 데이터셋 구성은 (1) 사이트 스크리닝(로그인 불필요·상대적으로 안정적 콘텐츠 우선), (2) 전문가 A의 콘텐츠 프로브 발굴과 Q&A 초안 작성, (3) 점진적 에이전트 보조(progressive verification)로 답 복구 가능성 확인, (4) 전문가 B의 독립 검토·보관(스크린샷 보존) 순서로 진행된다.
* 평가 실행 환경은 All-in-One Sandbox(4 CPU 코어, 8 GiB 메모리, 8 GiB 시스템 디스크)에서 에이전트 실행 예산 3,600초를 기본으로 하고 웹검색 도구는 비활성화하여 '사이트 내 획득'에 집중했다.
* 주요 실험은 전체 802개 과제(및 사이트 비례 샘플 400개 하위집합)에서 여러 LLM 릴리즈와 하니스 조합을 비교했다.
* 또한 멀티모달 보조 스킬(영상/오디오 인식·전사용 외부 모델 호출) 유무, 도구 조합 소거 실험, 하니스별 비교, 판정자(LMM judge) 민감도 분석, 반복 실행 안정성 분석을 수행했다.

## 주요 결과

- 벤치마크 전반에서 DS-V4.1-Flash + Claude Code 조합이 전체 EM 76.43% 및 LLM-judged accuracy 87.53%로 최고 성능을 보였다(테이블 1). 해당 행의 카테고리별 EM은 Data & Work 82.45%, Media & Games 75.00%, Spatial & 3D 77.97%, Info & Services 72.37%였다. 비용·시간 관점에서는 DS-V4.1-Flash의 총 비용은 $82.10(테이블 표기)는 실험별 가격체계가 반영된 값이며 평균 실행시간 8.03분, 툴 호출 평균 65.86회로 보고되었다.
- GPT-6.1-Sol + Codex는 전체 EM 71.07%·judge 86.41%로 경쟁력이 있었으며, 같은 모델의 이전 버전 GPT-5.6-Sol에 비해 개선을 보였다(테이블 1).
- 도구 소거(ablation): 도구를 전혀 쓰지 않는 단일턴 QA는 EM 21.00%·judge 26.50%에 그쳤다. Bash만·browser-use만·Web Fetch만 등의 조합을 비교한 결과(B, WF, BU), B+WF+BU 조합이 InSite-Bench-400에서 EM 76.00%·judge 87.75%·비용 $40.93로 높은 성능을 보였고, Web Fetch 단독은 비용은 크지만(표기 $172.95) 정확도는 낮아(EM 44.50%) 단순 페이지 fetch만으로는 불충분함을 보였다(테이블 2).
- 멀티모달 보조 스킬: GLM-5.3의 경우 보조 스킬 활성화로 EM 62.50%→67.75%, judge 71.50%→79.50%로 개선되었고, DS-V4.1-Flash도 EM 76.00%→77.50%, judge 87.75%→89.00%로 개선되어(테이블 3) 외부 시각·음성 모델 호출이 획득 증거의 문서화·해석에 도움을 주었다.
- 하니스 영향: 동일 LLM이라도 하니스에 따라 성능이 달라졌다(테이블 4). 예컨대 DS-V4.1-Flash는 Claude Code에서 EM 76.00%로 가장 높았고, 다른 하니스( Codex, OpenCode, Pi)에서는 EM·judge가 다소 낮아 하니스·툴 인터페이스가 성능에 유의미한 영향을 미침을 보였다. 또한 모델 간 상대 순위가 하니스별로 바뀌기도 했다.  
추가로 LLM 판정자 비교에서 판정 모델·이유추적 노력 수준을 바꿔도 전체 LLM-judged accuracy는 매우 안정적(±0.37pp 이내)이며, 개별 유효 비일치 답에 대한 판정 일치는 97–99% 수준이었다(테이블 5).  
궤적 분석에서 성공 패턴: (S1) 구조화된 계산(테이블·열·행 보존 후 코드로 계산), (S2) 국지적 사실 추출(특정 프레임/구간에서 텍스트 추출), (S3) 소스 자산 직접 분석(3D 파일의 좌표 이용) 등이 관찰되었고, 실패 패턴으로는 (F1) 잘못된 증거 선택, (F2) 과제 제약 무시(예: 시계열 순서), (F3) 데이터 구조 손실(행/열 라벨 소실), (F4) 관찰 커버리지 미흡(가려진 영역 미검사), (F5) 정보가치 없는 검증(동일 잘못된 소스의 반복 확인), (F6) 실행·제출 실패(도구 요청 미실행 또는 <answer> 태그 누락)가 식별되었다(섹션 4.7 및 보충 자료 D의 사례).

## 한계

- 저자 명시 한계: (1) 로그인 필요 없는 비교적 안정적 사이트를 우선 선별했으므로 사이트 변경·접근성 문제(콘텐츠 변경·제한)가 반복 평가에 영향을 줄 수 있음; (2) 하니스별 API·reasoning 설정·실행일 차이는 하니스 효과의 완전한 귀속(attribution)을 제한함; (3) 각 소스 카테고리 내 과제들이 요구하는 모달리티가 다양해 단일 카테고리 점수가 세부 모달리티 차이를 완전히 반영하지 못함.
- 추가로 본문에서 확인되는 제약(저자 언급과 구분): 벤치마크는 실시간으로 변하는 웹 콘텐츠를 포함하므로 동일 과제의 재평가 시 참조 정답이 변경될 수 있고(저자도 보관 스크린샷을 저장했음), 대표성 편향(top-20 사이트에 과제 집중)으로 인해 전체 점수가 일부 인기 플랫폼 성능에 더 민감함(보충 자료 A.2). 또한 빠른 모델 발전으로 고정 과제 세트는 곧 포화될 수 있어(본문 논의) '행동·오류 진단' 목적에는 유용하지만 장기적 절대 성능 추적에는 한계가 있음.

## 개발자 관점

- 재현성: 데이터셋·검증 파이프라인은 전문가 A/B의 단계(프로브 발굴→점진적 에이전트 보조로 복구 가능성 확인→독립 리뷰→스크린샷 보관)를 따라야 하며, 논문은 사용한 시작 URL, 사이트 범위(S)와 보관된 스크린샷을 아카이빙했다고 명시함. 재현 시 동일한 progressive verification 절차를 따를 것.
- 하니스·도구 구성: 멀티모달·인터랙티브 증거 획득 성능은 하니스와 도구 조합에 크게 의존하므로 (1) browser-use + Bash + Web Fetch 같은 복합 스킬 제공을 권장하며, (2) 단순 페이지 fetch만으로는 대화형·미디어 기반 증거를 확보하기 어렵다.
- 멀티모달 보조 스킬 활용: 영상 프레임·이미지 OCR·음성 전사 등 외부 전문 모델을 호출하는 multimodal skill은 정확도와 비용(총 호출 횟수 감소 측면)에 도움을 주므로 실제 시스템에서는 선택적 외부 시각·음성 인식 파이프라인을 통합해야 함.
- 증거-구조·검증 체계: 개발자는 툴 결과에서 '값'뿐 아니라 값의 필드·시간 라벨·출처(페이지/요소 식별자)를 유지하여 이후 계산에서 라벨 손실로 인한 오류를 방지해야 하고, 검증 루틴은 단순 재읽기가 아니라 '이 소스가 과제의 대상인지'를 확인하도록 설계해야 함(예: 차트 vs 표 구분 검증).
- 운영·비용: 실험은 Sandbox(4 CPU, 8GiB RAM, 8GiB 디스크)와 에이전트 실행 시간 3,600초 제한으로 수행되었고, 모델·하니스·보조 스킬에 따라 비용·실행시간 차이가 크므로 프로덕션 적용 시 비용-성능 트레이드오프를 사전 평가할 것(논문은 비용·평균시간·툴 호출 수를 공개함).

**근거 범위:** 본 분석은 제출된 논문 PDF 본문(메인 텍스트 및 보충자료)을 근거로 작성되었다. 표·수치·테이블 값은 PDF에 표기된 데이터를 그대로 인용했으며, 실험 환경·가격·모델 릴리즈 일자 등은 논문 본문에 명시된 정보에 기반한다. PDF에서 부분적으로 요약된 값(예: 일부 비용은 '표기'나 오프피크/피크 구분이 있으며 세부 청구 내역)은 논문에 명시된 범위 내에서만 기술했으며, 본문 외부의 추가 실행 결과나 비공개 구현 세부사항은 포함하지 않았다.
