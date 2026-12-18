# PRISM-DS: Closing the Task-Profile-to-Skill Loop for Data-Science Agents

- **게시일:** 2026-12-18
- **arXiv:** [2612.27692v1](http://arxiv.org/abs/2612.27692v1) · [PDF](https://arxiv.org/pdf/2612.27692v1)
- **저자:** Fan Shu, Yite Wang, Ruofan Wu, Boyi Liu, Zhewei Yao, Yuxiong He, Feng Yan
- **분야:** cs.AI
- **선정 점수:** 5.06
- **선정 이유:** 최근성 0.9, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.5, 학술 신호 0.8, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-18 목록으로 돌아가기](../daily/2026-12-18.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Overall workflow of PRISM-DS. The system first profiles the task into a structured report, retrieves](../assets/papers/prism-ds-closing-the-task-profile-to-skill-loop-for-data-science-agents/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Overall workflow of PRISM-DS. The system first profiles the task into a structured report, retrieves*

![Figure 2: Profile-guided agentic retrieval. The task profile provides the information used to construct the retrieval](../assets/papers/prism-ds-closing-the-task-profile-to-skill-loop-for-data-science-agents/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2: Profile-guided agentic retrieval. The task profile provides the information used to construct the retrieval*

![Figure 4: Step-wise RPG curves on DSBench (Jing et al., 2024). Left: GPT-5. Right: Claude Sonnet 4.5. X-axis:](../assets/papers/prism-ds-closing-the-task-profile-to-skill-loop-for-data-science-agents/figure-3.jpg)

*Figure · 원문 PDF 7쪽 · Figure 4: Step-wise RPG curves on DSBench (Jing et al., 2024). Left: GPT-5. Right: Claude Sonnet 4.5. X-axis:*

<!-- paper-visuals:end -->

## 한 문장 요약

PRISM-DS는 데이터 과제의 특성과 난점을 진단하고 이에 맞는 구현 가능한 기술을 초기 생성과 단계별 개선 때 반복 검색하여 데이터 사이언스 에이전트의 모델링 선택을 개선한다.

## 해결하려는 문제

기존 에이전트는 데이터의 결측·불균형·시간 구조와 평가 지표를 명시적으로 진단하지 않은 채 LLM의 내재 지식, 사례 검색 또는 웹 검색에 의존하기 쉽다. 이 때문에 검색 결과와 모델링 선택이 현재 과제의 실제 난점이나 수정 중인 파이프라인 단계에 맞지 않을 수 있다. 연구 질문은 관찰된 데이터에 근거한 과제 프로파일과 적용 조건이 명시된 기술 검색을 연결하고 개선 단계마다 검색을 반복하면, 제한된 실행 예산에서 해법의 품질과 신뢰성을 높일 수 있는가이다.

## 핵심 기여

- 메달 수상 노트북 1,504개에서 추출한 기술 4,421개를 모달리티→과제 유형→난점→해결 방법군의 4단계 분류와 파이프라인 단계 태그로 구성하였다.
- 데이터에서 관찰한 근거와 평가 지표를 구조화된 프로파일로 만들고, 이를 기술의 적용 조건과 연결하는 과제 프로파일-기술 검색 루프를 제안하였다.
- LLM 검색 에이전트가 분류 체계를 탐색하고 초기 해법 생성뿐 아니라 선택된 파이프라인 단계의 개선 시에도 기술을 다시 검색하도록 하였다.
- 고정 검증 분할, 제출물 검증기, 개선안 평가 에이전트를 결합하고 세 벤치마크 및 여러 LLM 백본에서 성능을 평가하였다.

## 접근 방법

* 프로파일러는 과제 설명과 이용 가능한 학습·테스트 데이터를 검사해 모달리티, 과제 유형, 지표와 방향, 결측률·값 분포 및 근거가 있는 난점을 기록한다.
* 검색 에이전트는 분류 체계 탐색, 난점·코드 단계 필터, 의미 검색과 기술 상세 조회를 도구 호출로 조합하고 적용 조건과 LLM 관련성 필터를 통과한 기술을 반환한다.
* 같은 대회에서 나온 기술은 평가 시 제외하며, 적합한 기술이 없으면 선택적으로 웹 검색을 사용한다.
* 초기화에서는 검색 결과 한 묶음을 공유하며 이전 후보와 점수를 참고해 후보 5개를 순차 생성한다.
* 이후 최고 후보를 블록으로 나누고 보상, 방문 횟수, 감소하는 탐색 계수와 단계 사전값을 사용하는 UCT로 개선 대상을 선택해 단계별 검색과 개선을 5회 수행한다.
* 평가 에이전트가 유망하다고 판단한 변경만 실행하고, 고정 검증 분할에서 기존 최고 점수보다 좋은 후보를 유지한다.
* 제출물의 행 수·식별자 정렬·구조를 규칙 기반으로 검사하고 실패 시 디버깅한다.
* 이 논문은 새 예측 모델의 학습보다 기존 LLM과 도구를 이용한 추론 시 오케스트레이션을 다룬다.

## 주요 결과

- 공통 설정은 CPU 전용 해법 실행, 프레임워크별 10개 해법 단계, 단계당 최대 3회 추가 디버깅이다. PRISM-DS는 초기 후보 5개와 개선 5회를 사용하며, 비교 대상은 DS-Agent, ML-Master, MLE-STAR이다.
- DSBench 74개 과제에서 GPT-5 기반 최종 RPG는 PRISM-DS 64.01±0.46%, 최강 기준선 DS-Agent 54.99±0.66%로 9.02%p 차이였다. RPG는 과제별 벤치마크 기준선과 전문가 점수를 이용해 정규화한 지표이다.
- DSBench 구성요소 실험에서 모든 구성요소를 끈 경우 54.84±0.88%, 핵심 프로파일-검색 루프만 켠 경우 62.48±0.43%, 전체 시스템은 64.01±0.46%였다. 같은 KB를 쓴 임베딩 검색에서는 원문 질의 59.16%, 프로파일 질의 62.87%, 프로파일 기반 에이전트 검색 64.01%였다.
- MLE-Bench-Lite의 17개 과제에서는 GPT-5 기반 유효 제출률이 100.00%, 메달 획득률이 52.94%였다. 가장 높은 기준선 메달 획득률은 ML-Master의 35.29%였다. 원래 22개 중 데이터가 1GB를 넘는 5개 과제는 제외하였다.
- DareBench 모델링 과제에서 GPT-5 기반 점수는 48.38±1.85로 최강 기준선 MLE-STAR의 44.24±2.09를 상회하였다. DSBench에서 Qwen3-32B를 사용했을 때도 최종 RPG는 55.71%로 최강 기준선 52.29%보다 높았다.

## 한계

- 저자 명시: 기술 KB는 Python 중심 데이터 사이언스 워크플로에 최적화되어 있으며 R, Julia, SQL 중심 환경으로의 확장이 필요하다.
- 저자 명시: 평가된 과제는 모두 KB 분류 체계의 적어도 한 분기에 대응했다. 분류 체계 밖 과제에서 웹 검색 대체 경로의 성능은 별도 벤치마크로 평가하지 않았다.
- 실험 범위상 제약: CPU 전용 실행과 MLE-Bench-Lite의 1GB 이하 부분집합 결과이므로 GPU 중심 모델이나 더 큰 데이터에 대한 효과를 직접 일반화하기 어렵다.
- 본문에서 확인되는 제약: 동일 검증 분할을 여러 후보 선택과 개선에 반복 사용하므로 검증 데이터에 대한 과적합 가능성이 있다. 고정 분할 자체가 시계열·그룹 구조에 적합함을 보장하지는 않는다. 이는 본문 절차에 근거한 추론이다.

## 개발자 관점

- 재현 시 KB 원천 대회와 평가 대회의 일치 여부를 필터링하고, 데이터 진단 결과·검색 경로·적용 조건·선택된 기술을 기록해야 한다. 기술 카드는 생성 프롬프트에서 필수 지시가 아니라 선택적 참고 자료로 제공된다.
- 후보 비교에는 동일한 검증 분할을 사용하되, 과제별 시간 순서와 그룹 경계를 반영하고 반복 선택에 따른 과적합을 별도로 점검하는 편이 안전하다.
- 생성 코드의 실행 성공만으로 제출 성공을 판단하지 말고 행 수, 식별자와 순서, 출력 스키마를 검증한 뒤 실패를 디버깅 루프로 보낼 수 있다.
- 비용 계획에서는 검색과 LLM 호출을 포함해야 한다. DSBench에서 PRISM-DS는 과제당 평균 79.35분과 358,420토큰을 사용했으며, MLE-STAR의 평균 59.84분보다 느렸다.
- 생성·개선 프롬프트는 CPU 환경과 허용 패키지를 전제로 하며 다중 폴드 교차검증을 금지한다. 배포 환경에 맞춰 패키지 제한, 시간 예산, 데이터 접근 권한과 샌드박스 정책을 다시 설계해야 한다.

**근거 범위:** 논문 PDF 본문 기반 분석이며 제공된 1~26쪽 추출 텍스트의 본문, 표, 알고리즘과 부록을 검토하였다. 본문은 KB 원천을 금메달 노트북이라고도 기술하지만 부록의 KB 예시는 동메달로 표기하여 원천 구성에 불일치가 있다. 또한 부록은 일부 방법이 매 단계 최고 검증 체크포인트를 사용한다고 설명하지만 단계별 평균 표에는 하락 구간이 있어 선택·집계 세부사항을 확정하기 어렵다. 반복 실험 횟수와 KB 구축의 전체 구현 세부사항도 제공된 텍스트만으로는 명확히 확인하기 어렵다.
