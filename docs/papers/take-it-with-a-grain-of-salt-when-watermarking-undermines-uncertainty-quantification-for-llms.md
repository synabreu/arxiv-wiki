# Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs

- **게시일:** 2026-12-04
- **arXiv:** [2612.06243v1](http://arxiv.org/abs/2612.06243v1) · [PDF](https://arxiv.org/pdf/2612.06243v1)
- **저자:** Mohit Singh Chauhan, Dylan Bouchard
- **분야:** cs.CL, cs.AI, cs.LG
- **선정 점수:** 5.26
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.3, 개발자 관심 0.0, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.6

[← 2026-12-04 목록으로 돌아가기](../daily/2026-12-04.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Watermarking with a shared key lowers the](../assets/papers/take-it-with-a-grain-of-salt-when-watermarking-undermines-uncertainty-quantification-for-llms/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: Watermarking with a shared key lowers the*

<!-- paper-visuals:end -->

## 한 문장 요약

워터마크가 LLM의 토큰 선택을 변경해 기존의 불확실성 정량화(UQ) 신호를 훼손할 수 있음을 분석하고, 물리적 토큰확률에 접근할 수 없거나 API가 키를 재사용할 때 성능 저하를 복구하는 블랙박스 방법 'echoed-salt generation'을 제안·평가한다.

## 해결하려는 문제

대형언어모델(LLM)의 환각(hallucination) 검출에 널리 쓰이는 불확실성 정량화(UQ) 기법들은 토큰 확률, 샘플들 간의 자기일관성(self-consistency), 혹은 자기평가(self-assessment)에 의존한다. 그러나 규제·상용화로 인해 LLM 출력에 텍스트 워터마킹이 적용되면(비밀 키와 앞선 토큰으로 생성된 의사난수에 기반하여 토큰을 재가중치하거나 샘플링을 변경) 이러한 신호들이 왜곡될 수 있다. 특히 API 사용자는 물리적(원래) 토큰확률(p)을 보지 못하고 워터마크된 확률(q)만 받거나, 서비스 측에서 동일한 워터마크 키를 재사용해 반복 샘플을 생성할 수 있어(공유 키 설정) UQ 성능 저하가 발생할 수 있다는 문제를 다룬다.

## 핵심 기여

- 워터마킹이 UQ 성능에 미치는 영향을 체계적으로 실험·이론적으로 분석한 최초 연구를 제시한다.
- 토큰확률 기반(white-box), 샘플 기반(self-consistency) 및 자기평가(reflexive) 계열의 다양한 스코어러들이 워터마킹에 어떻게 영향을 받는지(워터마크가 적용된 확률 q를 사용할 때와 샘플들에 동일 키를 재사용할 때를 구분하여) 실험적으로 규명했다.
- 왜곡이 없는(distortion-free) 워터마크 하에서는 (i) unwatermarked 확률 p로 계산하거나 (ii) 샘플마다 새로운 키로 생성하면 UQ 스코어와 정답의 결합분포가 워터마크가 없는 경우와 같다는 이론적 보장을 제시하고 증명했다 (Proposition 1).
- API 사용자 환경에서 자기일관성(scoring)을 복구하기 위한 블랙박스 기법 'echoed-salt generation'을 제안하고(각 샘플 앞에 고유 무작위 문자열 삽입 후 제거), 이 기법이 각 샘플의 워터마크 시드(seed)를 서로 다르게 만들어 주는 성질을 이론(Prposition 2)과 실험으로 보였다.
- 다양한 워터마크 설계(KGW, DiPmark, SynthID, GumbelSoft), 다섯 개 공개모델 및 두 상용 API, 네 개 단문(짧은 답변) 데이터셋에서 광범위한 평가를 수행하여 구체적 수치(예: AUROC 변화)로 결과를 보고했다.

## 접근 방법

* (1) 워터마크 모델링: 각 워터마크 정책을 q_j = w(p_j, κ, t_{<j}) 형태로 기술하고 KGW, DiPmark, SynthID, GumbelSoft(및 Gumbel-max) 네 계열을 본문 수식으로 정식화했다.
* 일부 설계(DiPmark, SynthID, Gumbel-max)는 키 평균에서 분포보존(distortion-free) 속성을 가지며 KGW·GumbelSoft는 그렇지 않음을 정리함.(2) 이론적 분석: Proposition 1에서는 distortion-free 가정 및 서로 다른 윈도우의 시드 독립성 하에서 (i) unwatermarked 확률 p로 계산하거나 샘플마다 독립 키를 쓰면 UQ 스코어-정답의 결합분포가 워터마크 없는 경우와 거의 같음을 총변동(total variation) 거리로 보장하고, (ii) 고정 키+Gumbel-max에서는 q가 선택된 토큰에 확률1을 부여해 토큰확률 기반 스코어가 무의미해지고 고정키 샘플은 동일 응답을 반복한다고 지적한다.(3) Echoed-salt generation: API 사용자용 블랙박스 대책으로, 각 레퍼런스 샘플 앞에 서로 다른 무작위 'salt' 문자열 σ_i(본문 실험에서 6그룹×4문자 하이픈 연결)를 지시문으로 삽입하고, 모델이 salt를 그대로 반복(에코)한다고 가정해 salt를 제거한 뒤 샘플들로 자기일관성 스코어를 계산한다.
* Proposition 2는 salted 위치들의 시드가(특이한 충돌 이벤트를 제외하고) 새로운 키와 유사하게 독립 균등 분포를 갖는다고 증명한다.(4) 실험 설정: TriviaQA, NQ-Open, PopQA, GSM-Plus에서 각 1000 문항씩, 모델 Qwen3-8B, Gemma-4-12B, Llama-3.1-8B, Phi-4, Nemotron-Nano-9B 사용.
* 원응답은 온도 1로 생성.
* 각 원응답에 대해 레퍼런스 샘플 5개를 세 방식으로 수집: (i) 고정 키(fixed key), (ii) 샘플마다 신규 키(fresh keys), (iii) echoed salts(고정 키에 salt 삽입).
* 스코어 평가는 AUROC(데이터셋·모델·스킴별)로 수행하고, Gemini 3.5 Flash-Lite로 정답 판정(인간 검증 시행).
* 또한 GPT-6-luna와 Grok-4.20 상용 API에 대해 워터마크 온/오프 실험을 수행했다.

## 주요 결과

- 전체적 경향: 'full access' 환경(키와 원래 확률 p 접근 가능)에서는 모든 스코어러 AUROC가 워터마크가 없을 때와 거의 동일하게 유지되었다(토큰확률 기반 및 self-consistency 모두 거의 변하지 않음).
- API 접근 환경: 워터마크가 적용된 확률 q를 관찰하거나 동일 키를 재사용하면 성능 저하가 모델·스킴에 따라 달라졌다. KGW와 DiPmark은 대체로 작은 영향(대부분의 스코어러에서 AUROC 감소 ≤ 0.01). 반면 SynthID와 GumbelSoft는 큰 영향: 토큰확률 기반(single-generation) 스코어러의 평균 AUROC가 모델·데이터셋 평균에서 약 0.05–0.09 감소했고(본문 여러 표와 요약), 블랙박스(self-consistency) 스코어러는 고정키 샘플에서 평균 AUROC가 0.10–0.15 감소했다.
- 샘플 반복(동일 키)과 반복 빈도: 고정키 샘플들이 원응답을 반복하는 비율(identical samples)은 워터마크별로 크게 달랐다(워터마크 없음: 0.20–0.52 범위; KGW 0.20–0.51; DiPmark 0.25–0.58; SynthID 0.64–0.85; GumbelSoft 0.52–0.77). Gumbel-max(결정론적)는 0.98–0.99 반복율을 보였고, 이 경우 고정키 self-consistency 스코어러의 AUROC는 거의 0.5(무정보)로 떨어짐.
- P(True) (reflexive) 손실: API가 q만 제공하는 경우 P(True) 스코어는 DiPmark, SynthID, GumbelSoft 하에서 0.025–0.133 AUROC 손실을 보임. KGW에서는 P(True) 변화가 거의 0.001 이내로 작게 관찰됨.
- Echoed-salt 효과: echoed-salt 생성은 짧은 답형 태스크에서 고정키로 인한 self-consistency AUROC 손실을 거의 복구했다. 오픈 모델들 평균에서 echoed salts는 고정키 대비 AUROC를 0.106–0.148 올렸고, '표준 샘플링(워터마크 없음)'과 비교하여 모든 스킴에서 AUROC가 0.014 이내로 회복되었다(본문은 'within 0.014' 표기). 신규 키(fresh keys)와도 성능 유사(차이 −0.012~0.007). 상용 API(GPT-6-luna, Grok-4.20) 실험에서도 워터마크로 인한 self-consistency AUROC 하락(0.024–0.042)을 echoed salts가 복구함(Table 2, Table 17 등).

## 한계

- 저자가 명시한 한계: echoed salts는 모델이 salt를 정확히 에코(반복)해야 효과적이며 일부 모델(Llama-3.1-8B)은 과제·스킴에 따라 에코 비율이 낮아(최저 78%) 샘플 수가 줄어들 수 있다.
- salt를 삽입하면 reference 샘플은 p(·|x,σ_i)에서 표본화되므로 샘플 분포가 바뀌고, 워터마크가 없을 때에도 동일 원응답에 대해 AUROC 변화가 평균 0.008 이내였으나 특정 모델·태스크에서는 최대 0.152까지 차이가 발생(본문 보고)해 salt 지시문이 모든 모델·태스크에서 중립적이지 않다.
- 실험은 주로 단문(짧은 응답) 태스크에 집중했고 장문(장기 전기/바이오)에서는 echoed salts가 부분적 복구만 제공했음(공유되는 시드가 salt 이후 위치에도 남아 있어 완전 복구 불가).
- 모든 실험은 온도 1로 수행했으며 낮은 온도 등 다른 생성 파라미터가 효과 크기를 바꿀 수 있음. 또한 echoed salts는 consistency 계열에만 적용했으므로 P(True) 등 reflexive 손실 문제는 여전히 남아 있다(특히 q만 이용 가능 시).(저자가 밝힘)

## 개발자 관점

- 배포자(서비스 제공자) 관점: 가능한 경우 워터마크를 적용하더라도 (i) API에서 원래 확률 p를 노출하지 않거나(노출 시 q로 인한 왜곡 주의), (ii) 샘플링 시 요청별로 서로 다른 워터마크 키를 사용하면(또는 키를 새로 뽑으면) UQ 성능을 유지할 수 있다. 본문 이론(Proposition 1)이 distortion-free 설계에서 이를 보장한다.
- API 사용자(소비자) 관점: 토큰확률 기반 스코어를 q에 의존해 계산하면 SynthID·GumbelSoft 등에서 AUROC가 0.05–0.09 감소하므로 q만 주어지는 환경에서는 토큰확률 기반 스코어 사용을 주의해야 한다. 자기일관성(scoring)에는 echoed-salt generation이 블랙박스에서 실용적 해결책으로 유용하다.
- 구현 실무: 본문 구현은 salt를 '6 그룹 × 4 문자'의 하이픈 연결 형식(예: NF0V-9P05-KXHA-...)으로 사용했고, salt 토큰 길이는 토크나이저별로 15–28 토큰 범위였다. salt를 원문에 그대로 반복(에코)하도록 지시하고, 생성결과에서 선행 공백과 salt를 제거한 뒤 스코어링 해야 한다. 모델이 salt를 생략하면 해당 샘플을 재생성하거나 재시도해야 함(실험에서는 대부분 모델이 ≥98% 에코).
- 비용·지연 고려: salt는 샘플 길이를 증가시키므로 API 호출별 토큰 요금과 지연이 늘어남(본문 salt 길이·토크나이저 정보 근거). echoed-salt 방식은 레퍼런스 샘플을 추가로 생성하므로 self-consistency를 위해 샘플 수를 유지하려면 추가 비용이 발생한다.
- 안전·신뢰성: echoed-salt는 워터마크 키·정책을 변경하지 않고도 API 사용자 차원에서 적용 가능한 블랙박스 방법이나, salt 자체가 스코어 통계에 영향을 줄 수 있으므로(특히 일부 모델에서 AUROC 변화가 큼) 모델별·태스크별로 검증(컴플라이언스 비율, AUROC 변화)을 선행해야 한다.

**근거 범위:** 이 분석은 제공된 논문 PDF 본문(제목·초록·본문·표·결과·토의·한계·부록 참조 지시)을 근거로 작성함. 본문에서 언급된 수치(예: AUROC 변화, 동일 응답 비율, 모델·데이터셋·샘플링 설정)는 PDF 표와 본문 단락에 명시된 값만 사용했으며, 일부 부록의 세부 항목은 본문에서 요약·참조된 부분을 기준으로 기술함. 제공된 PDF 외부의 비공개 설정(상용 API의 내부 키 정책 등)은 본문에 명시되지 않아 언급을 회피했음을 밝힌다.
