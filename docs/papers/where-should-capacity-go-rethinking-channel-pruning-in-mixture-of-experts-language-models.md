# Where Should Capacity Go? Rethinking Channel Pruning in Mixture-of-Experts Language Models

- **게시일:** 2026-12-30
- **arXiv:** [2612.46404v1](http://arxiv.org/abs/2612.46404v1) · [PDF](https://arxiv.org/pdf/2612.46404v1)
- **저자:** Xinpei Gao
- **분야:** cs.LG, cs.AI
- **선정 점수:** 4.98
- **선정 이유:** 최근성 1.1, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.5, 개발자 관심 0.7, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.4

[← 2026-12-30 목록으로 돌아가기](../daily/2026-12-30.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Capacity allocation at 50% pruning. (a)](../assets/papers/where-should-capacity-go-rethinking-channel-pruning-in-mixture-of-experts-language-models/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: Capacity allocation at 50% pruning. (a)*

![Figure 2: Overview of HARP. Weight concentration determines layer and expert priorities (left). HCA assigns](../assets/papers/where-should-capacity-go-rethinking-channel-pruning-in-mixture-of-experts-language-models/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2: Overview of HARP. Weight concentration determines layer and expert priorities (left). HCA assigns*

![Figure 3: Expert priority interventions. (a) Held-out](../assets/papers/where-should-capacity-go-rethinking-channel-pruning-in-mixture-of-experts-language-models/figure-3.jpg)

*Figure · 원문 PDF 7쪽 · Figure 3: Expert priority interventions. (a) Held-out*

<!-- paper-visuals:end -->

## 한 문장 요약

HARP는 MoE 언어 모델의 전문가 내부 채널을 가지치기할 때 성능 보존과 효율적인 추론을 위해 가중치 집중도로 전문가별 용량을 계층적으로 배분하고 채널 선택을 별도로 수행한다.

## 해결하려는 문제

라우터와 모든 전문가를 유지하면서 전문가 내부 채널을 줄일 때, 정확히 정해진 전역 가지치기 예산을 계층과 전문가에 어떻게 배분할지가 연구 질문이다. 균등 폭은 전문가의 차이를 무시하고, 보정 데이터의 라우팅 빈도나 활성화에 기반한 배분은 해당 데이터의 도메인에 편향될 수 있다. 또한 임의의 전문가별 폭은 GPU 커널을 파편화해 속도 향상을 제한한다.

## 핵심 기여

- 보정 데이터 없이 사전학습 가중치의 집중도를 이용해 계층과 전문가에 용량을 배분하고, 정확한 전역 예산을 충족하는 3단계 폭 할당기 HCA를 제안한다.
- 용량 배분과 채널 선택을 분리해 Channel-SP, WandaStd, ENP 등 서로 다른 채널 점수 산정 방식과 결합한다.
- 전문가 그룹 개입, 우선순위 역전, 라우팅 빈도 비교를 통해 텍스트 KL 발산이 낮아도 수학·코드 성능 손실이 클 수 있음을 분석한다.
- 보정 기반 점수의 코퍼스 민감도를 줄이는 선택적 SP 순위 앵커링과 실제 폭을 사용하는 grouped GEMM 추론 방식을 제시한다.

## 접근 방법

* 대상은 SwiGLU 기반 MoE의 라우팅 전문가이며, 어텐션·라우터·공유 전문가·밀집 FFN은 변경하지 않는다.
* 전문가의 gate·up 행과 down 열로 묶인 채널을 함께 제거한다.
* HCA는 가중치 벡터의 집중도 SP=N\|\|Θ\|\|²₂/\|\|Θ\|\|²₁을 계층과 전문가 단위로 계산한다.
* 기본 설정에서 Layer-SP의 제곱에 비례해 계층별 목표 예산을 정하고, 각 계층에서 Expert-SP 순서로 균등 폭 K0 주변의 세 폭 K0−128, K0, K0+128을 배정한다.
* 정수 폭과 하드웨어 정렬 제약을 적용한 뒤 남은 예산을 보정해 전역 채널 수를 정확히 맞춘다.
* 정렬 단위는 대체로 64이며 DeepSeek의 25% 가지치기에서는 32다.
* 이후 각 전문가에서 선택한 점수 기준의 상위 K개 채널을 남긴다.
* 기본 Channel-SP는 채널에 결합된 세 투영의 가중치 집중도를 사용하므로 전체 절차를 보정 데이터나 재학습 없이 CPU에서 수행할 수 있다.
* 선택적 앵커링은 Channel-SP와 보정 기반 점수의 정규화된 순위를 더하며, 보정 토큰이 없는 전문가는 Channel-SP로 대체한다.
* 추론 시 가중치를 실제 폭으로 잘라 패딩 없이 저장하고 packed-ragged grouped GEMM을 사용한다.

## 주요 결과

- Qwen3-30B-A3B, Qwen3.6-35B-A3B, DeepSeek-V2-Lite-Chat에서 라우팅 전문가 파라미터의 25% 또는 50%를 일회성으로 가지치기했다. 8개 영어 벤치마크의 총 31,382개 예제를 사용했으며, MRP는 각 과제의 원본 대비 성능 비율을 평균한 값이다.
- 50% 가지치기에서 Channel-SP와 HCA를 결합한 HARP의 MRP는 균등 폭 대비 Qwen3에서 58.96%→68.68%, Qwen3.6에서 73.88%→85.50%였다. 차이는 각각 9.72%p와 11.62%p이며 두 비교 모두 p<0.001이었다. 두 Qwen 모델의 세 점수 방식 전체에서는 HCA의 개선폭이 9.2~15.9%p였다.
- 같은 50% 설정의 DeepSeek에서는 Channel-SP 기준 MRP가 균등 폭 37.23%, HARP 37.60%로 차이가 0.36%p에 그쳤고 통계적으로 유의하지 않았다. 95% 신뢰구간은 −1.05~1.75%p였다.
- 계층별 예산과 폭 분포를 고정한 Qwen3.6 비교에서 WikiText-2 라우팅 빈도 배분은 HARP보다 WikiText-2 KL이 낮았다(0.413 대 0.623). 그러나 수학·코드 4개 과제의 평균 정확도는 40.97% 대 74.91%로 HARP가 33.94%p 높았다. Qwen3의 차이는 26.10%p였다.
- 보정 기반 WandaStd와 ENP에 SP 순위 앵커링을 추가하자 48개 보정 설정 중 46개에서 MRP가 개선됐다. DeepSeek의 25% 가지치기와 WandaStd 설정에서는 코퍼스 간 MRP 범위가 균등 배분의 49.9%p에서 HCA와 앵커링 적용 후 6.8%p로 줄었다. 네 보정 코퍼스는 WikiText-2, C4, MetaMath, CodeAlpaca였다. 반면 Qwen3.6의 50% 가지치기에서 보정 없는 HARP는 평균 MRP 85.5%로 앵커링한 두 점수 방식보다 높았다. 따라서 보정 점수 결합이 항상 최선은 아니었다고 볼 수 있다. 이와 함께 HARP와 Routing-Freq의 지식·상식 4개 과제 평균 정확도 차이는 두 Qwen 모델 모두 1%p 미만이었다. 선택적 SP 순위 앵커링은 48개 보정 설정 중 46개에서 MRP를 높였으며, DeepSeek의 25% 가지치기와 WandaStd 설정에서는 코퍼스 간 MRP 범위를 균등 배분의 49.9%p에서 HCA와 앵커링 적용 후 6.8%p로 줄였다. 평가 코퍼스는 WikiText-2, C4, MetaMath, CodeAlpaca였다. 50% 가지치기에서 네 코퍼스 평균 MRP는 Qwen3.6과 DeepSeek 모두 보정 없는 HARP가 앵커링된 두 점수 방식을 앞섰다. 즉, 앵커링은 보정 데이터 민감도를 줄이는 선택지이지 항상 최선의 점수를 보장하지는 않았다. 앵커링이 개선하지 못한 나머지 두 설정은 모두 WandaStd였다. 50% 가지치기에서 Qwen3와 Qwen3.6에 대한 세 점수 방식의 HCA 개선폭은 9.2~15.9%p였다. 이 범위는 보정 없는 Channel-SP와 보정 코퍼스 평균을 낸 WandaStd 및 ENP의 균등 배분 대비 결과를 함께 요약한다. 두 Qwen 모델의 Channel-SP 비교는 모두 p<0.001이었다. 전문가 폭 배정을 무작위로 바꾸는 실험에서 Qwen3.6 HARP의 MRP는 85.50%, 세 무작위 배정의 평균은 68.45%였다. 전문가 우선순위를 역전하면 MRP는 43.80%였다. 이 실험은 계층별 예산과 폭 분포를 고정했다. 3단계 폭은 평가한 세 모델 모두에서 5단계 폭보다 높은 MRP를 보였으나, DeepSeek의 차이 0.81%p는 95% 신뢰구간 −0.64~2.26%p로 불확실했다. Qwen3와 Qwen3.6의 차이는 각각 1.64%p와 2.54%p였다. HARP의 보정 없는 기본 설정은 CPU에서 수행할 수 있지만 실제 추론 효율은 GPU 백엔드에 의존한다. 단일 H20에서 Qwen 모델의 50% 가지치기는 원본 대비 모델 로딩 GPU 메모리를 26.94~29.96 GiB 줄였으며, 배치 1~16에서 TTFT를 1.13~1.26배, 종단 간 지연을 1.02~1.21배 개선했다. 측정은 입력 2,048토큰과 출력 128토큰으로 고정하고 워밍업 20회 후 30회 실행의 중앙값을 사용했다. 균등 폭 가지치기는 HARP보다 더 빠른 TTFT를 보였지만 두 Qwen 모델에서 MRP가 9.7~11.6%p 낮았다. Qwen3의 경우 전체 전문가 제거 기준인 AIMER의 50% 가지치기 MRP는 71.8%로 HARP의 68.7%보다 높아, HARP가 모든 모델에서 모든 기준을 앞서는 것은 아니었다. 실험에서는 원본 대비 성능 비율의 과제별 평균인 MRP를 사용하므로 단순 정확도 평균과 혼동하지 않아야 한다. 주요 비교의 신뢰구간은 과제별 계층화된 10,000회 대응 부트스트랩으로 계산했다.

## 한계

- 저자 명시: 평가 모델은 두 계열의 세 가지 세분화된 SwiGLU MoE에 한정되며, 활성 파라미터가 수백억 개인 모델이나 다른 활성화 함수에는 검증되지 않았다.
- 저자 명시: 지연 시간은 NVIDIA H20 한 종류와 입력 2,048·출력 128토큰의 고정 워크로드에서 측정했다. 양자화나 복구 미세조정과의 결합도 평가하지 않았다.
- 저자 명시: 벤치마크는 영어 중심이며 다국어와 긴 문맥 생성은 미평가다. TENP 등 일부 최신 기준은 공식 이기종 할당 코드 대신 공개 설명을 바탕으로 재현했다.
- 실험상 제약: DeepSeek에서는 계층별 SP 변동이 작아 예산이 거의 균등하게 배분됐고, 50% 가지치기에서 HARP의 균등 배분 대비 개선은 유의하지 않았다. Qwen3에서는 AIMER의 MRP가 HARP보다 3.1%p 높았다. 따라서 모델이나 기준 방법에 관계없이 우월하다고 일반화할 수 없다. 각 설정은 한 번 실행됐고, 보고된 대응 부트스트랩 신뢰구간은 주로 평가 예제의 표본 불확실성을 반영한다.

## 개발자 관점

- 재현 시 가지치기 비율의 분모를 전체 모델이 아닌 라우팅 전문가의 투영 가중치로 맞추고, 전역 채널 합계와 정렬 단위를 체크포인트 내보내기 전에 검증해야 한다.
- 전문가 채널을 제거할 때 gate·up의 같은 행과 down의 대응 열을 함께 잘라야 한다. 폭 할당과 채널 점수를 분리하면 같은 할당을 유지한 채 점수 방식만 교체할 수 있다.
- 도메인이 불확실하면 보정 없는 HARP를 기준선으로 삼고, 보정 점수를 쓸 경우 여러 코퍼스와 SP 앵커링을 비교하는 것이 유용하다. 텍스트 KL만 보지 말고 실제 수학·코드 등 목표 작업을 별도로 평가해야 한다.
- 속도와 메모리 절감은 마스크만 적용해서는 논문의 조건을 재현할 수 없다. 실제 가중치 슬라이싱과 이기종 폭을 처리하는 grouped GEMM이 필요하며, 자체 GPU와 배치·토큰 길이에서 균등 폭 대비 정확도와 지연을 함께 측정해야 한다.
- 안전성 측면에서 가지치기 후 성능 유지가 유해 출력, 편향 또는 안전 지침 준수를 보장하지는 않는다. 논문은 이를 측정하지 않았으므로 배포 전 별도 안전성 회귀 평가가 필요하다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출 텍스트는 본문과 부록을 포함한 1~17쪽을 다루며, 결과는 저자 보고 수치다. 원본 PDF의 시각 요소와 실제 코드·체크포인트 실행 결과는 별도로 검증하지 않았다.
