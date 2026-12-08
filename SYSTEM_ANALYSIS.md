# `connect-ai-writer` 시스템 아키텍처 및 상세 분석 보고서

- **분석 일시**: 2026-12-08
- **프로젝트 버전**: `0.3.1` (`package.json` 기준)
- **런타임 요구사항**: Node.js `>=20.19` (ESM `"type": "module"`)
- **라이선스**: MIT + Commons Clause (`LICENSE`, `NOTICE.md`)

---

## 1. 시스템 개요

`connect-ai-writer`는 **1인 사업가 및 크리에이터를 위한 AI 글쓰기 자동화 에이전트 키트**입니다.  
하나의 원본 소스(동영상, 자막, 메모, YouTube 링크, 웹페이지, 리서치 폴더)를 입력받아, 여러 텍스트/SNS 플랫폼 규격에 맞는 초안 작성, 실제 자료 기반 이미지/카드 생성, 숫자·인용·방향성 검증, AI 문체(번역투/상투어) 탐지, 브라우저 임시저장/게시, 타 에이전트(`connect-ai-motion`, `connect-ai-marketer`) 핸드오프까지 일관된 파이프라인으로 처리합니다.

### 핵심 설계 철학
1. **팩트 기반 엄격성**: 소스에 없는 숫자·인용·날짜·약속을 허용하지 않으며, 증감 방향성(`늘었다`/`줄었다`) 충돌까지 검사합니다.
2. **실제 자료 기반 시각화**: 가짜 인물·가짜 스크린샷·허위 수치를 생성하지 않고, 영상 프레임 추출, 인용 카드, 숫자 카드, 단계 다이어그램, 사용자 제공 파일만 사용합니다.
3. **안전한 브라우저 자동화**: 기본 동작은 **임시저장(Draft)**까지이며, `--publish`가 명시되고 SHA-256 검증 봉인(`check.json`)이 유효한 경우에만 게시를 수행합니다.

---

## 2. 디렉토리 및 모듈 구조

```text
connect-ai-writer/
├── bin/
│   └── cli.mjs                 # CLI 통합 진입점 (명령어 라우팅 및 옵션 파싱)
├── lib/                        # 핵심 비즈니스 로직 (33개 파일)
│   ├── run.mjs                 # start / build 메인 오케스트레이터 및 handoff 생성
│   ├── config.mjs              # 설정 로더 (platforms, rules, banned, theme, writer.config)
│   ├── source.mjs              # 소스 파서 (.srt, .vtt, .txt, .md, 영상, YouTube, URL)
│   ├── web.mjs                 # 웹페이지 본문 추출 (@mozilla/readability + linkedom)
│   ├── brief.mjs               # 에디토리얼 브리프 템플릿 생성/검증/HTML 렌더링
│   ├── plan.mjs                # 제목 및 첫 줄(Hook) 템플릿 및 점수화
│   ├── research.mjs            # 다중 출처 수집, facts.md 검증 및 research.html 생성
│   ├── trends.mjs              # Google Trends RSS, 검색 자동완성, Wikipedia 조회수, 브라우저 리스닝
│   ├── voice.mjs               # 사용자 자막 기반 말투표(voice.md) 추출
│   ├── writer.mjs              # 외부 headless writer CLI(--writer) 실행기
│   ├── check.mjs               # 플랫폼 규격, 숫자/인용/방향성, 금지어/이모지 검증
│   ├── humanize.mjs            # 한국어 번역투/AI 문체 탐지 및 전후 사실 보존 비교
│   ├── images.mjs              # [image: ...] 지시어 처리 및 플랫폼 규격 리사이즈
│   ├── cards.mjs               # quote / stat / title / steps 카드 HTML/스크린샷 생성
│   ├── frames.mjs              # ffmpeg 기반 영상 선명 프레임 추출
│   ├── focus.mjs               # 이미지 크롭 포커스 처리
│   ├── chrome.mjs              # 로컬 Chrome/Edge/Chromium 탐색 및 헤드리스 캡처
│   ├── scenes.mjs              # 코드 기반 SVG 일러스트레이션 엔진 (동화책 등)
│   ├── story.mjs               # 아동 그림책(동화) 파싱, 연령별 검증, book.html/PDF 빌드
│   ├── preview.mjs             # 플랫폼별 preview.html, 통합 index.html, sheet.jpg 생성
│   ├── seal.mjs                # check.json SHA-256 무결성 봉인 및 검증
│   ├── post.mjs                # Threads / X / Naver Blog 브라우저 자동 입력/임시저장/게시
│   ├── ego.mjs                 # ELDO(cab) / Ego Lite(ego-browser) Node.js 런타임 브릿지
│   ├── browser.mjs             # 브라우저 실행기 선택(cab 우선, ego 폴백) 및 상태 확인
│   ├── engines.mjs             # 연계 에이전트(motion, video-motion, product-photo, marketer) 탐색/연동
│   ├── install.mjs             # 에이전트 스킬(Claude Code, Codex, Antigravity, Cursor) 설치/제거
│   ├── doctor.mjs              # 실행 환경(Node, sharp, Chrome, ffmpeg, yt-dlp, ELDO/Ego) 진단
│   ├── banner.mjs / name.mjs / tool.mjs / face.swift / brand.json
├── skill/                      # AI 에이전트용 스킬 정의 (SKILL.md 및 skills/*.md 11종, assets)
├── themes/                     # 카드/미리보기 테마 (default.json, paper.json)
├── scripts/                    # dogfood.mjs, render-scholar.mjs, showcase.mjs, switch-license.mjs
├── tests/                      # 테스트 스위트 (run.mjs, skills.mjs, naver.mjs, v03.mjs)
├── examples/                   # 데모용 샘플 소스 및 포스트
├── platforms.json              # 9개 플랫폼 규격 및 톤 정의
├── rules.json                  # 검증 규칙 레벨 (fail / warn / off) 및 과장 표현 목록
├── banned.json                 # AI 투 금지/주의 표현 (ko / en)
└── humanize.json               # 휴머나이저 정규식 패턴 (번역투, 연출, 상투 문구, 부풀리기 등)
```

### 외부 패키지 의존성 (`package.json`)
| 패키지 | 버전 | 용도 |
|---|---|---|
| `@mozilla/readability` | `0.6.0` | 웹페이지 본문 추출 |
| `linkedom` | `0.18.14` | 경량 DOM 파서 (Readability 연동) |
| `marked` | `18.1.3` | 블로그용 `post.html` 마크다운 변환 |
| `sharp` | `0.35.5` | 이미지 리사이즈, 프레임 시트(`frames.jpg`, `sheet.jpg`) 합성 |

---

## 3. 핵심 파이프라인 및 동작 흐름

```mermaid
flowchart LR
    A["원본 소스 / 주제"] --> B["trends / research"]
    A --> C["start (source.json, brief.md)"]
    B --> C
    C --> D["brief --check / plan --score"]
    D --> E["post.md 작성 (AI 에이전트 / --writer)"]
    E --> F["humanize (AI 문체/사실 보존 검사)"]
    F --> G["build (이미지 생성 + check + seal + preview)"]
    G --> H["post --to threads|x|naver (ELDO / Ego Lite)"]
    G --> I["motion / handoff (connect-ai-motion / marketer)"]
```

### 주요 CLI 명령어 (`bin/cli.mjs`)
- **`demo`**: 예제(`examples/source/notes.md`)로 즉시 파이프라인 실행 및 `index.html` 생성 (Chrome/계정 불필요)
- **`start <source>`**: 소스 파싱 후 `out/<날짜>_<슬러그>/` 작업 폴더, `source.json`, `source.txt`, `frames.jpg`, `brief.md`, 플랫폼별 `post.md` 템플릿 생성
- **`brief [run] (--check)`**: 독자·목적·핵심 주장·공개 범위·다음 행동을 정의하는 `editorial-brief.md` 생성 및 검증
- **`plan [run] (--score)`**: 제목과 첫 줄(Hook) 후보 작성 및 점수 평가
- **`research` (`add` / `check`)**: 다중 웹/파일 출처 수집(`sources/S1.txt` 등) 및 `facts.md`의 모든 수치·인용을 원문과 대조 검증
- **`trends`**: Google Trends RSS, Google/YouTube/Naver 검색어 자동완성, Wikimedia 페이지뷰 API, (선택) Naver DataLab 및 ELDO/Ego Lite 브라우저 리스닝 수집
- **`voice <transcripts...>`**: 사용자 자막에서 종결어미/상용 표현/금지어를 추출해 `voice.md` 생성
- **`humanize <file> [--after]`**: `humanize.json` 패턴으로 1,000자당 AI 티 점수 산출 및 수정 전후 숫자·인용·고유명사·증감 방향성 보존 여부 확인
- **`build [run]`**: `[image: ...]` 렌더링(`images.mjs`), 전체 검증(`check.mjs`), SHA-256 봉인(`check.json`), `post.txt`/`post.html`/`post.json`/`preview.html`/`index.html`/`sheet.jpg`/`handoff/` 생성
- **`check [run] (--trace)`**: 텍스트 검증만 빠르게 수행 (`--trace` 시 모든 숫자의 출처 라인 추적)
- **`post [run] --to <platform>`**: `check.json` 봉인 무결성을 확인한 뒤 ELDO(`cab`) 또는 Ego Lite(`ego-browser`)를 통해 편집기에 입력 및 임시저장 (기본) 또는 게시(`--publish`)
- **`story` / `motion` / `engines` / `doctor` / `install-skill`**: 그림책 동화 제작, `connect-ai-motion` 연동 영상 스크립트/렌더링, 환경 진단, 에이전트 스킬 설치

---

## 4. 지원 플랫폼 및 검증 체계

### 지원 플랫폼 (`platforms.json`)
| 키 | 플랫폼 | 유형(`kind`) | 글자 제한 | 이미지 규격 | 이미지 수 | 포스팅 방식 |
|---|---|---|---|---|---|---|
| `threads` | Threads | `chain` (최대 10개) | 500자 | 1080x1350 (4:5) | 1~10 | `ego` (브라우저) |
| `naver` | Naver blog | `article` | 800~20,000자 | 1600x900 (16:9) | 3~30 | `ego` (브라우저) |
| `x` | X | `chain` (최대 8개) | 280 (`x-weighted`) | 1600x900 (16:9) | 1~4 | `ego` (브라우저) |
| `linkedin` | LinkedIn | `single` | 3,000자 | 1200x1200 (1:1) | 1~20 | `handoff` |
| `instagram` | Instagram | `carousel` | 2,200자 | 1080x1350 (4:5) | 1~20 | `handoff` |
| `tistory` | Tistory (선택) | `article` | 800~30,000자 | 1600x900 (16:9) | 3~30 | `handoff` |
| `brunch` | Brunch (선택) | `article` | 800~30,000자 | 1600x900 (16:9) | 2~30 | `handoff` |
| `newsletter` | Newsletter (선택) | `article` | 500~8,000자 | 1200x630 (1.91:1) | 1~10 | `handoff` |
| `article` | Long-form article (선택) | `article` | 2,500~40,000자 | 1600x900 (16:9) | 2~30 | - |

### 검증 규칙 (`rules.json`, `lib/check.mjs`)
- **`fail` 레벨**: `numbersInSource`(출처에 없는 숫자), `quotesInSource`(출처와 다른 인용문), `limits`(글자/이미지/파트 수 초과), `bannedPhrases`, `emoji`, `cornerBrackets`(`「」『』`), `emDash`(`—―`), `noImages`, `placeholder`, `email`, `sources`
- **`warn` 레벨**: `claimWords`(과장 표현), `watchPhrases`, `firstPartImage`, `generatedImages`, `hooks`(첫 줄 길이), `seo`(제목 길이, 소제목 수, 키워드 배치)
- **방향성 충돌 검사 (`directionClashes`)**: 동일 숫자 주변의 증감 표현(예: 소스 `15% 증가` vs 포스트 `15% 감소`) 불일치 탐지

---

## 5. 보안 및 안전 아키텍처

1. **명령어 실행 격리 (`lib/config.mjs`)**:  
   `imageHook`, `writer` 같은 로컬 명령어 실행 설정은 프로젝트/실행 폴더 내 `writer.config.json`에서 의도적으로 무시(`_ignored`)하며, 오직 사용자 홈 디렉토리(`~/.connect-ai/connect-ai-writer/writer.config.json`) 또는 CLI 플래그로만 허용합니다.
2. **파일 접근 경계 (`lib/images.mjs`)**:  
   `localFile()`은 심볼릭 링크를 해석한 실제 경로(`realpathSync`)가 현재 `runDir` 내부이거나 사용자가 명시적으로 전달한 `--files` / 원본 소스 경로에 속한 경우에만 접근을 허용합니다.
3. **HTML 새니타이징 (`lib/run.mjs`)**:  
   `articleHtml()` 생성 시 `script`, `iframe`, `svg` 등 위험 태그와 `on*` 이벤트 핸들러, 비허용 스킴(`javascript:` 등)을 `sanitizeHtml()`로 제거합니다.
4. **무결성 봉인 (`lib/seal.mjs`, `lib/post.mjs`)**:  
   `build` 시 `post.md`, `post.json` 및 참조된 이미지 파일들의 SHA-256 해시를 `check.json`에 기록하며, `post` 실행 시 해시가 일치하고 실패(`fail`)가 없는 경우에만 브라우저 입력을 진행합니다.
5. **작업 공간 격리 (`lib/ego.mjs`)**:  
   브라우저 자동화 시 매 실행마다 고유한 새 `taskSpace`를 생성해 작업한 뒤 종료하며, 로그인/비밀번호/인증코드는 절대 자동 입력하지 않습니다.

---

## 6. 현재 로컬 환경 점검 및 발견된 이슈

분석 과정에서 실제 진단 및 테스트 명령을 실행하여 확인한 현재 상태입니다.

1. **의존성 미설치 (`node_modules` 부재)**:
   - `node bin/cli.mjs doctor` 실행 시 `Cannot find package 'sharp' imported from F:\ProJectHome\connect-ai-writer\lib\frames.mjs` 오류 발생.
   - 사용 전 `npm install` 실행이 필요합니다.
2. **Windows 환경 테스트 호환성 이슈 (`tests/run.mjs`)**:
   - `npm test` 실행 시 Node.js `v26.14.0` (Windows) 환경에서 `ERR_UNSUPPORTED_ESM_URL_SCHEME` (`Received protocol 'f:'`) 발생.
   - 원인: `tests/run.mjs` 13행 `const imp = (f) => import(path.join(KIT, f));`에서 Windows 절대 경로를 `pathToFileURL()` 변환 없이 동적 `import()`에 전달함.
3. **Git 원격 저장소 SSL 설정**:
   - 시스템 기본 `schannel` 백엔드에서 루트 인증서 오류(`SEC_E_UNTRUSTED_ROOT`)가 발생하여, 로컬 저장소 `.git/config`에 `http.sslbackend = openssl`을 적용해 `origin/main`과 동기화 완료된 상태입니다.
