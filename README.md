# arXiv AI Wiki

[최신 논문](https://synabreu.github.io/arxiv-wiki/latest.html) | [날짜별 아카이브와 제목 검색](https://synabreu.github.io/arxiv-wiki/daily/index.html) | [일일 작업 기록](https://github.com/synabreu/arxiv-wiki/actions/workflows/daily.yml)

arXiv의 AI 관련 논문 중 이전에 소개하지 않은 논문을 매일 최대 5편 선정해 한국어로 분석한다. 논문 제목을 누르면 선정 점수와 이유, 연구 방법, 실험 결과, 한계, 개발자 관점의 시사점을 읽을 수 있다. 상세 페이지에는 arXiv 초록과 PDF 링크가 있으며, 추출 조건을 충족한 그림은 원문 쪽수와 함께 표시한다.

**논문 선정과 본문 분석은 별도 단계다.** Python 코드가 제목, 초록, 분야와 학술 지표로 순위를 정한다. 선정이 끝난 뒤 OpenAI Responses API가 PDF에서 추출한 텍스트를 분석한다.

## 아키텍처

```mermaid
flowchart TD
    A["예약 실행 또는 수동 실행"] --> B["arXiv 메타데이터 수집"]
    B --> C["게시 시각과 기존 ID로 필터링"]
    H["기존 문서와 처리 이력"] --> C
    C --> D["후보별 점수 계산"]
    S["Semantic Scholar 지표"] --> D
    D --> E{"선정 논문이 있는가?"}
    E -->|아니요| N["기존 문서 유지"]
    E -->|예| P["선정 논문 PDF 캐시"]
    P --> T["본문 추출과 발췌"]
    T -->|텍스트| R["Responses API"]
    T -->|추출 예외| F["초록 사용"]
    F --> R
    R --> M["상세 문서와 목록 생성"]
    P --> V["Figure 영역 검사와 JPEG 저장"]
    V --> M
    M --> G["문서와 처리 이력 커밋"]
    G --> J["GitHub Pages에서 Jekyll 빌드와 배포"]
```

그림은 일일 작업의 데이터 흐름을 나타낸다. 기본 설정에서는 선정 논문의 분석을 모두 마친 뒤 상세 문서를 작성하면서 Figure를 추출한다. `--no-llm`을 사용하면 분석 단계를 건너뛰고 초록을 싣는다. 이때도 Figure 추출을 위해 PDF를 요청한다.

## 2027년 1월 1일 발행 예시

[일일 작업 #162](https://github.com/synabreu/arxiv-wiki/actions/runs/53084165358)가 만든 [커밋 `24959b0`](https://github.com/synabreu/arxiv-wiki/commit/24959b0bc926a3eb5aa067c0c264e4dc1fe9db3b)에는 상세 문서 5개와 JPEG 14개가 포함됐다. 당일 목록, 최신 목록, 아카이브, 처리 이력까지 합쳐 23개 파일이 바뀌었다. [Pages 배포 기록](https://github.com/synabreu/arxiv-wiki/actions/runs/53084454033)에서 같은 커밋의 빌드와 배포 성공을 확인할 수 있다.

| 순위 | 논문 제목 일부 | arXiv ID | 선정 점수 | Figure 수 |
| ---: | --- | --- | ---: | ---: |
| 1 | [MAGE](https://synabreu.github.io/arxiv-wiki/papers/mage-matrix-weighted-attention-graph-energies-for-llm-family-fingerprinting.html) | `2612.50197v1` | 7.60 | 3 |
| 2 | [TrustContrast](https://synabreu.github.io/arxiv-wiki/papers/trustcontrast-a-minimal-contrast-benchmark-for-over-refusal-and-trust-boundaries-in-multi-agent-llm-systems.html) | `2612.50113v1` | 7.52 | 2 |
| 3 | [When Memory Misleads](https://synabreu.github.io/arxiv-wiki/papers/when-memory-misleads-learning-task-conditioned-applicability-for-reliable-conversational-memory.html) | `2612.50226v1` | 6.91 | 3 |
| 4 | [Localizing Numerical Failure Modes](https://synabreu.github.io/arxiv-wiki/papers/localizing-numerical-failure-modes-in-large-language-model-based-fault-diagnosis-for-predictive-maintenance-a-step-level-evaluation-across-models.html) | `2612.50131v1` | 6.18 | 3 |
| 5 | [Backstop First](https://synabreu.github.io/arxiv-wiki/papers/backstop-first-empirical-failure-modes-of-reasoning-dos-defenses-and-the-role-of-deterministic-caps.html) | `2612.50211v1` | 6.05 | 3 |
| | **합계** | | | **14** |

[당일 목록](https://synabreu.github.io/arxiv-wiki/daily/2027-01-01.html)의 5편 모두 근거 범위에 PDF 본문을 명시했다. 예를 들어 MAGE는 추출문 일부가 중복되거나 잘렸다고 밝혔다. 정량 결과를 인용할 때는 원문 표와 실험 조건을 함께 확인한다.

## 논문 선정

[CLI](https://github.com/synabreu/arxiv-wiki/blob/main/src/arxiv_wiki/cli.py)는 `cs.AI`, `cs.CL`, `cs.LG`, `cs.CV`, `cs.SE`, `cs.DC`를 하나의 OR 조건으로 묶어 [arXiv API](https://github.com/synabreu/arxiv-wiki/blob/main/src/arxiv_wiki/arxiv_client.py)에 요청한다. 기본 설정에서는 제출일 내림차순으로 **6개 분야를 합쳐 최대 50편**을 가져온 뒤 최초 게시 시각(`published`)이 최근 72시간 이내인 논문만 남긴다.

일별 목록과 상세 문서, `data/last_run.json`에서 기존 arXiv ID를 읽는다. ID 끝의 버전 번호를 제거하므로 이미 소개한 논문의 개정판도 제외된다. 남은 후보에 대해 [Semantic Scholar](https://github.com/synabreu/arxiv-wiki/blob/main/src/arxiv_wiki/scholarly.py)의 논문 및 저자 지표를 일괄 조회한다. 조회가 실패하거나 색인되지 않은 항목은 해당 지표를 0으로 처리한다.

| [점수 항목](https://github.com/synabreu/arxiv-wiki/blob/main/src/arxiv_wiki/ranking.py) | 상한 | 계산 기준 |
| --- | ---: | --- |
| 최근성 | 2.5 | 최초 게시 후 경과 시간이 길수록 로그 함수로 감점 |
| 인용 영향 | 2.5 | 인용 수 최대 2.0점과 영향력 있는 인용 수 최대 0.5점 |
| 저자 영향 | 2.0 | 저자 중 최고 h-index와 최다 누적 인용 수를 각각 반영 |
| AI 주제 적합성 | 3.0 | 분야 가중치 최댓값과 LLM, 추론, 에이전트 등 키워드 점수 |
| 개발자 관심 | 1.5 | 코드 공개, 도구 사용, 메모리, 지연 시간, 배포 등 |
| 학술 신호 | 1.8 | 벤치마크, 데이터셋, 실험, 증명 등 최대 1.5점에 초록 800자 이상이면 0.3점 추가 |
| 오픈 웨이트와 주요 연구조직 | 4.0 | 조직 및 모델명과 가중치 공개 관련 표현을 각각 최대 2.5점으로 계산한 뒤 합계에 상한 적용 |

7개 항목의 합계는 최대 **17.3점**이다. 총점을 소수 둘째 자리까지 반올림하고 동점이면 인용 수, 저자 최고 h-index, 최초 게시 시각 순으로 큰 값을 우선한다. 최대 5편을 선정하며 후보가 없으면 문서와 처리 이력을 갱신하지 않는다.

NVIDIA, Qwen, DeepSeek, Kimi, GPT-OSS, `open weights`, `checkpoint` 등은 제목과 초록에 해당 표현이 있을 때 가산점을 준다. 저자 소속이나 실제 가중치 공개 여부를 별도로 검증하지 않는다. 점수는 해당 실행의 후보를 비교하는 데 사용한다.

## PDF 본문 분석과 Figure 추출

### 본문을 모델에 전달하는 방법

[분석기](https://github.com/synabreu/arxiv-wiki/blob/main/src/arxiv_wiki/analyzer.py)는 PyMuPDF로 각 페이지의 텍스트를 읽고 줄바꿈과 공백을 정리한 뒤 페이지 번호를 붙인다. 모델에는 제목, 저자, 분야, 초록과 함께 **최대 120,000자의 본문 텍스트**를 보낸다.

- 추출문이 한도 이내이면 전부 사용한다. 한도를 넘으면 앞 45,000자, 실험과 평가, 결과, 한계 등 키워드 주변의 발췌문, 끝 25,000자를 순서대로 합친 뒤 한도에서 자른다. 발췌 구간은 서로 겹칠 수 있다.
- 일일 분석 중 PDF 다운로드나 텍스트 추출에서 예외가 발생하면 초록을 사용하고 예외 종류를 프롬프트에 기록한다. OCR 단계는 없으며 빈 문자열만 반환되면 초록 대체 분기가 실행되지 않는다.
- `client.responses.parse(..., text_format=PaperAnalysis)`로 [Pydantic 스키마](https://github.com/synabreu/arxiv-wiki/blob/main/src/arxiv_wiki/models.py)에 맞춘 한국어 응답을 받는다. API 호출이 실패하거나 `output_parsed`가 없으면 일일 작업은 문서 작성 전에 중단된다.

상세 문서에는 한 문장 요약, 연구 문제, 핵심 기여, 접근 방법, 주요 결과, 한계, 개발자 관점과 근거 범위를 표시한다. 스키마의 `keywords`는 상세 문서에 별도로 표시하지 않는다. 근거 범위는 모델이 작성하므로 PDF 추출 성공 여부를 판정하는 실행 로그로 사용할 수 없다.

### Figure를 고르는 방법

[Figure 추출기](https://github.com/synabreu/arxiv-wiki/blob/main/src/arxiv_wiki/figures.py)는 PDF를 페이지 순서로 탐색한다. 그림 이미지는 모델에 전달하지 않는다.

1. 텍스트 블록이 `Figure 1:` 또는 `Figure II.`와 같은 캡션으로 시작하는지 검사한다. `Fig.`, `Table`로 시작하는 블록은 제외한다.
2. 캡션 위쪽으로 페이지 높이의 최대 52%까지 살핀다. 가로 또는 세로가 100포인트 미만인 영역은 제외한다. 후보 영역과 겹치는 개별 이미지 면적이 영역의 3% 이상이거나 벡터 도형의 교차 면적 합이 4% 이상이면 채택한다.
3. 조건을 통과한 영역을 논문당 최대 3개까지 JPEG로 저장한다. 상세 문서에 캡션과 PDF 쪽수를 붙인다. 파일 번호는 추출 순서다.

캡션 위치로 영역을 추정하므로 주변 본문이 포함되거나 그림 일부가 잘릴 수 있다. 후보가 없거나 추출에 실패하면 그림 없이 문서를 생성한다. 본문 분석과 Figure 추출은 프로세스 안에서 URL 기준으로 최대 10건의 [PDF 캐시](https://github.com/synabreu/arxiv-wiki/blob/main/src/arxiv_wiki/pdf.py)를 공유한다.

## 로컬 실행

[패키지](https://github.com/synabreu/arxiv-wiki/blob/main/pyproject.toml)는 Python 3.11 이상을 지원한다. GitHub Actions는 Python 3.12를 사용한다. 다음은 Bash 기준 설치 절차다.

```bash
git clone https://github.com/synabreu/arxiv-wiki.git
cd arxiv-wiki
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

### OpenAI 호출 없이 시험하기

`--no-llm`으로 실행해도 외부 데이터 조회와 파일 쓰기가 발생한다. 아래 명령은 임시 디렉터리에서 실행하므로 저장소의 문서와 처리 이력이 유지된다. 기존 이력을 읽지 않으므로 실제 일일 선정 결과와 달라질 수 있다.

```bash
demo_dir="$(mktemp -d)"
(
  cd "$demo_dir" || exit 1
  arxiv-wiki --limit 1 --no-llm
)
echo "$demo_dir"
```

### 한국어 분석 생성하기

저장소 루트에서 실행하면 로컬의 `docs/`와 `data/last_run.json`이 갱신된다. CLI 자체는 Git 커밋이나 푸시를 수행하지 않는다. OpenAI API 사용료가 발생할 수 있다.

```bash
read -rs -p "OpenAI API key > " OPENAI_API_KEY
echo
export OPENAI_API_KEY
arxiv-wiki --lookback-hours 72 --max-results 50 --limit 5
```

분야는 `--categories cs.AI cs.CL`처럼 공백으로 구분한다. `SEMANTIC_SCHOLAR_API_KEY`는 선택 사항이다. 키가 없어도 학술 지표 조회를 시도한다.

| 실행 경로 | 모델 선택 방식 |
| --- | --- |
| 로컬 CLI | `--model` → 환경 변수 `OPENAI_MODEL` → 기본값 `gpt-5-mini` 순으로 적용 |
| 일일 생성 | `daily.yml`이 `OPENAI_MODEL`을 `gpt-6.1-terra`로 지정한다. 저장소 변수는 참조하지 않는다. |
| 기존 논문 재분석 | `reanalyze-pdf.yml`이 저장소 변수 `OPENAI_MODEL`을 사용한다. 미설정 시 `gpt-5-mini`를 사용한다. |

## 생성 파일과 처리 이력

| 기본 경로 | 역할 |
| --- | --- |
| `docs/index.md` | 사이트 홈과 버전 안내. 일일 생성 대상에서 제외된다. |
| `docs/latest.md` | 가장 최근에 생성한 논문 목록 |
| `docs/daily/YYYY-MM-DD.md` | 실행 환경의 `date.today()`를 기준으로 만든 날짜별 목록 |
| `docs/daily/index.md` | 날짜 역순 아카이브. 브라우저에서 논문 제목의 일부를 검색할 수 있다. |
| `docs/papers/<slug>.md` | 제목을 정규화한 파일명으로 저장한 상세 문서 |
| `docs/assets/papers/<slug>/figure-N.jpg` | 상세 문서에 삽입한 Figure |
| `data/last_run.json` | 실행 날짜, 이번에 선정한 ID(`papers`), 누적 ID(`seen_papers`) |

[Markdown 생성기](https://github.com/synabreu/arxiv-wiki/blob/main/src/arxiv_wiki/markdown.py)는 배포 후 이동할 수 있도록 내부 문서 링크를 `.html`로 작성한다. 같은 날짜에 새 후보를 다시 선정하면 그날의 목록은 새 결과로 덮어쓴다. `--output-dir`은 일별 목록 경로를 바꾸며 상세 문서와 최신 목록은 그 상위 디렉터리를 기준으로 저장한다. 이력 파일은 항상 현재 작업 디렉터리의 `data/last_run.json`을 사용한다.

## GitHub Actions와 Pages 배포

1. **Settings → Secrets and variables → Actions**에서 `OPENAI_API_KEY`를 Secret으로 등록한다. 필요하면 `SEMANTIC_SCHOLAR_API_KEY`도 Secret으로 등록한다. 기존 논문의 재분석 모델은 Variables에서 지정한다.
2. **Settings → Pages → Build and deployment**에서 `Deploy from a branch`를 선택하고 `main` 브랜치의 `/docs`를 게시 소스로 지정한다.
3. **Actions → Daily arXiv AI Wiki**에서 실행 기록을 확인한다. 일일 작업은 UTC 23시 10분, 한국 시간 다음 날 **오전 8시 10분**에 예약된다. 실제 시작 시각은 달라질 수 있다.
4. 일일 작업이 변경 파일을 커밋하면 해당 커밋의 `pages build and deployment` 기록을 확인한다. 이 저장소의 [빌드 로그](https://github.com/synabreu/arxiv-wiki/actions/runs/53084454033/job/164381490980)에서는 Jekyll이 `./docs`를 `./docs/_site`로 변환하고, [배포 작업](https://github.com/synabreu/arxiv-wiki/actions/runs/53084454033/job/164381768801)이 결과물을 게시했다.

**포크에서 배포가 누락될 때** [GitHub Pages 공식 문서](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)에 따르면 기본 `GITHUB_TOKEN`으로 푸시한 커밋은 Pages 빌드를 트리거하지 않는다. 생성 작업만 성공했다면 동일한 커밋에 대한 Pages 실행 기록과 게시 소스를 확인한다.

### 워크플로별 역할

네 워크플로는 모두 수동 실행을 지원하며 `contents: write`를 요청한다. 일일 작업은 동시 실행을 제한하고 기존 실행을 취소하지 않는다. 문서 생성 단계의 제한 시간은 30분이다.

| 워크플로 | 자동 실행 조건 | 처리 내용 |
| --- | --- | --- |
| [daily.yml](https://github.com/synabreu/arxiv-wiki/blob/main/.github/workflows/daily.yml) | 매일 `10 23 * * *` UTC | 최대 50편을 조회하고 5편까지 분석한 뒤 변경 파일을 자동 커밋한다. |
| [reanalyze-pdf.yml](https://github.com/synabreu/arxiv-wiki/blob/main/.github/workflows/reanalyze-pdf.yml) | 해당 YAML 변경 푸시 | 기존 상세 문서의 PDF 링크로 분석을 다시 수행한다. 기본 대상은 전체 상세 문서다. |
| [enrich-visuals.yml](https://github.com/synabreu/arxiv-wiki/blob/main/.github/workflows/enrich-visuals.yml) | Figure 코드, 보강 스크립트, 패키지 설정 또는 해당 YAML 변경 푸시 | 기존 논문에서 Figure를 다시 추출하고 상세 문서와 이미지를 갱신한다. |
| [migrate-legacy.yml](https://github.com/synabreu/arxiv-wiki/blob/main/.github/workflows/migrate-legacy.yml) | `main`에 마이그레이션 스크립트 변경 푸시 | 2026년 8월 4일과 5일의 구형 문서를 변환한다. 최신 목록과 아카이브도 다시 쓰므로 일상적인 갱신에는 사용하지 않는다. |

[arXiv 요청 모듈](https://github.com/synabreu/arxiv-wiki/blob/main/src/arxiv_wiki/arxiv_http.py)은 같은 호스트에 최소 3초 간격으로 요청한다. 호출 제한, 일시적 서버 오류, 시간 초과와 연결 오류에는 최초 요청을 포함해 최대 5회 시도한다. `Retry-After`를 우선 적용하고, 값이 없으면 지수 백오프에 임의 지연을 더한다.

## 변경 내역

[2027년 1월 2일 기준 소스](https://github.com/synabreu/arxiv-wiki/tree/37d5f274eda42aab171a570bd61a46e0277a808d)의 패키지 버전은 `0.3.0`이다. [기존 README](https://github.com/synabreu/arxiv-wiki/blob/37d5f274eda42aab171a570bd61a46e0277a808d/README.md)는 PDF 분석을 향후 기능으로 소개하고 일일 작업의 기본 모델을 `gpt-5-mini`로 안내했다. 생성 파일 목록에는 논문별 상세 문서와 Figure 경로가 빠져 있었다. 이번 문서에서는 본문 발췌와 초록 대체 조건, Figure 처리, 선정 기준, 실행 경로별 모델 설정과 배포 절차를 반영했다.

| 날짜 | 주요 변경 |
| --- | --- |
| 2027-01-02 | [다음 일일 갱신](https://github.com/synabreu/arxiv-wiki/commit/37d5f274eda42aab171a570bd61a46e0277a808d)으로 최신 목록이 교체됐다. 1월 1일 결과는 날짜별 아카이브에 남아 있다. |
| 2027-01-01 | [일일 발행](https://github.com/synabreu/arxiv-wiki/commit/24959b0bc926a3eb5aa067c0c264e4dc1fe9db3b)으로 논문 5편과 Figure 14개를 추가했다. 소스 코드, 워크플로와 README는 그대로 유지됐다. |
| 2026-12-13 | [일일 분석 모델](https://github.com/synabreu/arxiv-wiki/commit/da0fbe70181e98ea171c2b7726f3d229569261af)을 `gpt-6.1-terra`로 변경했다. |
| 2026-08-11 | [v0.3.0](https://github.com/synabreu/arxiv-wiki/commit/3e044489606934a7b0c0e2c2838e3a61e0df2750)에서 arXiv 요청 제어, PDF 캐시 공유와 일일 작업 동시 실행 제한을 반영했다. |
| 2026-08-07 | v0.2.0에서 [오픈 웨이트 관련 가중치](https://github.com/synabreu/arxiv-wiki/commit/204020f6ce33a33efe7d915b53fc8b7409a212c9)를 추가했다. 같은 날 [제목 검색](https://github.com/synabreu/arxiv-wiki/commit/403d9c77e74ec369256c57243411f76579518ad0)과 Pages용 HTML 링크도 적용했다. |
| 2026-08-05 | [Figure 추출](https://github.com/synabreu/arxiv-wiki/commit/0d5b1bd6c3579b899af506dd4d78ab25ab856c55)과 [PDF 본문 분석](https://github.com/synabreu/arxiv-wiki/commit/e2e3d893d8369c116b24003a25d45b8e5e721759)을 구현했다. |

## 개발 및 테스트

```bash
python -m pip install -e ".[dev]"
pytest -q
ruff check src tests
```

## 라이선스

프로젝트 코드는 [MIT 라이선스](https://github.com/synabreu/arxiv-wiki/blob/main/LICENSE)를 따른다. 원문 PDF는 저장소에 재배포하지 않는다. 상세 문서에 포함된 Figure는 원 논문에서 추출한 자료이므로 재사용 시 해당 논문의 라이선스와 출처 표시 조건을 확인한다.
