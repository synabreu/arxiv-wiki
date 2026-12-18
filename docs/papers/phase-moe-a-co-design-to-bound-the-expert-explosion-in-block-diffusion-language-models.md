# Phase-MoE: A Co-Design to Bound the Expert Explosion in Block Diffusion Language Models

- **게시일:** 2026-12-18
- **arXiv:** [2612.27657v1](http://arxiv.org/abs/2612.27657v1) · [PDF](https://arxiv.org/pdf/2612.27657v1)
- **저자:** Van-Hoan Trinh, Vincent Pauline, Stefan Bauer
- **분야:** cs.LG
- **선정 점수:** 4.99
- **선정 이유:** 최근성 0.8, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.5, 개발자 관심 0.8, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.6

[← 2026-12-18 목록으로 돌아가기](../daily/2026-12-18.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Expert usage and MoE latency under continuous batching. We compare standard](../assets/papers/phase-moe-a-co-design-to-bound-the-expert-explosion-in-block-diffusion-language-models/figure-1.jpg)

*Figure · 원문 PDF 4쪽 · Figure 1: Expert usage and MoE latency under continuous batching. We compare standard*

![Figure 2: Expert sharing under continuous batching. Both rows show the same queue in arrival](../assets/papers/phase-moe-a-co-design-to-bound-the-expert-explosion-in-block-diffusion-language-models/figure-2.jpg)

*Figure · 원문 PDF 6쪽 · Figure 2: Expert sharing under continuous batching. Both rows show the same queue in arrival*

![Figure 3: Routing biases during soft shaping. Each panel shows M>0,: at one of five training steps](../assets/papers/phase-moe-a-co-design-to-bound-the-expert-explosion-in-block-diffusion-language-models/figure-3.jpg)

*Figure · 원문 PDF 7쪽 · Figure 3: Routing biases during soft shaping. Each panel shows M>0,: at one of five training steps*

<!-- paper-visuals:end -->

## 한 문장 요약

Phase-MoE는 블록 확산 언어 모델의 연속 배칭에서 발생하는 전문가 폭증을 줄이기 위해, 디노이징 단계별 전문가 풀을 학습하고 비슷한 단계의 요청을 함께 스케줄링한다.

## 해결하려는 문제

MoE 기반 블록 확산 모델은 토큰마다 소수의 전문가를 선택하지만, 한 블록과 여러 요청이 선택한 전문가의 합집합은 커져 HBM에서 읽어야 하는 가중치가 증가한다. 요청별 전문가 수를 r로 제한해도 배치 전체의 활성 전문가 수는 최대 min(N, r×배치 크기)까지 늘어난다. 반대로 추론 시 배치 전체에 하나의 전문가 풀을 강제하면 개별 요청에 필요한 전문가가 제외되어 품질이 저하될 수 있다. 논문은 학습 시 라우팅과 추론 시 스케줄링을 함께 설계해 이 메모리–품질 절충을 완화할 수 있는지 묻는다. 실험에서는 전체 전문가 256개 중 단일 요청이 평균 약 74개를 사용하지만, 한 스텝에 16개 요청을 처리하면 225개를 초과한다(2절).

## 핵심 기여

- 요청별 전문가 제한만으로는 연속 배칭의 전문가 합집합을 충분히 제한할 수 없다는 문제를 정식화하고 사후 라우팅의 배치 단위 절충을 분석한다.
- 디노이징 단계별 후보 전문가 풀을 학습하고 고정하는 Phase-Constrained MoE를 제안한다.
- 가까운 단계의 요청을 묶고 오래 대기한 요청을 우선 포함하는 Phase Scheduler를 제안한다.
- 동일 학습 예산의 기준 모델 및 DES, TEAM, dMoE와 비교해 전문가 사용량, 커널 지연, 생성 품질, 서빙 처리량을 평가한다.

## 접근 방법

* 각 블록의 단계 φ를 남은 마스크 토큰 수로 정의하고, 토큰별 게이트 점수에 단계별 전문가 편향을 더해 후보 풀에서 상위 k개를 선택한다.
* 학습의 소프트 단계에서는 전문가 부하 균형과 단계 특화를 반영해 편향을 갱신하고, 단계 축의 가우시안 평활화와 이중 평균 중심화를 적용한다.
* 이후 각 단계에서 편향이 큰 K개 전문가만 남기는 하드 프루닝을 수행하고, 고정된 풀 안에서 계속 사전학습과 지도 미세조정을 진행한다.
* 프리필과 완료된 블록의 캐시 반영에 해당하는 φ=0에서는 전체 전문가 풀을 유지한다.
* 추론 시에는 φ=0 요청을 우선 처리하고, 나머지 요청을 φ 순으로 정렬해 단계 폭이 최소인 슬라이딩 윈도우를 선택한다.
* 디노이징 배치 선택에서 반복적으로 제외된 요청이 임계값을 넘으면 가장 오래 기다린 요청을 포함한다.
* 같은 단계의 배치는 레이어당 최대 K개 전문가만 활성화하지만, 여러 단계가 섞인 배치의 상한은 해당 단계별 후보 풀의 합집합 크기이다(3~4절).

## 주요 결과

- 실험 설정: 동일한 Ling-mini-2.0 체크포인트에서 SmolLM-Corpus 100억 토큰으로 계속 사전학습하고 OpenHermes 2.5의 20억 토큰으로 지도 미세조정했다. 주 설정은 블록 크기 32, MoE 레이어당 전문가 256개, 토큰당 선택 전문가 8개이며, 단계별 후보 풀은 128개 또는 96개이다(5.1절).
- 생성 품질: 무제한 기준 모델 대비 Top-128의 MMLU는 0.666→0.631, GSM8K는 0.588→0.553, IFEval은 0.543→0.493으로 하락했다. Top-96은 각각 0.620, 0.524, 0.468이었다. 따라서 품질이 완전히 보존된 것은 아니며 작은 풀이 더 큰 성능 손실을 보였다(표 1).
- A100 연속 배칭 시뮬레이션에서 동시 요청 128개, 스텝 배치 8개일 때 기준 모델+FCFS의 평균 활성 전문가는 204.67개, MoE 커널 지연은 20.14ms였다. Top-128+Phase Scheduler는 112.73개와 13.74ms로 각각 44.9%, 31.8% 감소했고, Top-96은 89.65개와 12.38ms로 각각 56.2%, 38.5% 감소했다(표 2).
- H100에서 다중 도메인 요청 900개를 처리한 종단 간 실험에서 기준 모델+FCFS는 169.48 출력 토큰/초였다. Top-128+Phase Scheduler는 181.85로 7.3% 높았고, 같은 Top-128 체크포인트의 FCFS 161.26 대비로는 12.8% 높았다. Top-96은 183.53으로 각각 8.3%, 13.3% 높았다. 체크포인트별 출력 토큰 수가 다르므로 요청 지연은 동일 체크포인트 안에서 비교해야 한다(표 3).
- 동시 요청 64개, 스텝 배치 16개에서 dMoE의 요청별 라우팅을 배치 전체 공유 풀로 바꾸면 전문가 수는 절반 이상 줄었지만 IFEval 부분집합 정확도는 9.3%p 하락했다. Phase-MoE는 단계 스케줄링을 사용해 해당 부분집합에서 Top-128과 Top-96 모두 50%를 넘겼다(5.3절).

## 한계

- 저자 명시: 단계마다 동일한 크기의 후보 풀을 사용했으며, 단계별로 서로 다른 풀 크기를 배분하는 방법은 향후 연구 과제로 남겼다(6절).
- 저자 명시: Phase Scheduler는 평균 요청 지연을 줄였지만, H100 실험에서 동일 체크포인트의 FCFS 대비 P99 지연은 Top-128에서 11.2%, Top-96에서 20.1% 증가했다. 대기 임계값은 여러 요청이 동시에 임계값을 초과할 때 결정적인 최대 지연을 보장하지 않는다(표 3, F.4절).
- 실험 범위상 제약: 주 결과는 하나의 초기 체크포인트와 블록 크기 32를 중심으로 도출됐다. 블록 크기 16·64의 추가 실험은 있으나 다른 모델 계열이나 대규모 실제 운영 환경으로의 일반화는 확인되지 않는다.
- 실험 범위상 제약: 후보 풀 축소는 생성 품질 손실을 수반한다. 특히 Top-64의 GSM8K는 0.385, IFEval은 0.340으로 기준 모델의 0.588, 0.543보다 크게 낮다(표 12). 따라서 풀 크기의 유효 범위를 보편적 한계로 해석할 수 없다.

## 개발자 관점

- 재현 시 동일 초기 체크포인트, 데이터 및 토큰 예산을 유지하고, 활성 전문가 수와 커널 지연뿐 아니라 생성 품질도 함께 비교해야 한다. 저자는 학습·추론 코드를 https://github.com/VanHoann/dllm_project 에 공개했다고 명시한다.
- 기존 모델에 추론 시 마스크만 씌우는 방식과 구분해야 한다. 제안법은 단계별 편향의 소프트 학습, 풀 고정, 추가 학습을 필요로 하므로 재학습 비용과 배포 이득을 함께 평가해야 한다.
- 구현 시 프리필·블록 캐시 반영은 전체 전문가 풀로 처리하고 디노이징만 제한하는 구성이 중요하다. φ=0까지 Top-128로 제한한 실험에서는 GSM8K가 0.553에서 0.392로 떨어졌지만 활성 전문가 수는 112.73에서 111.90으로만 줄었다(표 12).
- 배포 시 동시성, 배치 크기, 단계 폭, 고유 전문가 수와 P95·P99 지연을 함께 관측해야 한다. 후보 풀이 겹치도록 학습되지 않았거나 함께 묶을 요청이 부족하면 스케줄링 이득이 줄 수 있다.
- 안전성 측면에서 라우팅 제약이 지시 이행 점수를 낮춘 만큼 기존 안전 평가와 출력 필터를 그대로 충분하다고 가정하지 말고, 변경된 체크포인트에 대해 별도로 검증해야 한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출문에는 본문 1~11쪽과 일부 부록이 포함되지만 중복과 누락이 있어, 본문에 언급된 모든 부록의 세부 실험 설정과 하이퍼파라미터를 독립적으로 확인할 수는 없다. 수치는 확인 가능한 표와 본문에 한정했다.
