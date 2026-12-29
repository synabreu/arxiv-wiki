# Do News-Derived Sentiment Signals Improve Bitcoin Price Forecasting? Evidence from Large Language Models

- **게시일:** 2026-12-29
- **arXiv:** [2612.42882v1](http://arxiv.org/abs/2612.42882v1) · [PDF](https://arxiv.org/pdf/2612.42882v1)
- **저자:** Maryam Fakhari, Mehran Safayani
- **분야:** cs.LG, cs.AI, cs.CE
- **선정 점수:** 6.18
- **선정 이유:** 최근성 0.4, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.3, 개발자 관심 0.2, 학술 신호 0.7, 오픈 웨이트·주요 연구조직 신호 2.5

[← 2026-12-29 목록으로 돌아가기](../daily/2026-12-29.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Example prompt for structured news-impact extraction.](../assets/papers/do-news-derived-sentiment-signals-improve-bitcoin-price-forecasting-evidence-from-large-language-models/figure-1.jpg)

*Figure · 원문 PDF 6쪽 · Figure 1: Example prompt for structured news-impact extraction.*

![Figure 2: Minute-level Bitcoin price movements from 1-2 June 2024 with annotated news events.](../assets/papers/do-news-derived-sentiment-signals-improve-bitcoin-price-forecasting-evidence-from-large-language-models/figure-2.jpg)

*Figure · 원문 PDF 12쪽 · Figure 2: Minute-level Bitcoin price movements from 1-2 June 2024 with annotated news events.*

![Figure 3: Hourly Bitcoin price movements from 1-20 June 2024 with annotated news events.](../assets/papers/do-news-derived-sentiment-signals-improve-bitcoin-price-forecasting-evidence-from-large-language-models/figure-3.jpg)

*Figure · 원문 PDF 13쪽 · Figure 3: Hourly Bitcoin price movements from 1-20 June 2024 with annotated news events.*

<!-- paper-visuals:end -->

## 한 문장 요약

이 논문은 두 LLM으로 암호화폐 뉴스 제목에서 구조화된 감성을 추출하고 가격 방향 분류 및 Chronos 예측 보정에 적용해 단기 비트코인 예측에 대한 뉴스 신호의 기여를 평가한다.

## 해결하려는 문제

기존 암호화폐 예측 연구는 주로 소셜미디어 감성에 의존하며, 감성을 제외한 기준 모델과의 비교, 우연을 보정한 분류 평가, 예측 개선의 통계적 검정이 부족하다. 이 연구는 뉴스에서 추출한 감성이 과거 가격 정보에 더해 독립적인 예측 가치를 제공하는지, 그 가치가 예측 기간·LLM·뉴스 출처에 따라 달라지는지 묻는다.

## 핵심 기여

- 암호화폐 예측 문헌을 검토해 뉴스 감성의 활용 부족, 감성 제외 기준선의 부재, 데이터와 코드 공개 부족을 정리했다.
- DeepSeek-R1과 4비트 양자화 LLaMA 3 8B Instruct로 뉴스의 방향, 영향 기간, 강도 등을 추출하고 두 모델의 일치도를 평가했다.
- 1~24시간 방향 분류에서 모델, 예측 기간, 영향 기간과 강도별 필터링의 효과를 비교했다.
- 50개가 넘는 뉴스 출처별 예측 성능을 평가하고 Chronos에 뉴스 기반 보정을 적용한 뒤 Diebold–Mariano 검정으로 기준선과 비교했다.
- 2020~2025년 뉴스 코퍼스, LLM 감성 주석 데이터와 실험 코드를 공개했다고 보고했다.

## 접근 방법

* CoinDesk Data의 CryptoCompare 뉴스에서 영어 기사를 수집하고 CCXT로 Binance BTC/USDT 가격을 가져와 시간별 종가와 정렬했다.
* 뉴스 제목만 DeepSeek-R1 API와 Unsloth 기반 4비트 양자화 LLaMA 3 8B Instruct에 입력해 방향, 0~10 영향 점수, 예상 영향 기간, 예상 변동률과 설명을 JSON으로 추출했다.
* 무영향과 형식 오류 항목은 제외했다.
* 분류 실험에서는 뉴스 시점 가격과 미래 예측 구간의 평균 종가를 비교해 상승·하락 정답을 만들고 LLM의 방향 판단과 비교했다.
* 두 모델이 방향·기간·점수에 모두 일치한 6,622건을 중심으로 예측 기간과 필터링을 분석했으며, 출처별 분석은 별도로 DeepSeek 전체 유효 표본을 사용했다.
* 예측 실험에서는 사전학습 Chronos의 출력에 뉴스 방향 합계에 따른 ±0.1% 보정을 적용했다.
* 제안 방식은 영향 점수 8 이상인 뉴스 중 단기 최근 10건과 중기 첫 10건을 선택하고 방향 합계가 문턱값에 도달할 때 보정한다.
* 가격 모델의 학습이나 구조 변경은 설명되지 않았다.

## 주요 결과

- 전체 뉴스 코퍼스는 229,172건이며, 결론에서 DeepSeek와 LLaMA의 주석 표본은 각각 134,364건과 132,433건으로 보고한다. 2024년 뉴스 99,194건 중 두 모델의 공통 유효 표본은 73,115건이었다.
- 공통 유효 표본에서 두 모델의 방향 일치율은 83.93%였으나 방향·기간·점수가 모두 일치한 비율은 9.06%였다. 모델 간 일치 자체가 실제 가격 방향에 대한 정확도를 뜻하지는 않는다.
- 2024년 1시간 분류에서 DeepSeek는 78,527건에 대해 정확도 51.01%, 가중 F1 52.03%, κ 0.0098을 기록했다. LLaMA는 정확도 50.53%, 가중 F1 52.26%, κ -0.0030이었다. 두 모델의 유효 표본 수가 달라 완전히 동일한 표본 비교는 아니다.
- 완전 일치 6,622건의 1시간 분류는 정확도 51.34%, 가중 F1 51.42%, κ 0.0218이었다. 1~24시간 가중 F1은 50.13~51.42%, κ는 -0.0064~0.0218이었다.
- 단기 영향 뉴스만 남겨도 1시간 가중 F1은 50.88%, κ는 0.0194로 개선되지 않았다. 별도의 고영향 분류 실험에서 점수 8 초과 뉴스의 κ는 전 기간에 걸쳐 음수였다. 이는 Chronos 보정에 사용한 점수 8 이상 조건과 다르다.

## 한계

- 저자 보고: 평가된 단기 방향 예측의 κ는 대체로 0에 가까웠으며, 뉴스 기반 Chronos 보정의 오차 감소는 통계적으로 유의하지 않았다. 출처별 표본이 매우 작은 경우 지표가 불안정하다고도 지적했다.
- 실험 범위상 제약: 분류는 주로 2024년 BTC/USDT와 영어 뉴스에, Chronos 평가는 2024-10-05~2024-12-08에 한정된다. 다른 자산·언어·기간이나 다른 감성 결합 방식으로 일반화하기 어렵다.
- 실험 범위상 제약: 제목만 사용했고 무영향 판단과 형식 오류를 제외했으므로, 결과는 전체 뉴스 또는 기사 본문을 활용하는 방법의 효용을 직접 평가하지 않는다.
- 실험 범위상 제약: 모델 간 합의는 정답 검증이 아니다. 사람 검토의 표본 수, 평가 기준과 정량 결과는 본문에 구체적으로 제시되지 않았다. LLM의 학습 데이터와 평가 기간이 겹칠 가능성도 본문만으로 확인할 수 없다.

## 개발자 관점

- 재현 시 뉴스 코퍼스는 https://huggingface.co/datasets/maryamfakhari/coindesk-crypto-news-2020-2025, 주석은 https://huggingface.co/datasets/maryamfakhari/CryptoNewsImpact, 코드는 https://github.com/mrymfakhari/news-sentiment-bitcoin-forecasting 에서 확인한다. 본문은 공개를 보고하지만 여기서는 링크의 실제 접근성을 검증하지 않았다.
- 구현 시 뉴스 시각과 가격을 정렬할 때 미래 가격이 입력에 섞이지 않도록 병합 방향과 경계 조건을 확인한다. 제안 보정의 중립 구간 설명은 ±8을 포함하면서 동시에 ±8 이상을 보정한다고 기술하므로 코드에서 경계 동작을 확인해야 한다.
- 가격만 사용하는 기준선과 뉴스 결합 모델을 같은 기간에 비교하고 정확도·가중 F1뿐 아니라 클래스별 성능과 κ를 확인한다. 겹치는 예측 창에서는 오차의 자기상관을 고려한 검정을 사용한다.
- 출처별 κ 차이는 모니터링할 가치가 있지만 여러 출처 중 사후 선택한 결과이므로, 실제 필터링 정책은 별도 기간에서 재검증한다.
- 제목 전용 입력과 4비트 양자화는 토큰 및 추론 자원 절감의 선택지다. 다만 본문은 비용이나 지연 시간의 정량 비교를 제공하지 않는다. 현재 결과만으로 뉴스 신호를 독립적인 자동 매매 근거로 배포하기보다 위험 관리와 성능 감시를 우선한다.

**근거 범위:** 논문 PDF 본문 기반 분석이며, 제공된 1~32쪽 추출 텍스트를 사용했다. 그림의 세부 내용과 그림 속 프롬프트는 텍스트만으로 완전히 확인하기 어렵고, 데이터·코드의 실제 내용과 접근성은 별도로 검증하지 않았다. 본문은 Chronos 제안 보정의 MAE를 647.57에서 643.96으로 보고하고 MSE 기준 p=0.162, MAE 기준 p=0.228로 유의한 개선이 없다고 보고한다.
