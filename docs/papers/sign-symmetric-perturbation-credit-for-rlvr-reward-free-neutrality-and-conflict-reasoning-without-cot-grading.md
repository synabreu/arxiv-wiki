# Sign-Symmetric Perturbation Credit for RLVR: Reward-Free Neutrality and Conflict Reasoning Without CoT Grading

- **게시일:** 2027-01-02
- **arXiv:** [2612.51113v1](http://arxiv.org/abs/2612.51113v1) · [PDF](https://arxiv.org/pdf/2612.51113v1)
- **저자:** Ziyang Xu, Haitian Zhong, Hao Zhou, Hao Qin, Chenhan Jin, Shengze Xu, Tieyong Zeng
- **분야:** cs.LG, cs.AI, cs.CL
- **선정 점수:** 4.64
- **선정 이유:** 최근성 0.7, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.1, 개발자 관심 0.0, 학술 신호 0.6, 오픈 웨이트·주요 연구조직 신호 1.2

[← 2027-01-02 목록으로 돌아가기](../daily/2027-01-02.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Overview of Premise-Lift vs. uniform RLVR. Left: GRPO/Dr.GRPO smear one scalar advantage across](../assets/papers/sign-symmetric-perturbation-credit-for-rlvr-reward-free-neutrality-and-conflict-reasoning-without-cot-grading/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Overview of Premise-Lift vs. uniform RLVR. Left: GRPO/Dr.GRPO smear one scalar advantage across*

![Figure 2: Stability and active-group reference curve.](../assets/papers/sign-symmetric-perturbation-credit-for-rlvr-reward-free-neutrality-and-conflict-reasoning-without-cot-grading/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2: Stability and active-group reference curve.*

![Figure 3: Two-family Theorem 1 verification and Qwen3-8B controls.](../assets/papers/sign-symmetric-perturbation-credit-for-rlvr-reward-free-neutrality-and-conflict-reasoning-without-cot-grading/figure-3.jpg)

*Figure · 원문 PDF 7쪽 · Figure 3: Two-family Theorem 1 verification and Qwen3-8B controls.*

<!-- paper-visuals:end -->

## 한 문장 요약

이 논문은 전제가 바뀐 문제에서 RLVR의 일률적 토큰 보상 할당을 개선하기 위해, 고정 참조 모델의 프롬프트 변형 민감도로 부호 대칭 가중치를 만드는 Premise-Lift를 제안한다.

## 해결하려는 문제

GRPO와 Dr.GRPO는 최종 답의 정오에서 얻은 하나의 어드밴티지를 모든 생성 토큰에 동일하게 적용한다. 이 방식은 변경된 전제에 의존하는 추론과 일반적인 문구를 구분하지 못하며, 실패 응답의 모든 토큰을 벌점할 때 엔트로피와 KL이 급증할 수 있다. 추론 과정(CoT)을 별도로 채점하면 이런 문제를 완화할 여지가 있지만, 채점에 맞춘 추론 은폐 위험이 있다. 저자들은 무작위 보상에서 불필요한 갱신 편향을 막는 조건과 CoT 채점 없이 전제 민감 토큰에 보상을 집중하는 방법을 연구한다.

## 핵심 기여

- 결과와 독립인 보상 및 그룹 내 교환가능성 등의 조건에서, 어드밴티지의 조건부 중립성에 양·음 부호별 가중치 대칭이 필요충분함을 보인다. 온폴리시 정책 경사 중립성과 오프폴리시 PPO 클리핑의 예외도 제시한다.
- 고정 참조 모델의 원본·변형 프롬프트 간 토큰 로그확률 차이로 평균 1의 부호 대칭 가중치를 만드는 Premise-Lift를 제안한다.
- 최종 답만 검사하는 결정적 검증기와 전제가 변경된 산술·논리 문제, 지시 이행 평가로 구성된 고정 벤치마크를 마련한다.
- 4개 모델에서 총 44회 실행하고 무작위 보상, 의미 보존 편집, 비대칭 가중치와 드리프팅 참조 모델 등을 대조군으로 평가한다.
- 실패 응답의 음의 업데이트에 따른 엔트로피 증가를 이상화된 국소 모델로 분석하고, 중립 토큰의 가중치 감소가 안정화에 기여할 조건을 제시한다.

## 접근 방법

* 기본 모델은 동결하고 모든 선형 투영에 FP32 LoRA를 학습한다.
* 각 원본 프롬프트에서 응답 8개를 생성하고 최종 답의 정오만으로 그룹 어드밴티지를 계산한다.
* 어댑터를 끈 고정 참조 모델로 동일 응답을 원본과 정답 라벨이 없는 변형 프롬프트에 조건부로 평가해 토큰별 로그확률 차이 Δ를 구한다.
* log(1+\|Δ\|)를 클리핑하고 바닥값과 혼합한 뒤 응답별 평균이 1이 되도록 정규화해 양·음 어드밴티지에 같은 가중치를 적용한다.
* 이 가중 어드밴티지를 GRPO 또는 Dr.GRPO의 클리핑 목적함수와 k2 KL 항에 사용한다.
* 변형 프롬프트에는 추가 롤아웃이나 역전파가 없으며 교사 강제 순전파가 추가된다.
* 추론 때는 일반적인 생성 절차를 사용한다.
* 정리의 정확한 영 기대 경사는 보상 독립성, 그룹 내 교환가능성, 정확한 온폴리시 평가와 최적화기 적용 전 정책 경사에 한정되며 KL 항이나 다중 에포크 오프폴리시 업데이트 전체의 중립성을 보장하지 않는다.

## 주요 결과

- 실험은 학습 960개와 보류 평가 1,570개 문항을 사용한다. 4개 4B~8B 모델에서 학습 100스텝, 스텝당 프롬프트 16개와 응답 8개, 평가 문항당 응답 8개를 사용했다.
- Qwen3-8B에서 Premise-Lift의 Dr.GRPO 대비 3개 시드 평균 향상은 K&K-Conflict Pass@1에서 6.4±2.5%p, 복합 충돌 점수에서 3.2±1.1%p다. 표의 2027 시드 K&K-Conflict 값은 각각 57.1%와 47.8%다.
- Qwen3-4B의 단일 시드에서 K&K-Conflict Pass@1은 Premise-Lift 41.9%, Dr.GRPO 28.6%이며, 저자는 반올림 전 수치 기준 13.4%p 향상을 보고한다. 복합 점수는 GRPO 62.6% 대비 63.2%로 차이가 작고 유의하지 않다.
- Qwen3-8B의 의미 보존 편집 대조군도 K&K-Conflict에서 55.2%로 Dr.GRPO의 47.8%보다 7.4%p 높다. 의미를 바꾸는 전제 편집의 추가 복합 점수 이득은 단일 시드에서 1.5%p이고 p=0.068이다.
- Llama-3.1-8B의 안정 학습률 설정에서 복합 점수는 3개 시드 평균 40.4±0.6%로 Dr.GRPO의 39.9±1.1%보다 소폭 높다. Qwen2.5-7B에서는 각각 45.2%, 44.9%로 차이가 작다. 이 Qwen2.5 수치는 단일 시드다. 본문은 반올림 전 차이로 0.2%p를 보고한다. 반면 Qwen3-8B의 비대칭 변형은 단일 시드 K&K-Conflict에서 81.8%를 기록하지만 보상 무관 중립성을 만족하지 않는다. Llama의 높은 학습률에서는 대칭 Premise-Lift도 60스텝에 중단됐다. 무작위 보상 실험에서 비대칭 가중치의 최종 KL은 대칭 방식보다 Qwen3-8B에서 약 150배, Llama에서 약 158배였다.

## 한계

- 저자 명시: 학습 시 국소 변형 프롬프트가 필요하다. 의미를 바꾸는 변형의 추가 효과는 작고 단일 시드이므로 다중 시드와 다른 도메인에서 검증이 필요하다.
- 저자 명시: 변형 입력에 대한 추가 순전파 비용이 있으며, 70B 이상 모델, 전체 파라미터 학습, 100스텝보다 긴 학습은 평가하지 않았다.
- 저자 명시: CoT 언급률과 부하 기여도는 추론 충실성의 대리지표일 뿐 은폐나 스테가노그래피가 없다는 보장은 아니다. 다중 에포크 PPO에서는 클리핑으로 정확한 중립성이 깨질 수 있다.
- 본문에서 확인되는 제약: 엔트로피 감소의 이론적 조건은 이상화된 국소 업데이트에 의존하며 관련 토큰별 공분산은 직접 측정하지 않았다. 높은 학습률에서의 안정성도 보장하지 못했다. 한계적으로 성공 표본이 없는 문제에서는 활성 그룹이 생기지 않아 학습 신호가 부족하다. 복합 점수의 문항 부트스트랩 유의성은 학습 시드 간 변동을 대체하지 못하며, 일부 주요 대조군과 Qwen3-4B·Qwen2.5 결과는 단일 시드다.

## 개발자 관점

- 재현 시 그룹 크기 8, 100스텝, 최대 생성 길이 1,536, 단일 PPO 에포크, LoRA r=32와 α=64, 가중치 바닥 혼합 α=0.4와 클립 상한 2.5를 먼저 맞춘다. 무작위 보상과 의미 보존 편집 대조군도 함께 실행한다.
- 구현에서 고정 참조 모델의 원본 로그확률을 KL 계산과 공유하고, 변형 프롬프트는 어댑터를 끈 상태에서 기울기 없이 평가한다. 동일 가중치를 양·음 어드밴티지에 적용하고 유효 토큰 기준으로 응답별 평균을 1로 정규화한다.
- 안정성 평가에서는 KL, 엔트로피, 잘림률과 답변 길이를 함께 관찰한다. 논문은 Llama에서 학습률을 10^-5에서 3×10^-6으로 낮추고 KL 계수를 0.04에서 0.08로 높여 안정성을 회복했다.
- 비용 산정에는 추가 추론 패스가 아니라 학습 중 추가 순전파를 반영한다. 단일 B200의 전체 학습·평가 시간은 Qwen3-8B에서 Dr.GRPO 291.2분, Premise-Lift 310.5분이었고 Llama에서는 각각 226.4분, 243.3분이었다.
- 배포 시 전제 준수가 외부 문서의 악성 지시 준수로 이어지지 않도록 신뢰할 수 있는 작업 전제와 비신뢰 입력을 구분하고 지시 계층을 적용한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 20쪽 추출 텍스트의 본문, 표, 부록을 근거로 했으며 원본 PDF의 시각적 서식이나 실험 코드·로그는 독립 확인하지 않았다. 표의 일부 복합 점수는 다중 시드 평균이고 개별 분할 점수는 2027 시드이므로 직접 차감해 해석하지 않았다.
