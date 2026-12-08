# Youil System

유일시스템의 Astro 정적 웹사이트. 영어(`/`)와 한국어(`/ko`)를 지원합니다.

## 시작하기

`.nvmrc`의 Node.js 버전과 npm을 사용합니다.

```bash
nvm install
nvm use
npm ci
cp .env.example .env
npm run dev
```

개발 서버는 `http://localhost:4321`에서 열립니다. 검색엔진 인증 환경변수는 [예제 설정](.env.example)을, Claude Code와 Codex 설정은 [설치 가이드](docs/setup.md)를 참고하세요.

## 명령어

| 명령어 | 용도 |
| --- | --- |
| `npm run dev` | 개발 서버 |
| `npm run check` | 타입·템플릿 검사 |
| `npm run build` | 검사 후 정적 빌드 |
| `npm run preview` | 빌드 결과 미리보기 |
| `npm run format` | 코드 포맷 |

## 구조

| 경로 | 역할 |
| --- | --- |
| [`src/`](src/) | Astro 페이지, 컴포넌트, 번역, 스타일, 이미지 |
| [`public/`](public/) | 빌드 결과에 복사되는 영상과 파비콘 |
| [`docs/`](docs/) | 개발 환경과 도구 설정 문서 |
| [`scripts/`](scripts/) | 개발 보조 스크립트 |
| [`.github/workflows/`](.github/workflows/) | GitHub Actions 빌드 검사 |
| [`AGENTS.md`](AGENTS.md) | Claude Code와 Codex가 함께 읽는 프로젝트 규칙 |

`node_modules/`, `dist/`, `.astro/`, 실제 `.env`와 개인 설정은 제외합니다. `package-lock.json`은 커밋합니다.

## Git 작업 흐름

`main`은 배포 기준 브랜치이고 `dev`는 기능을 통합해 검증하는 브랜치입니다.

1. 최신 `dev`에서 `작업유형/도메인/작업명` 형식으로 브랜치를 만듭니다. 예시는 `feat/home/hero-layout`, `feat/gearbox/product-detail`, `fix/support/inquiry-link`입니다.
2. 작업 브랜치에서 `dev`로 PR을 열고 빌드 검사 통과 후 **Squash and merge**로 병합합니다.
3. 배포할 변경이 준비되면 `dev`에서 `main`으로 PR을 열고 빌드 검사 통과 후 **Create a merge commit**으로 병합합니다.

커밋 메시지는 Conventional Commits 형식을 사용합니다. 여러 작업을 동시에 진행할 때는 작업별 브랜치와 Git worktree를 사용합니다.

## 배포

`npm ci` 후 `npm run build`를 실행하고 `dist/`를 정적 호스팅에 배포합니다. 운영 환경에 Node.js는 필요하지 않습니다. 도메인은 `astro.config.mjs`의 `site`에서 관리합니다. CI는 빌드만 검사하며 배포는 별도로 설정합니다.
