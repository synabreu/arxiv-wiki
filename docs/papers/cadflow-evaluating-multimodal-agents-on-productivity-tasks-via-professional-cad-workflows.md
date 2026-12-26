# CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows

- **게시일:** 2026-12-26
- **arXiv:** [2612.41332v1](http://arxiv.org/abs/2612.41332v1) · [PDF](https://arxiv.org/pdf/2612.41332v1)
- **저자:** Yuchi Wang, Xinyu Fang, Rongyao Fang, Tiancheng Gu, Weihao Yu, Xilin Wei, Yizhou Wang, Dayiheng Liu, Hongsheng Li, Shuai Bai
- **분야:** cs.CL, cs.AI, cs.CV
- **선정 점수:** 5.04
- **선정 이유:** 최근성 0.7, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.6, 학술 신호 0.8, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-26 목록으로 돌아가기](../daily/2026-12-26.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Overview of CADFLOW. Left: CADFLOW comprises 130 professional CAD assignments spanning](../assets/papers/cadflow-evaluating-multimodal-agents-on-productivity-tasks-via-professional-cad-workflows/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: Overview of CADFLOW. Left: CADFLOW comprises 130 professional CAD assignments spanning*

![Figure 2: Overview of CADFLOW construction and evaluation. (a) Assignment Construction: Valid configurations](../assets/papers/cadflow-evaluating-multimodal-agents-on-productivity-tasks-via-professional-cad-workflows/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2: Overview of CADFLOW construction and evaluation. (a) Assignment Construction: Valid configurations*

![Figure 3: Performance across domains and functional capabilities. (a) Overall scores by domain. (b) Pass rates for](../assets/papers/cadflow-evaluating-multimodal-agents-on-productivity-tasks-via-professional-cad-workflows/figure-3.jpg)

*Figure · 원문 PDF 8쪽 · Figure 3: Performance across domains and functional capabilities. (a) Overall scores by domain. (b) Pass rates for*

<!-- paper-visuals:end -->

## 한 문장 요약

CADFlow는 멀티모달 에이전트의 전문 CAD 업무 수행 능력을 평가하기 위해 5개 분야의 연계형 설계 과제 130개와 프로그램 검사·독립 에이전트 검사를 결합한 평가 체계를 제안한다.

## 해결하려는 문제

기존 CAD 벤치마크는 주로 단순 부품 생성이나 개별 편집·조립 작업에 집중해, 실제 업무처럼 기존 설계를 해석하고 수정·조립·검증·납품하는 전체 과정을 충분히 평가하지 못한다. 또한 형상 생성 중심 인터페이스나 GUI 전용 조작만으로는 네이티브 CAD 프로젝트의 편집 가능성과 장기 작업 수행 능력을 함께 측정하기 어렵다. 이 논문은 최신 모델의 일반적인 코딩·멀티모달 능력이 복잡한 전문 CAD 워크플로의 신뢰할 만한 완수로 이어지는지를 묻는다.

## 핵심 기여

- 기계·제품 63개, 건축·인테리어 28개, 토목 14개, 플랜트·시설 13개, 회로·PCB 12개로 구성된 130개 과제 벤치마크를 제시한다.
- 분야·언어·지시 형식·작업·입력 자료를 조합해 과제를 설계하고, 핵심 설계 변경이 후속 조립과 검증에 영향을 주도록 전문가가 각 과제를 검토·수정한다.
- 기능 정확성, 엔지니어링 품질, 시각 품질을 분리하는 5,173개 비공개 검사항목과 프로그램 검사·독립 판정 에이전트의 이중 평가 절차를 구축한다.
- 12개 모델의 전체 성능과 기능별 통과율을 비교하고, 중간 프로젝트 제공 및 CAD 인터페이스 변경이 결과에 미치는 영향을 분석한다.
- 전문가 10명이 평가한 산출물 100개와 자동 평가를 비교하고, 판정 모델·점수 집계·실행 하네스의 민감도를 추가로 검토한다.

## 접근 방법

* 각 과제는 자연어 지시, 도면·사양·기존 CAD 프로젝트 등의 보조 자료, 에이전트에게 공개하지 않는 체크리스트로 구성된다.
* 과제 구성 시 설계 행렬에서 후보를 추출하고 MLLM 판정으로 충돌하는 조합을 제거한 뒤, MLLM 초안을 분야 전문가가 수정한다.
* 체크리스트도 모델이 생성·검증하고 전문가가 검토한다.
* 별도의 모델 학습은 제안하지 않는다.
* 평가 대상 에이전트는 격리된 Linux 환경에서 FreeCAD 1.1.3 또는 KiCad 9를 MCP와 애플리케이션 내 Python으로 조작해 네이티브 프로젝트와 요구된 산출물을 제출한다.
* 과제당 생성 예산은 최대 12시간과 500턴이며, 모든 모델은 지원되는 최고 추론 강도로 실행한다.
* 평가에서는 340개 항목을 프로그램으로 검사하고 나머지 4,833개는 GPT-6 Astra 판정 에이전트가 네이티브 객체·작업 사본·렌더링을 이용해 검사한다.
* 기능 항목은 이진 판정하며 연관 항목을 모두 충족해야 해당 기능 단위에 점수를 부여한다.
* 엔지니어링·시각 항목은 0~3점으로 평가하며, 중요 항목 실패 시 해당 범주 점수를 60점으로 제한한다.
* 과제별 최종 점수는 기능 점수/100에 엔지니어링·시각 점수의 평균을 곱하고, 이를 과제 간 평균한다.

## 주요 결과

- 12개 모델 중 GPT-6 Astra가 종합 71.93점, GPT-6.1 Sol이 69.22점, Claude Opus 5.5가 66.11점을 기록했다. 8개 모델은 50점 미만이었으며 Seed2.1 Pro는 11.67점이었다.
- 모델별 평균을 종합한 기능 단위 통과율은 기하·배치 80.7%, 설계 조정 69.1%, 조립·연결 59.7%, 프로젝트 파일·내보내기 55.3%, 제조·유지보수 50.3%였다.
- FreeCAD 과제 20개에서 사전에 검증된 중간 프로젝트로 후속 작업을 시작하면, 동일한 후속 검사항목 기준 GPT-6.1 Sol은 68.41점에서 69.94점으로, Qwen3.8-Max는 26.32점에서 34.80점으로 올랐다.
- 같은 20개 과제에서 네이티브 MCP·Python 기준 대비 CadQuery 전용 방식은 Sol에서 16.61점, Qwen에서 8.56점 낮았고, GUI 전용 방식은 각각 25.43점과 14.19점 낮았다.
- 전문가의 산출물 종합 평가와 자동 점수의 피어슨 상관계수는 0.74였으며, 항목별 자동 평가와 전문가 평가의 상관계수는 기능 0.79, 엔지니어링 0.73, 시각 0.57이었다. 세 판정 모델을 사용한 비교와 네 가지 대체 점수 집계 방식에서는 모두 12개 모델의 순위가 유지됐다.

## 한계

- 저자가 보고한 성능 한계: 최신 에이전트도 기초 형상 생성에 비해 장기 워크플로의 일관성, 조립·연결, 납품 파일, 제조·유지보수 요구사항에서 성능이 떨어진다.
- 실험 범위상 제약: 과제는 영어와 중국어만 포함하고 기계·제품 분야가 130개 중 63개를 차지한다. FreeCAD와 KiCad 중심 결과를 다른 언어·상용 CAD 도구·산업 현장 전체로 일반화하기는 어렵다.
- 평가상 제약: 5,173개 항목 중 4,833개를 모델 판정자가 평가하며, 주 판정 모델인 GPT-6 Astra도 평가 대상이다. 교차 판정에서 순위는 유지됐지만, 시각 항목의 전문가 상관계수는 0.57로 기능 항목보다 낮다.
- 비교상 제약: 인터페이스·워크플로 이어 하기 실험은 전기 과제가 없는 20개 과제와 2개 모델에 한정된다. 인터페이스별로 표현 가능한 기능과 평가 대상 요구사항이 다르므로 점수 차이를 조작 방식만의 순수한 효과로 해석하기 어렵다. 중간 프로젝트의 효과도 초기 오류 방지 외에 제공된 설계 자체의 도움을 포함할 수 있다.

## 개발자 관점

- 재현 시 FreeCAD·KiCad 버전, MCP 도구, 모델별 하네스, 최고 추론 강도, 시간·턴 제한과 비공개 체크리스트 분리를 함께 맞춰야 한다. 본 실험에서 두 GPT 모델은 Codex CLI, 나머지는 Claude Code를 사용했다.
- 에이전트 구현에서는 형상 생성 후 끝내지 말고 네이티브 객체·치수·충돌·매개변수 변경 상태를 검사하고, 수정 후 재검증 및 납품 파일 재열기를 수행하는 단계를 명시하는 것이 유용하다.
- 긴 작업은 검증 가능한 중간 프로젝트로 나누어 저장하고, 후속 단계에서 기준 좌표와 치수의 일관성을 확인할 필요가 있다. 다만 중간 산출물 제공 효과는 논문의 제한된 부분집합에서 확인된 결과다.
- 비용 계획에는 생성뿐 아니라 판정 비용도 반영해야 한다. 과제당 보고 토큰 평균은 GPT-6 Astra가 912만, Claude Opus 5.5가 4,437만이었으며, 판정 에이전트에는 별도로 최대 6시간과 300턴이 허용됐다. 토큰 수는 공급자 보고 항목의 합으로 직접적인 금액은 아니다.
- 배포 시 렌더링이 그럴듯하다는 이유만으로 설계를 승인하지 말아야 한다. 논문은 조립 간섭, 출입구를 막는 가구, 토양에 묻힌 배수구를 확인했으므로 안전·제조 관련 산출물에는 독립 검사와 전문가 승인을 유지하는 것이 적절하다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트는 본문과 부록 25쪽을 포함하지만 원본 PDF, 코드, 데이터 및 외부 공개 여부는 독립적으로 확인하지 않았다. 첫쪽 그림 설명에는 모델 11개가 언급되나 본문 실험과 표 1은 12개 모델을 제시하므로 후자를 기준으로 정리했다.
