# EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration

- **게시일:** 2026-12-19
- **arXiv:** [2612.29397v1](http://arxiv.org/abs/2612.29397v1) · [PDF](https://arxiv.org/pdf/2612.29397v1)
- **저자:** Fanzhe Yan, An Wang, Hankun Dai, Ming Hu, Jiaqi Yu, Xuanyu Zheng, Kaiyu Jiang, Bin Wen, Lin Wang, Chengru Song
- **분야:** cs.LG, cs.CV
- **선정 점수:** 5.31
- **선정 이유:** 최근성 0.8, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.9, 개발자 관심 0.5, 학술 신호 0.6, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-19 목록으로 돌아가기](../daily/2026-12-19.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: EVidRL coordinates reuse across rollout and training. Prompt Affinity colocates same-prompt requests for replica-local](../assets/papers/evidrl-efficient-long-video-reinforcement-learning-through-cross-stage-execution-orchestration/figure-1.jpg)

*Figure · 원문 PDF 3쪽 · Figure 1: EVidRL coordinates reuse across rollout and training. Prompt Affinity colocates same-prompt requests for replica-local*

![Figure 2: Shared-prefix layout: common prompt tokens oc-](../assets/papers/evidrl-efficient-long-video-reinforcement-learning-through-cross-stage-execution-orchestration/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2: Shared-prefix layout: common prompt tokens oc-*

![Figure 3: For one 30K-token prompt with eight 1K-token responses under CP4 (CSA ratio 4), DST reduces physical rows by](../assets/papers/evidrl-efficient-long-video-reinforcement-learning-through-cross-stage-execution-orchestration/figure-3.jpg)

*Figure · 원문 PDF 6쪽 · Figure 3: For one 30K-token prompt with eight 1K-token responses under CP4 (CSA ratio 4), DST reduces physical rows by*

<!-- paper-visuals:end -->

## 한 문장 요약

EVidRL은 긴 비디오 강화학습의 중복 계산을 줄이기 위해 공유 접두사 학습, 엔진 간 시각 특징 재사용, 프롬프트 친화 라우팅을 통합한 실행 프레임워크이다.

## 해결하려는 문제

GRPO와 같은 그룹 기반 강화학습에서는 동일한 긴 비디오 프롬프트에서 여러 응답을 생성하지만, 기존 시스템은 학습 궤적별로 공통 접두사를 반복 처리하고 롤아웃과 학습 엔진에서 같은 영상을 다시 인코딩하며 관련 요청을 서로 다른 추론 복제본에 분산한다. 일반적인 트리 어텐션 마스크만으로는 압축 어텐션의 분기별 의존성과 컨텍스트 병렬 랭크 간 통신을 보존하기 어렵고, 엔진별 입력 배치가 달라 시각 특징을 그대로 전달하기도 어렵다. 연구 질문은 학습 의미를 유지하면서 이 세 범위의 재사용을 함께 활용할 수 있는지이다.

## 핵심 기여

- DST는 압축 어텐션의 분기별 이력과 컨텍스트 병렬 의존성을 보존하면서 호환되는 접두사 계산을 공유한다.
- ViTreuse는 롤아웃에서 생성한 동결 시각 특징을 학습 엔진으로 전달하고, 접두사 병합과 병렬 분할 이후에도 특징과 토큰의 대응을 유지한다.
- 프롬프트 친화 라우팅은 동일한 전체 프롬프트의 요청을 같은 추론 복제본에 배치해 시각 특징과 접두사 KV 캐시의 지역성을 높인다.
- 세 기법을 verl 0.9.1, Megatron, SGLang에 통합하고 장기 실행, 구성요소별 실험, 메모리 및 수치 일관성 평가를 수행한다.

## 접근 방법

* 롤아웃 단계에서 전체 프롬프트 토큰의 해시와 제한된 LRU 매핑으로 요청을 복제본에 결속하고, 새 결속은 프롬프트 할당 수와 진행 중 요청 수를 고려해 선택한다.
* 동결된 비전 인코더와 프로젝터의 출력은 미디어별로 /dev/shm에 저장하고 위치·형상·자료형 등의 핸들을 궤적과 함께 전달한다.
* 학습 단계의 DST는 토큰, 선행 이력, 시각 입력, 위치 및 기록된 MoE 전문가 할당이 같은 경우에만 토큰 계산을 병합해 접두사 트리를 만든다.
* 조상 경로별로 CSA와 HCA 압축 항목 및 가시성을 구성하고, 컨텍스트 병렬 랭크 간 필요한 항목을 인과적 all-to-all로 교환한다.
* 이후 물리적 출력을 논리적 궤적 순서로 복원하고 각 응답의 손실에서 공유 행으로 기울기를 누적한다.
* ViTreuse는 특징 행 인덱스를 트리 직렬화와 병렬 분할에 따라 변환해 각 랭크의 입력에 삽입하며, 호환성 검사에 실패하면 시각 인코딩으로 대체한다.
* 기존 정책 로그 확률 계산과 GSPO 액터 업데이트 모두에 이 절차를 적용한다.
* [본문 4~7쪽]

## 주요 결과

- 실험은 캡셔닝, 계수, 객관식 질의응답, 그라운딩, 순서 판단을 포함한 비디오 지시 데이터와 305B 규모 DeepSeek-V4-Flash-Vision을 사용한다. 비교 기준은 기본 KV 캐시와 시각 중복 제거 등을 유지한 튜닝된 verl 0.9.1이다. 두 장기 실행 설정 모두 프롬프트당 응답 8개를 사용한다. [8쪽]
- 초기 10단계를 제외한 설정 A의 11~120단계 평균 시간은 2,706.2초에서 921.2초로 감소해 2.94배 빨라졌다. 설정 B의 11~60단계에서는 2,906.7초에서 1,002.1초로 감소해 2.90배 빨라졌다. A와 B의 전역 배치 크기는 각각 64개와 128개 프롬프트이다. [8~9쪽]
- 별도의 5단계 온라인 실험에서 첫 단계를 제외하고 노출된 외부 채점 대기 구간을 보정한 시스템 속도는 3.10배였다. 기존 정책 로그 확률 계산과 액터 업데이트의 합은 1,967초에서 365초로 감소해 5.39배 빨라졌다. 이 실험의 구성별 응답은 독립적으로 샘플링됐다. [8, 10쪽]
- V32K·V64K·V96K 작업에서 DST의 물리 토큰 행 압축률은 5.99~6.75배였고, 전체 학습 속도 향상은 4.77~6.77배였다. 동일한 32K 동적 토큰 예산에서 컨텍스트 병렬 크기로 정규화한 계획 논리 토큰 수는 기준선 31.8K, EVidRL 205.2K였다. [10~12쪽]
- 라우팅 비교에서 프롬프트 친화 방식은 롤아웃 배치 완료 시간을 304.5초에서 246.4초로 줄이고 접두사 KV 캐시 적중률을 20.6%에서 81.5%로 높였으며 비디오 인코더 호출을 83.4% 줄였다. [11쪽]​

## 한계

- 저자가 명시한 적용 제약: DST 구현은 동결된 인덱서와 기록된 전문가 라우팅을 사용하는 DeepSeek-V4-Flash-Vision의 정적 실행 경로를 지원한다. 시각 특징 재사용도 비전 인코더와 프로젝터가 동결되고 입력 처리와 특징 표현이 호환되어야 한다. [5, 7~8쪽]
- 저자가 명시한 성능 조건: 실제 접두사 압축 및 지연 개선은 계산 호환성, 실행 배치, 연산자 효율과 분산 통신 비용에 좌우된다. 짧은 공유 접두사나 긴 응답에서는 공유 이점이 줄어든다. [10쪽]
- 실험 범위에서 확인되는 제약: 평가는 단일 모델 계열과 두 시스템 설정에 집중되어 있다. GPU 모델과 개수의 구체값, 데이터셋 이름과 규모는 제공된 본문에 명시되지 않아 독립 재현과 다른 환경으로의 일반화 판단이 어렵다. [8쪽]
- 실험 범위에서 확인되는 제약: 기존 공유 접두사 시스템과의 직접 성능 비교는 없으며 저자들은 압축 어텐션 연산과 분산 교환 지원 부족을 그 이유로 제시한다. 따라서 비교 결과만으로 다른 시스템 대비 우위를 확정할 수 없다. [8쪽]

## 개발자 관점

- 재현 시 verl 0.9.1의 Megatron·SGLang 구성, MoE 라우팅 재생, 동적 마이크로배치, 동결 모듈과 GSPO 설정을 함께 기록해야 한다. GPU 종류·개수와 데이터셋 세부사항은 별도 확인이 필요하다.
- DST 구현에서는 토큰 일치만으로 병합하지 말고 위치, 시각 입력, 조상 경로와 전문가 할당까지 검증해야 한다. 분기별 압축 항목, 비인접 랭크 교환, 역전파 시 공유 행의 기울기 합산을 테스트해야 한다.
- 시각 특징 재사용에는 특징과 토큰의 행 매핑을 레이아웃 변환과 함께 전파하고, 가중치 지문·입력 서명·형식 검증 및 재인코딩 대체 경로를 마련해야 한다.
- 배포 시 복제본별 캐시 적중률뿐 아니라 요청 집중과 완료 시간을 함께 관찰해야 한다. 전체 프롬프트 결속은 캐시 내용을 직접 추적하지 않으므로 캐시 축출이나 복제본 장애에도 대응해야 한다.
- 비용 산정에는 GPU 계산 절감뿐 아니라 공유 메모리, RPC, 호스트 캐시와 정리 비용을 포함해야 한다. 장기 실행에서 특징 내보내기와 읽기 오버헤드는 단계당 9초 미만이었지만 이는 해당 실험 조건의 수치이다. 공유 메모리의 접근 권한과 수명 관리도 배포 환경에서 점검하는 것이 좋다. [7, 9쪽]

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 14쪽 추출 텍스트를 사용했으며, 성능 수치는 표와 본문에 명시된 실험 조건에 한정한다. GPU 모델·개수와 데이터셋의 구체적 식별 정보는 본문에서 확인하기 어렵고, 저자의 별도 한계 절은 없다.
