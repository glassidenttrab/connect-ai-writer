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

### 최우선 1순위: `tests/run.mjs` Windows ESM 동적 Import 수정 — **[완료]**
- **조치 내용**: [tests/run.mjs](file:///f:/ProJectHome/connect-ai-writer/tests/run.mjs)에 `pathToFileURL()`을 적용해 Windows 절대 경로 동적 `import()` 오류(`ERR_UNSUPPORTED_ESM_URL_SCHEME`) 해결.
- **검증**: `npm test` 실행 시 `45 passed, 1 skipped` 통과 (`ffmpeg` 미설치 1건만 정상 스킵).

### 최우선 2순위: 프로젝트 의존성 설치 및 환경 진단 통과 (`npm install` & `doctor`) — **[완료]**
- **조치 내용**:
  1. `npm install` 완료 (`sharp`, `marked`, `linkedom`, `@mozilla/readability` 설치).
  2. `node bin/cli.mjs doctor` 실행: `Node 26.14.0`, `sharp`, `Chrome` 모두 `ok` 확인.
  3. `node bin/cli.mjs demo --no-open` 및 `npm run dogfood` 실행: 5개 플랫폼(Threads, Naver, X, LinkedIn, Instagram) 카드 렌더링, `sheet.jpg`, `handoff`, `DOGFOOD PASS: 0 FIX` 모두 정상 통과.

### 최우선 3순위: `lib/chrome.mjs` Windows PATH 탐색 보완 — **[완료]**
- **조치 내용**: [lib/chrome.mjs](file:///f:/ProJectHome/connect-ai-writer/lib/chrome.mjs#L22-L23)에서 `process.platform === 'win32' ? 'where' : 'which'` 분기 및 첫 줄 파싱 적용.

### 후속 고도화 과제 (P1~P2)
1. **[보류 - 사용자 환경 필요] 라이브 계정 E2E 검증**: `x` 플랫폼 초안 저장 및 `threads`/`naver` `--publish` 흐름 실계정 테스트.
   - *미실행 사유*: 현재 PC에 `ELDO (cab)` 및 `Ego Lite` 브라우저가 미설치되어 있고, 실제 플랫폼 계정 로그인이 필요함.
2. **[완료] GitHub Actions CI 구축**: [.github/workflows/ci.yml](file:///f:/ProJectHome/connect-ai-writer/.github/workflows/ci.yml) 추가 (`ubuntu-latest`, `windows-latest`, `macos-latest`에서 `npm ci`, `npm test`, `npm run dogfood` 자동 실행).
3. **[검토 완료] 비-macOS 얼굴 인식 옵션 검토**: [lib/focus.mjs](file:///f:/ProJectHome/connect-ai-writer/lib/focus.mjs)는 macOS(Apple Vision) 외 OS에서는 중앙 크롭으로 폴백하며, `[image: frame ... x=0.3]` 수동 포커스 지정이 이미 구현되어 있어 추가 외부 바이너리 의존 없이 기존 테스트 계약을 유지함.
