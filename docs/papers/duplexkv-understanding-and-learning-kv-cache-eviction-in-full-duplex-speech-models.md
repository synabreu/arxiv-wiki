# DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models

- **게시일:** 2026-12-20
- **arXiv:** [2612.29415v1](http://arxiv.org/abs/2612.29415v1) · [PDF](https://arxiv.org/pdf/2612.29415v1)
- **저자:** Jungwon Choi, Saehoon Kim, Byungseok Roh, Juho Lee
- **분야:** cs.CL, cs.LG, cs.SD
- **선정 점수:** 4.49
- **선정 이유:** 최근성 0.5, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 3.0, 개발자 관심 0.7, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-20 목록으로 돌아가기](../daily/2026-12-20.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Overview of DuplexKV and JET. At inference, each KV head keeps the M tokens with](../assets/papers/duplexkv-understanding-and-learning-kv-cache-eviction-in-full-duplex-speech-models/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Overview of DuplexKV and JET. At inference, each KV head keeps the M tokens with*

![Figure 2: Effect of removing each token type](../assets/papers/duplexkv-understanding-and-learning-kv-cache-eviction-in-full-duplex-speech-models/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2: Effect of removing each token type*

![Figure 3: Comparison with eviction policies](../assets/papers/duplexkv-understanding-and-learning-kv-cache-eviction-in-full-duplex-speech-models/figure-3.jpg)

*Figure · 원문 PDF 9쪽 · Figure 3: Comparison with eviction policies*

<!-- paper-visuals:end -->

## 한 문장 요약

DuplexKV는 전이중 음성 대화에서 시간에 따라 증가하는 KV 캐시를 제한하기 위해 보존 게이트를 학습하고, 실제 생성 답변에 대한 LLM 판정으로 게이트를 추가 조정하는 방법이다.

## 해결하려는 문제

전이중 모델은 사용자가 말하지 않는 동안에도 양측 오디오 프레임을 캐시에 기록하므로 세션 길이와 동시 사용자 수에 따라 메모리 비용이 증가한다. 최근 토큰만 남기는 방법은 오래된 중요 정보를 놓칠 수 있고, 누적 어텐션은 오래된 토큰이 더 많은 질의를 받는 편향이 있다. 또한 토큰의 가치가 내용, 화자 스트림, 턴 제어 기능에 따라 달라지므로 텍스트 모델용 제거 기준만으로는 충분하지 않을 수 있다. 저자들은 제한된 예산에서 무엇을 보존해야 하는지, 그리고 고정된 답변에 대한 다음 토큰 손실이 실제 생성 답변의 실패를 포착하는지를 연구한다. (3~4쪽)

## 핵심 기여

- 서로 다른 음성 생성 구조를 가진 두 백본에서 캐시의 토큰 유형별 구성과 제거 비용을 분석하고, 턴 제어 토큰과 화자별 오디오의 중요성을 확인했다.
- 고정 예산에서 백본과 공동 학습하는 경량 L0-Gate와 어텐션·최신성 순위 결합을 이용한 DuplexKV 제거 정책을 제안했다.
- 실제 생성 답변에 대한 LLM 판정을 이용해 제거 경계의 토큰 보존 점수를 조정하는 Judged Eviction Tuning(JET)을 제안했다.
- 사용자 끼어들기와 장시간 대화에서 기존 제거 정책, 응답 품질, 턴 획득률 및 실시간 비용을 비교했다.

## 접근 방법

* L0-Gate는 토큰의 마지막 계층 표현을 RMSNorm과 단일 선형 투영에 통과시켜 보존 로짓을 만든다.
* 게이트는 계층과 KV 헤드 사이에서 공유되며 추가 파라미터는 1만 개 미만이다.
* 학습 시 게이트 점수의 top-M으로 예산 마스크를 구성하고, 제거된 토큰이 다시 캐시에 들어오지 못하게 하며, straight-through 추정기로 게이트에 기울기를 전달한다.
* 전체 캐시를 사용하는 무기울기 첫 번째 패스로 점수를 구하고, 마스크를 적용한 두 번째 패스에서 다음 토큰 손실과 L0 정규화를 계산해 백본과 게이트를 공동 학습한다.
* L0 항 자체가 보존 개수를 정하는 것은 아니다.
* 추론에서는 각 KV 헤드별로 게이트 점수, 누적 어텐션, 최신성의 백분위 순위를 가중 합산하고 현재 단계 토큰을 포함해 최대 M개를 남긴다.
* 시스템 프리픽스는 M에 포함하지 않고 항상 보존한다.
* JET는 일부 헤드만 보존한 사용자 오디오·에이전트 텍스트를 단어 단위로 묶어 생성 답변과 함께 LLM에 제시한다.
* 판정된 보존·제거 라벨을 한 번 수집한 뒤 백본을 고정하고 클래스 균형 교차 엔트로피를 기존 목적함수에 더해 게이트를 조정한다.
* (5~7쪽)

## 주요 결과

- 토큰 제거 분석에서 MiniCPM-o 4.5의 턴 제어 토큰은 세션 캐시의 6.5%였지만 이를 모두 제거하면 판정 점수가 4.03점 하락했다. Raon-SpeechChat에서는 4.0%인 턴 상태 토큰을 제거할 때 턴 획득률이 0.935에서 0.050으로 떨어졌다. (4쪽)
- Behavior-SD에서 M=64로 공동 학습하고, 200개 에피소드의 Full-Duplex-Bench v1.0 사용자 끼어들기 과제에서 평가했다. M은 KV 헤드당 토큰 예산이고, 판정 점수는 턴을 획득한 에피소드의 답변만 평균낸다. (8쪽)
- M=32에서 DuplexKV+JET의 판정 점수와 턴 획득률은 MiniCPM-o 4.5에서 4.46과 1.00, Raon-SpeechChat에서 3.90과 0.98이었다. 비교 정책 중 AudioKV는 MiniCPM-o에서 4.28과 0.96, R-KV는 Raon-SpeechChat에서 3.78과 0.59였다. (표 1)
- M=64에서 DuplexKV+JET는 MiniCPM-o에서 4.44와 1.00, Raon-SpeechChat에서 4.27과 0.99를 기록했다. JET가 없는 DuplexKV의 해당 점수는 각각 4.39와 4.07이었다. (표 1)
- 최대 24분의 otoSpeech 장시간 평가에서 MiniCPM-o의 M=64 DuplexKV 점수는 시간 구간별 3.79~3.89였고, 최고 비교 정책은 3.78에서 3.00으로 낮아졌다. JET 적용 점수는 세 시간 구간에서 4.19~4.48이었다. (9쪽, 그림 4)

## 한계

- 저자 명시: JET의 판정 신호를 맞장구와 턴 전환의 타이밍으로 확장하는 것은 향후 과제다. 캐시 제거는 모델이 기억하는 대화 내용을 바꾸므로 실제 배포 데이터에서 별도 평가가 필요하다. (10쪽)
- 실험 범위: 주요 끼어들기 학습·평가 데이터는 TTS로 합성됐으며, 장시간 응답 품질 비교는 전체 캐시에서도 Raon-SpeechChat의 장시간 턴 획득이 저조해 MiniCPM-o에 한정됐다. (9~10쪽)
- 실험 범위: 주요 판정 점수는 답변한 에피소드만 대상으로 하므로 턴 획득률과 함께 해석해야 한다. 일부 비교 정책은 평가된 답변 수가 적다. (표 1)
- 방법상 제약: 학습 게이트는 전체 캐시 표현을 읽지만 추론에서는 제거된 캐시의 표현을 읽는다. 저자들의 50개 에피소드 분석에서 두 보존 집합의 Jaccard 지수는 0.664~0.865로, 완전히 일치하지 않았다. (6쪽, 36~37쪽)

## 개발자 관점

- 재현 시 백본별 토큰 기록 방식과 헤드별 예산을 구현하고, 시스템 프리픽스는 예산 밖에서 보존하며 현재 단계 토큰은 예산에 포함해야 한다. 코드 주소는 https://github.com/jungwon-choi/DuplexKV 이다.
- 단순히 공개 백본에 게이트만 붙이는 방식이 아니다. 제안된 성능은 백본과 게이트의 공동 학습 및 선택적인 JET 조정을 포함한다. JET 판정은 백본별 Behavior-SD 대화 1,000개에서 수집했다.
- 운영 모니터링에서는 답변 품질과 턴 획득률을 함께 측정해야 한다. 턴을 획득해도 엉뚱한 질문에 답하거나 단편적인 답변을 생성할 수 있다.
- H200에서 백본당 20분 세션 5개를 측정했을 때 M=64의 제한 캐시들은 1분 대비 20분 VRAM 증가가 최대 0.042GB였다. 전체 캐시는 Raon-SpeechChat에서 10.3GB, MiniCPM-o에서 3.5GB 증가했다. 이는 해당 하드웨어와 구현에서의 측정치다. (9~10쪽)
- 배포 전 실제 도메인의 장시간 기억, 무음 처리와 턴 전환을 검증하고 라이선스를 확인해야 한다. 논문은 Raon-SpeechChat을 CC BY-NC 4.0으로 명시한다. (10쪽)

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출문에는 본문 1~10쪽과 일부 부록이 포함되지만, 중복과 잘린 부분이 있어 본문이 참조하는 모든 부록의 세부 설정을 독립적으로 확인하지 못했다. 수치는 확인 가능한 표와 본문을 따랐으며, 논문의 출판 상태와 코드 저장소는 별도로 검증하지 않았다.
