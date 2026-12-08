# WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling

- **게시일:** 2026-12-08
- **arXiv:** [2612.11702v1](http://arxiv.org/abs/2612.11702v1) · [PDF](https://arxiv.org/pdf/2612.11702v1)
- **저자:** Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang
- **분야:** cs.CV
- **선정 점수:** 4.97
- **선정 이유:** 최근성 1.2, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.6, 개발자 관심 0.5, 학술 신호 0.8, 오픈 웨이트·주요 연구조직 신호 0.0

[← 2026-12-08 목록으로 돌아가기](../daily/2026-12-08.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1. WorldRender overview. 461 game maps with pixel-aligned RGB, white-box renders of fine, medium, and coarse proxies, depth,](../assets/papers/worldrender-a-multi-modal-and-multi-fidelity-dataset-for-proxy-conditioned-world-modeling/figure-1.jpg)

*Figure · 원문 PDF 1쪽 · Figure 1. WorldRender overview. 461 game maps with pixel-aligned RGB, white-box renders of fine, medium, and coarse proxies, depth,*

![Figure 2. WorldRender data engine. Agents build multi-level proxies and plan revisit trajectories in Unreal Engine maps. Each recorded](../assets/papers/worldrender-a-multi-modal-and-multi-fidelity-dataset-for-proxy-conditioned-world-modeling/figure-2.jpg)

*Figure · 원문 PDF 4쪽 · Figure 2. WorldRender data engine. Agents build multi-level proxies and plan revisit trajectories in Unreal Engine maps. Each recorded*

![Figure 3. Proxy construction methods. SuperDec [21] and Prim-](../assets/papers/worldrender-a-multi-modal-and-multi-fidelity-dataset-for-proxy-conditioned-world-modeling/figure-3.jpg)

*Figure · 원문 PDF 5쪽 · Figure 3. Proxy construction methods. SuperDec [21] and Prim-*

<!-- paper-visuals:end -->

## 한 문장 요약

3D 프록시(다중 해상도·색상/화이트박스)와 정렬된 기하·재료 버퍼를 포함한 대규모 합성 데이터셋(WorldRender)을 제시하고, 렌더된 프록시 깊이를 이용한 기하유도 메모리 추적(target→history)으로 반복 재방문 시 외형 일관성을 크게 개선한 프로시-컨디셔닝 비디오 월드 모델을 제안한다.

## 해결하려는 문제

프록시(condition) 기반 비디오 월드 모델은 에이전트가 만든 거친 프록시와 영상 디퓨전을 결합해 상호작용 가능한 탐험형 세계를 생성할 수 있으나, (1) 공개 데이터셋은 장기 일관성 학습에 필요한 재방문(loop-closure)과 다양한 프록시 정밀도를 동시에 제공하지 못하고(규모·모달리티·프록시 해상도 한정), (2) 모델은 장거리 탐색 후 재방문 시 이전에 생성한 외형을 회복하는 데 실패하며, (3) 역사 참조 검색 시 생성된 프레임에서 얻은 깊이·포즈 오류가 누적되어 적절한 참조를 고르기 어렵다는 한계를 해결하는 것이 목표이다.

## 핵심 기여

- WorldRender: 461개 맵, 4,110개 경로(총 30.48시간), 3단계(fine/medium/coarse) 프록시(화이트박스 및 컬러), 정렬된 RGB·depth·normal·flow·albedo·roughness·metallic 등 멀티모달 버퍼를 포함한 공개 합성 데이터셋을 구축하여 프록시-컨디셔닝과 메모리 학습을 동시에 지원함.
- 에이전트 기반 다중-레벨 프록시 구성 파이프라인: 각 에셋을 의미론적으로 보존하면서 fine→medium→coarse로 점진 추상화(각 레벨을 독립적으로 생성)하고, 컬러/화이트박스 변형을 제공해 조건 강도를 제어할 수 있도록 함.
- 에이전트 기반 궤적 계획기: 장거리 횡단(long traversal)과 지역 재방문(local revisit)을 모두 포함하도록 맵-적응형 경로를 자동 생성·검사·실행하여 재방문 학습 신호를 확보함.
- 기하유도 메모리 메커니즘: 타깃-투-히스토리(target→history) 깊이 기반 가시성 검사로 과거 프레임을 검색하고, 검색된 히스토리 이미지를 디퓨전 모델의 self-attention 컨텍스트(구조화된 프롬프트와 함께)로 투입하여 장기 외형 기억을 유지함.
- 재현 가능한 벤치마크: same-pose와 cross-view 재방문을 포함한 55개 이벤트(크기별 tier) 및 대응 평가(PSNR/LPIPS/DINOv2/SigLIP 등)를 제안하여 재방문 일관성 성능 측정 체계를 마련함.

## 접근 방법

* 데이터 엔진: Unreal Engine 맵을 대상으로 에이전트가 (1) 각 에셋에 대해 독립적으로 fine/medium/coarse 프록시를 생성하고(Blender 코드 자동화 + 반복적 검토), 원본 인스턴스 변환을 유지해 픽셀 정렬을 보장하며 컬러·화이트박스 변형을 출력, (2) 맵 레이아웃과 랜드마크를 바탕으로 시작점·지점·지속시간을 지정하는 계획자를 통해 지역 재방문과 장거리 횡단 경로를 생성·미리보기·실행함.
* 렌더링 단계에서는 원본 장면과 모든 프록시 맵에서 동일 카메라 경로로 RGB와 G-buffer들을 동기화하여 추출함.
* 기하유도 메모리(검색) 알고리즘: 목표 프레임의 픽셀을 격자 샘플링해 프록시 깊이로 3D로 올리고, 각 역사 프레임으로 투영해 역사 프레임의 렌더된 프록시 깊이와의 깊이 일관성(보충: 보이는 경우 \|zh - dh\| ≤ 0.15 m + 0.03 dh 조건)을 검사하여 '타깃에서 역으로 어느 역사 프레임이 목표 표면을 관찰했는가'를 판정함.
* 그 후 그리디로 가장 많은 타깃 표면을 추가로 커버하는 역사 프레임을 선택(윈도우당 참조 예산 K, 실험에서는 K∈[0,6])함.
* 메모리로 선택된 원본 RGB 프레임들은 디퓨전 기반 영상 생성기의 self-attention에 참조 이미지로 주입되고(구조화된 프롬프트로 <Picture k> 태깅, 재출현 시각 정보 포함), 프록시-타깃 패치 간 RoPE(회전 포지션 임베딩)를 공유하여 공간적 대응을 유도함.
* 모델 학습·추론 설정(논문 본문 및 보충): MiniMax H3 Ref2VA 사전학습 모델을 초기화, LoRA로 태스크-적응(DeCFG 어댑터 사용해 파인튜닝 중 기본 모델 손상 방지), 4-step DMAD 샘플러, 158프레임 창(≈6.6s), 해상도 1344×768 @24FPS, 오버랩 윈도우 롤아웃(이전 윈도우의 생성된 꼬리를 고정), 생성 중 자기-롤아웃(history)을 사용.

## 주요 결과

- 데이터셋: WorldRender은 461개 맵, 4,110개 궤적(그중 3,699 지역 재방문, 411 장거리 횡단), 30.48시간의 캡션된 클립을 포함하며, 각 클립은 원본 RGB와 정렬된 white-box/colored 프록시(3단계), depth·normal·flow·albedo·roughness·metallic을 제공함.
- 벤치마크(cross-view 재방문, 55 events): 제안 모델(Ours)은 평균 bidirectional DINOv2 = 0.6241, SigLIP = 0.7323을 기록하여 동일 코어 설정에서 가장 높은 성능을 보였음. 비교 대상 중 강력한 공개 베이스라인인 SolarRenderer는 DINOv2 = 0.5001, SigLIP = 0.6831로 논문 실험에서 Ours 대비 DINOv2가 0.1240 포인트, SigLIP가 약 0.049 점 낮았음(논문 표 참고).
- same-pose 재방문(12 trajectories): Ours는 PSNR = 18.85 dB, LPIPS = 0.2656, DINOv2 = 0.8727, SigLIP = 0.7560를 달성했으며, 강력한 공개 베이스라인 SolarRenderer는 PSNR = 12.45 dB, LPIPS = 0.5650로 큰 격차를 보였음. 전체 비교에서 Ours에서 메모리 제거(Ours w/o memory) 시 cross-view DINOv2가 0.4958로 떨어지고(대비 Ours 0.6241), same-pose PSNR이 11.74로 약 7.1 dB 감소해 기억 참조의 중요성이 실험적으로 증명됨.
- 정성적: 여러 장면 사례에서 제안 모델은 재방문 시 이전에 생성된 세부(예: 문장식 장식, 쓰레기통, 그래피티)를 복원한 반면, 타 방법들은 카메라 운동을 프록시대로 따르지 못하거나(모션 드리프트), 재생성(regeneration)으로 인해 일치하지 않는 외형을 만들어냄.
- 추가 지표: 제안 모델은 영상의 imaging quality(MUSIQ)와 proxy tracking error 등 보조 지표에서 경쟁력 있는 성능을 보였으나(예: imaging quality 0.7085, proxy track 0.3267), background consistency·flow-warp flicker 같은 temporal 안정성 지표에서는 일부 공개 모델이 더 높은 값을 보였음(논문 Supplementary 분석 참조).

## 한계

- 저자 명시/언급된 제약: 본 데이터셋은 합성(언리얼 엔진) 렌더링 기반의 오픈소스 합성 데이터셋으로 설계되었으며, 실제 촬영(real-world) 도메인으로의 일반화 성능은 본문에서 평가 범위에 포함되지 않음(즉, 실세계 도메인 갭은 해결 대상에 포함되지 않음).
- 본문/실험에서 확인되는 제약(분석적 판단): (1) 데이터 분포 관점에서 장거리 횡단은 전체 궤적의 10%에 불과(411/4,110)하여 장거리 재방문 패턴이 상대적으로 적게 대표될 수 있음; (2) 메모리 검색은 '렌더된 프록시 깊이' 가용성에 의존하므로 프록시가 없거나 프록시-타깃 정렬이 심하게 깨진 경우(프록시 품질/정렬 실패)에는 메커니즘이 적용되기 어렵다; (3) 합성 장면을 따르는 모델이 대규모 상용 상업용 모델과 비교해 카메라 추적(프록시 정합성)은 더 우수했으나, 인접 프레임 기반의 temporal 안정성(예: background consistency, flow-warp flicker)은 항상 최고가 아니어서 '추종성(trajectory fidelity) vs. 인접 프레임 부드러움' 사이의 트레이드오프가 존재함; (4) 벤치마크 규모는 55개 cross-view 이벤트와 12개 same-pose 트래젝토리로 정량 평가를 제공하지만, 장면·시나리오 다양성의 한계로 추가 일반화 검증이 필요함.

## 개발자 관점

- 데이터셋·접근성: WorldRender(https://luocfprime.github.io/WorldRender/)은 461 맵과 정렬된 멀티모달 G-buffer(깊이, 법선, 옵틱플로우, albedo/roughness/metallic) 및 multi-fidelity 프록시를 공개하므로 프록시-컨디셔닝 연구나 메모리 연구 재현에 적합함.
- 메모리 검색 구현 핵심: 타깃→히스토리 방식(target→history)으로 (1) 타깃 픽셀을 격자 샘플링해 프록시 깊이로 3D 좌표로 올리고, (2) 각 후보 역사 프레임에 투영하여 렌더된 프록시 깊이와 깊이 일관성(|zh - dh| ≤ 0.15 m + 0.03 dh)을 검사한 뒤, (3) 그리디로 가장 많은 타깃 표면을 추가로 커버하는 역사 프레임을 선택하면(윈도우당 K 참조), 전통적 히스토리→타깃 투영보다 커버리지 순위 왜곡을 줄일 수 있음.
- 프롬프트·컨텍스트 처리: 검색된 역사 RGB를 구조화된 프롬프트(<Picture k>와 재출현 시각 명시)로 디퓨전 모델의 self-attention에 넣고 프록시/타깃 패치 간 RoPE를 공유하여 공간적 인덕티브 바이어스를 주면 안정적 기억 주입이 가능함.
- 훈련·추론 비용 절감 팁: 사전학습된 MiniMax H3 Ref2VA를 LoRA로 태스크 적응(DeCFG 어댑터 사용)해 파인튜닝함으로써 전체 모델 재학습보다 효율적으로 성능을 끌어올림. 또한 4-step DMAD 같은 빠른 샘플러와 오버랩 롤아웃(이전 윈도우 꼬리 고정)을 사용해 장기 시퀀스 학습·생성 비용을 제어함.
- 주의점·배포 고려사항: (1) 데이터가 합성임을 고려해 실제 입력(예: 게임/엔진 프록시)과 실세계 센서 데이터 간 도메인 불일치가 발생할 수 있음, (2) 프록시와 실제 타깃 간 정렬 문제(클리핑·심한 오클루전)는 학습/추론 성능을 크게 저하시킬 수 있으므로 전처리(품질 필터링, 정렬 검사)가 중요함, (3) 상업적 모델과의 비교에서 나타난 카메라 추적(프록시 정합) vs. 인접프레임 안정성의 트레이드오프를 염두에 두고 애플리케이션 목적(정확한 재방문 복원 vs. 매끄러운 영상)을 기준으로 구성 선택 필요.

**근거 범위:** 본 분석은 제공된 논문 PDF 본문(및 부록)의 텍스트를 근거로 작성되었음. 표·수치·알고리즘 디테일은 본문과 Supplementary에서 직접 인용했으며, 논문에 명시되지 않은 하이퍼파라미터·학습 배치 크기·정확한 컴퓨트 비용 등은 추정하지 않았음. 추가 구현 세부나 원자료(코드/모델 체크포인트)는 저자 공개 페이지를 참조하면 재현에 도움이 될 것으로 보임.
