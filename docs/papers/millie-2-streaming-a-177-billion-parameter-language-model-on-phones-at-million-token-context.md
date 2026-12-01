# Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context

- **게시일:** 2026-12-01
- **arXiv:** [2611.41874v1](http://arxiv.org/abs/2611.41874v1) · [PDF](https://arxiv.org/pdf/2611.41874v1)
- **저자:** Ben Krause
- **분야:** cs.CL, cs.LG
- **선정 점수:** 5.71
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.2, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.1

[← 2026-12-01 목록으로 돌아가기](../daily/2026-12-01.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: The routed part of a mixture-of-experts module. Each selected expert receives the same](../assets/papers/millie-2-streaming-a-177-billion-parameter-language-model-on-phones-at-million-token-context/figure-1.jpg)

*Figure · 원문 PDF 3쪽 · Figure 1: The routed part of a mixture-of-experts module. Each selected expert receives the same*

![Figure 2: Qwen Sparse Attention. The indexer scores compact reference keys to select blocks. The](../assets/papers/millie-2-streaming-a-177-billion-parameter-language-model-on-phones-at-million-token-context/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2: Qwen Sparse Attention. The indexer scores compact reference keys to select blocks. The*

![Figure 3: Expert streaming. Early scores determine admissions to the resident pool. The destination](../assets/papers/millie-2-streaming-a-177-billion-parameter-language-model-on-phones-at-million-token-context/figure-3.jpg)

*Figure · 원문 PDF 6쪽 · Figure 3: Expert streaming. Early scores determine admissions to the resident pool. The destination*

<!-- paper-visuals:end -->

## 한 문장 요약

177B 파라미터 모델(Qwen3.8-Flash-Next)을 전화기에서 동작시키기 위해 전문가(Expert) 가중치와 과거 키/값(KV)을 저장소에서 스트리밍하고, 메모리에 이미 있는 항목을 우대하는 선행 예측과 Residency-Biased Attention(RBA) 및 고정 코드 기반의 로그 스케일 복구 학습을 결합한 방법을 제시한다.

## 해결하려는 문제

대형 희소( MoE ) 언어모델과 백만 토큰 급의 attention 히스토리를 한 프로세스의 RAM 한도(예: iPhone 18 Pro의 12 GB)에 맞춰 동작시키는 문제. 구체적으로는 (1) 전체 체크포인트(압축 후도 수십 GB)와 1M 토큰의 KV 캐시가 동시에 필요할 때 메모리 부족과 I/O 지연, (2) 레이어 실행 시점에 필요한 전문가 가중치/과거 블록을 제때 읽어오지 못해 발생하는 대기·성능 저하, (3) 저장소 기반 가중치·KV 선택 정책이 모델 품질에 미치는 영향이라는 기존 방법의 한계에 대응하는 것이 연구 질문이다.

## 핵심 기여

- 효율적 전문가 스트리밍(Expert streaming): 이전 레이어 상태로 어느 전문가를 가져올지 미리 예측하고 RAM에 있는 전문가에 보너스를 주어 우선 유지·재사용하며, 후보 비거주(expert)들에 대해 비동기 읽기를 시작해 계산과 오버랩한다.
- Residency-Biased Attention (RBA): 전체 히스토리를 요약하는 참조 인덱스를 RAM에 두고, 이전(lookahead) 레이어의 쿼리로 블록의 관련도 점수에 거주성(residency) 보너스를 더해 어떤 KV 블록을 메모리에 남기거나 가져올지 결정하되, 목적 레이어가 도달하면 해당 레이어의 쿼리로 재평가(재랭킹)하여 실제 attention을 수행한다.
- 로그 파라미터화 스케일 훈련(Recovery distillation): 압축 코드(3-bit Q3 또는 ternary)를 고정하고 그룹 단위 로그 스케일(θg)만 학습하여 품질을 회복하며, 학생 모델은 전화기에서의 전문가 선택 제약을 그대로 적용받고 교사(logits)로 증류한다.
- 실제 전화기 배포·운영 전략: 레이어-마이너(prefill)로 긴 프리필을 레이어 단위로 처리해 레이어별 I/O 공유 비용을 낮추고, 플랫폼별 lookahead 거리 및 재랭킹 정책(iPhone: 1-layer rerank current-query, Android: 3-layer lookahead early selection) 등 엔지니어링 디자인을 제시한다.
- 패킹·그룹화된 저비트 표현과 전용 커널: 전문가 가중치를 그룹(예: 128) 단위로 코드+스케일로 저장하고, 코드만 읽어 forward/backward에서 스케일(로그 파라미터)만 업데이트하는 특수 커널을 사용해 훈련·배포를 가능하게 함.

## 접근 방법

* 아키텍처/알고리즘 요약: 부모 모델은 Qwen3.8-Flash-Next(48 레이어, 12개의 QSA sparse attention 레이어 포함, 각 MoE 모듈에 512 전문가, 목적 레이어에서 10개 선택).
* Millie 2는 다음 구성요소를 도입·조합한다.
* 전문가 스트리밍(Expert streaming): 각 목적 레이어 ℓ에 대해 (1) lookahead 예측기(aℓ,e)를 이전(또는 앞선) 레이어의 잔차(residual) 상태에서 계산해 초기사전 후보(Nℓ)를 제시하고, 이때 RAM에 이미 있는 전문가 또는 보호된(nonresident protected) 후보들에게 보너스 b를 더해 우선 입장시킨다(식(1)).
* (2) 비동기 I/O로 비거주 전문가의 읽기를 시작하고, 목적 레이어에 도달하면 목적 라우터(zℓ,e) 점수로 실제 활성 전문가 Sℓ(상위 10개)을 선택한다.
* lookahead 예측기는 LoRA(adapter BℓAℓ)로 학습하여 목적 라우팅 분포를 근사한다.
* Residency-Biased Attention (RBA): 전체 히스토리의 블록별 128-d 참조키를 RAM에 유지(index Iℓ).
* 이전 레이어에서 만든 조기 쿼리로 블록별 점수 sj를 계산하고 표준편차 단위의 보너스 βσs를 j∈Rℓ(메모리 거주)인 블록에 더해 상위 512 블록을 입장(읽기 시작)시키며(식(4)), 목적 레이어는 도달 시 현재 쿼리로 거주 후보를 재랭킹하여 up-to-512 블록의 실제 per-token KV로 attention을 실행한다.
* Lookahead 거리 d는 플랫폼별(예: iPhone d=1 rerank, Android d=3 early-selection)로 다르게 설정.
* 레이어-마이너(prefill) 최적화: 긴 프리필을 레이어 단위로 처리하여 한 레이어의 가중치를 한 번만 로드하고 창(window) 내의 여러 토큰이 공유하도록 함.
* 이후 autoregressive decode는 토큰당 모든 레이어를 순차 실행.
* 저비트 압축 및 복구: 전문가 가중치는 그룹화(전문가 그룹 g: 128 weights)된 코드(cg,i)와 그룹 스케일 sg로 표현.
* Q3(3-bit 코드 집합)와 ternary(3-value) 포맷을 사용.
* 복구 학습은 그룹 스케일을 로그 파라미터 θg로 재파라미터화(bwg,i(θg)=sg,0 exp(θg)cg,i)하고, 학생이 전화기 제약(전문가 입장 제한 등)을 그대로 겪으며 교사의 next-token logits로 증류(온라인·오프라인)한다.
* 스케일은 FP16로 저장하고 배포시 그룹화하여 추가 압축.
* 훈련·추론 절차: (1) lookahead 라우터/인덱서 예측기는 라우팅 분포/블록 점수를 맞추도록 학습, (2) 압축 코드 고정 후 로그 스케일만 학습(약 39M completion tokens for Q3, 100M for ternary), (3) 배포 시 RAM에 소수의 resident 전문가 및 resident KV 포지션만 유지하고 나머지는 스토리지에서 비동기 읽기, (4) 목적 레이어는 재평가로 실제 활성화된 전문가/블록을 최종 선택하여 attention/FFN 계산을 수행.

## 주요 결과

- 체크포인트·메모리: Q3(압축) 메인 체크포인트 파일 56.3 GB, 1M 토큰의 풀 KV(압축 Q8) 및 인덱스 포함 시 전체 '압축 가중치 + attention 데이터' 합계 69.5 GB(본문 제시). Ternary 체크포인트 파일 크기 36.9 GB. (표 1, 본문).
- 전화기 성능(표 9): iPhone 18 Pro에서 Q3 단기 컨텍스트 생성 14.1 tokens/s(128 출력 토큰 측정), Q3 1M-context 문서 질문 응답 시 9.9 tokens/s(274 출력 토큰 측정). +3 expert bias에서 단기 15.5 tokens/s. Ternary iPhone: 단기 16.9 tokens/s, 1M 11.7 tokens/s.
- 질적 성능(표 2, 3): Q3 with RBA는 여러 벤치마크에서 부모 모델에 근접한 성능 유지(예: GPQA Diamond: RBA 91.9% vs Parent 90.4%; LiveCodeBench v6: 90.5% vs Parent 91.2%)—그러나 일부 과제(예: HumanEval)에서는 스트리밍/attention 변경으로 점수 하락 관찰(Table 2). Ternary의 저메모리 배포는 부모보다 더 큰 품질 격차를 보임(Table 3: GPQA 84.3% vs Parent 90.4%).
- 질의응답 1M 토큰(표 7): 동일 Q3 체크포인트에 대해 64문제에서 Native attention 51/64, RBA(64K resident, +0.5σ) 54/64, RBA(16K resident, +1σ) 47/64. 보수적(64K) 설정이 native에 근접하거나 동등한 성능을 보임.
- GPU↔Phone 분포 일치(표 8): GPU에서 시뮬레이션한 분포와 iPhone의 분포 KL 차이(Q3, 스트리밍 양쪽 켜짐) 평균 0.00581 nats/token(ternary 0.00405), 즉 시뮬레이션이 전화기 동작을 근사함을 보임. Fixed-continuation KL(표 6)에서 장기 히스토리(BABILong 약 990K)에서는 RBA가 native 대비 +0.00906 nats/token 증가 등 변화가 문맥에 따라 달라짐.  

## 한계

- 저자가 명시한 한계
- 품질 격차: 저메모리(특히 ternary) 배포에서 부모 모델 대비 성능 저하가 관찰되며 일부 벤치(예: HumanEval, IFBench strict)에서 차이가 있음(본문에서 여러 표로 보고).
- 실험 범위에서 드러나는 제약(본문 근거)
- 아키텍처 종속성: 연구는 Qwen3.8-Flash-Next 기반(구조: Gated DeltaNet + Qwen Sparse Attention, 512 전문가 등)으로 설계·평가되었으므로 다른 아키텍처(다른 sparse attention 패턴·라우터 구조)로의 일반화는 본문에서 직접 검증되지 않음.
- 저장소·I/O에 대한 높은 요구: 모델 파일(수십 GB)과 전체 KV의 스토리지 백엔드 필요. RAM이 충분하지 않으면 resident 풀 크기·bias 조정으로 성능/품질 트레이드오프가 필요(그에 따른 자동 튜닝 제시 없음).
- 배터리·열 영향: 1시간 비냉각 iPhone 테스트에서 배터리 75%→40% 감소(본문), 지속적/대량 배포 시 전력·열 문제가 실무 장벽일 수 있음.
- 런타임 복잡도: lookahead 거리·재랭킹·비동기 I/O·eviction 정책 등 런타임 설계가 복잡하고 구현·검증 비용이 큼(본문에서 여러 정책·알고리즘 기술).

## 개발자 관점

- 재현을 위한 핵심 자원: 모델 체크포인트(예: Q3 56.3 GB 또는 ternary 36.9 GB)를 스토리지에 둘 수 있어야 하며 디바이스별 resident 전문가 슬롯(예: 논문은 32 또는 48), resident KV 포지션(예: 16,384 / 65,536) 및 참조 인덱스(RAM 유지)를 설계해야 한다(본문 Table11–12, Section 3).
- 배포 시 튜닝 축: resident 전문가 수와 입장 bias(b)는 RAM·품질·속도의 핵심 트레이드오프다(Section 4.7, Figure 6). 디바이스별(예: iPhone vs Android) lookahead 거리(d)와 재랭킹 정책을 달리 적용해 I/O·계산 오버랩을 최대화해야 한다(Section 3.2, 3.3).
- 필요한 구현 요소: (1) early predictor(lookahead router)와 목적 라우터를 분리한 라우팅 파이프라인, (2) 비동기 스토리지 읽기·eviction·recency 갱신을 포함한 전문가 풀 관리, (3) 참조 인덱스와 블록 입장/재랭킹 로직(RBA), (4) 패킹된 저비트 포맷을 직접 읽는 특수 커널(전·후방 전파에서 코드만 참조), (5) 복구(distillation) 파이프라인—학생이 배포 제약을 그대로 겪도록 설정된 증류 데이터 및 교사 로그 확립(본문은 Q3 약 39M 위치, ternary 100M 위치 사용).
- 운영·비용 고려사항: (1) 로컬 실행은 서버 비용(클라우드 추론) 절감과 개인정보/오프라인 사용성 장점이 있으나 스토리지(수십 GB), I/O 대역, 전력·열 관리, 배터리 영향이 커서 앱 레벨의 적절한 UX(예: 사전 프리필, 냉각, 배경 처리 정책)가 필요하다(본문 배터리 예시).
- 안전·샌드박스: 전화기에서 agent가 행동을 취하는 평가(웹/Android agent) 예시가 있으므로 로컬 모델이 앱·네트워크·시스템을 제어하는 시나리오에서는 권한 제한·감사·검증·네트워크 차단 옵션 등 안전 장치를 갖춰야 함(본문 agent 평가 설명).

**근거 범위:** 이 분석은 제공된 논문 PDF 본문 전체의 텍스트(본문, 표, 부록)를 근거로 작성되었다. 표와 본문에 명시된 수치(파일 크기, 토큰/초, resident 크기, KL 값, 훈련 토큰 수 등)는 본문에서 직접 인용하였다. 구현의 미세한 런타임 세부사항(내부 커널 최적화 코드, 파일 형식의 정확한 바이트 레이아웃 등)은 PDF에 제한적으로 기술되어 있어 그런 세부사항은 본문에 명시된 범위 내에서만 보고하였다; 그 밖의 런타임·HW 특정 최적화는 문서 외 정보가 필요할 수 있다.
