# CENT$: Cost-Efficient Token Serving at Scale

- **게시일:** 2026-12-07
- **arXiv:** [2612.07902v1](http://arxiv.org/abs/2612.07902v1) · [PDF](https://arxiv.org/pdf/2612.07902v1)
- **저자:** Hakbeom Jang, Inho Song, Younghun Min, Junki Park, Hoshik Kim, Sam H. Noh, Jongryool Kim
- **분야:** cs.DC
- **선정 점수:** 5.36
- **선정 이유:** 최근성 0.5, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.3, 개발자 관심 0.7, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-07 목록으로 돌아가기](../daily/2026-12-07.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. Estimated GPU and cache-media provisioning costs rel-](../assets/papers/cent-cost-efficient-token-serving-at-scale/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1. Estimated GPU and cache-media provisioning costs rel-*

![Figure 2. KV cache reuse across 626 Opus 4.5 agent sessions. Sessions are ordered by aggregate cached-equivalent hits, and unique KV](../assets/papers/cent-cost-efficient-token-serving-at-scale/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2. KV cache reuse across 626 Opus 4.5 agent sessions. Sessions are ordered by aggregate cached-equivalent hits, and unique KV*

![Figure 3. Remote KV retrieval through (a) storage node and (b)](../assets/papers/cent-cost-efficient-token-serving-at-scale/figure-3.jpg)

*Figure · 원문 PDF 4쪽 · Figure 3. Remote KV retrieval through (a) storage node and (b)*

<!-- paper-visuals:end -->

## 한 문장 요약

CENTS는 CXL 하이브리드 메모리(CXL-HM) 장치의 제한된 DRAM을 명시적 스테이징 창으로 관리하고 prefix 기반 프리페칭과 GPUDirect RDMA 서버-푸시 전송을 결합해 테라바이트급 공유 KV 풀을 낮은 비용으로 효율적으로 제공하는 시스템이다.

## 해결하려는 문제

Agentic LLM 서비스에서 prefix KV 재사용은 중복 연산을 줄이지만 재사용 가능한 컨텍스트를 보관·검색하는 비용 부담을 증가시킨다. GPU HBM만으로 캐시 용량을 늘리면 고비용·전력 문제가 발생하고, 원격 SSD 기반 풀은 용량 비용은 낮지만 스테이징·주소 조회·호스트 I/O 오버헤드로 인해 검색 지연이 커져 재사용 이득을 상쇄할 수 있다. 연구 질문은 제한된 장치 DRAM을 가진 SSD-백드 CXL-HM을 이용해 원격 공유 KV 풀을 경제적으로 보관하면서도 GPU에 지연이 적게 전달할 방법이다.

## 핵심 기여

- 실제 CXL-HM 하드웨어를 이용한 LLM 서비스용 공유 KV 캐싱의 최초 실증적 사용 및 능력·제약 분석(논문 주장).
- 장치-사이드 스테이징과 GPUDirect RDMA를 조정하는 하드웨어–소프트웨어 인터페이스와 KV Manager의 issue–wait–transfer–release 수명주기 설계.
- 프리픽스 기반 프리페칭, 장치 내부 스테이징 보호 및 전송 완료 시 즉시 해제하는 서버-푸시 전송을 결합하여 소량의 장치 DRAM으로 테라바이트급 KV 풀을 지원하는 시스템 구현 및 종합 평가.

## 접근 방법

* 아키텍처: CENTS는 CXL-HM 장치를 원격 공유 KV 풀로 배치하고 각 장치를 RDMA 메모리 영역(MR)으로 노출한다.
* 서빙 스택(vLLM 확장)이 prefix 매칭으로 재사용 가능한 KV 블록들의 주소(노드, MR, 오프셋, 길이)를 판별하여 CENT$ Metadata Service와 KV Manager에 배치된 배치형 프리페치 힌트를 보낸다.
* KV Manager는 장치별 prefetch 명령을 발행해 내부 컨트롤러가 SSD→장치DRAM 스테이징을 수행하도록 한다.
* 수명주기: KV Manager는 issue(프리페치 명령 발행)→wait(장치가 DRAM에 블록을 적재·보호할 때까지 대기)→transfer(GPUDirect RDMA Write를 이용한 서버-푸시로 GPU 버퍼에 직접 쓰기)→release(모든 로컬 send 완료 관찰 즉시 장치의 스테이징 보호 해제)를 명시적으로 관리해 제한된 DRAM을 재활용한다.
* 구현 세부: 스테이징 예산 기본값은 장치 DRAM의 50%로, devdax를 통해 장치 메모리를 매핑하고 NIC과 NUMA 토폴로지에 맞춰 장치를 배치한다.
* 전송은 범위 병합(최대 32MB 배치)으로 최적화되며, 실패는 제한된 재시도 후 캐시 미스로 처리한다.
* 통합: Dynamo와 vLLM에 플러그인 형태로 구현해 GET/PUT 경로를 확장하고 배치형 프리페치/전송을 수행함.

## 주요 결과

- 동작 환경: 4노드 실험(복수 H200 GPU 노드, 400Gbps 네트워크), 실제 XCENA CXL-HM 장치 사용. 주요 워크로드: Opus 4.5, Kimi-K2(모두 Qwen3-Coder-30B), LMSYS-Chat-1M(Llama-3.1-8B).
- DRAM 대비 처리량 보존: CENT$는 Opus 4.5에서 DRAM 전용 대비 82.7%, Kimi-K2에서 95.2%, LMSYS-Chat-1M에서 75.5%의 전체 토큰 처리량을 유지함(본문 평가 결과).
- 토큰 처리량(종합 수치, Figure 8(d)): Opus 4.5 토큰/s: Recomputation 150.6K, GPU-prefix 177.3K, R-DRAM 257.7K, RN-SSD 124.9K, CENT$ 213.0K. Kimi-K2: Recomputation 82.0K, GPU-prefix 140.8K, R-DRAM 159.7K, RN-SSD 95.8K, CENT$ 152.0K. LMSYS(4GPU): Recomputation 104.1K, GPU-prefix 138.9K, R-DRAM 323.4K, RN-SSD 120.0K, CENT$ 244.2K.
- 대역폭·지연: LMSYS-Chat-1M에서 CENT$ 평균 측정 전송(TX) 대역폭 109.26 Gbps, R-DRAM 148.98 Gbps, RN-SSD 49.40 Gbps. CENT$는 RN-SSD 대비 Opus에서 평균 TTFT를 86.61% 줄이고 Kimi에서 64.20% 줄였다고 보고함(본문 수치).
- 비용효율: 평가 가정에서 원격 풀 구성 비용을 약 $108K에서 약 $31K로 줄여 원격 풀 컴포넌트 비용을 71.31% 절감함(본문, Table 2 및 비용 비교). CENT$는 R-DRAM 대비 토큰 처리량 증가당 원격 풀 비용 효율(incremental throughput per dollar)을 Opus 4.5에서 약 1.55×, Kimi-K2에서 2.07×, LMSYS-Chat-1M에서 2.00× 향상시켰다고 보고함. (본문 수치).","소프트웨어-관리 DRAM–SSD(에뮬레이션 E-CMX) 비교: E-CMX는 주소 조회 오버헤드로 전송 사이에 유휴가 발생, 접근 지연(p50/p99)은 CENT$가 각각 2.88 ms/22.02 ms인 반면 E-CMX는 41.94 ms/2147.48 ms로 크게 증가함(본문 측정).","배치 전송 효과: 배치 ON은 p50·p99 end-to-end 지연을 최대 각각 25.2%·26.9% 감소시키고 평균 검색 대역폭을 106→126 Gbps(18.9% 증가)로 향상시킴(본문 실험).

## 한계

- 저자 명시 한계: 제한된 장치 DRAM 용량이 근본적 제약이며 이를 해결하려면 호스트-장치 간의 긴밀한 조정이 필요함(논문 전반 지적). 워크로드 의존성: Opus와 Kimi처럼 세션·툴 호출 패턴에 따라 검색 타이밍과 부하가 달라 성능 프로파일이 변함(본문 분석). 소프트웨어-관리 DRAM–SSD(예: E-CMX)에서는 주소 조회·스테이징 경로가 꼬이면 꼬리 지연이 크게 증가함(저자가 제시한 관찰).
- 본 분석에서 합리적으로 확인되는 한계(추정 아님): 평가가 특정 하드웨어·소프트웨어 스택(XCENA CXL-HM, Supermicro SYS-322, H200 GPU, Dynamo + vLLM 통합)과 네트워크 토폴로지(400 Gbps, 4노드) 하에서 수행되어 다른 하드웨어·대규모 배포에 대한 일반성은 제한됨. CENT$는 R-DRAM 대비 처리량·p99 TTFT에서 여전히 성능 손실(예: p99 TTFT가 Opus에서 20.61%, Kimi에서 16.90% 높음)을 보이며 이는 완전 동등한 성능 보장을 의미하지 않음. 구현 복잡성: KV Manager·장치 API 연장, devdax 매핑, NUMA/ NIC 정렬, GPUDirect RDMA 사용 등 운영·배포 복잡도가 증가함. 비용 비교는 논문 내의 구성·가격 가정(Table 2, 장치 컨트롤러 비용 등)에 의존함(가정 민감).

## 개발자 관점

- 재현 핵심: GPUDirect RDMA(GDR) 기반 서버-푸시(IBV WR SEND로 GPU 버퍼 예약 + KV Manager의 GDR Write) 경로를 구현해야 하며 CXL-HM 장치의 장치-메모리 매핑(devdax)과 RDMA MR 등록이 필요함.
- KV Manager 설계: 프리페치 힌트(프리픽스 매칭 결과)를 받아 장치별 prefetch 명령으로 변환하고 issue–wait–transfer–release 수명주기를 엄격히 관리하여 스테이징 예산(기본 50% DRAM)을 계정해야 함.
- 배치·코얼레싱: 전송은 범위 병합(저자 실험에서 최대 32MB 배치)으로 수행해 네트워크·스토리지 오버헤드를 암타이징하고 비동기 전송 워커로 즉시 제출하도록 구현할 것.
- 토폴로지 고려: CXL 장치와 NIC을 NUMA/대역폭 관점에서 그룹화하여 장치 접근 경로(시스템-RAM 우회)를 최소화해야 함(시스템-RAM 경유 시 대역폭 약 75%로 저하 보고).
- 운영·복원력: 전송·조회 실패는 제한된 재시도 후 캐시 미스로 처리하고 미완료 전송은 폐기하여 정답성 유지(지연 영향 허용). 로그·계측을 통해 주소 조회 지연과 스테이징 예약 부족 상황을 모니터링할 것. 비용·배포: CENT$는 원격 풀 비용을 크게 줄이나(논문 시나리오에서 ≈71% 절감) 초기 장치 컨트롤러·통합 개발 비용 및 운영 복잡성을 고려해야 함.

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(페이지 내용, 그림 및 표 포함)에 근거해 작성되었음. 수치는 본문과 그림(Figures 1,8,9,10,11) 및 Table 1·2에서 직접 추출한 값이다. 다만 일부 비용 요소(예: CXL-HM 장치 컨트롤러의 상세 비용 Cd 등)와 배치별 미세한 구현 파라미터는 본문에 명시가 제한적이므로 해당 부분은 논문 내 표기와 가정에 따랐음을 밝힌다.
