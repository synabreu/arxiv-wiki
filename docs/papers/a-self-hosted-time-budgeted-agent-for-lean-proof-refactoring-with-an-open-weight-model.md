# A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactoring with an Open-Weight Model

- **게시일:** 2026-12-01
- **arXiv:** [2611.41820v1](http://arxiv.org/abs/2611.41820v1) · [PDF](https://arxiv.org/pdf/2611.41820v1)
- **저자:** Ke Zhang, Pengzhen Lin, Zhouxing Shi, Maziar Raissi
- **분야:** cs.AI
- **선정 점수:** 7.65
- **선정 이유:** 최근성 1.0, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.5, 학술 신호 0.9, 오픈 웨이트·주요 연구조직 신호 2.2

[← 2026-12-01 목록으로 돌아가기](../daily/2026-12-01.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Pipeline for one problem: its time line within the 48 hours (top) and the agent session](../assets/papers/a-self-hosted-time-budgeted-agent-for-lean-proof-refactoring-with-an-open-weight-model/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Pipeline for one problem: its time line within the 48 hours (top) and the agent session*

<!-- paper-visuals:end -->

## 한 문장 요약

48시간·4×A100 자원 제한 하에서 사전학습·미세조정 없이 Qwen3.8-Flash-Next FP8를 self-host해, 도구 호출 에이전트와 런너가 Lean 4 프로젝트 내에서 컴파일·계측하며 참조 증명을 탐색(Discovery)·정제(Refinement)해 다중목표(길이·heartbeats·버전전이)를 최적화하는 일반화 가능한 증명 리팩터링 하니스이다.

## 해결하려는 문제

목표는 주어진 Lean 4 정리의 참조 증명을 문장·공리 변경 없이 리팩터링하여 길이(length)와 실행 비용(heartbeats)을 줄이고 여러 Lean 버전에서 컴파일 가능성을 유지해 Combined(길이·heartbeat·zero-shot 평균)를 높이는 것이다. 기존 대회 접근(예: Lean Refactor)은 고정된 모델을 검색된 리팩토리·전략으로 안내하는 방식이었으나, 본 작업은 문제별 기법·내용을 하드코딩하지 않고 열린 가중치 모델을 도구 호출 중심 에이전트로 운용해 시간·하드웨어(4×A100, 48h) 제약 아래 보편적으로 적용되는 리팩터링 허브를 설계·평가한다.

## 핵심 기여

- 문제 일반화: 문제별 기법이나 데이터베이스 없이 모든 Lean 4 증명에 적용되는 도구-호출 에이전트 하니스 제안(발표된 프롬프트는 특정 문제 내용 포함하지 않음).
- 도구 중심 파이프라인: 9개 로컬 도구(lean_compile, lean_edit, lean_try, lean_inspect, lean_inspect_name, search_project, lean_search, read_file, write_file)와 불변 후보 저장소를 이용해 모든 검증된 후보를 컴파일·계측하고 보관하는 실행 구조를 구현.
- 시간·문맥 관리 전략: 각 문제에 대해 discovery(탐색)→refinement(정제) 두 단계와 대화 재구성(체크포인트로 대화 축소, rebuild threshold R)을 도입해 토큰 캐시·스루풋 제약을 고려한 문맥 설정(R=60k, 재구성 시 약 13k 토큰으로 축소).
- self-hosted FP8 운영·실무적 수정: vLLM 기반으로 Qwen3.8-Flash-Next FP8(무미세조정)을 4×A100에 서빙하며 A100에서의 세 가지 호환성 패치(전문가 병렬성 설정, Triton FP8 byte copy 패치, FlashInfer 커널 빌드용 C++ 컴파일러) 및 CPU KV 오프로딩을 도입해 운영 가능함을 보임.
- 실증 성과: 제출 런에서 60문제 동시 실행, 제출 결과 Combined 79.25(길이 감소 62.48%, heartbeat 감소 76.96%, zero-shot 98.3%)를 달성하고 모든 제출 증명이 Lean 커널로 완전 검증됨. 

## 접근 방법

* 전체 파이프라인 개요: 각 문제에 대해 모델과 상호작용하는 '에이전트 세션'을 한 개씩 띄우고, 세션은 런너(Python 프로세스)가 도구 실행·후보 저장·대화 제어를 담당한다.
* 모델은 도구 호출만으로 변경을 제안하고, 런너가 로컬로 증명을 컴파일·계측해 유효한 증명을 불변(candidateN.lean)으로 저장하고 자동으로 메트릭(길이 감소%, heartbeat 감소%, zero-shot%)을 계산한다.세부 요소: - 두 단계 작업: Discovery(요약·구조적 대안 탐색, 요청 시간의 첫 60%) → Refinement(체크포인트로 가져온 'best' 및 최대 4개 유효 후보 중 하나를 하나의 구체적 변경 단위로 개선).
* - 도구 집합: lean_compile(전체 증명 체크·채점), lean_edit(라인 교체 후 체크), lean_try(한 상태에서 여러 전술 스니펫 시도·선택적 적용), lean_inspect(전술 전 목표·가설 확인), lean_inspect_name(식별자 타입/정의 조회), search_project(로컬 프로젝트 검색), lean_search(Mathlib 검색 서비스 호출), read_file/write_file(드래프트·노트).
* - 컨텍스트 관리: 모든 요청은 전체 대화를 전송하며 대화는 요청당 약 1k 토큰 증분, 재구성 임계값 R에서 체크포인트로 대화를 약 13k 토큰으로 축소해 prefix cache 재사용을 유지.
* 제출 설정에서는 R=60k, CPU KV 오프로딩(호스트 96 GiB) 사용.
* - 런너의 Lean 전용 작업: 새 best 후보 프로파일링(가장 느린 3 전술 반환), 모델-독립 모델프리 패스(heartbeat·length passes)를 런너가 실행해 개선 시만 수용.
* - 서빙/모델: Qwen3.8-Flash-Next-FP8(무미세조정) self-hosted with vLLM 0.31.0, TP=4 + expert parallelism, prefix caching, CPU KV offloading, 샘플링: temperature=1.0, top-p=0.95, top-k=20.
* - 종료/선택: 모델 요청은 마감 50분 전에 중단, 런너가 모델-프리 패스와 모든 나열된 Lean 버전에서의 컴파일을 통해 후보를 완전 검증하고 Combined 기준으로 제출 증명 선택.

## 주요 결과

- 제출 run(60문제): Combined 79.25 (공식 평가), 길이 감소 62.48%, heartbeat 감소 76.96%, zero-shot 전이 98.3%.
- 런 통계: 60문제가 동시 실행되어 각 문제당 441–1,489 요청(평균 784), 전체 모델 요청 47,013회, 서버 출력 2.69e8 토큰(약 1,640 output tokens/s 평균), 평균 대화 재구성 횟수 25회, 후보 증명 53,972개 생성, 그중 15,032개 유효 확인.
- 버전 호환성: 60문제 중 58문제는 모든 기재된 Lean 버전에서 컴파일 통과; 나머지 2문제는 각자 나열된 버전 중 하나에서만 성공(더 최신 버전의 전용 렘마 사용 때문에 발생).
- 서빙 성능·문맥 임계값: self-hosted에서 문맥 임계값 R에 따라 prefix 캐시 히트와 출력 스루풋이 급격히 변함 — R≈60k에서 CPU KV 오프로딩 사용 시 출력 약 1,250–1,500 tokens/s, R=80k에서 히트율 붕괴(22–40%)로 출력 약 530 tokens/s로 하락. 제출은 R=60k, CPU KV offloading 사용.
- 운영·재현 관련: 전체 작업(모델 다운로드·환경 복원 포함) 소요 47.8시간(설정 1.6h, 모델 요청 45.6h, 종료 단계 CPU 0.25h). 모델은 무미세조정으로 사용했으며 self-hosting 시 A100 관련 세 가지 코드 패치가 필요했음(expert parallelism, Triton byte copy 패치, FlashInfer 커널용 C++ 컴파일러).

## 한계

- [저자 언급] 비결정성: 샘플링(temperature=1.0), 동시 배치, 외부 서비스(LeanSearch) 의존성 등으로 같은 설정이라도 런마다 결과가 달라짐. 제출은 단일 최종 런이므로 런간 분산 추정이 제한적임.
- [저자 언급] 문맥 캐시·메모리 민감성: 문맥 임계값(R)이 지나치게 크면 GPU KV 캐시가 오버플로우해 prefix 재사용이 무력화되고 스루풋이 급감함(80k에서 심각). 이 문제는 vLLM의 캐시·메모리 정책과 A100 환경에서 관찰됨.
- [저자 언급] 외부 서비스 의존성: lean_search는 공개 LeanSearch 서비스에 의존하며 이 서비스의 가용성·인덱스 상태가 결과에 영향 줄 수 있음.
- [저자 언급] 로컬 스코어·토크나이저 불일치: 길이 측정은 로컬 Lean 문법 토크나이저에 기반하며 아레나의 비공개 워커 토크나이저와 일치하는지 확인되지 않음(본문 언급).

## 개발자 관점

- 재현 우선순위: 코드·사전 빌드된 Lean 환경(깃허브·Hugging Face 데이터셋 grenadeComing/lean-refactor-envs) 사용해 환경 복원 시간을 크게 줄일 것(아카이브 복원으로 수시간→수분 단축).
- 모델 서빙 팁: vLLM 0.31.0에 TP=4+expert parallelism, prefix caching, CPU KV offloading(약 96 GiB 호스트 RAM) 설정 필요. A100에서 FP8·MoE 모델을 돌릴 경우 expert 병렬성 설정·Triton FP8 byte copy 패치·FlashInfer 커널 빌드용 C++ 컴파일러 패치 적용을 준비할 것(리포지토리의 patch 스크립트 참고).
- 문맥 관리: 전체 동시 세션의 합이 GPU KV 캐시의 약 2/3 이내가 되도록 재구성 임계값(R)을 설정(제출에서는 R=60k)하고, 재구성 시 대화를 ~13k 토큰으로 축소해 prefix 히트율 유지. CPU KV 오프로딩을 통해 높은 R에서의 성능 저하를 완화할 수 있음.
- 런너 설계: 모델은 도구 호출만 하게 하고 런너가 'lean_profile', 'lean_optimize', 'lean_shorten' 같은 모델-프리 패스를 실행해 비용을 절약하고 안정성(일관된 패스 적용)을 확보. 발견·정제(two-phase) 구조(첫 60% 탐색, 이후 정제)와 체크포인트 기반 재구성이 실험상 유리(긴 세션 한 번이 여러 짧은 시도보다 우수).
- 종료·선택 정책: 모델 요청은 마감 50분 전 중단하고 런너가 남은 모델-프리 패스와 모든 나열된 Lean 버전에서 후보를 컴파일해 최종 후보를 선택하도록 할 것(버전 전이 확인을 끝에 모아 처리하면 CPU 자원 활용 최적화).

**근거 범위:** 분석은 제공된 논문 PDF 본문 전체의 텍스트를 근거로 작성함. 본문에서 직접 언급된 수치(Combined, 감소율, 요청·토큰 수, 후보 수, 재구성 임계값 등)만 사용했으며, 저자가 명시적으로 확인하지 않은 내부 토크나이저 일치성이나 런의 통계적 분산(제출 본 런은 단일 실행)의 특성은 본문 근거로만 표기함. 운영 세부사항(예: A100 패치의 정확한 코드 변경)은 본문에서 요약된 설명을 따랐고, 외부 서비스의 현행 상태나 향후 변경은 본문에서 예측되지 않았음.
