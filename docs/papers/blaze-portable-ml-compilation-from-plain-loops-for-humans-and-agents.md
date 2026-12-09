# Blaze: Portable ML Compilation From Plain Loops for Humans and Agents

- **게시일:** 2026-12-09
- **arXiv:** [2612.13627v1](http://arxiv.org/abs/2612.13627v1) · [PDF](https://arxiv.org/pdf/2612.13627v1)
- **저자:** Manjeet Singh
- **분야:** cs.PL, cs.AR, cs.DC, cs.LG
- **선정 점수:** 6.47
- **선정 이유:** 최근성 1.2, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.3, 개발자 관심 0.7, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 2.0

[← 2026-12-09 목록으로 돌아가기](../daily/2026-12-09.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: (a) Single-trunk Blaze compilation pipeline:](../assets/papers/blaze-portable-ml-compilation-from-plain-loops-for-humans-and-agents/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: (a) Single-trunk Blaze compilation pipeline:*

![Figure 2: Clean-room coding-agent evaluation across hardware backends (per-kernel data in Tables 10–12, Appendix C). (a) Non-](../assets/papers/blaze-portable-ml-compilation-from-plain-loops-for-humans-and-agents/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2: Clean-room coding-agent evaluation across hardware backends (per-kernel data in Tables 10–12, Appendix C). (a) Non-*

![Figure 3: Per-compile verification census on Qwen3.5-9B decode and prefill (--verify-cert, Z3 4.15.4; Table 18, Appendix G). (a)](../assets/papers/blaze-portable-ml-compilation-from-plain-loops-for-humans-and-agents/figure-3.jpg)

*Figure · 원문 PDF 5쪽 · Figure 3: Per-compile verification census on Qwen3.5-9B decode and prefill (--verify-cert, Z3 4.15.4; Table 18, Appendix G). (a)*

<!-- paper-visuals:end -->

## 한 문장 요약

Blaze는 사람과 에이전트가 쓴 평범한 스칼라 루프(.blz)와 분리된 선언적 스케줄(.lum)을 MLIR 기반 컴파일 파이프라인으로 결합해 하나의 하드웨어 중립 타일 IR(blaze_tile.program)로 낮추고, 6개 네이티브 백엔드(NVIDIA CUDA/PTX, AMD ROCm/HSACO, Apple Metal, Arm SME, x86-64/NEON, Apple ANE)에 대해 자동미분(옵션), 안전성 검증(4단계), @graph 캡처·재생, 제로-의존성 C ABI 산출물을 제공하여 다양한 HW에서 전용 엔진과 동등하거나 우수한 성능을 내는 시스템을 제안한다.

## 해결하려는 문제

기존의 ML 커널 언어와 라이브러리는 타일 크기·포인터 산술·공유 메모리 스위즐·배리어 등 하드웨어 세부사항을 연산 코드에 직접 섞어 둬(1) 특정 칩에 고정된 코드가 되기 쉬우며, (2) 타일/레이아웃 변경 시 여러 위치를 동기화해 수정해야 하고, (3) 서브바이트·바운드·정밀도 관련 침묵 오류(예: 서브바이트 블록 오버런, 32비트 바이트 오프셋 래핑, 체크포인트 헤더 불일치)가 발생하고, (4) 손수 튜닝된 추론 커널은 자동미분/역전파가 없어 전/후방 코드베이스가 분리되는 문제를 낳는다. 또한 많은 런타임은 벤더 라이브러리·메모리 관리에 잠식되어 기존 호스트 응용에 끼워넣기 어렵다.

## 핵심 기여

- .blz: 사람이 읽고 쓰는 단순 스칼라 루프(views·타입화된 다차원 뷰)로 연산을 기술하고, 23개 선언적 양자화 포맷 레지스트리를 통해 서브바이트/블록 스케일 양자화를 타겟 중립적으로 표현하는 언어 설계.
- .lum: 외부 선언적 스케줄 언어로 블록/레지스터 타일, 파이프라인 단계, 동기화, 공유메모리 스위즐 등 스케줄링 파라미터를 분리해 수치·메모리 안전성을 유지하면서 에이전트가 안전하게 튜닝할 수 있도록 함.
- 하나의 하드웨어-중립 타일 IR(blaze_tile.program) + 타겟별 blaze_tile.pipeline을 통해 6개 네이티브 백엔드로 낮추며, 백엔드별 emit 단계는 스케줄러 출력을 사용해 타겟 ISA(PTX/HSACO/MSL/SME/AVX/ANE)로 렌더링하도록 구조화.
- 컴파일/실행 안전성 보장용 4단계 검증 파이프라인: (1) 체크포인트 헤더 검사 verify-spec, (2) 22개 Lean 4 기계증명(해시 앵커), (3) per-compile Z3 SMT + 구조적 IR 검사(--verify/--verify-cert), (4) 런타임 float64 골든 섀도우(dual-emitted f64)로 최종 머신 코드 검증.
- --autodiff를 통한 퓨전 전 루프 수준의 자동미분(역전파도 blaze.loop_nest로 생성되어 동일한 퓨전·검증·C-ABI 파이프라인을 통과)과 @graph 캡처·재생 및 제로-의존성 C ABI(.so/.dylib + blaze/host.h)로 실시간 C++17 내 온-디바이스 훈련·추론 통합을 실현.

## 접근 방법

* 논문 본문 기준으로 Blaze의 접근은 다음 계층으로 구성된다.
* (1) .blz 프론트엔드는 다차원 view()와 범위 for 루프를 받아 blaze.loop_nest로 낮추고 루프 정규화(초기화 폴드, 범위 분할, 안전한 조건 읽기 호이스팅)를 수행한다.
* 양자화는 23포맷 레지스트리의 각 행에서 blaze_tile.codec을 생성해 블록 단위 설정(region)과 워드-스텝(region) 두 부분으로 나누어 SWAR 비트 연산 또는 16-entry LUT로 언패킹하도록 한다.
* (2) 동일한 함수 내에서 FusionGraph를 구성해 임시 @scratch 배열을 온칩에 유지할지 판단하고, 역할(Parallel/Repeat/Depth) 기반 21-op 타일 어휘를 가진 blaze_tile.program을 합성한다.
* 온라인 리듀스(예: softmax의 safe_max/재스케일)를 단일 패스로 합쳐 메모리 할당 없이 실행한다.
* (3) .lum(또는 --emit schedule로 출력됨)은 외부에서 블록/레지스터 타일, 파이프라인 깊이, S-stage 링버퍼, 동기화 타입, 공유메모리 스위즐 등을 설정하고 blaze_tile.pipeline을 생성한다.
* 스케줄러는 probed hardware tables(장치별 읽기 BW, 워프/웨이브 폭, 레지스터/SM 한계 등)를 참조해 비용모델(FusionCostModel)으로 레지스터/공유메모리 압력을 계산, 과도한 퓨전을 피한다.
* (4) 백엔드별 얇은 렌더러가 schedule 출력에 따라 PTX/HSACO/MSL/SME/AVX/ANE 지시문을 생성한다.
* (5) 검증 파이프라인은 위에 기술한 4단계로 구성되며, Lean 4의 22 증명은 C++ 코드의 57개 포인트에 해시 앵커로 연결되어 C++와 증명이 일치하지 않으면 CI가 차단한다.
* (6) --autodiff는 루프 체인을 역변환해 backward 루프-네스트를 생성하되, 병렬/리덕션 축을 판별해 원자 연산 대신 명시적 합계 축을 생성하고 세그먼트-리플레이(activation 재계산)로 활성화 테이프를 줄인다.
* (7) 산출물은 제로-종속성 C ABI의 공유 라이브러리로 빌드되며 @graph로 첫 호출에서 안전성 점검 후 CUDA/HIP/Metal 그래프 캡처·재생을 지원한다.

## 주요 결과

- 다중 하드웨어(Blackwell B200/B300, RTX 4090, H100, AMD MI350X, Apple M4 SME/Metal/ANE, x86 Zen4 등)에서 벤치마크: HGX B200/B300 Qwen3.5-9B(Q4_K_M) 디코드에서 113–355 tok/s를 보고하며, Blaze는 동일 하드웨어 동급 비교에서 llama.cpp 대비 1.14x–1.42x, vLLM/SGLang 대비 1.20x–1.32x 속도 우위를 보였음(Table 5/3).
- AMD MI350X의 17-커널 스위트(스케줄-프리)에서 11커널 기하평균으로 PyTorch ROCm 7.2 대비 1.23x 속도 향상(17/17 rel-L2 = 0) 및 일부 메모리/온라인 리덕션 한계 상황에서 HBM 대역폭 근접 스트리밍으로 최대 4.74x(rope_d128) 속도 향상 기록(Table 8).
- blaze_torch(torch.compile backend)로 RTX 4090에서 22개 HF·Vision 설정을 낮추었고, TorchInductor 대비 실행속도 1.00x–1.85x(최대 1.85x) 향상과 출력 f64 대비 L2 드리프트가 대체로 더 작음(최대 3.71x L2 오차 감소) — TorchInductor가 세 번의 경우에 greedy argmax를 뒤집은 반면 Blaze는 22/22 구성에서 greedy argmax 일치(Fig. 9, Table 15).
- 제로-스케줄 모델 브링업 사례: FLUX.3-Image-Klein(1024^2, 16 steps) 를 CUDA/ROCm/Metal에 대해 단일 .blz 소스와 제로 .lum 스케줄로 55분 내 온보딩 성공했고, 특정 FP8 에필로그 퓨전 규칙 수정으로 Blackwell tcgen05 및 CDNA4 MFMA 백엔드 모두 속도 개선을 관찰(Fig. 10, Table 3).
- --autodiff를 이용한 런타임 온-디바이스 학습 사례: RTX 4090에서 Qwen3.5-9B(Q4_K_M) 디코드 중 순차적 온라인 드래프터(5-token) 학습으로 실시간 추론 스루풋이 세션별로 2.62x–2.92x까지 향상되고(최대 3.11x 피크), 100% 손실 없는 greedy 토큰 일관성 유지(표 20, Fig. 4).

## 한계

- 저자 명시(아키텍처적 한계): (1) 서브-웨이브(sub-wave) 기하(내부 MMA atom, 서브웨이브(웨이브·레인·레지스터)↔(row,col) 프래그먼트 맵, 레지스터 순회, 불규칙 gather/scan 프리페치)는 현재 C++ 백엔더 emitters에 하드코딩되어 .lum으로 노출되지 않아 일부 불규칙·특수 패턴(2D bilinear grid sampling, Mamba-2 SSD scans, sparse CSR SpMM 등)에서는 Raw HIP/Triton이 Iteration-3에서 Blaze를 능가함(논문 섹션 7.1 및 섹션 2.4의 에이전트 벤치).
- 저자 명시(TCB 관련): Lean 4 증명과 Z3/구조적 IR 검사는 target instruction emission 이전 단계까지만 적용되므로 PTX/HSACO/MSL/LLVM 코드 생성 및 IEEE-754 반올림 동작은 신뢰 기반(TCB)에 남아 있으며, 이를 보완하기 위해 Stage 4 float64 골든 섀도우와 실실리콘 테스트를 사용함.
- 저자 명시(하이브리드 ANE 한계): Metal+ANE 하이브리드 LoRA 훈련에서 lora_B는 f32 참조와 일치하나 lora_A 축의 그래디언트 감소는 f16 언더플로우를 피하려면 Metal/CPU의 f32 누적이 필요함.
- 실험 범위 제약(논문 본문 근거): 결과는 논문에 고정된 하드웨어·드라이버·프레임워크 버전(Table 2)에 기반하며, 다른 드라이버/하드웨어/런타임 조합에서 동일한 결과를 보장하지 못함.

## 개발자 관점

- .blz와 .lum의 분리는 연산(수학)과 실행(스케줄)을 명확히 분리해 스케줄 탐색(에이전트·튜너)에 따른 수학적 오염 위험을 제거하므로 에이전트가 안전하게 튜닝 가능하다(예: --emit schedule, --emit report, --verify로 후보 검증).
- 제로-의존성 C ABI(.so/.dylib + blaze/host.h)와 @graph 캡처·재생은 기존 C++ 서버에 통합하기 용이하며, blaze_gpu_set_stream/blaze_boundary_wait를 통해 스트림 바인딩과 부분적 호스트 대기(태그)를 지원한다 — 베어 메탈 서버 통합 시 장점이 크다.
- 강한 컴파일타임+런타임 검증(22 Lean 4 증명 해시 앵커, per-compile Z3 SMT 및 구조적 IR 체크, 런타임 float64 골든 섀도우)은 서브바이트 양자화, 64비트 오프셋 래핑, 링버퍼 불일치 같은 잠재적 침묵 버그를 조기에 잡아 디버깅·배포 위험을 크게 낮춘다.
- 실제 성능 재현을 위해서는 probed hardware tables(읽기 BW, 워프/웨이브 폭, 레지스터/SM 한계)를 확보해 스케줄러 비용 모델을 보정해야 하며, 최종 1–2 단계 성능은 백엔더 내부 서브웨이브 기하에 의존하므로 필요시 백엔더 확장(또는 .lum로의 서브웨이브 노출)이 요구된다.
- 자동미분 옵션(--autodiff)은 전/후방 코드의 동일 파이프라인 검증·퓨전·생성(단일-trunk)을 가능하게 해 온-디바이스 미세조정(LoRA, 드래프터) 및 실서비스 학습을 C++17 환경에서 직접 수행할 수 있게 하므로, 운영 환경에서 Python 종속 없애는 데 실용적이다.

**근거 범위:** 이 분석은 제출된 논문 PDF 본문(전체 페이지 텍스트)에 기초해 작성되었으며, 초록은 보조적으로만 사용했다. 표·그림·부록에 명시된 수치와 검증 항목(예: Table 1–19, Figures 1–10, Appendix A–G 등)을 본문에서 직접 인용했다. 구현의 저-level 세부사항(예: 내부 C++ 함수 구현 라인별 동작)이나 PDF에 명시되지 않은 외부 환경의 재현성(다른 드라이버/미세옵션 영향)은 본문에서 확인되지 않아 본 분석에서는 추정하지 않았다.
