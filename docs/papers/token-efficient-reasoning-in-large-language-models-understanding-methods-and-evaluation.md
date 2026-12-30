# Token-Efficient Reasoning in Large Language Models: Understanding, Methods, and Evaluation

- **게시일:** 2026-12-30
- **arXiv:** [2612.46268v1](http://arxiv.org/abs/2612.46268v1) · [PDF](https://arxiv.org/pdf/2612.46268v1)
- **저자:** Lihao Zhuang, Wei Chen, Delu Zeng
- **분야:** cs.AI
- **선정 점수:** 4.77
- **선정 이유:** 최근성 1.0, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.7, 개발자 관심 0.6, 학술 신호 0.5, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-30 목록으로 돌아가기](../daily/2026-12-30.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Evolution of token-efficient reasoning from explicit CoT prompting in 2022 through symbolic representations,](../assets/papers/token-efficient-reasoning-in-large-language-models-understanding-methods-and-evaluation/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Evolution of token-efficient reasoning from explicit CoT prompting in 2022 through symbolic representations,*

![Figure 3: Dual-axis explicit taxonomy contrasting process efficiency and representation efficiency, alongside implicit](../assets/papers/token-efficient-reasoning-in-large-language-models-understanding-methods-and-evaluation/figure-2.jpg)

*Figure · 원문 PDF 6쪽 · Figure 3: Dual-axis explicit taxonomy contrasting process efficiency and representation efficiency, alongside implicit*

![Figure 4: Reported ∆accuracy (pp) versus token reduction (%) relative to each paper’s own baseline. Abbreviations:](../assets/papers/token-efficient-reasoning-in-large-language-models-understanding-methods-and-evaluation/figure-3.jpg)

*Figure · 원문 PDF 12쪽 · Figure 4: Reported ∆accuracy (pp) versus token reduction (%) relative to each paper’s own baseline. Abbreviations:*

<!-- paper-visuals:end -->

## 한 문장 요약

이 논문은 대형 언어모델의 정확도를 유지하면서 추론 토큰을 줄이는 방법을 이해하기 위해 단일 추론 경로 연구를 과정 효율, 표현 효율, 잠재 추론으로 분류하고 정확도·토큰·실제 연산비용의 상충관계를 분석한 서베이다.

## 해결하려는 문제

긴 추론 연쇄는 이미 구한 답을 반복 검증하거나 정답에서 오답으로 이탈할 수 있고, 학습 과정의 길이 편향도 장황함을 강화할 수 있다. 반대로 일률적인 길이 제한은 어려운 문제에서 유망한 풀이를 조기에 포기하게 만든다. 논문은 토큰 효율을 어떻게 정의하고, 비효율과 중복이 왜 발생하며, 추론 과정·표현·잠재 계산을 통해 어떻게 개선할지를 묻는다. 특히 잠재 추론에서는 출력 토큰 감소만으로 실제 연산비용 감소를 판단할 수 없다고 지적한다.

## 핵심 기여

- 기대 정확도와 비용의 제약 최적화 및 파레토 관점에서 토큰 효율을 정의하고, 명시적 추론의 비용을 추론 토큰과 최종 답변 토큰의 합으로 구분했다.
- 명시적 추론을 추론량을 조절하는 과정 효율과 표현 방식을 바꾸는 표현 효율로 분리하고, 암묵적·잠재 추론을 별도 축으로 정리했다.
- 과잉 추론, 미숙한 조기 중단, GRPO의 길이 편향과 자기 수정의 한계를 설명하고, 중복 탐지 기준 9가지를 비교했다.
- 특정 추론 구간을 제거해도 기대 과제 보상이 허용 오차 내에서 유지되면서 비용이 줄어드는 반사실적 중복 개념과 다중 구간 제거의 비가산성 문제를 제시했다.
- 대표 최적화 방법 43개의 특성과 기존 논문의 정확도·길이 결과를 비교하고, 잠재 추론에 대해서는 반복 깊이·FLOPs·메모리·지연시간을 함께 보고할 것을 제안했다.

## 접근 방법

* 새 모델을 학습하거나 통합 실험을 수행한 논문이 아니라, 2026년 12월까지의 관련 문헌을 주제별 검색과 인용 추적으로 수집한 서베이다.
* 단일 추론 경로의 프롬프트 예산, 조기 종료, 추론 모드 전환, SFT·선호도 최적화·강화학습 기반 길이 제어를 과정 효율 방법으로 분류한다.
* 간결한 초안, 토큰·구간 압축, 기호 표현은 표현 효율 방법으로 정리한다.
* 암묵적·잠재 방법은 명시적 추론의 가중치 내재화, 은닉 상태를 다시 입력하는 연속 사고, 공유 블록의 반복 계산으로 나누어 추가 모듈과 반복 깊이, FLOPs 및 KV 캐시 특성을 비교한다.
* 문헌의 주 평가 과제는 GSM8K·MATH-500·AIME 수학, ProntoQA·ProsQA 논리, BigCodeBench 프로그래밍, GPQA 과학 질의응답이다.
* 병렬 샘플링, 다중 모델 라우팅, 도구 사용 및 시스템 수준 가속은 범위에서 제외한다.

## 주요 결과

- DEER의 원 논문에서는 10개 벤치마크와 11개 모델 평가에서 프로그래밍 벤치마크의 평균 생성 길이가 64.9% 줄고 pass@1이 2.1%포인트 상승했다. BigCodeBench에서는 길이가 67.1% 줄고 pass@1이 0.2%포인트 하락했다. 종단 간 지연시간은 27.9~40.1% 감소한 것으로 보고됐다.
- DAST는 DeepSeek-R1-Distill-Qwen-7B의 MATH-500 평균 출력을 3,506개에서 2,802개 토큰으로 20.1% 줄였으며 정확도는 92.8%에서 92.6%로 변했다. 같은 체크포인트의 AIME24 정확도는 60.0%에서 53.3%로 하락했다. 논문은 AIME24에 대응하는 토큰 절감률이 별도로 보고되지 않아 직접 짝지어 비교하지 않았다.
- Chain of Draft는 GPT-4o의 GSM8K 출력을 일반 CoT 대비 평균 205.1개에서 43.9개 토큰으로 78.6% 줄였지만, 정확도도 95.4%에서 91.1%로 하락했다.
- TokenSkip은 Qwen2.5-14B-Instruct의 GSM8K 평균 추론 길이를 313개에서 181개 토큰으로 42.2% 줄이면서 정확도 차이를 0.4%포인트 이내로 유지했다고 보고됐다.
- 병렬 잠재 반복 방식은 H100에서 추론 SFT 기준 대비 지연시간이 15.16초에서 11.47초로 줄었지만, 최대 메모리는 3.3GiB에서 6.3GiB로 늘었다. 이는 출력 토큰 절감과 실제 자원 절감이 같지 않음을 보여주는 사례다.

## 한계

- 저자 명시: 원 논문들이 추론 토큰과 답변 토큰을 별도로 보고하는 경우가 드물고, 잠재 추론에서는 동일 조건의 FLOPs·메모리·지연시간 비교도 부족하다.
- 저자 명시: 방법별 모델, 프롬프트, 디코딩 설정과 기준선이 달라 보고된 절감률을 통합 순위로 직접 비교할 수 없다.
- 저자 명시: 표의 43개 방법 중 40개가 수학에서 평가되어 있으며, 형식 논리·코드와 검증이 어려운 과제로의 일반화는 충분히 입증되지 않았다.
- 저자 명시: 확신도, 엔트로피, 특정 전환 표현은 반사실적 중복의 근사치일 뿐이다. 과신한 오답이나 나중에 효용이 나타나는 준비 단계에서 조기 종료·압축이 실패할 수 있다.

## 개발자 관점

- 배포 전 동일 모델·프롬프트·디코딩 설정에서 기준선을 재현하고 정확도와 추론·답변·전체 출력 토큰을 따로 기록한다. 고정 배치 크기의 지연시간 중앙값과 95백분위수도 함께 측정한다.
- 닫힌 API에서는 먼저 간결한 프롬프트나 문제별 예산을 검증하되, 쉬운 문제와 어려운 문제를 나누어 평가한다. 단순한 일괄 토큰 상한은 복잡한 풀이를 잘라낼 수 있다.
- 조기 종료나 반성 억제는 신뢰도 보정과 오답 분석을 병행한다. 모델이 ‘Wait’ 같은 특정 표현을 쓰지 않거나 확신에 찬 오답을 내는 경우에도 안전한지 확인한다.
- 잠재·반복 추론을 도입할 때는 출력 토큰뿐 아니라 잠재 반복 횟수, FLOPs, 최대 KV 메모리와 종단 간 지연시간을 길이 제어된 명시적 추론 기준선과 비교한다.
- 수학 외의 실제 업무 데이터와 난도별 집합을 준비하고 정답에서 오답으로 바뀌는 비율과 조기 중단 오류를 추적한다. 비용 절감 목표보다 서비스에 필요한 최소 정확도를 먼저 정한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트의 1~16쪽을 근거로 했으며, 수치는 서베이가 인용한 원 논문의 보고값이지 이 서베이의 통합 재실험 결과가 아니다. 원 논문 PDF와 외부 서지 정보는 별도로 검증하지 않았고, 일부 결과의 세부 실험 설정은 제공된 본문만으로 확인하기 어렵다.
