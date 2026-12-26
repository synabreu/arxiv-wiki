# RSIBench: Can AI Agents Improve Their Own Harnesses?

- **게시일:** 2026-12-26
- **arXiv:** [2612.41450v1](http://arxiv.org/abs/2612.41450v1) · [PDF](https://arxiv.org/pdf/2612.41450v1)
- **저자:** Yuxuan Zhang, Haoxiang Cao, Weicheng Gu, Weichu Xie, Hao Zhang, Yiwen Xie, Zhishang Xiang, Junwen Miao, Dingjie Song, Zining Huang, Liya Zhu, Jiarong Liang, Cong Wei, Rui-Jie Zhu, Ruoxi Ning, Haohang Huang, Xuan Lu, Wenlong Deng, Jingzhe Ding, Yifu Luo, Zehao Jin, Zelin Zhao, Hao Yu, Shukai Liu, Siwei Wu, Zhiheng Lyu, Jiajun Shi, Yu Wang, Yueyang Wang, Yuxuan Wu, Jingyuan Zhang, Han Zhou, Penghui Du, Xingwei Qu, Haodong Duan, Ziyang Wu, Cheng Luo, Jun Feng, Yuyu Zhang, Mohan Zhang, Xiaoyu Shen, Yaxin Du, Chengyi Yang, Zhiling Yan, Yuwen Li, Haotian Luo, Xian Wu, Jiajun Wu, Shaoyong Li, Yipeng Zhu, Zhengkang Guo, Tuney Zheng, Jian Yang, Yuhao Wu, Chenghua Lin, Ge Zhang, Dongfu Jiang, Ping Nie, Rui Meng, Wenhu Chen, Shen Yan, Kelsey R. Allen
- **분야:** cs.CL
- **선정 점수:** 5.50
- **선정 이유:** 최근성 0.8, 인용 영향 0.0 (인용 0회), 저자 영향 0.0 (최고 h-index 0), AI 주제 적합성 2.2, 개발자 관심 0.9, 학술 신호 0.6, 오픈 웨이트·주요 연구조직 신호 1.1

[← 2026-12-26 목록으로 돌아가기](../daily/2026-12-26.html)

<!-- paper-visuals:start -->
## 주요 Figure

> 원문 PDF에서 실제 Figure 캡션과 그림 영역이 함께 확인된 자료만 자동 추출했다.

![Figure 1: Left: comparison of three paradigms. In RSIBENCH, the revised harness helps produce](../assets/papers/rsibench-can-ai-agents-improve-their-own-harnesses/figure-1.jpg)

*Figure · 원문 PDF 2쪽 · Figure 1: Left: comparison of three paradigms. In RSIBENCH, the revised harness helps produce*

![Figure 2: Harness revision and evaluation in RSIBENCH. Left: editable shared resources and Pi](../assets/papers/rsibench-can-ai-agents-improve-their-own-harnesses/figure-2.jpg)

*Figure · 원문 PDF 5쪽 · Figure 2: Harness revision and evaluation in RSIBENCH. Left: editable shared resources and Pi*

![Figure 3: An accepted Claude Opus 5 Coding Session revision from the main SWE run (exp-07,](../assets/papers/rsibench-can-ai-agents-improve-their-own-harnesses/figure-3.jpg)

*Figure · 원문 PDF 9쪽 · Figure 3: An accepted Claude Opus 5 Coding Session revision from the main SWE run (exp-07,*

<!-- paper-visuals:end -->

## 한 문장 요약

RSIBench는 가중치를 고정한 에이전트가 자신이 사용하는 하네스를 반복 수정·계승하도록 하고, 훈련 과제에서 선택된 수정이 미공개 과제에도 일반화되는지 평가한다.

## 해결하려는 문제

기존 연구는 산출물 개선이나 하네스 수정의 일부를 평가했지만, 수정된 하네스가 다음 수정 제안에도 참여하는 재귀적 과정과 그 결과의 미공개 과제 일반화를 함께 평가하는 사례는 제한적이었다. 특히 선택에 사용된 훈련 점수의 개선이 같은 영역의 새로운 과제나 다른 영역으로 이전되는지, 어떤 수정이 어떤 모델에 효과적인지가 핵심 질문이다.

## 핵심 기여

- 네 영역의 검증기 기반 과제 100개와 훈련·미공개 평가 분할을 갖춘 재귀적 하네스 개선 벤치마크를 제안했다.
- 모델 가중치를 고정한 채 Pi 하네스의 18개 구성요소를 수정하고, 채택된 하네스가 후속 과제 수행과 수정 제안에 모두 참여하는 절차를 정의했다.
- 7개 모델의 28개 단일 탐색 실행을 통해 수정의 연속 채택과 미공개 과제 성능을 측정했다.
- 같은 영역 일반화와 영역 간 이전을 분석하여 훈련 성능 개선이 미공개 성능 개선을 보장하지 않음을 보였다.
- 모듈별 수정 분석과 단일 수정면 실험을 통해 효과적인 하네스 수정이 모델에 따라 달라짐을 보였다.

## 접근 방법

* 각 모델은 동일한 오픈소스 Pi 하네스에서 출발한다.
* 수정 가능한 범위는 프롬프트·스킬 등 공유 자원 6개와 에이전트 루프·도구 런타임 등 소스 모듈 12개다.
* 모델 가중치와 과제 정의, 검증기, 샌드박스, 권한 및 예산은 고정한다.
* 각 라운드에서 현재 하네스로 훈련 과제를 실행하고 메시지, 도구 호출과 출력, 산출물, 점수 및 이전 수정 이력을 이용해 후보를 제안한다.
* 허용 범위와 실행 가능성을 검증한 뒤, 후보의 훈련 평균이 기존에 저장된 점수보다 높고 두 과제 이상이 개선되며 기존 성공 과제에 심각한 퇴행이 없을 때만 채택한다.
* 기본 실험은 모델·영역별로 독립적인 5라운드 탐색 1회를 수행한다.
* 과제는 Terminal 15/15개, Environment Learning 15/15개, SWE 8/8개, Science 12/12개로 각각 훈련/평가에 분할한다.
* 과제별 반복 실행 점수를 평균한 뒤 과제 평균을 구하며, RSI lift는 동일한 미공개 과제에서 최종 점수와 초기 점수의 차이로 정의한다.
* 전체 결과는 네 영역에서 각각 탐색한 하네스의 미공개 과제 점수를 과제 수에 따라 합산한 값이다.

## 주요 결과

- 전체 50개 미공개 과제의 과제 수 가중 결과에서 7개 모델 모두 양의 RSI lift를 기록했다. Claude Opus 5는 36.42%에서 44.75%로 +8.33%p, Kimi K3는 +7.05%p, GLM-5.3은 +3.44%p, DeepSeek V4 Pro는 +2.67%p, Claude Opus 4.8은 +2.44%p, GPT-5.6-Sol은 +1.78%p, GPT-5.5는 +0.55%p였다. 모델별 평균은 +3.75%p였다. 각 모델·영역 조합의 단일 탐색에 대한 점 추정치다.
- 140개 라운드 중 32개 수정이 채택됐다. 수정이 채택된 21개 실행 중 16개에서 같은 영역의 미공개 점수가 올랐다. 이전 수정을 바탕으로 추가 수정이 채택된 실행 8개 중 7개에서 최종 미공개 점수가 초기보다 높았다.
- Opus 5의 SWE 실행에서는 종료 직전 요구사항을 재검토하는 수정을 추가한 뒤 미공개 점수가 66.67%에서 79.17%로 올랐다. 반면 GPT-5.5의 Science 실행에서는 훈련 성공이 4/36에서 6/36으로 늘었지만 미공개 성공은 4/36에서 1/36으로 줄어 −8.33%p였다.
- 세 모델의 12개 방향별 영역 간 이전 평균은 Opus 5 +5.00%p, GPT-5.6-Sol −0.89%p, GPT-5.5 −0.53%p였다. Opus 5의 Terminal 대상 세 이전 결과를 제외하면 평균이 −0.25%p로 바뀌어 공통 기준점의 변동에 민감했다.
- Terminal에서 프롬프트만 수정하도록 제한했을 때 Opus 5는 +15.56%p, DeepSeek V4 Pro는 −4.44%p였다. 독립적인 30라운드 Terminal 실험 두 건에서는 모두 4라운드 이후 수정이 채택되지 않았다. GPT-5.6-Sol은 미공개 점수가 +4.44%p였고 Opus 5는 초기 하네스를 유지했다.

## 한계

- 저자 명시: 초기 하네스를 고정한 수정 제안자 대조군 등이 없어, 관찰된 성능 향상에서 재귀적으로 진화한 제안자의 기여를 비재귀적 탐색과 분리할 수 없다.
- 저자 명시: 주 결과는 모델·영역별 독립 탐색 1회에 따른 점 추정치이며, 평가와 초기 점수의 실행 간 변동이 결과와 영역 간 이전 해석에 영향을 준다.
- 실험 범위상 제약: 영역별 미공개 과제가 8~15개이고 일부 차이는 반복 실행 한두 번의 성공 차이에 해당하므로, 작은 성능 차이의 안정성을 판단하기 어렵다.
- 실험 범위상 제약: 과제는 특정 모델의 사전 성능 등을 기준으로 선별됐고 모델 가중치는 고정됐다. 따라서 결과를 전체 벤치마크 분포나 가중치까지 바꾸는 자기개선으로 일반화할 수 없다.

## 개발자 관점

- 재현 시 모델·영역마다 초기 하네스와 독립 탐색을 분리하고, 과제 분할·검증기·반복 일정·예산을 고정한 뒤 초기와 최종 점수를 같은 미공개 과제에서 비교하는 것이 적절하다.
- 수정 후보는 허용 파일 범위와 실행 가능성을 먼저 검사하고, 훈련 개선뿐 아니라 기존 성공 과제의 퇴행도 확인하는 게이트를 두는 것이 유용하다. 다만 캐시된 기준과 엄격한 거부 규칙은 장기 탐색을 정체시킬 수 있다.
- 종료 전 요구사항 점검과 테스트 재실행처럼 실행 흐름에 구체적인 검사를 넣는 방식을 시험할 수 있다. 단순히 의미를 검증하라고 지시하는 것만으로는 출력의 실질적 정확성이 보장되지 않는다.
- 배포 전에는 모델별·영역별 회귀 평가와 롤백을 준비하고, 수정된 코드 경로가 실제로 실행됐는지도 추적해야 한다. 본문에는 의도한 분기가 대상 과제에서 실행되지 않았는데도 훈련 게이트를 통과한 사례가 있다.
- 비용은 탐색과 평가를 함께 계측해야 한다. 논문의 미공개 과제당 비용은 Opus 5 294.30달러, Kimi K3 57.74달러였다. 가중치 후학습과의 비용 비교는 가정에 기반한 추정치이므로 동일 예산·동일 성능의 우열로 해석하면 안 된다.

**근거 범위:** 논문 PDF 본문 기반 분석이다. 제공된 추출문에는 본문과 일부 부록이 포함되지만 중복·절단된 구간이 있어 전체 PDF의 완전성을 확인하기 어렵다. 특히 게이트의 정확한 심각한 퇴행 임계값과 전체 부록 세부사항은 확인 가능한 범위에서만 서술했다.
