# dLLMSlice: Elastic SM Partitioning and Layer-Preemptible Refresh for Diffusion LLM Serving

- **게시일:** 2026-12-09
- **arXiv:** [2612.13541v1](http://arxiv.org/abs/2612.13541v1) · [PDF](https://arxiv.org/pdf/2612.13541v1)
- **저자:** Mona Moghadampanah, Adib Rezaei Shahmirzadi, Farhana Amin, Dimitrios S. Nikolopoulos
- **분야:** cs.DC
- **선정 점수:** 5.48
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.1, 개발자 관심 0.6, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.4

[← 2026-12-09 목록으로 돌아가기](../daily/2026-12-09.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Serving a long Refresh (A), a shorter Refresh (B) that](../assets/papers/dllmslice-elastic-sm-partitioning-and-layer-preemptible-refresh-for-diffusion-llm-serving/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: Serving a long Refresh (A), a shorter Refresh (B) that*

![Figure 2: Block-wise cached dLLM inference. (a) A request](../assets/papers/dllmslice-elastic-sm-partitioning-and-layer-preemptible-refresh-for-diffusion-llm-serving/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2: Block-wise cached dLLM inference. (a) A request*

![Figure 3: Refresh–Reuse interference under Sangam. (a) A sample of 40 consecutive serving iterations. (b) Request latency](../assets/papers/dllmslice-elastic-sm-partitioning-and-layer-preemptible-refresh-for-diffusion-llm-serving/figure-3.jpg)

*Figure · 원문 PDF 4쪽 · Figure 3: Refresh–Reuse interference under Sangam. (a) A sample of 40 consecutive serving iterations. (b) Request latency*

<!-- paper-visuals:end -->

## 한 문장 요약

dLLMSlice는 GPU의 SM을 탄력적으로 분할하고 Transformer 레이어 경계에서 Refresh를 중단·재개하는 LayerRefresh와 작업량 기반 스케줄러를 결합해 반복되는 Refresh와 경량 Reuse 간의 간섭을 줄여 dLLM 온라인 서빙 성능을 높인다.

## 해결하려는 문제

블록 단위 KV 캐시를 쓰는 diffusion LLM(dLLM) 추론에서는 각 출력 블록 경계마다 전체 컨텍스트를 재계산하는 비용이 큰 Refresh와 캐시를 재사용하는 경량 Reuse가 반복된다. 기존 시스템은 두 단계를 시간적으로 공유해 Reuse가 긴 Refresh 뒤에 정체되거나(시간 공유), SM을 정적으로 분할해도 실행 중인 Refresh가 Idle SM을 회수하지 못하고 짧은 Refresh가 긴 Refresh에 막히는(공간 분할 + 비선점적 실행) 문제가 있다. 연구 질문은 어떻게 GPU를 공간적으로 탄력 공유하면서도 Refresh를 선점(preemptible) 가능하게 해 간섭을 줄이고 높은 SLO 달성률과 좋은 처리량을 확보할 수 있는가이다.

## 핵심 기여

- Refresh–Reuse 간섭을 정량적으로 분석하고 시간 공유 및 정적 SM 분할의 한계를 규명함(논문 §3).
- LayerRefresh: Transformer 레이어 경계에서 Refresh를 한 레이어 단위로 실행·중단·재개해 선점과 SM 재할당을 가능하게 함(논문 §4.3).
- Elastic SM partitioning: Refresh와 Reuse에 서로 다른 SM 파티션을 할당하고, 한 단계가 비활성일 때 다른 단계가 해당 SM을 회수하도록 구현함(논문 §4.2).
- Work-aware 스케줄러: 프롬프트 길이와 최대 생성 예산을 바탕으로 잔여 작업량을 추정해 Refresh 우선순위를 정하고, 대기 기반 우선도 승격으로 기아를 완화함(논문 §4.4).
- 구현(기존 Sangam 확장)과 실험: CUDA Green Contexts 기반으로 LayerRefresh·탄력적 파티셔닝을 Sangam에 통합해 A100 및 L40S에서 LLaDA-8B·Dream-7B로 평가하고 성능·정확도·오버헤드를 검증함(논문 §5, §6).

## 접근 방법

* 아키텍처 개요: dLLMSlice는 Refresh 큐와 Reuse 배치를 독립적으로 관리하고, 두 단계가 동시에 활성화될 때는 오프라인 프로파일링으로 정한 고정 비율의 SM 파티션(예: A100에서 LLaDA-8B는 Reuse에 24 SM 할당)을 사용해 Refresh와 Reuse를 서로 다른 SM 위에서 병행 실행한다(§4.2).
* LayerRefresh: Refresh를 Transformer의 각 레이어 단위로 실행하고, 레이어 ℓ이 끝난 시점에서 히든 스테이트(h_ℓ), 다음 레이어 인덱스, 유지할 KV 캐시 페이지 등을 보존해 중단(Suspend)·재개(Resume)를 가능하게 한다.
* 중단은 반드시 레이어 경계에서 이뤄지며 최대 동시 보존 Refresh 수를 제한(기본 3개)해 메모리 사용을 통제한다(§4.3, Alg.1).
* 스케줄링: 각 요청 i의 잔여 작업량 W_i는 남은 블록 수 n_i와 프로파일된 per-layer Refresh 시간 b_TR(L_i), Reuse 단계 시간 b_TU(1,L_i)를 이용해 식(1)로 계산하고(논문 §4.4), 대기열은 잔여 작업량이 작은 순으로 정렬한다.
* 대기 중인 더 짧은 Refresh는 실행 중인 Refresh를 레이어 경계에서 선점할 수 있으며, 누적된 suspension 시간이 추정된 uninterrupted 실행시간에 도달하면 추가 선점이 금지된다.
* 우선도 승격은 대기시간 누적으로 임계치 X(기본: 평균 고립(latency)×4)를 넘으면 적용된다(§4.4).
* 구현 세부사항: Sangam을 약 3.3K 줄의 Python 코드와 1.1K 줄의 오프라인 프로파일러로 확장했고, PyTorch·FlashInfer·cuda-python Green Contexts로 SM 파티션을 생성·관리하며, 전체 GPU Reuse는 CUDA Graph, 분할 실행은 즉시(eager) 실행으로 처리한다(§5).

## 주요 결과

- 평가 환경: NVIDIA A100(108 SM, 80GB)에서 LLaDA-8B(32-layer)·Dream-7B(28-layer)와 세 가지 워크로드(Azure, LongBench QA, arXiv)를 사용했고, LLaDA-8B는 L40S에서도 평가(§6.1).
- 서빙 용량(80% SLO 달성 기준, 2× median isolated latency) 평균 결과(표 2): 예시로 LLaDA-8B Azure에서 Sangam 0.703 req/s → dLLMSlice 0.912 req/s(≈30% 증가). 표 전체 기준으로 A100에서 Sangam 대비 dLLMSlice가 모델·워크로드 합쳐 7–30% 용량 증가, Sangam-WA(작업 인지 스케줄링만 적용) 대비 최대 30% 향상 보고(§6.2, 표 2).
- 고부하에서의 goodput(표 3): A100에서 dLLMSlice는 Sangam 대비 LLaDA-8B에서 20–45% 좋은 요청 처리량(goodput) 향상, Dream-7B에서 15–28% 향상(§6.2, 표 3).
- 지연·꼬리 지연: 중간(latency median)은 Sangam 대비 12–31% 감소했으나 p99는 워크로드별 차이 존재(예: arXiv에서는 p99가 11–19% 증가, Azure에서는 p99가 최대 3% 이내 증가). p99 악화는 우선도 승격 임계치 X를 낮춰 완화 가능(§6.2, §6.4).
- 오버헤드 및 정확성: 단독 Refresh를 레이어별로 실행해도 전체 연속 실행 대비 오버헤드는 0.2% 이내이며, SM 할당 변경의 호스트 지연 중앙값은 0.065 ms, Resume 중앙값은 1.33 ms, 스케줄 결정 중앙값은 84.7 μs이다. 검증 실험(각 모델 A100에서 426 Refresh, LLaDA-8B 추가로 L40S 426 Refresh 포함)에서 중단·재개·SM 재할당을 포함한 모든 테스트 사례의 logits가 비트-동일(bitwise-identical)을 보였고 per-layer KV 체크섬도 일치함(§6.6).

## 한계

- 저자 명시 제한사항: dLLMSlice는 반복되는 Refresh-Reuse 패턴이 뚜렷한 캐시된 dLLM 서빙에 타깃을 둠으로써 가벼운 부하나 요청 자체가 Refresh 중심인 경우 이득이 줄어듦(논문 §8).
- 실험 범위 제한: 평가 대상은 A100에서 두 모델(LLaDA-8B, Dream-7B)과 L40S에서 LLaDA-8B, 세 워크로드(포아송 도착)로 한정되어 있으며 CUDA Green Contexts(엔비디아 전용)에 의존함(논문 §8, §6).
- 아키텍처·운영 제약: 정적 병행 SM 파티션을 오프라인 보정으로 결정하므로 워크로드 특성이 크게 변하면 재보정이 필요할 수 있고, 우선도 승격은 기아를 완화하지만 엄격한 대기시간 상한을 보장하지 않음(논문 §4.2, §4.4, §8).
- 확장성 한계: 텐서 병렬(tensor-parallel) 실행에서 LayerRefresh를 적용하려면 랭크 간 레이어 경계 동기화가 필요하고, 다중 GPU 배치나 버스티(arrival burst) 트래픽 처리는 향후 과제임(논문 §8).

## 개발자 관점

- 재현·구현: 구현은 Sangam 기반으로 약 3.3K 줄의 Python 코드와 1.1K 줄의 프로파일러를 추가했으며 PyTorch·FlashInfer·cuda-python Green Contexts를 사용하므로 Sangam 코드베이스와 NVIDIA 드라이버 기능(Green Contexts)에 접근 가능해야 함(§5).
- 오프라인 프로파일링: 모델당 오프라인 프로파일링 비용이 있음(약 35분/모델) — SM 파티션 선택과 스케줄 추정치(b_TR, b_TU)에 필요(§5, §6.6).
- 메모리·상태 관리: 레이어 중단 시 보존되는 히든 스테이트는 2·L·d 바이트(예: LLaDA-8B 4K 컨텍스트에서 32 MiB/Refresh)이고 기본적으로 최대 3개의 중단 Refresh를 허용해 메모리 유지량을 제어함(§4.3).
- 운영·튜닝: 우선도 승격 임계치 X(기본: 평균 고립 지연×4)는 p99와 goodput 간의 트레이드오프를 결정하므로 워크로드에 맞춰 조정해야 함(예: arXiv에서 X를 2×로 낮추면 p99 개선 대비 goodput 2–7% 손실) (§6.4).
- 배포 고려사항: SM 개수만 아니라 GPU별 메모리 대역폭·실제 Reuse 성능을 고려해 SM 파티션과 파라미터를 조정해야 하며(예: L40S는 SM 수는 많아도 Reuse 성능이 느려 더 큰 분리 이득), 텐서 병렬·다중 GPU 환경으로 확장하려면 추가 설계 필요(§6.5, §8).

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(본문 섹션 1–9, 표와 그림, 알고리즘 및 구현/평가 섹션)을 기반으로 작성했습니다. 수치는 논문 본문과 표(§6)에서 직접 인용했으며, 'GPU 수 절감'과 같은 일부 평가 해석은 논문이 가정한 선형 스케일링 전제 하에서 보고된 값입니다. PDF에서 확인되지 않거나 명시적이지 않은 내부 구현 세부(예: 내부 함수명)는 기술하지 않았습니다.
