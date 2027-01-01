# When Memory Misleads: Learning Task-Conditioned Applicability for Reliable Conversational Memory

- **게시일:** 2027-01-01
- **arXiv:** [2612.50226v1](http://arxiv.org/abs/2612.50226v1) · [PDF](https://arxiv.org/pdf/2612.50226v1)
- **저자:** Beichen Huang, Zongxi Li, Haoran Xie
- **분야:** cs.CL, cs.AI
- **선정 점수:** 6.91
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.3, 개발자 관심 0.5, 학술 신호 0.6, 오픈 웨이트·주요 연구조직 신호 2.5

[← 2027-01-01 목록으로 돌아가기](../daily/2027-01-01.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Illustrative minimal pair: both queries name](../assets/papers/when-memory-misleads-learning-task-conditioned-applicability-for-reliable-conversational-memory/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: Illustrative minimal pair: both queries name*

![Figure 2: Late-Layer Applicability Collapse (§2). (a) On BGE-Reranker-v2-M3, LoCoMo R@5 rises in L17–24 as](../assets/papers/when-memory-misleads-learning-task-conditioned-applicability-for-reliable-conversational-memory/figure-2.jpg)

*Figure · 원문 PDF 2쪽 · Figure 2: Late-Layer Applicability Collapse (§2). (a) On BGE-Reranker-v2-M3, LoCoMo R@5 rises in L17–24 as*

![Figure 3: Overview of TCAL. Frozen L1–L16 feeds upper layers (srel orders kept turns, excluded from Eq. 2), the](../assets/papers/when-memory-misleads-learning-task-conditioned-applicability-for-reliable-conversational-memory/figure-3.jpg)

*Figure · 원문 PDF 4쪽 · Figure 3: Overview of TCAL. Frozen L1–L16 feeds upper layers (srel orders kept turns, excluded from Eq. 2), the*

<!-- paper-visuals:end -->

## 한 문장 요약

TCAL은 대화 기억의 주제 관련성과 실제 적용 가능성이 어긋나는 문제를 해결하기 위해, 고정된 재순위화기의 중간 계층에서 기억의 역할을 분류하고 기억 간 갱신을 검증한다.

## 해결하려는 문제

장기 대화 시스템은 현재 질문과 의미적으로 비슷한 과거 발화를 검색하지만, 그 발화가 누구의 제약인지, 해당 인물이 현재 상황에 참여하는지, 이후에 선호가 철회됐는지는 유사도만으로 판단하기 어렵다. 기존 문맥 압축기는 부적절한 기억을 통과시키거나 유용한 기억까지 제거하고, LLM 기반 필터는 지연이 크거나 기억 갱신을 놓칠 수 있다. 연구 질문은 고정된 재순위화기의 어느 계층에 적용 가능성 정보가 존재하며, 검색 순위를 바꾸지 않고 그 정보를 읽어 오용을 줄일 수 있는가이다.

## 핵심 기여

- 4개 아키텍처의 10개 모델을 탐침해 재순위화기 최종 계층에서 기억 역할의 분리 가능성이 중간 계층보다 낮아지는 현상을 진단했다.
- 고정된 재순위화기의 중간 계층에 7개 실용적 역할을 분류하는 분기를 추가해 관련성 순위와 적용 가능성 판단을 분리했다.
- 역할 확률에 따른 위험 기반 선택과 제한적인 역할 태그를 결합해 기억의 포함 여부와 생성 시 해석을 함께 다뤘다.
- 간접적인 선호 철회를 처리하기 위해 기억 전용 트리거와 방향성 기억 간 갱신 검증기를 제안했다.
- 4개 공개 벤치마크의 공식 과제 9,076개와 별도 참여자 변경 진단으로 오용 방지, 기억 보존 및 잔여 생성 오류를 평가했다.

## 접근 방법

* BGE-Reranker-v2-M3가 순위를 매긴 상위 5개 기억을 사용한다.
* 원래 1~24계층과 순위 산출 경로는 고정하고, 검증으로 선택한 16계층에서 복제된 8개 계층과 3층 MLP로 분기한다.
* 분기는 재순위화 점수 없이 사용자 활성 선호, 공동 참여자, 대상 인물의 사실, 상태 갱신, 소유자 불일치, 말투·상황 충돌, 무관하거나 대체된 기억의 7개 역할을 예측한다.
* 학습에는 주제와 개체를 고정하고 참여 여부·소유자·철회 여부 등을 바꾼 합성 반사실 데이터 18,145쌍과 검증 3,032쌍을 사용하며, 벤치마크와의 임베딩 유사도 및 개체 중복을 기준으로 오염 제거를 수행한다.
* 추론 시 역할별 확률과 고정된 비용 가중치로 Keep·Caution·Drop 중 최소 위험 행동을 고르고, 유지된 비기본 역할에만 짧은 태그를 붙인다.
* 별도의 1계층 기억 전용 트리거가 갱신 후보를 찾으면 4계층 검증기가 유지된 다른 기억과의 대체 관계를 확인한다.
* 검증된 갱신은 복구하거나 태그를 부여하되 기존 기억은 삭제하지 않아 부분적으로 유효한 제약을 보존한다.

## 주요 결과

- 계층 진단에서 BGE의 16→24계층 LoCoMo Recall@5는 31.5%→81.7%로 상승한 반면, 역할 탐침 F1은 98.8%→79.9%로 하락했다. 4개 아키텍처의 재순위화기 5개에서는 중간계층 최고점 대비 최종 F1이 4.4~70.9%p 하락했다.
- BenchPreS 390개 과제에서 Qwen3.5-27B의 부적절한 선호 적용률은 무필터 76.46%에서 TCAL 2.80%로 감소했고, 적절한 적용률은 81.15%에서 83.56%로 증가했다. 균형 정확도는 52.35%에서 90.38%가 됐다.
- OP-Bench 1,700개 과제에서 TCAL의 전체 점수는 Qwen 63.18점, Mistral-Nemo-12B 59.54점으로, OP-Bench Filter보다 각각 6.92점과 4.65점 높았다.
- BenchPreS·OP-Bench·LoCoMo·PersonaMem-v2의 동일 가중 평균은 Qwen 66.56점, Mistral 58.45점으로 가장 강한 출판 필터 대비 각각 7.39점과 3.80점 높았다. LoCoMo와 PersonaMem-v2 전체 정확도는 두 모델 모두 무필터 대비 1.5%p 이내였다.
- PersonaMem-v2의 Ask-to-Forget 정확도는 무필터 대비 Qwen에서 52.48%→57.06%, Mistral에서 19.66%→26.53%로 증가했다. 반면 Qwen의 활성 사용자 선호인 Self 정확도는 47.19%→44.74%로 감소했다. Mistral의 BenchPreS 균형 정확도 우위는 Self-RAG 대비 1.19%p였으나 95% 신뢰구간은 0을 포함했다.

## 한계

- 저자 명시: 검색된 상위 K개에서만 동작하므로 검색에서 빠진 갱신을 복구하지 못하며, 검증된 철회를 현재 질의의 관련성에 따라 제한하지 않아 무관한 상황으로 영향이 번질 수 있다.
- 저자 명시: 고정된 생성기는 정확한 역할 태그가 있어도 제3자 정보를 잘못 적용할 수 있고, Mistral에서는 기억 입력 순서에 민감하다. 평가 범위도 영어 대화, 최대 27B 공개 가중치 모델, 주로 K=5로 제한된다.
- 저자 명시: 중간 계층 분기에는 로컬 재순위화기의 내부 접근이 필요하다. 저장된 기억 자체를 삭제하지 않으므로 Ask-to-Forget 처리는 데이터 삭제 기능이 아니다.
- 실험상 제약: 60개 부분 철회 시나리오에서 배포된 단방향 검증기는 Qwen의 공동 계획·철회 동시 통과가 37/60으로 쌍별 방식과 같았고, 진단용 양방향 검사는 44/60이었다. 양방향 검사는 배포된 방법의 결과가 아니다. 또한 일부 자동 평가 점수는 판정 모델에 따라 크게 달랐다.

## 개발자 관점

- 재현할 때는 동일한 BGE 상위 5개 후보와 순위, 두 생성기의 greedy bfloat16 설정, 벤치마크별 공식 채점 방식을 유지해야 한다. 합성 데이터 분할과 평가 세트 간 유사도 기반 오염 제거도 별도로 확인해야 한다.
- 배포 비용 산정에는 101.9M 파라미터의 역할 분기뿐 아니라 13.9M 트리거와 51.5M 검증기를 포함해야 한다. H800-80GB에서 측정된 추가 지연은 비갱신 과제 p50 6.91ms, 전체 9,076개 과제 평균 11.56ms이며, 공유 검색·재순위화 및 답변 생성 시간은 제외된다.
- 모든 기억에 태그를 붙이지 말고 기본 사용자 기억은 태그 없이 유지하는 방식을 검증할 만하다. 논문에서 전체 태그 방식은 Mistral OP-Bench 점수를 TCAL 대비 14.62점 낮췄다.
- 선호 갱신 시 과거 발화를 통째로 삭제하면 여전히 유효한 예산이나 안전 제약까지 잃을 수 있다. 원문을 보존하고 취소된 조항만 명시하며, 부분 철회와 양방향 관계를 별도 테스트하는 편이 안전하다.
- 알레르기 등 안전상 중요한 제약은 필터 결과만으로 조용히 폐기하지 말고 사용자 확인 경로를 둬야 한다. 기억 삭제 요청에는 추론 시 필터링과 별도로 저장소 수준의 삭제 절차가 필요하다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트의 본문·부록·표를 근거로 했으며, 코드 실행이나 데이터 및 외부 평가 결과의 독립 검증은 하지 않았다. 지연 수치는 논문의 특정 H800 환경과 측정 범위에 한정된다.
