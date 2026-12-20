# CloudWeaver: Generative 3D Cloud Reconstruction from a Single Satellite Image

- **게시일:** 2026-12-20
- **arXiv:** [2612.29328v1](http://arxiv.org/abs/2612.29328v1) · [PDF](https://arxiv.org/pdf/2612.29328v1)
- **저자:** Paul Borne Pons, Kara D. Lamb, Mikolaj Czerkawski, Odran Sourdeval, Loic Landrieu
- **분야:** cs.CV, cs.LG
- **선정 점수:** 4.28
- **선정 이유:** 최근성 0.5, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 1.9, 개발자 관심 0.5, 학술 신호 0.3, 오픈 웨이트·주요 연구조직 신호 1.1

[← 2026-12-20 목록으로 돌아가기](../daily/2026-12-20.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. From a top-view image to a dense 3D cloud field. Starting from a single top-view satellite image I, we sequentially generate](../assets/papers/cloudweaver-generative-3d-cloud-reconstruction-from-a-single-satellite-image/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1. From a top-view image to a dense 3D cloud field. Starting from a single top-view satellite image I, we sequentially generate*

![Figure 2. Conditional curtain generation. A conditioning net-](../assets/papers/cloudweaver-generative-3d-cloud-reconstruction-from-a-single-satellite-image/figure-2.jpg)

*Figure · 원문 PDF 3쪽 · Figure 2. Conditional curtain generation. A conditioning net-*

![Figure 3. Probabilistic calibration of CloudWeaver and CCIC.](../assets/papers/cloudweaver-generative-3d-cloud-reconstruction-from-a-single-satellite-image/figure-3.jpg)

*Figure · 원문 PDF 5쪽 · Figure 3. Probabilistic calibration of CloudWeaver and CCIC.*

<!-- paper-visuals:end -->

## 한 문장 요약

CloudWeaver는 단일 위성 영상과 희소한 수직 관측으로 학습한 조건부 플로 매칭 모델을 이용해 여러 수직 단면을 일관되게 생성·조립함으로써 다양한 3D 얼음 구름 구조를 복원한다.

## 해결하려는 문제

위성의 수동 영상은 넓은 영역을 내려다보지만 구름 내부의 수직 구조를 직접 보여주지 못하며, 레이더와 라이다는 위성 궤도를 따른 좁은 수직 단면만 관측한다. 같은 영상에 부합하는 3D 구름이 여럿 존재하는 부정정 문제이므로 결정론적 회귀는 가능한 구조를 평균하여 경계와 미세 구조를 흐리게 만들 수 있다. 연구 질문은 완전한 3D 정답 없이 희소한 단면만으로 학습하면서, 단일 영상에 조건부인 다양하고 공간적으로 일관된 3D 구름을 생성할 수 있는지이다.

## 핵심 기여

- 저자들이 아는 한, 희소한 수직 관측만으로 학습하여 단일 위성 영상에 조건부인 다양한 밀집 3D 구름장을 생성하는 첫 생성 모델을 제안한다.
- 조건부 단면 생성, 교차점 제약을 적용한 순차 조립, 최근접 이웃 보간으로 구성된 3단계 3D 복원 방법을 제시한다.
- 두 데이터셋과 세 비교 모델에 공통 평가 프로토콜을 적용하고 점별 정확도, 확률 예측, 분포 현실성 및 구름 형상을 함께 평가한다.
- 물리적 단면 통계와 위성 영상 렌더링을 이용해 직접적인 3D 정답이 없는 상황에서 복원 결과를 간접적으로 평가한다.

## 접근 방법

* 조건화 네트워크는 전체 256×256 위성 영상을 ResNet-34 인코더 기반 U-Net으로 처리하여 픽셀당 80차원 특징을 만들고, 지정한 수평 궤적의 특징을 추출한다.
* 수직 단면 생성기는 교차 어텐션을 사용하는 U-Net으로, 노이즈와 관측 단면 사이의 선형 경로에 대한 조건부 플로 매칭을 학습한다.
* 궤적 방향에는 RoPE를, 고도에는 절대 위치 인코딩을 사용한다.
* 학습 단면의 50%에서는 무작위 열을 정답값으로 고정하여 인페인팅을 학습하고, 입력 영상에는 90도 단위 회전을 적용한다.
* 추론 시 영상 특징은 한 번만 계산하며, 기존 생성 위치에서 가장 먼 픽셀을 지나가는 임의 방향의 단면을 순차 생성한다.
* 각 단면은 가우시안 노이즈에서 10회 오일러 적분으로 생성하고, 매 단계에서 이전 단면과의 교차 열을 기존 값으로 덮어써 일치시킨다.
* 기본 설정은 볼륨당 200개 단면이며, 남은 복셀은 최근접 이웃으로 채운다.
* RMSE와 CRPS 평가에는 각각 독립적으로 생성한 볼륨 10개의 앙상블을 사용한다.

## 주요 결과

- 실험은 약 3km 해상도의 11채널 MSG/SEVIRI 영상과 CloudSat–CALIPSO 단면을 짝지은 FDL 181,653개 및 ICN 89,068개 장면을 사용한다. FDL은 날짜 기준 분할을, ICN은 2010년 테스트 분할을 사용하며, 비교 대상은 FDL, IceCloudNet, CCIC이다.
- 얼음 수분 함량(IWC)의 전체 3D 복원 결과에서 FDL 테스트 RMSE는 46.7mg/m³로 최선의 비교 모델 CCIC의 45.6과 비슷했고, ICN에서는 50.0으로 최선의 비교 모델 CCIC의 53.4보다 낮았다. 두 값 모두 10개 샘플 평균에 대한 결과이다.
- IWC 단면 KID는 FDL에서 3.1 대 최선의 비교 모델 26.1, ICN에서 2.1 대 9.7이었다. 수치는 모두 표의 KID×10³ 기준이며 낮을수록 좋다. 관측 궤적을 미리 알고 직접 단면을 생성하는 오라클의 값은 각각 0.9와 0.7이었다.
- ICN의 얼음 결정 수농도에서 RMSE는 55.2 대 최선의 비교 모델 FDL의 57.5였고, CRPS는 4.1 대 4.8, KID×10³은 1.9 대 15.7이었다. RMSE와 CRPS의 단위는 10³개/m³이다.
- FDL의 구름 상단·하단 높이 MAE는 각각 1.17km와 1.05km로 최선의 비교 모델인 ICN의 1.26km와 1.12km보다 낮았다. 반면 복셀 단위 구름 IoU는 63.3%로 ICN의 64.4%보다 낮았다. 10개 샘플의 순위 히스토그램은 대체로 균일했다고 보고한다. 불확실도와 유의성은 날짜 단위의 짝지은 부트스트랩 2,000회로 평가했다. (표 1·2, 5~6쪽).

## 한계

- 저자 명시: 반복적인 단면 생성과 플로 적분 때문에 256×256 장면의 H100 추론 시간은 3.6초로, 결정론적 FDL·ICN의 5ms보다 길다. 이는 전체 3D 볼륨 한 개의 비교이며 10개 앙상블 비용과 구분해야 한다.
- 저자 명시: 밀집 3D 지도 데이터가 없어 수평 일관성을 보장하기 어렵고, 순차 생성은 초기 오류를 전파하거나 인공물을 만들 수 있다. 전체 복원의 단면 KID도 오라클보다 높다.
- 실험 범위상: 실제 밀집 3D 정답이 없으므로 정량 평가는 관측 궤적의 단면과 렌더링에 의존한다. 렌더링 결과만으로 전체 3D 구조의 정확성이나 물리적 타당성이 입증되지는 않는다.
- 실험 범위상: 모델은 얼음 구름만 예측하며 액체 구름은 모델링하지 않는다. 두 데이터셋은 상당 부분 겹치고 평가 입력은 MSG/SEVIRI로 제한되어 있어 다른 센서나 지역에 대한 일반화는 확인되지 않았다. 위성 디스크 가장자리의 인공물도 보고된다. (7~8쪽, 부록 B·E).

## 개발자 관점

- 재현 시 단면 생성기만 평가하는 오라클과 200개 단면으로 전체 볼륨을 복원한 평가를 구분해야 한다. ICN 지표는 64개 고도 중 3.8km 위의 유효한 55개 층에서 계산한다.
- 구현 시 교차점 값 고정을 매 적분 단계에 적용하고, 학습 시 알려진 열 마스크와 인페인팅을 함께 사용해야 한다. 무작위 단면을 독립 생성하면 FDL 단면 KID×10³이 3.1에서 10.7로 악화되었다.
- 비용은 볼륨당 조건화 네트워크 1회와 단면 수×오일러 단계 수만큼의 생성기 실행에 비례한다. 기본값은 200×10회이며 앙상블 크기에 따라 비용이 다시 선형 증가한다.
- 최종 모델은 각각 40에포크, AMD MI300A 2개에서 FDL 21.0시간, ICN 9.6시간 학습했다. 조건화 및 생성 네트워크의 총 파라미터는 6,210만 개다.
- 운영 시 단일 생성 결과를 관측된 정답으로 취급하지 말고 앙상블 불확실도와 관측 가능 범위를 함께 전달해야 한다. 새로운 센서·지역에는 재검증이 필요하며, 액체 구름이나 검증되지 않은 3D 복사 효과에 대한 직접적 결론은 피해야 한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 1~25쪽 추출 텍스트의 본문과 부록을 사용했으며, 수치는 주로 표 1~3과 부록의 실험 설정을 따랐다. 그림의 세부 시각 정보와 코드·모델 가중치의 실제 공개 및 실행 가능 여부는 별도로 확인하지 못했다.
