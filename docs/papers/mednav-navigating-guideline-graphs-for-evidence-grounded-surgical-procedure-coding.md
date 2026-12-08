# MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding

- **게시일:** 2026-12-08
- **arXiv:** [2612.11687v1](http://arxiv.org/abs/2612.11687v1) · [PDF](https://arxiv.org/pdf/2612.11687v1)
- **저자:** Amir Aghdam, Shawn Bonk, Mahdi Alizadeh
- **분야:** cs.CL, cs.AI
- **선정 점수:** 7.27
- **선정 이유:** 최근성 1.2, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 1.2, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-08 목록으로 돌아가기](../daily/2026-12-08.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: MedNav on a synthetic cerebral angiogram note, after the surgeon answered its questions. Where the](../assets/papers/mednav-navigating-guideline-graphs-for-evidence-grounded-surgical-procedure-coding/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: MedNav on a synthetic cerebral angiogram note, after the surgeon answered its questions. Where the*

![Figure 2: MedNav overview. (A) Guidelines compile once into an executable graph. (B) Per note, the LLM walks](../assets/papers/mednav-navigating-guideline-graphs-for-evidence-grounded-surgical-procedure-coding/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2: MedNav overview. (A) Guidelines compile once into an executable graph. (B) Per note, the LLM walks*

![Figure 3: The surgeon’s side of the case in Figure 1.](../assets/papers/mednav-navigating-guideline-graphs-for-evidence-grounded-surgical-procedure-coding/figure-3.jpg)

*Figure · 원문 PDF 4쪽 · Figure 3: The surgeon’s side of the case in Figure 1.*

<!-- paper-visuals:end -->

## 한 문장 요약

MedNav은 코딩 가이드라인으로 컴파일한 실행 가능 지식 그래프에 LLM의 읽기(네비게이션)만 허용하고 결정은 결정론적 실행자가 수행하며, 누락된 결정적 사실은 외과의에게 타겟 질문으로 묻는 방식으로 근거 기반 CPT 수술 절차 코딩을 구현한 시스템이다.

## 해결하려는 문제

수술 기록을 CPT 코드로 전환할 때 각 코드는 노트에 문서화된 사실에 근거해야 하고 상호 작용하는 연간 변경 규칙(NCCI, add-on, MUE 등)을 준수해야 한다. 기존 LLM 기반 접근법은 모델이 직접 코드를 생성하면 코드와 근거(노트) 또는 인코딩된 규칙 사이 연결이 없어 지원되지 않는 코드나 규칙 위반을 낳기 쉽고, 단순한 가이드라인 조회(RAG)는 지식을 제공하지만 일관된 적용을 보장하지 못하며, 가이드라인 변경 시 모델 재학습이 필요할 수 있다. 연구 질문은 LLM을 어떻게 규칙으로 제약된 실행 가능한 구조에 묶어 '읽기'(사실 인출)와 '결정'(코드 선택)을 분리하여 신뢰 가능한 자동화 코딩을 실현할 수 있는가이다.

## 핵심 기여

- LLM이 실행 가능한 지식 그래프를 도구로만 탐색하도록 제한하고, 결정론적 실행자가 규칙을 완전 집행해 출력이 인코딩된 규칙을 어기지 않게 하는 '가이드라인-제약 에이전틱(reasoning-constrained) 접근'을 제안하고 구현함.
- 누락된 결정적 사실을 외과의에게 타겟 질문으로 제시하고 한 번의 응답으로 실행자를 재실행해 즉시 결과를 갱신하는 임상의 대상 인터페이스(워크스페이스)와 증거 연동(traceable evidence) 기능을 제공함.
- 가이드라인을 컴파일해 얻은 실행 가능 지식 그래프(검사: 형제 코드 상호 배타성, 모든 코드 도달성, add-on의 적격 primary 보장)를 공개 소스와 함께 공개하고, 그래프와 모델 분리를 통해 특정 LLM의 미세조정 없이 작동하게 설계함.
- 실제 제퍼슨 헬스 신경외과 1,965개 보류 테스트 노트(총 5,905 청구 코드, 54종 코드)에서 네 개의 오픈 웨이트 모델을 비교 평가해, MedNav가 직접 프롬프트와 RAG 대비 F1을 유의미하게 개선하고(모델별로 3.9~25.0 포인트 개선), 인코딩된 규칙 위반을 전혀 발생시키지 않음을 보였음.

## 접근 방법

* 시스템은 세 부분으로 구성된다.
* (1) 오프라인 컴파일: AAPC/Optum 등의 라이선스된 가이드라인 페이지에서 LLM과 전문가 검토로 추출한 '패싯(facets)', 결정 테이블(코드별 조건 φc), 규칙(R)을 컴파일해 실행 가능 지식 그래프 G(도메인 D, 개념 P, 가족 F, 패싯 Φ, 규칙 R)를 만든다.
* 컴파일러는 형제 코드 상호배타성, 모든 코드의 도달성, add-on의 적절한 primary 존재 등 구조적 검사를 수행한다.
* 평가 그래프는 199개 family, 1,144개 코드를 포함한다.
* (2) 그라운디드 에이전트 네비게이션: LLM은 도구 집합 T={open,start,facets,submit,search,link,finish}을 통해서만 그래프를 탐색하고 노트에서 인용(quotation)과 함께 패싯 값을 제출한다.
* 에이전트는 절대 코드를 명시하지 않고 각 절차 인스턴스 i에 대해 사실(패싯값+인용)을 기록한다.
* 동작은 JSON 액션으로 이루어지며 런타임에서 값 검증을 한다.
* (3) 결정론적 실행자: 실행자는 Kleene 3값 논리로 각 코드 조건 φc를 평가해 '강제 결정'(Eq.2)에 해당할 때만 가족에서 코드를 선택하고, 그 후 규칙(추가 코드의 적격성, 배타적 제외, NCCI, MUE 등)을 고정점 방식으로 적용해 위반 코드를 제거하고 단위를 제한한다.
* 미해결(unknown) 멤버가 남으면 실행자는 Eq.3에 따라 가장 식별력 있는 패싯을 골라 외과의에게 타겟 질문을 생성하고, 외과의 응답은 모델 호출 없이 저장된 사실을 기반으로 즉시 재실행된다.
* 전체 실행은 그래프·사실·응답에 결정적으로 의존한다.

## 주요 결과

- 데이터: 제퍼슨 헬스 신경외과의 2,458개 노트 중 개발 493, 테스트 1,965로 분리(보류 테스트 노트: 1,965, 청구 코드 합계 5,905, 코드 종류 54). 평가 그래프: 199 families, 1,144 codes.
- 비교 모델/설정: gpt-oss-120B, Qwen3-32B, MedGemma-27B, Nemotron-3.5-120B를 각기 직접 프롬프트(Direct), RAG(상위 10개 가이드라인 항목 BM25), MedNav로 실행하여 마이크로 정밀도/재현율/F1과 노트 단위 full coverage 및 규칙 위반률을 측정함.
- 주요 정량 성능(테스트 집합, micro-F1 등): MedNav은 모든 모델에서 RAG 대비 F1을 향상시킴: Qwen3 +3.9 포인트(47.2 → 51.1), gpt-oss +11.4 포인트(47.9 → 59.3), MedGemma +23.0 포인트(37.4 → 60.4), Nemotron +25.0 포인트(49.6 → 74.6). MedNav의 모델별 F1은 gpt-oss 59.3, Qwen3 51.1, MedGemma 60.4, Nemotron 74.6이다.
- 규칙 준수: MedNav 출력은 인코딩된 hard rule(NCCI indicator-0, add-on without primary, MUE 초과 등) 위반률 0%를 기록함. 반면 RAG는 모델별로 37–42%의 규칙 위반을 보임(주로 단위 제한 위반).
- 오라클 응답 시 성능 상한: MedNav가 생성한 질문을 청구 코드에 최적으로 답하는 오라클로 채우면 F1은 추가로 8~26 포인트 상승해 gpt-oss 74.4, Qwen3 77.5, MedGemma 74.7, Nemotron 82.9가 되었고, '출력에 모든 청구 코드 포함' 비율은 모델별로 51–71%까지 증가(최대 71%: Nemotron)함. 평균 질문 수는 노트당 1.2~5.2개(모델별 차이).

## 한계

- 저자가 명시한 한계: 평가가 한 기관(제퍼슨 신경외과) 데이터에 한정되어 있고 다른 전문의·분야로 확장하려면 해당 분야 가이드라인을 그래프로 컴파일해야 하며, 컴파일러 검사는 구조적 일관성(상호 배타성, 도달성 등)을 보장하지만 임상적 완전성을 자동으로 보장하지는 못함.
- 저자가 명시한 한계: 현재 범위에서 'distinct-service'를 덮는 modifier 외의 수식자(modifiers)는 다루지 않음.
- 실험적 제약(본문에서 확인되는 한계): 청구된 코드(ground truth)는 인증된 코더의 청구 기록을 사용했으나 제3자 재검증(조정)은 없고 지표는 단위와 수식자들을 무시(노트 수준의 코드 집합만 비교)함.
- 운영상/실행상 제약: 일부 모델은 에이전트의 단계 예산(step budget)을 소모해 탐색을 다 못하는 경우가 있었음(예: Nemotron 9개 노트에서 예산 소진, 다른 모델들은 더 많은 노트에서 소진: 130~295). 또한 MedNav의 초기 분석은 RAG보다 느려 '수 분' 수준으로, 실시간 즉각 응답보다 코더의 사전 분석(work-ahead)에 적합함.

## 개발자 관점

- 가이드라인을 구조화된 결정 테이블과 패싯으로 컴파일하면 코드 선택을 결정론적으로 분리할 수 있어 규칙 준수가 보장된다. 다만 그래프 컴파일은 LLM 기반 추출 후 전문가 검토가 필요하고 임상적 완전성은 수작업으로 보완해야 한다.
- LLM은 '읽기/인용' 역할에 집중시키고 코드 결정은 실행자(비-모델)에게 위임하면 근거 추적(provenance)과 감사 패킷(audit packet)을 자동 생성하기 쉬우며 규칙 위반을 방지할 수 있다.
- 타겟 질문 설계(가장 불확실성을 줄이는 패싯 선택, Eq.3)는 외과의의 최소 응답으로 결정에 도달하게 해 인간-인-루프 비용을 줄인다. 외과의 응답은 모델 호출 없이 즉시 재실행되므로 인터랙션 지연이 작다.
- 모델 선택 관점에서 에이전틱 도구 사용에 맞게 설계된 모델이 '도달(reach)' 성능에서 유리했으므로(논문: Nemotron, gpt-oss 순) 에이전트용 LLM과 도구 통합 역량이 중요한 요소다. 시스템은 특정 모델에 미세조정하지 않아도 작동한다.
- 배포·재현 관점: 그래프·컴파일러·인터페이스를 오픈소스로 공개해 기관 내부 서버에서 실행 가능하도록 설계했고(로컬/호스팅 LLM 지원), 감사 기록은 노트 원문을 저장하지 않고 해시·증거 발췌를 포함하도록 되어 개인정보 통제 측면에서 유리하다. 하지만 가이드라인 업데이트는 그래프 재컴파일이 필요하므로 운영 프로세스에 이 업데이트를 포함시켜야 한다.

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(본문, 그림 캡션, 표, 부록)을 근거로 작성했습니다. 표·그림의 작은 수치나 막대 그래프의 상세값은 본문 표와 명시적 서술을 우선했고, 일부 런타임 수치(세부 하드웨어별 지연)는 그래프에서 추정하기 어려워 정성적으로 기술했습니다. 본문에 명시된 수치(데이터셋 크기, 그래프 크기, 모델 이름, 표 2의 정량 결과, 오라클 실험 설정 및 저자 기술적 한계)를 직접 인용했습니다.
