# Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model

- **게시일:** 2026-12-14
- **arXiv:** [2612.18943v1](http://arxiv.org/abs/2612.18943v1) · [PDF](https://arxiv.org/pdf/2612.18943v1)
- **저자:** Shengming Yin, Zhening Liu, Ningyuan Tang, Zekai Zhang, Yanran Zhang, Chenyang Zhu, Kun Yan, Xiao Xu, Jiahao Li, Kaiyuan Gao, Yuxiang Chen, Jie Zhang, Xiaoyue Chen, Zikai Zhou, Lihan Jiang, Donghao Zhou, Shuo Cao, Zihao Liu, Binxuan Zhao, Jiahao Wang, Qihang Ai, Rui Song, Yitong Wang, Zhendong Wang, Yan Shu, Zhouyang Li, Niantong Li, Weixu Qiao, Guangzheng Hu, Hu Wei, Yanan Wang, Bing Zhao, Yunfei Mao, Siyu Wang, Hongqing Chen, Chang Si, Zhixiang Ruan, Xing Wang, Langshi Chen, Man Yuan, Deqing Li, Yujia Wu, Keyue Jiang, Xingrui Wang, Kuan Zhou, Yu Wu, Hao Meng, Xiaofei Sun, Na Ni, Zenan Liu, Tingkun Wen, Xiaoxiao Xu, Lin Qu, Dayiheng Liu, An Yang, Fei Zong, Hongzhu Shi, Hai Xu, Wei Wang, Yichang Zhang, Jiamang Wang, Lionel M. Ni, Heung-Yeung Shum, Bo Zheng, Chenfei Wu
- **분야:** cs.CV
- **선정 점수:** 5.41
- **선정 이유:** 최근성 0.4, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.0, 개발자 관심 0.9, 학술 신호 0.6, 오픈 웨이트·주요 연구조직 신호 1.5

[← 2026-12-14 목록으로 돌아가기](../daily/2026-12-14.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: LMArena performance of Qwen-Image-2.1. Elo scores (higher is better, accessed on November 2, 2026) for](../assets/papers/qwen-image-21-a-general-fast-and-strong-open-image-generation-foundation-model/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1: LMArena performance of Qwen-Image-2.1. Elo scores (higher is better, accessed on November 2, 2026) for*

![Figure 2: Showcase of Qwen-Image-2.1. Examples span photorealistic portraits and scenes, stylized illustrations,](../assets/papers/qwen-image-21-a-general-fast-and-strong-open-image-generation-foundation-model/figure-2.jpg)

*Figure · 원문 PDF 2쪽 · Figure 2: Showcase of Qwen-Image-2.1. Examples span photorealistic portraits and scenes, stylized illustrations,*

![Figure 3: Showcase of Qwen-Image-2.1. Examples illustrate single- and multi-image editing, including reference-](../assets/papers/qwen-image-21-a-general-fast-and-strong-open-image-generation-foundation-model/figure-3.jpg)

*Figure · 원문 PDF 3쪽 · Figure 3: Showcase of Qwen-Image-2.1. Examples illustrate single- and multi-image editing, including reference-*

<!-- paper-visuals:end -->

## 한 문장 요약

Qwen-Image-2.1은 잠재 공간이 정렬된 RGB·RGBA VAE와 분리된 사후학습, 하이브리드 인과 어텐션 및 KV 캐시를 이용해 이미지 생성·편집과 투명 이미지 처리를 하나의 빠른 오픈 모델로 통합한다.

## 해결하려는 문제

기존 오픈 이미지 모델은 문자 렌더링이나 인물 생성 등 특정 작업에 특화되어 있고, 범용 폐쇄형 시스템은 구성과 성능 원인을 분석하기 어렵고 추론 비용이 높다. 특히 투명 이미지 데이터가 부족하고 RGBA 입력용 보상 모델이 없어 RGB 품질 향상과 투명도 처리를 함께 학습하기 어렵다. 논문은 하나의 모델에서 이들 작업을 통합하면서 다중 참조 이미지 편집의 반복 연산을 줄일 수 있는지 연구한다.

## 핵심 기여

- 텍스트 기반 이미지 생성, 단일·다중 이미지 편집, 투명 이미지 생성과 편집을 지원하는 통합 모델을 제안한다.
- 잠재 공간이 정렬된 RGB·RGBA VAE와 분리된 사후학습을 통해 RGBA 전용 보상 모델 없이 RGB 강화학습의 품질 향상과 투명도 처리 능력을 결합한다.
- 텍스트에는 토큰 단위, 이미지에는 청크 단위 인과 어텐션을 적용하고 조건부 KV 캐시를 재사용해 추론을 가속한다.
- 여러 생성·편집 벤치마크에서 비교 대상 오픈 모델 대비 높은 성능을 보고하고, VAE 교체와 캐시 및 사후학습 구성요소를 제거하는 실험을 제시한다.

## 접근 방법

* 모델은 잠재 공간이 정렬된 RGB·RGBA VAE, 입력 이미지와 프롬프트를 인코딩하는 Qwen3-VL-8B, 플로 매칭으로 학습하는 7B 단일 스트림 Causal-MMDiT로 구성된다.
* 이미지 수 K를 0, 1, 2 이상으로 설정해 각각 생성, 단일 이미지 편집, 다중 이미지 편집을 처리한다.
* RGB VAE를 시각 기반 모델의 특징에 정렬한 뒤 4채널로 확장하고, 흰색·검은색 배경에 합성한 RGBA 이미지의 특징을 이용해 계속 학습한다.
* 사전학습에서는 Qwen-Image-2.0을 인과 어텐션으로 전환해 공통 RGB 모델을 만든다.
* 이후 한 분기에서는 DiffusionNFT와 기존 RGB 보상 모델로 생성·편집 전문가 네 개를 학습하고, 다른 분기에서는 RGBA VAE와 투명도 데이터로 계속 학습한다.
* RGBA 분기로 초기화한 학생을 RGB 전문가와 RGBA 앵커 교사의 속도 예측에 온폴리시 증류한다.
* 추론 시 각 이미지 청크 내부는 양방향, 청크 사이는 인과적으로 어텐션한다.
* 조건 토큰의 타임스텝을 0으로 고정해 첫 디노이징 단계에서 계산한 KV를 이후 단계에 재사용한다.

## 주요 결과

- Qwen-Image-Bench 텍스트 생성 종합 점수는 60.28로, 비교한 오픈 모델 MOSS-Image-SFT의 58.07보다 2.21점 높다. 폐쇄형 GPT Image 2의 64.69보다는 낮다.
- GEdit 단일 이미지 편집 종합 점수는 영어 8.366, 중국어 8.524로, JoyAI-Image-Edit의 8.290과 8.208을 상회한다. 다만 지각 품질은 각각 8.050과 8.091로 JoyAI의 8.273과 8.119보다 낮다.
- MDMR-Bench 다중 이미지 편집 종합 점수는 86.8로 비교 대상 오픈 모델 중 최고이며, 전체 비교에서는 GPT Image 2의 88.8에 이어 두 번째다.
- 투명 이미지 생성 GenEval 종합 점수는 0.89로 Qwen-Image-Layered 1.5의 0.79를 상회한다. 투명 편집 TransEdit-Bench 종합 점수도 영어 8.78, 중국어 8.63으로 해당 비교 모델의 8.65와 8.54보다 높다.
- RefMatte-RW100에서 MSE 0.016, MAD 0.021을 기록했지만, SAD는 36.840으로 OmniAlpha의 14.768보다 높다. 모든 매팅 지표에서 최고인 것은 아니다. 마팅 지표는 낮을수록 좋다. 여기서 '마팅'은 '매팅'을 뜻한다. 1024×1024 출력과 동일 해상도 참조 8장, 40단계, NVIDIA H800 한 대의 조건에서는 종단 간 지연이 전체 어텐션 Qwen-Image-2.0의 250.3초에서 캐시 적용 시 37.4초로 줄어 6.70배 빨랐다. 이 비교는 어텐션 방식뿐 아니라 모델 버전도 다르다. 별도 제거 실험에서는 GEdit 지연이 캐시 미사용 94.14초에서 사용 시 56.12초로 줄었고 종합 점수는 8.366으로 같았다.

## 한계

- 저자 명시: 투명 이미지 데이터가 부족하고 RGBA 이미지를 입력받는 보상 모델이 없어 RGB와 투명도 학습을 분리해야 했다. 투명 이미지 편집용 기존 학습 데이터도 없다고 설명한다.
- 실험상 제약: ImageNet 재구성에서 RGB 인코더와 RGBA 디코더를 교차 사용하면 PSNR이 RGB 쌍의 33.30에서 31.68로 낮아져 잠재 공간 호환이 손실 없이 완전한 것은 아니다.
- 실험상 제약: RGBA 앵커를 제거하면 TransEdit-Bench 점수가 8.78에서 5.36으로 떨어져, 증류 과정에서 투명도 능력을 보존하려면 앵커가 중요하다.
- 본문에서 확인되는 제약: 속도 결과는 제시된 해상도·참조 이미지 수·40단계·H800 설정에 한정되며, 메모리 사용량과 다른 하드웨어에서의 지연은 제시되지 않는다. 안전성, 편향, 저작권 및 유해 콘텐츠에 대한 체계적 평가는 본문에서 확인되지 않는다.

## 개발자 관점

- 배포 시 7B는 디노이저의 파라미터 수다. 별도의 Qwen3-VL-8B와 VAE도 필요하므로 7B 단독 모델로 메모리와 비용을 산정하면 안 된다.
- KV 캐시를 구현할 때 조건 토큰이 대상 노이즈를 참조하지 않도록 마스킹하고 조건 타임스텝을 0으로 고정해야 한다. 참조 이미지가 많을수록 이점이 커질 수 있지만, 실제 워크로드에서 캐시 메모리와 지연을 함께 측정해야 한다.
- 재현 시 RGB 사전학습은 45K단계와 9.7K단계, RGBA 계속 학습은 7.8K단계다. RGB 강화학습은 전문가별 10단계, 온폴리시 증류는 90단계이며 각 롤아웃에 40 디노이징 단계를 사용한다. 다만 본문에는 보상 모델의 구체적 구성과 전체 데이터 내역이 충분히 제시되지 않아 완전 재현에는 추가 자료 확인이 필요하다.
- 투명 자산 파이프라인에서는 RGBA 출력을 유지하고 다양한 배경에 합성해 가장자리와 알파 품질을 별도 검증하는 것이 좋다. VAE 교체는 호환되지만 재구성 품질 저하가 관찰된다.
- 안전성 평가 결과가 제시되지 않았으므로 서비스 적용 전 유해 이미지, 개인정보·인물 편집, 저작권 및 편향에 대한 자체 평가와 정책을 마련해야 한다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 본문 추출 텍스트의 아키텍처, 학습 설정, 표와 제거 실험을 근거로 했다. 정성적 그림의 실제 화질과 외부 리더보드·모델 저장소의 현재 상태는 독립적으로 확인하지 못했다. 본문에 없는 메모리 사용량, 상세 보상 모델 구성 및 안전성 성능은 추정하지 않았다.
