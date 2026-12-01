# Perception Before Simulation: Sketch-Based Generation of Multibody Simulation Code With Vision Language Models

- **게시일:** 2026-12-01
- **arXiv:** [2611.41871v1](http://arxiv.org/abs/2611.41871v1) · [PDF](https://arxiv.org/pdf/2611.41871v1)
- **저자:** Tobias Möltner, Peter Manzl, Sebastian Weyrer, Michael Pieber
- **분야:** cs.AI
- **선정 점수:** 6.06
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.3, 개발자 관심 0.2, 학술 신호 0.9, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-01 목록으로 돌아가기](../daily/2026-12-01.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Four-bar mechanism (ID 19, Tab. 1) with point masses and distance constraints:](../assets/papers/perception-before-simulation-sketch-based-generation-of-multibody-simulation-code-with-vision-language-models/figure-1.jpg)

*Figure · 원문 PDF 5쪽 · Figure 1: Four-bar mechanism (ID 19, Tab. 1) with point masses and distance constraints:*

![Figure 2: Pipeline for code generation from sketches. Sketches are rendered from param-](../assets/papers/perception-before-simulation-sketch-based-generation-of-multibody-simulation-code-with-vision-language-models/figure-2.jpg)

*Figure · 원문 PDF 7쪽 · Figure 2: Pipeline for code generation from sketches. Sketches are rendered from param-*

![Figure 4: Overall success under down-scaling (left) and rotation (right) for IR (sketch only)](../assets/papers/perception-before-simulation-sketch-based-generation-of-multibody-simulation-code-with-vision-language-models/figure-3.jpg)

*Figure · 원문 PDF 14쪽 · Figure 4: Overall success under down-scaling (left) and rotation (right) for IR (sketch only)*

<!-- paper-visuals:end -->

## 한 문장 요약

스케치에서 엔지니어링 멀티바디 시뮬레이션 코드를 생성하기 위해 비전-언어 모델(VLM)이 먼저 도형을 인식해 코드-중립 중간표현(IR)을 생성하고, 별도의 코더 LLM이 이를 시뮬레이션 코드로 변환하는 2단계 파이프라인을 제안하여 스케치 입력에서의 성공률을 유의하게 개선함.

## 해결하려는 문제

기존 연구는 자연어 설명으로부터 멀티바디 시뮬레이션 코드를 생성해왔으나 복잡한 기계계의 경우 텍스트 설명이 길고 오류가 생기기 쉬워 실제 엔지니어가 자연스럽게 사용하는 스케치 표현을 직접 입력으로 받아 올바른 시뮬레이션 모델(토폴로지·파라미터·궤적 일치)을 생성할 수 있는지, 그리고 실패 원인이 인식(스케치 해독)인지 코드 생성 자체인지가 불명확했다. 본 연구는 스케치 기반 입력에서 물리적으로 정확한 시뮬레이션 코드를 생성할 수 있는지, 어떤 파이프라인 설계가 효과적인지, 실패가 어디에 집중되는지를 규명한다.

## 핵심 기여

- 스케치 입력을 대상으로 23개의 파라미터화된 기계모델(각 모델 5개 파라미터 인스턴스, 총 115 과제)을 이용해 자동화된 폐루프 벤치마크를 구축하고, 생성된 시뮬레이션 모델을 실행 가능성, 그래프 동형성(토폴로지), 파라미터 일치, 궤적 일치로 검증하는 평가체계를 적용한 점.
- 스케치 인식(Perception)과 코드 생성(Simulation)을 분리한 2단계 파이프라인을 제안하여, VLM이 스케치로부터 코드-중립 중간표현(IR)을 추출하고 고정된 코더 LLM이 이를 Exudyn 파이썬 코드로 변환하도록 한 설계와 그 효과 분석.
- 12개 오픈-웨이트 VLM에 대해 텍스트-only, 스케치-only, 스케치+텍스트 조건을 동일 과제로 비교하여 '텍스트→스케치' 성능 격차를 정량화한 점.
- 중간표현 설계(닫힌 어휘의 요소 선탐색(tags) + JSON IR)와 대체 설계(자유문 텍스트 IR, 선탐색 제거)에 대한 소거(ablation) 분석을 통해 성능 이득의 원인을 선탐색(체크리스트 효과)으로 규명한 점.
- 스케일·회전에 대한 강건성 실험과 손으로 그린 스케치 전이 실험을 포함하여 실패 원인을 분류(실행 오류·토폴로지 오류·파라미터 오류)하고, 주요 병목이 스케치 인식에 있음을 보인 점.

## 접근 방법

* 벤치마크: 23개 기계 모델(진자·진동자·강체·4-bar·빔 등)을 도메인 전문가가 Exudyn 파라미터화 코드로 구현하고 각 모델마다 5개의 무작위 파라미터 집합으로 총 115 과제를 생성.
* 각 과제는 시뮬레이터의 지상-진짜 모델로부터 '스케치 스타일'로 렌더링(표준 크기 1092×728 픽셀)되며 주석·각도·값 등을 포함해 모델을 완전히 표현하도록 설계됨.
* 파이프라인 설계: (0) baseline: 텍스트 설명 → 고정 코더 LLM(Qwen2.5-Coder-32B-Instruct)으로 코드 생성; (1) naive: VLM 이미지 입력이 직접 코드(컴포넌트 선택 2a + 코드 작성 2b) 생성; (2) naive+text: 스케치+텍스트를 VLM에 제공해 직접 코드 생성; (3) IR: VLM이 Stage1a(닫힌 어휘의 11개 태그로 존재요소 선탐색)→Stage1b(JSON 형식 IR 작성)으로 IR를 생성하고, 고정 코더 LLM이 IR를 받아 Stage2a(컴포넌트 선택)·2b(코드 작성) 수행; (4) IR+text: 스케치+텍스트에서 IR 생성 후 코더에 전달.
* IR 스키마는 world, grounds, parts, connectors, constraints, joints, loads, beams, excitation 등으로 그룹화된 JSON이며 각 필드에 자유문 설명(어떻게 읽었는지)을 추가 가능.
* 평가는 네 단계: 실행가능성(Exudyn 실행 및 솔루션 파일 생성), 토폴로지(시뮬레이션 모델→그래프, 노드 유형 카테고리 일치하는 그래프 동형성 검사, 타임아웃 60s), 파라미터 일치(동형성 대응 하에서 rtol=1e-4, atol=1e-6으로 수치 비교), 궤적 일치(상태 좌표 전시간 스택의 노름이 ε=0.1 이하).
* 통계: 12개 오픈-웨이트 VLM에 대해 0-온-온(temperature=0) bf16, vLLM 서빙, 단일 NVIDIA RTX PRO 6000(96GB)에서 실행.
* 소거실험: JSON IR vs 자유문 IR, Stage1a(태그 선탐색) 유무 비교.
* 강건성: 스케일(0.9×→0.2×) 및 회전(±45°) 변형과 손그림(8개 모델, 3사람 세트 A/B/C) 전이 실험.

## 주요 결과

- 파이프라인 평균 성공률(12개 VLM 평균): text-only baseline(고정 코더 LLM) 94.8%, naive(스케치→VLM 직렬코드) 23.9%, naive + text 70.2%, IR(스케치→IR→고정 코더) 48.0%, IR + text 78.2%.
- 스케치-단독 조건에서 2단계(IR) 파이프라인은 naive 대비 성공률을 두 배로 향상시킴(48.0% vs. 23.9%), 이 차이는 VLM 12종에 대해 중간값 이득 17.8 퍼센트포인트로 통계적으로 유의(p = 0.003, Wilcoxon signed-rank).
- 코더 LLM을 고정하면(인식만 변함) 텍스트→스케치 전환으로 성공률이 94.8%에서 48.0%로 하락하여 손실의 주 원인이 인식(스케치 해독)임을 확인.
- IR의 성능 이득은 JSON 스키마 자체가 아니라 Stage1a의 닫힌 어휘(11개 태그) 선탐색에 기인함. 소거실험에서 선탐색이 없으면 JSON IR의 손해가 커지고(자유문 IR가 무선택 시 중간값 +17.0 PPs 우세, p = 0.001), 선탐색이 있으면 자유문과의 격차가 줄어듦(중간값 6.5 PPs, p = 0.002).
- 에러 분류(평균, IR 파이프라인): 컴포넌트 선택 성공률 98.1%, 실행 성공률 91.6%, 올바른 토폴로지 68.3%, 올바른 파라미터 48.1%로, 가장 큰 병목은 토폴로지·파라미터 읽기에 있음(즉 인식 오류가 주된 실패 원인). 궤적 일치는 토폴로지·파라미터가 맞으면 따름(정합성이 보장됨).

## 한계

- 저자가 명시한 한계: 주된 벤치마크는 자동 생성된(렌더링된) 스케치에 기반해 체계적 변형과 완전한 그라운드트루스를 가능하게 했으나 손그림 샘플은 작음(8개 모델 × 3세트 중 세트 A는 개발 중 사용됨)으로 보다 큰 독립적 손그림 데이터가 필요하다고 저자들이 밝힘.
- 저자가 명시한 한계: 강건성 테스트는 성능 스펙트럼을 대표하는 4개 VLM에 대해 수행했으며, IR의 이득이 상용/독점 VLM 전반에 걸쳐 동일하게 적용되는지는 추가 검증이 필요함(논문에서 소유권 VLM에는 제한적으로 평가함).
- 실험적·관찰적 제약: 파이프라인은 고정된 순서로 실행되고 오류를 수정하는 루프가 없으므로 실패 시 자동 재시도·수정 전략(에이전트식 계획·재시도)은 평가되지 않음.
- 범위 제약: IR는 코드-중립으로 설계되었으나 실제로 Exudyn 기반 코드로만 검증되었고 상용 다른 멀티바디 툴(예: Project Chrono 등)에의 전이는 본문에서 평가되지 않음(전이가 '원리상 가능'하다고만 명시).

## 개발자 관점

- 재현성: 논문에서 사용한 코드, 프롬프트, 스케치 데이터는 공개 깃허브(https://github.com/tmoeltnerUIBK/sketch2sim.git)로 제공되어 재현이 가능함.
- 리소스·구현: 모든 모델은 bf16로 unquantized 상태(vLLM 서빙)로 단일 NVIDIA RTX PRO 6000(96GB)에서 실행되었고, 추론은 온도 0, 확장 추론(extended reasoning)은 사용하지 않아 응답시간·비용을 낮춤. 확장 추론은 이전 작업에서 추론시간을 10배 이상 늘림.
- 파이프라인 설계 권장: 스케치 입력 기반 시스템에서는 스케치 인식 단계에서 닫힌 어휘의 요소 선탐색(checklist)을 도입하면(예: 11개 태그) 구조적 오독을 크게 줄일 수 있음. 구조화된 IR를 쓸 경우에도 태그 선탐색을 포함시키는 것이 중요함.
- 검증·안전성: 자동화된 평가 루틴(실행성·그래프 동형성·파라미터 비교·궤적 비교)을 파이프라인에 통합하면 모델 생성의 물리적 정합성을 보장할 수 있고, 운영 환경에서는 이 검증 스텝을 배포 전 필수로 둬야 함.
- 입력 품질 요구사항: 신뢰할 만한 성능을 위해 스케치 해상도(논문 실험 기준: 표준 크기 1092×728, VLM 인코더 토큰화 단위와 정렬됨)를 유지하고 최소 0.7× 이상 크기 및 ±10° 이내 회전을 권장함(이하로 가면 성능 급감). 실제 어플리케이션에서는 전처리(크기 보정·회전 보정)와 사용자 가이드가 필요함.

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(페이지 1–24)의 내용만을 근거로 작성되었다. 표·표본·수치(성공률, 검사 허용오차, 벤치마크 구성, 실험 설정 등)는 본문에 명시된 값들을 그대로 사용했으며, 본문 외부의 구현·추가 실험 결과나 비공개 모델 동작 세부사항은 포함하지 않았다.
