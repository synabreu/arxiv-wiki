# FireAnt: Efficient on-device agentic phone control

- **게시일:** 2026-12-04
- **arXiv:** [2612.06285v1](http://arxiv.org/abs/2612.06285v1) · [PDF](https://arxiv.org/pdf/2612.06285v1)
- **저자:** Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps, Alex Batlle Casellas, Aleksandr Ermolov, Arnau Padres Masdemont, Motasem Alfarra, Dharmesh Tailor, Corrado Rainone, Davide Belli, Suparna S Nair, Christos Louizos, Jordi Ros-Giralt, Ork de Rooij, Arash Behboodi, Bence Major
- **분야:** cs.AI
- **선정 점수:** 4.87
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.2, 개발자 관심 1.3, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-04 목록으로 돌아가기](../daily/2026-12-04.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: End-to-end system overview of FireAnt. World Modeling specifies each target application as a mock](../assets/papers/fireant-efficient-on-device-agentic-phone-control/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: End-to-end system overview of FireAnt. World Modeling specifies each target application as a mock*

![Figure 2: Prevalence of each complexity category. Fraction of tasks in our dataset flagged to be in each of the](../assets/papers/fireant-efficient-on-device-agentic-phone-control/figure-2.jpg)

*Figure · 원문 PDF 15쪽 · Figure 2: Prevalence of each complexity category. Fraction of tasks in our dataset flagged to be in each of the*

![Figure 3: Distribution of complexity flags per task. Fraction of tasks flagged under 0, 1, 2, 3, or all 4 complexity](../assets/papers/fireant-efficient-on-device-agentic-phone-control/figure-3.jpg)

*Figure · 원문 PDF 19쪽 · Figure 3: Distribution of complexity flags per task. Fraction of tasks flagged under 0, 1, 2, 3, or all 4 complexity*

<!-- paper-visuals:end -->

## 한 문장 요약

실제 GUI 대신 경량화된 mock REST API 환경과 Portable Action Layer를 함께 설계해, 동일한 정책을 오프라인에서 효율적으로 학습하고 별도 재학습 없이 온디바이스 실제 앱을 제어할 수 있게 하는 API-우선(on‑device) 전화 제어 프레임워크 FireAnt를 제안한다.

## 해결하려는 문제

기존의 전화 제어 에이전트는 화면 스크린샷과 비전-언어 백본을 통해 GUI를 직접 조작하는 방식이 주류여서(1) 매-스텝 이미지 입력으로 인한 높은 문맥·지연·추론비용, (2) UI 재설계에 취약한 로버스트니스, (3) 온디바이스 메모리·지연·전력 제약에서의 비효율성을 감수해야 했다. 이에 따라 연구는 주로 '정책을 작게·빠르게 만드는 것'에 집중되었고, 환경(앱 인터페이스)을 효율성 목표에 맞춰 재설계하는 공동설계 관점은 부족했다.

## 핵심 기여

- API-우선 학습 환경(Agentic World Modeling): 각 타깃 앱을 기능 규격과 스키마로부터 경량 FastAPI 기반의 mock REST 서버로 모델링해 대규모, 난이도 제어가 가능한 태스크·상태·전문가 궤적을 생성하는 파이프라인을 제시함.
- Portable Action Layer: 학습 시의 mock API와 배포 시의 실제 온디바이스 액션(플랫폼 인텐트·접근성 API·앱 엔드포인트)을 동일한 JSON action 계약으로 추상화하여, 정책을 재학습 없이 양쪽 환경에서 동일하게 실행되도록 함.
- 경량 에이전트 학습·허니트니스 설계: 도구(툴) 발견(prompt-driven get_tools), 응답 포맷 강제, 스키마 내부화(schema internalization) 등 프롬프트와 훈련 절차를 설계하고 SFT와 온-정책 증류(OPD)를 적용한 훈련 레시피를 제시함.
- 운용성 확장: 런타임 토글 가능한 하이브리드 AI(로컬 우선, 필요 시 클라우드 에스컬레이션), 안전성 스크리닝(모델 자체에 모니터링 suffix 또는 학습된 임베딩으로 판별), 문맥관리(프루닝·요약) 등 온디바이스 제약을 고려한 기능을 통합함.
- 종합 평가: MobileWorld, MobileGym, MobileGym++ 같은 벤치마크와 자체 AppVerse 데이터를 사용해, GUI-기반 최첨단 모델들과 비교해 성공률 대비 효율성(Pareto 우위)을 달성하고 온디바이스 메모리·지연 제약 아래 실제 앱 제어 가능성을 보였음.

## 접근 방법

* 전체 설계는 세 구성으로 이루어진다.
* (1) World Modeling / Data Generation: 각 앱은 기능 스펙(범위 서술)과 구조화된 데이터 스키마(테이블·컬럼·foreign-key·컬럼별 합성 지침)로 정의된다.
* 태스크는 먼저 생성하고(task-first) 이어서 LLM이 row-plan을 생성해 환경 상태(필수 행·distractor 등)를 채운 뒤, mock FastAPI 서버 인스턴스들을 병렬로 띄워 전문가 롤아웃을 수집하고 LLM-심판으로 정답 여부를 판정해 필터링한다.
* (2) Harness / Agent: 에이전트는 대화형 프롬프트로 동작하며 초기에는 앱 이름만 주고 필요 시 get_tools로 툴 목록/스키마를 조회하도록 해 문맥 길이를 절감한다.
* 모든 행동은 JSON {

## 주요 결과

- ] form 으로 통일된 계약을 통해 Portable Action Layer에서 mock 또는 실제 구현으로 라우팅된다. (3) Training: SFT(전문가 궤적에 대한 지도학습)과 OPD(온-정책 교사-학생 증류)를 적용한다. OPD는 두 단계(오프-정책으로 먼저 교사 텍스트 분절을 학습한 뒤, 온-정책으로 학생 에피소드를 생성하고 교사 분포로 뒤따라 학습)를 사용해 cross-tokenizer 문제를 해결한다. 모델 경량화·온디바이스 실행을 위해 Qwen3 계열을 LoRA로 SFT/OPD하고 8-bit weight/16-bit activation 양자화, Hexagon NPU용 정적 prefill/decode 그래프를 생성하며 같은 프롬프트 접두(prefix)에 대해 KV 캐시를 재사용해 정산(prefill) 비용을 줄인다.
- results':['데이터·환경 규모: API-control(저자 구현) 1,808 multi-app 툴-사용 태스크, MobileGym 4,190 태스크, MobileWorld 2,700 태스크 등으로 학습/증류 실험을 수행함(본문 Section 6.2).','성능(요약): FireAnt(Qwen3+FireAnt) SFT/OPD로 학습한 API 인터페이스 정책은 GUI-기반 최첨단 모델들에 비해 성공률 대비 효율성(Pareto)에서 우세함을 보고함. 예컨대 MobileWorld 표에서 Qwen3+FireAnt(4B) 성공률 43.0%로 보고(생성 토큰 평균 1,601, Peak CL(p80) 11,883, 평균 턴 14.5).','GUI vs API 비교(동일 태스크): MobileGym/MobileGym++에서 동일한 태스크를 GUI 기반 모델과 API(FireAnt)로 풀 때 API 쪽이 생성 토큰 수와 평균 턴수에서 훨씬 적은 비용으로 동등하거나 더 나은 성공률-효율성을 달성하는 경향을 보임(본문 Table 9,10에 다수 비교 수치 수록).','온디바이스 실행 가능성: Qwen3 계열을 LoRA로 미세조정하고 AIMET으로 양자화(8-bit weights, 16-bit activations)해 Hexagon NPU로 export하여 온디바이스 메모리·지연 제약 내에서 제어가 가능함을 보임.','문맥관리·안전성 기법 효과: 문맥 프루닝·요약 등으로 4k/8k와 같은 온디바이스 문맥 한계 내에서 성공률을 개선할 수 있음을 실험적으로 보고(Section 8.6, 부록 E 결과).'], 
- limitations':['저자 명시 한계: (i) 태스크와 환경 대부분을 LLM으로 합성하므로 “생성된 태스크가 실제로 풀이 가능할 것”을 보장하지 못해, 이를 해결하기 위해 전문가 롤아웃으로 solvability 필터링을 적용했으나 합성 분포가 실제 사용자·앱 분포와 다를 수 있음(본문 4.4 설명). (ii) OPD에서 cross-tokenizer 문제로 인해 두단계(off-policy → on-policy) 절차가 필요하며, 토크나이저 불일치가 학습 불안정성을 유발할 수 있음(Section 6.2). (iii) 온디바이스 제약(컨텍스트 윈도우·KV 캐시·NPU 한계)은 문맥관리·양자화·특정 SDK 의존 등 엔지니어링 절차를 요구함(Section 7).'], 

## 한계

- 실험·범위에서 드러나는 제약: (i) 성공률은 모델·크기별로 편차가 크며(본문 표 참조), FireAnt(4B)도 일부 벤치마크에서 상위 대형 GUI 모델들(예: 상용 6.1 계열)보다 낮은 절대 성공률을 보이는 경우가 있어(예: 상용 모델들의 성공률 최대 ~80% 보고), 실전 배포 시 추가 개선이 필요함. (ii) 합성된 AppVerse와 mock 서버는 실제 앱의 비정형적 버그·네트워크 행위·접근성 차이를 온전히 반영하지 못할 가능성이 있어 전이(generalization) 위험이 존재함. (iii) 안전성 판단(authorization 등)은 요청 문장만으로 판별 가능한 경우에만 잘 작동하도록 구성되어 있으며, 실제 권한·인증 검증과 결합된 시스템 설계가 필요함.

## 개발자 관점

- 앱을 한 번만 스펙(기능 문서 + 스키마)으로 정의하여 FastAPI 기반 mock REST 서버를 자동 생성하면 데이터 생성·검증·병렬 롤아웃이 현저히 저렴하고 검증 가능해짐 — 재현 가능한 대규모 전문가 궤적 수집에 유리함.
- Portable Action Layer 패턴은 학습 시/배포 시 인터페이스 구현 차이를 캡슐화하여 정책을 변경 없이 재사용하게 하므로, 새로운 앱 추가는 action namespace와 양쪽 백엔드 구현만 추가하면 됨(정책·학습 데이터 불변).
- 스키마 내부화(schema internalization)를 통해 런타임 도구 발견 비용(문맥 길이·추가 턴)을 낮출 수 있으나, 이를 위해 SFT에서 툴 스키마를 포함한 사례를 보여줘야 함.
- 온디바이스 배포는 양자화(8-bit weight/16-bit activation), KV 캐시 재사용(프리필 비용 절감), 문맥관리(프루닝/요약) 등을 조합해야 실용적임. 요약은 추가 전처리 비용을 유발할 수 있으므로 트레이드오프를 실험적으로 평가해야 함.
- 안전성과 프라이버시: 요청 차단 로직을 별도 모델로 돌리지 않고 에이전트의 프롬프트에 모니터링 suffix(또는 학습된 임베딩)로 통합하면 온디바이스 비용을 줄일 수 있으나, false negative/positive 위험을 검증된 정책·감사 로깅과 결합해야 함.

**근거 범위:** 이 분석은 제공된 논문 PDF 본문 텍스트(본문 섹션 1–8 및 부록 일부)를 기반으로 작성되었습니다. 표(예: Table 9,10)와 본문 서술에서 확인 가능한 수치(태스크 수, 성공률, 생성 토큰 수, Peak CL 등)를 인용했습니다. 다만 PDF 추출 과정에서 일부 페이지가 중복되거나 부분적으로 잘렸고(본문 일부가 반복·단절됨), 본문 끝부분(결론/Section 9)의 상세 문구와 일부 구현 세부(예: 정확한 하드웨어 지표, 전체 수치의 통계적 유의성)는 완전하게 확보되지 않아 그 영역은 명시적으로 만들지 않았습니다. 본문에서 저자가 직접 언급한 한계와 본문 근거로 합리적으로 확인되는 제약을 구분하여 기재했습니다.
