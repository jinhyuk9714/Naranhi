# Naranhi

Naranhi는 웹페이지와 YouTube 자막을 원문과 번역문으로 함께 볼 수 있게 만드는 브라우저 확장 프로그램입니다. Chrome/Edge MV3 확장, 번역 엔진 패키지, DeepL 프록시, YouTube 자막 안정화 로직을 pnpm monorepo로 구성했습니다.

## 문제 의식

웹페이지 번역은 문맥을 잃기 쉽고, 영상 자막 번역은 ASR 갱신과 재생 상태에 따라 깜빡이거나 어긋나기 쉽습니다. Naranhi는 원문을 유지한 채 번역을 주입하고, 선택 영역과 YouTube 자막처럼 사용 맥락이 다른 번역 흐름을 각각 분리해 다룹니다.

## 주요 기능

- 웹페이지 원문/번역 병행 표시 토글
- Readability 기반 콘텐츠 블록 추출과 안전한 DOM 주입
- IntersectionObserver 기반 visible-only 점진 번역 큐
- 선택 영역 번역 컨텍스트 메뉴
- popup, sidepanel, content script 간 설정 동기화
- YouTube watch 페이지 자막 토글과 상태 메시지
- ASR 자막 재번역, seek, pause, resume 상황의 렌더 안정화
- DeepL, OpenAI, Google 번역 엔진 패키지와 fallback manager
- DeepL 키를 브라우저에 직접 두지 않기 위한 로컬 프록시

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| 확장 | WXT, Chrome/Edge MV3, React |
| 패키지 관리 | pnpm workspace, Turborepo |
| UI | React, Tailwind CSS, Zustand |
| 번역 엔진 | DeepL, OpenAI, Google Translate API/무료 엔드포인트 래퍼 |
| 프록시 | Node.js, TypeScript |
| 테스트 | Vitest |

## 프로젝트 구조

```text
Naranhi/
├── apps/
│   ├── extension/         # WXT 기반 브라우저 확장
│   └── proxy/             # DeepL 요청을 중계하는 로컬 프록시
├── packages/
│   ├── core/              # 메시지, 설정, 번역 타입
│   ├── engines/           # DeepL/OpenAI/Google 엔진과 fallback
│   ├── ui/                # 공유 UI 컴포넌트
│   └── youtube/           # 자막 파싱, ASR 안정화, 렌더 정책
├── docs/                  # 아키텍처, 테스트, 보안/개인정보 문서
└── turbo.json
```

## 로컬 실행

의존성을 설치합니다.

```bash
pnpm install
```

DeepL 프록시를 실행합니다.

```bash
cd apps/proxy
DEEPL_AUTH_KEY="$DEEPL_AUTH_KEY" pnpm dev
```

확장을 빌드합니다.

```bash
pnpm --filter @naranhi/extension build
```

Chrome/Edge 확장 관리 화면에서 아래 경로를 로드합니다.

```text
apps/extension/.output/chrome-mv3
```

개발 모드가 필요하면 확장 개발 서버를 실행한 상태에서 `chrome-mv3-dev` 산출물을 사용합니다.

```bash
pnpm --filter @naranhi/extension dev
```

## 설정

확장 설정 화면에서 DeepL Proxy URL을 지정합니다. 로컬 기본값은 다음과 같습니다.

```text
http://localhost:8787
```

프록시가 실행 중인지 확인하려면 다음 명령을 사용합니다.

```bash
curl -i http://localhost:8787/health
```

## 검증

```bash
pnpm lint
pnpm test
pnpm build
```

## 현재 범위

이 저장소는 웹페이지 번역, 선택 번역, YouTube 자막 이중 표시를 v1 후보 범위로 다룹니다. 사이트별 규칙, 언어별 프로필, 문서 업로드 번역, 클라우드 과금 플로우는 현재 README 기준 범위에 포함하지 않습니다.
