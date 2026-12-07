# Archaeo-NER-Greek: A Dataset and Benchmark for Entity Extraction in Archaeological Texts

- **게시일:** 2026-12-07
- **arXiv:** [2612.07830v1](http://arxiv.org/abs/2612.07830v1) · [PDF](https://arxiv.org/pdf/2612.07830v1)
- **저자:** Stavroula Alexandropoulou, Prokopis Prokopidis
- **분야:** cs.CL
- **선정 점수:** 6.05
- **선정 이유:** 최근성 0.5, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.5, 개발자 관심 0.2, 학술 신호 0.8, 오픈 웨이트·주요 연구조직 신호 3.1

[← 2026-12-07 목록으로 돌아가기](../daily/2026-12-07.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Confusion matrices for the highest-scoring 5-shot LLM (Gemma 4 31B) and supervised model (Span-](../assets/papers/archaeo-ner-greek-a-dataset-and-benchmark-for-entity-extraction-in-archaeological-texts/figure-1.jpg)

*Figure · 원문 PDF 9쪽 · Figure 1: Confusion matrices for the highest-scoring 5-shot LLM (Gemma 4 31B) and supervised model (Span-*

![Figure 2: Screenshot of the Argilla platform configured for the Archaeo-NER-Greek task.](../assets/papers/archaeo-ner-greek-a-dataset-and-benchmark-for-entity-extraction-in-archaeological-texts/figure-2.jpg)

*Figure · 원문 PDF 12쪽 · Figure 2: Screenshot of the Argilla platform configured for the Archaeo-NER-Greek task.*

<!-- paper-visuals:end -->

## 한 문장 요약

현대 그리스어 고고학 텍스트용 수동 주석 NER 코퍼스(Archaeo-NER-Greek, 1,464 문장, 5,126 개 엔티티)와 이를 이용한 스팬 기반/토큰·생성 모델 벤치마크를 공개하고, 도메인 특화 범주(8개)로의 추출 성능을 비교·분석한다.

## 해결하려는 문제

그리스 고고학 문헌은 용어 변이와 다의성으로 단순 키워드 검색이 효과적이지 않으며, 고고학적 개념(유물, 층위, 시대 등)을 맥락에서 식별·구조화할 도메인 특화 NER 자원이 부재하다. 기존 일반 도메인 그리스어 NER 자원들은 고고학 텍스트의 전문 용어와 구조를 포착하지 못해 정보검색 및 지식구축에 한계가 있다.

## 핵심 기여

- Archaeo-NER-Greek: 99개 문서에서 추출한 1,464 문장(5,126 엔티티)을 수동 주석한 최초의 현대 그리스어 고고학 NER 데이터셋(8개 도메인 특화 범주)과 문서별 학습/검증/테스트 분할을 공개함.
- 주석 방법론과 가이드라인 제시 및 품질 검증: 195문장 중복 주석으로 언어학자·고고학자 간 미세 F1=0.89(정확한 span+레이블 매칭)을 보고하고, 범주별 일관성 및 경계 오류 분석을 수행함.
- 다양한 모델 비교 벤치마크: SpanMarker, GLiNER2(LoRA), GreekBERT, Qwen 3 8B(LoRA) 등 감독 학습 모델과 8개 오픈웨이트 LLM을 0-/few-shot으로 평가하여 supervised가 더 우수함을 실증함.
- 평가 프로토콜: 생성형·추출형 모델을 동일하게 비교하기 위해 오프셋을 사용하지 않는 mention-level exact match(주요 지표)와 token-level partial match(보완 지표) 두 가지를 사용함.
- 리소스·코드 공개 및 재현 가능성 보고: 데이터셋(Hugging Face, CC BY-NC 4.0), 코드·파이프라인(GitHub)과 테스트 예측·메트릭을 공개하고 계산 자원 및 비용(로컬 GPU 사용 시간·API 비용)을 명시함.

## 접근 방법

* 데이터 수집은 1996–2025년 출판물·보고서·전시 설명 등 99개 소스에서 wtpsplit으로 문장 분할 후 수동 검수해 1,464 문장을 구성하고, 도메인 전문가가 8개 범주(ARTEFACT, CONTEXT, FEATURE, LOCATION, MATERIAL, PERIOD, PERSON, SPECIES)로 수동 주석했다.
* 문서 단위로 79/10/10 문서(훈련/검증/테스트)로 분할해 문장 단위(1,180/151/133)로 학습·평가했다.
* 모델 측면에서는: (1) 토큰 레이블링(IBO2)으로 GreekBERT(110M) fine-tune, (2) 스팬 기반 SpanMarker(110M) fine-tune, (3) GLiNER2(308M) 자연어 레이블 정의를 입력해 LoRA 미세조정 및 제로샷 평가, (4) Qwen 3 8B에 LoRA로 적은 비용의 적응을 수행했다.
* 또한 Llama3·Gemma·Qwen·DeepSeek 등 8개 오픈웨이트 LLM을 0/1/3/5/10-shot으로 프롬프트해 JSON 출력을 요구했고, 모든 시스템을 오프셋-프리 mention exact match 및 토큰 기반 부분 일치로 동일하게 채점했다.
* 학습 하이퍼파라미터(에폭 수, lr, 배치 등)와 GLiNER2용 간결 레이블 정의, LLM 시스템 프롬프트 템플릿이 본문과 부록에 제시되었다.

## 주요 결과

- 데이터셋: 1,464 문장, 32,565 토큰, 5,126 엔티티(평균 3.50 엔티티/문장), 99문서(55개 전체·44개 발췌), 8범주. 주석 IAA(195문장 2인): 마이크로 F1=0.89(범주별 0.95 LOCATION ~ 0.83 PERIOD).
- 훈련/검증/테스트 분할: 문서 단위 분할로 훈련 1,180 문장(4,100 엔티티), 검증 151(567), 테스트 133(459). 엔티티 밀도 약 15.75 엔티티/100토큰로 균일.
- 감독학습(mention-level exact match, 평균/5시드): SpanMarker 0.78±0.02, GLiNER2 LoRA 0.77±0.01, GreekBERT 0.75±0.02, Qwen 3 8B LoRA 0.75±0.02. 토큰-부분일치에서는 GreekBERT가 최고(토큰 F1=0.85)로 경계 오류가 주된 성능 저하 원인임을 시사.
- 제로/few-shot LLM(오픈웨이트): 최고 성능은 Gemma 4 31B 5-shot으로 mention-level exact F1=0.66; 대부분의 LLM은 0.17–0.66 범위였고 전체적으로 감독학습 모델(0.75–0.78)을 넘지 못함. GLiNER2 제로샷은 F1=0.30(토큰 F1=0.39).
- 범주별 성능(mention-level): CONTEXT 및 PERIOD에서 높은 성능(0.78–0.84 F1), 낮은 지지도 범주(PERSON N=9, SPECIES N=6)에서는 변동과 낮은 점수(PERSON 0.60–0.74, SPECIES 0.45–0.59)가 관찰됨. 주요 오류는 경계 병합(boundary merges)과 CONTEXT↔ARTEFACT/FEATURE 혼동.

## 한계

- 저자 명시: 코퍼스 크기 및 범주 희소성 — 전체 1,464 문장(테스트 133)로 희귀 범주(PERSON=9, SPECIES=6)에 대한 테스트 지원이 작아 해당 범주의 변동성이 큼.
- 저자 명시: 평면(비중첩) 주석 스키마 — 중첩 엔티티를 허용하지 않아 수식어-핵심(head-modifier) 관계를 분할·평탄화해야 하며, 이로 인해 경계 오류와 범주 혼동이 발생함.
- 저자 명시: 오프셋-프리 평가 — 문자 오프셋을 사용하지 않아 정확한 경계 비교를 일부 포기했으며, 토큰 기반 보완 지표만 제공함.
- 저자 명시: 모델 범위 — 오픈웨이트 LLM 8종만 평가했으며 상용/최신 프론티어 모델은 미검증임(비교 제한).  
(위 4항은 논문 본문의 'Limitations' 절에 명시된 한계임.)  
추가로 본문에서 합리적으로 확인되는 제약들:  
- 문서 선택은 다양성 우선으로 통계적 대표성은 보장하지 않음(본문 명시), 따라서 결과의 일반화가 제한될 수 있음.  
- 평가의 mention-level exact match는 매우 엄격해 경계 약간의 편차로 성능 차이가 크게 보일 수 있음(본문의 토큰-대조 결과가 이를 뒷받침).  
- 주석 일관성 평가는 반복 표면형에 기반했으나 전체 코퍼스에 대해 독립적인 두 번째 IAA 서브셋은 제공되지 않음(저자 언급).

## 개발자 관점

- 데이터·코드 공개: 데이터셋(Hugging Face, CC BY-NC 4.0), 처리·학습·평가 파이프라인 및 테스트 예측을 GitHub에 공개했으므로 재현 가능성이 높음(저자 제공 리포지토리·파일 참조).
- 모델 선택: 문장 수준에서 정확한 경계 추출이 중요하면 스팬 기반 모델(SpanMarker, GLiNER2 LoRA)이 토큰 분류 기반 GreekBERT보다 mention-level에서 우수(0.78 vs 0.75). 토큰-부분일치는 GreekBERT가 강해 경계 보정(post-processing)으로 성능 향상 여지 있음.
- LoRA 적용: 대형 디코더 모델(Qwen 3 8B)에 LoRA로 적응하는 방식이 감독학습 성능(mention F1=0.75)에 도달할 수 있어 비용 효율적 대안임(학습 시 GPU시간·메모리 고려).
- 평가·출력 규격: 생성형 LLM과의 비교를 위해 오프셋 없는 JSON 출력(정확한 원문 서브스트링)과 mention-level 매칭을 채택했으므로 시스템 설계 시 동일한 문자열 매칭 규칙과 전처리(대/소문자·악센트 유지 또는 제거 규칙)를 엄격히 따라야 함.
- 주석 설계 개선 제안: 본문 오류분석(경계 병합, CONTEXT vs FEATURE/ARTEFACT 혼동)을 고려하면 향후 중첩 엔티티(nested NER) 또는 span-링크적 표기 도입이 유용하며 반자동(세미-자동) 주석 파이프라인으로 코퍼스 확장이 필요함(저자도 향후 연구로 제안).  
운영 비용: 로컬 실험에선 소형 모델(110M) 다중 시드 학습이 GPU 시간·비용 측면에서 매우 저렴(예: GreekBERT 5시드 ≈0.14 GPU시), 반면 GLiNER2 LoRA는 상대적으로 비용이 높음(≈15 GPU시). API 기반 LLM 평가 비용은 본 논문 실험에서는 총 <$10으로 보고됨(추정된 실제 비용은 사용 환경에 따라 달라짐).

**근거 범위:** 본 분석은 제공된 논문 PDF 본문(표, 본문, 부록 포함, 페이지 1–17)에서 직접 인용·요약한 내용에 근거함. 본문에 명시된 수치(데이터셋 크기, 분할, IAA, 모델별 F1, 학습 시간, 공개 리소스 등)만 사용했으며 외부 리포지토리나 링크의 현재 상태는 본 PDF에서 확인되지 않음. 부가적으로 저자가 명시한 한계와 본문 실험 결과(오류 분석, 토큰-대-멘션 차이)에서 합리적으로 도출 가능한 제약을 구분해 기재했음.
