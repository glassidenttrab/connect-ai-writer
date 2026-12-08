# `connect-ai-writer` 시스템 부족한 부분 점검 및 최우선 수정 과제

- **점검 일시**: 2026-12-08
- **점검 기준**: 실제 코드베이스 정적 분석 + `npm test`, `node bin/cli.mjs doctor` 실행 결과

---

## 1. 부족한 부분 종합 체크리스트

| 우선순위 | 영역 | 현재 상태 / 문제점 | 근거 위치 |
|---|---|---|---|
| **P0 (긴급)** | **Windows 테스트 실행 불가** | `tests/run.mjs`에서 Windows 절대 경로를 `pathToFileURL()` 없이 동적 `import()` 하여 `ERR_UNSUPPORTED_ESM_URL_SCHEME` 발생 | [tests/run.mjs](file:///f:/ProJectHome/connect-ai-writer/tests/run.mjs#L13) |
| **P0 (긴급)** | **패키지 의존성 미설치** | `node_modules`가 없어 `sharp` 등을 불러오지 못해 `doctor`, `build`, `demo` 등 핵심 명령 실행 불가 | [lib/doctor.mjs](file:///f:/ProJectHome/connect-ai-writer/lib/doctor.mjs#L20) |
| **P1 (높음)** | **Windows 브라우저 탐색 폴백** | `findChrome()` 내 PATH 탐색이 `spawnSync('which', ...)`로 고정되어 Windows 환경에서 `where` 분기가 누락됨 | [lib/chrome.mjs](file:///f:/ProJectHome/connect-ai-writer/lib/chrome.mjs#L22) |
| **P1 (높음)** | **라이브 포스팅 검증 미비** | `post.mjs`에서 `x`는 라이브 계정 미테스트(`not tested on a live account yet`), `threads`/`naver`의 `--publish`도 신규 상태 | [lib/post.mjs](file:///f:/ProJectHome/connect-ai-writer/lib/post.mjs#L16) |
| **P1 (높음)** | **플랫폼 규격 미검증 다수** | `naver`, `instagram`, `tistory`, `brunch`, `newsletter`, `article` 6종이 `verified: false` 상태 | [platforms.json](file:///f:/ProJectHome/connect-ai-writer/platforms.json#L53) |
| **P2 (보통)** | **비-macOS 인물 포커스 부재** | `findPeople()` 얼굴 인식 크롭이 macOS(`swift` + Apple Vision)에만 구현되어 Windows/Linux에서는 항상 중앙 크롭으로 동작 | [lib/focus.mjs](file:///f:/ProJectHome/connect-ai-writer/lib/focus.mjs#L17-L22) |
| **P2 (보통)** | **자동 포스팅 지원 플랫폼 제한** | `threads`, `x`, `naver`만 브라우저 자동 입력(`ego`) 지원; `linkedin`, `instagram`, `tistory`, `brunch`, `newsletter`는 `handoff` 전용 | [platforms.json](file:///f:/ProJectHome/connect-ai-writer/platforms.json#L108) |
| **P2 (보통)** | **CI/CD 워크플로우 부재** | `.github/workflows`가 없어 Push/PR 시 Windows·macOS·Linux 교차 테스트 및 `dogfood` 검증이 자동화되지 않음 | 프로젝트 루트 |

---

## 2. 최우선 수정 과제 (P0 -> P1 순서)

### 최우선 1순위: `tests/run.mjs` Windows ESM 동적 Import 수정
- **원인**: Windows에서 `import('F:\\ProJectHome\\...')` 형태는 `ERR_UNSUPPORTED_ESM_URL_SCHEME` 오류로 즉시 실패합니다.
- **수정 대상**: [tests/run.mjs](file:///f:/ProJectHome/connect-ai-writer/tests/run.mjs)
  - 9행: `import {fileURLToPath, pathToFileURL} from 'node:url';` 로 변경
  - 13행: `const imp = (f) => import(pathToFileURL(path.join(KIT, f)).href);`
  - 310, 312, 314행: `tests/naver.mjs`, `tests/skills.mjs`, `tests/v03.mjs` 동적 `import()`에도 모두 `imp(...)` 또는 `pathToFileURL(...)` 적용
- **기대 효과**: Windows 환경에서도 `npm test` 전체 스위트 정상 실행 가능.

### 최우선 2순위: 프로젝트 의존성 설치 및 환경 진단 통과 (`npm install` & `doctor`)
- **조치**:
  1. `npm install` 실행 (`sharp`, `marked`, `linkedom`, `@mozilla/readability` 설치)
  2. `node bin/cli.mjs doctor` 재실행하여 Chrome, `ffmpeg`, `yt-dlp`, ELDO(`cab`) 상태 점검
  3. `npm run demo` 실행으로 전체 파이프라인 E2E 동작 확인

### 최우선 3순위: `lib/chrome.mjs` Windows PATH 탐색 보완
- **원인**: `CANDIDATES.win32`의 기본 설치 경로(`Program Files`, `LOCALAPPDATA`)에 브라우저가 없고 PATH에만 등록된 경우 `spawnSync('which', ...)`가 Windows에서 실패합니다.
- **수정 방향**: `process.platform === 'win32' ? 'where' : 'which'` 분기 적용 (`lib/source.mjs`, `lib/engines.mjs`와 동일한 패턴으로 통일).

### 후속 고도화 과제 (P1~P2)
1. **라이브 계정 E2E 검증**: `x` 플랫폼 초안 저장 및 `threads`/`naver` `--publish` 흐름 실계정 테스트 후 [lib/post.mjs](file:///f:/ProJectHome/connect-ai-writer/lib/post.mjs#L16)의 `TESTED` 상태 갱신.
2. **GitHub Actions CI 구축**: `.github/workflows/ci.yml` 추가하여 `ubuntu-latest`, `windows-latest`, `macos-latest` 환경에서 `npm test` 및 `npm run dogfood` 자동 실행.
3. **비-macOS 얼굴 인식 옵션 검토**: Windows/Linux 환경에서도 `x=0.3` 수동 지정 외에 경량 로컬 인물/얼굴 감지 대안 지원 여부 검토.
