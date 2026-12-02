# OpenEmbed: A Family of Frontier Multimodal Embedding Models with Open Data, Code, and Weights

- **게시일:** 2026-12-02
- **arXiv:** [2612.02432v1](http://arxiv.org/abs/2612.02432v1) · [PDF](https://arxiv.org/pdf/2612.02432v1)
- **저자:** Yanqing Liu, Letian Zhang, Huaxiu Yao, Zeyu Zheng, Yuyin Zhou, Cihang Xie
- **분야:** cs.CV, cs.CL, cs.IR
- **선정 점수:** 7.81
- **선정 이유:** 최근성 0.9, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.1, 개발자 관심 0.2, 학술 신호 0.6, 오픈 웨이트·주요 연구조직 신호 4.0

[← 2026-12-02 목록으로 돌아가기](../daily/2026-12-02.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. OpenEmbed combines frontier-competitive multimodal embedding performance with fully open post-training. (a) Open-](../assets/papers/openembed-a-family-of-frontier-multimodal-embedding-models-with-open-data-code-and-weights/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1. OpenEmbed combines frontier-competitive multimodal embedding performance with fully open post-training. (a) Open-*

![Figure 2. Heterogeneous annotations are converted into unified](../assets/papers/openembed-a-family-of-frontier-multimodal-embedding-models-with-open-data-code-and-weights/figure-2.jpg)

*Figure · 원문 PDF 2쪽 · Figure 2. Heterogeneous annotations are converted into unified*

![Figure 3. Sampling weights, not dataset sizes, govern the final 2B](../assets/papers/openembed-a-family-of-frontier-multimodal-embedding-models-with-open-data-code-and-weights/figure-3.jpg)

*Figure · 원문 PDF 2쪽 · Figure 3. Sampling weights, not dataset sizes, govern the final 2B*

<!-- paper-visuals:end -->

## 한 문장 요약

공개 Qwen3.5 기반 백본과 51M의 큐리드 쌍(109 데이터셋)으로 구성된 두 단계(대조학습 + 분리된 지식증류) 학습 레시피를 통해 0.8B–9B 규모의 멀티모달 임베딩 모델군 OpenEmbed를 만들고, 데이터·코드·가중치를 전면 공개하여 기존 공개 모델과 경쟁하는 성능을 재현·공개하였다.

## 해결하려는 문제

최신 멀티모달 임베딩 모델은 성능 면에서 산업계(프로프라이어터리 API 또는 오픈 웨이트) 주도의 모델이 우수하지만, 이들의 포스트-트레이닝(학습 데이터, 레시피, 코드)이 폐쇄되어 있어 커뮤니티가 최고 성능 모델을 재현하거나 데이터·훈련 선택이 성능에 미치는 영향을 체계적으로 연구하기 어렵다. 이에 대응해 완전 공개(post-training data, code, weights 포함)하면서도 최첨단 성능에 근접하는 멀티모달 임베딩을 만드는 것이 본 논문의 연구 질문이다.

## 핵심 기여

- 완전 공개된 포스트-트레이닝 산출물: 51M의 정제된 쿼리-타깃 페어(109 큐레이션된 데이터셋), 학습/평가 코드, 모델 가중치, 교사(teacher) 임베딩 캐시와 데이터별 출처·라이선스·중복검사 목록을 공개함.
- 스케일별(0.8B/2B/4B/9B) OpenEmbed 모델군과 두 단계 레시피(1단계: 대조학습 + LoRA 기반 경량 비전 적응, 2단계: 캐시된 교사 임베딩을 이용한 분리된(decoupled) 지식증류) 제시 및 공개.
- 다양한 공개 주석을 통일된 쿼리-타깃 포맷(이미지, 텍스트, 문서 페이지 포함)과 명시적 하드 네거티브로 변환하여 문서·이미지·합성(이미지+텍스트) 검색을 모두 지원하도록 데이터 범위를 확장.
- 통제된 ablation 연구를 통해 (a) 동일-소스 훈련(added same-source) 및 더 넓은 작업 커버리지, (b) 비전 타워에 대한 축소 스케일 LoRA(α/r=1/32)의 효용, (c) 문서 페이지 하드 네거티브의 필요성, (d) 분리된(distinct) 지식증류가 성능 향상에 기여함을 실증적으로 분리하여 제시.
- 여러 벤치마크에서 상업용 API/모델(예: Gemini Embedding 2, Amazon Nova, Voyage 등)의 공개 리포트와 비교해 DOCCI, ViDoRe V3 등에서 우수하거나 경쟁력 있는 성능을 달성함.

## 접근 방법

* OpenEmbed는 다음 구성으로 설계·학습된다.
* (데이터) 109개의 큐레이션된 공개 데이터셋에서 전처리·통일한 51M 쿼리–타깃 레코드를 사용하고, 9B 모델만을 위해 별도 웹풀(13 데이터셋, 1.47B 레코드)에서 일부 샘플을 추가한다.
* 각 레코드는 쿼리·타깃(이미지/텍스트/둘 다), 명시적 네거티브(가능한 경우), 작업 지시문, 출처 메타데이터로 구성된다.
* (아키텍처) Qwen3.5 기반 단일 인코더를 사용하며, 입력은 <embedding> 토큰의 최종 히든 상태를 ℓ2 정규화해 임베딩으로 사용한다.
* Matryoshka prefix 전략으로 저차원(예: 64D 등) 임베딩을 추출·재정규화한다.
* (학습 레시피) 두 단계: 1) Stage 1 — LoRA 어댑터(언어·비전)에 기반한 대조학습(InfoNCE, Matryoshka 여러 폭으로 평균), 2) Stage 2 — 언어 LoRA를 r=256으로 확장하고 사전에 오프라인으로 계산·캐시한 두 개의 오픈 웨이트 교사(Qwen3-VL-Embedding-8B, WeMM-Embedding-9B)의 후보 유사도 분포를 따라 분리된(decoupled) 지식증류(positive-vs-rest 바이너리와 renormalized negative 분포를 별도 손실로 정합) 추가.
* 비전 타워는 축소 스케일(α/r=1/32) LoRA로 적응하며, 문서 학습에서는 각 쿼리 행(row)에 가용한 하드-네거티브 페이지를 추가한다.
* 배치 구성은 데이터셋별 샘플링 가중치·반복 상한(최대 6패스)으로 제어하고, 큰 배치(512–8,192)를 위해 GradCache와 커스텀 Pallas FlashAttention-2 커널을 사용해 메모리·속도 최적화를 적용한다.

## 주요 결과

- 학습 데이터: 109 큐레이션 데이터셋에서 처리된 51M 쿼리–타깃 레코드(2B stage-1에 대해 제시된 페어 수: 26.1M), 9B 모델은 추가로 웹풀에서 7.0M 페어를 샘플링함.
- MMEB-V2(36 이미지 작업, hit@1) 성능: OpenEmbed-2B 이미지 79.1, VisDoc(24 작업, nDCG@5) 80.5; OpenEmbed-9B 이미지 81.1(그라운딩 평균 97.6), VisDoc 82.4; OpenEmbed-0.8B 이미지 74.9, VisDoc 78.5 (Table 1).
- 공개-최고 오픈 2B 모델(VLM2Vec-V2) 대비: OpenEmbed-2B는 이미지에서 약 +14점(79.1 vs 64.9), VisDoc에서 약 +11점(80.5 vs 69.2)을 기록함 (Table 1).
- 문서·멀티모달 검색(외부 벤치마크): DOCCI 텍스트→이미지 R@1 — OpenEmbed-2B 94.7, OpenEmbed-9B 96.4; ViDoRe V3 nDCG@10 — OpenEmbed-2B 56.9, OpenEmbed-9B 59.7 (Fig. 1c, Fig. 6b). 여러 공개 리포트로부터 재계산된 API 점수(Gemini, Nova, Voyage 등)보다 DOCCI/ViDoRe에서 우수한 경우가 보고됨(논문 본문 표 및 그림 참고).
- 경량 임베딩 성능: OpenEmbed-2B의 첫 64차원만 사용해도 이미지 점수 75.2를 달성(64D), 동일 환경의 WeMM-Embedding-2B보다 0.9점 높음(64D 기반)으로 차지 저장·전송 비용을 크게 줄일 수 있음(Fig. 6a).(논문에서 64D 75.2 수치 보고).

## 한계

- 저자가 명시한 한계: (1) stage-2에서 사용하는 교사 모델들은 오픈 웨이트이지만 그 교사들의 포스트-트레이닝 데이터는 여전히 폐쇄적이라 완전한 투명성(학습 데이터 출처까지 포함)은 달성하지 못함; (2) 현재 입력 모달리티는 텍스트·이미지·문서 페이지만 지원하며 비디오·오디오에는 확장되지 않음; (3) MIEB의 compositionality 항목 등 일부 과제에서 성능이 뒤처짐; (4) 훈련 혼합에 합성 텍스트 왜곡(perturbed negatives)은 포함하지 않음.
- 본문 실험에서 확인되는 추가 제약(합리적 확증): (a) MMEB-V2에서 'out-of-distribution'으로 표기된 16개 중 13개 작업에 대해 동일-소스(same-source) 훈련 세트를 구축해 사용했으므로 해당 작업들에 대해 완전한 제로샷 성능 비교가 아님(이는 성능 향상에 큰 기여를 함, Tab. 3a); (b) stage-2 증류는 강력한 교사로부터 편향(bias)을 전이할 수 있어 교사-도메인 할당을 신중히 해야 함(본문에서 교사 선택 문제가 보고됨); (c) 9B 모델은 웹풀 샘플링을 포함하나 웹풀 이미지의 URL 의존성 등으로 100% 동일한 재현에는 외부 의존성이 존재할 수 있음(본문의 릴리스·재현 설명 참고).

## 개발자 관점

- 완전 재현 가능성: 저자들이 학습에 사용한 처리된 퀘리–타깃 레코드(출처·라이선스·중복 제어 포함), 학습/평가 코드, 모델 가중치(0.8B–9B), 캐시된 교사 임베딩 및 샘플링 설정을 공개하므로 연구자·개발자는 동일 레시피로 재현·확장 가능(릴리스 라이선스: 모델 weights CC BY-NC 4.0, 코드 Apache-2.0, 데이터는 소스별 조건에 따름).
- 데이터 설계: 다양한 작업 커버리지를 의도적으로 확장하고 동일-소스 훈련 데이터를 추가하면 해당 OOD 작업들에서 큰 성능 향상을 얻을 수 있으므로 벤치마크 단순 복제보다 작업별 동일-소스 정렬이 중요함(획득 이득: 13 OOD 작업에서 큰 기여, Tab. 3a).
- 모델 적응 전략: 비전 타워를 완전 파인튜닝하는 것보다 축소 스케일(α/r=1/32) LoRA를 적용하는 것이 동일 계산 예산 하에서 더 나은 성능을 제공하므로(예: stage-1에서 이미지 +1.24점 이득) 대규모 MLLM 기반 임베더에 LoRA 기반 비전 적응을 권장함(Tab. 3b).
- 증류·네거티브 처리: 문서 검색 성능을 위해서는 문서-행 수준의 명시적 하드 네거티브(하드-페이지)와 분리된(decoupled) 지식증류가 유용하며(VisDoc +0.41, ViDoRe +0.49; decoupled KL로 추가 이득), 증류용 교사 임베딩은 오프라인으로 미리 캐시해 두면 stage-2 학습 시 실시간 교사 순전파 비용을 크게 줄일 수 있음.
- 실무적 비용·시스템: OpenEmbed-2B 학습은 TPU v5p 32칩에서 약 40시간(대략 stage1 24.3h/780 chip-hours, stage2 14.9h/475 chip-hours) 소요되므로 동일 재현에는 적지 않은 컴퓨팅 자원이 필요하고, 대용량 배치·비전 LoRA 역전파에 대해 저자들이 도입한 커스텀 FlashAttention 커널과 GradCache 같은 시스템 최적화(메모리·속도)가 실제 구현에서 중요함(Table S19, S20).

**근거 범위:** 이 분석은 사용자 제공 논문 PDF 본문(주요 본문 및 부록 일부 포함)을 근거로 작성되었다. 본문과 표(Fig. 1, Table 1, Table 3, Fig. 6, S18 등)에 명시된 수치와 문장을 직접 인용·요약했으며, 부록의 상세 표(S23 등)는 본문에 인용된 내용 중심으로 참고했다. PDF에 인용된 일부 보조 테이블·세부 항목은 본 분석에서 전부 재구성하지 않았으므로(예: 데이터셋별 완전한 레코드 목록·세부 하이퍼파라미터는 부록 표 참조) 매우 세부적인 구현 수치나 추가 실험 결과를 더 확인하려면 원문 부록과 공개된 리포지터리를 직접 참조하기를 권한다.
