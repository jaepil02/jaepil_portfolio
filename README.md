# 이재필 개발자 포트폴리오

경력과 프로젝트를 소개하는 개인 웹사이트와, 그 내용을 바탕으로 질문에 답하는 AI 챗봇입니다.

> **핵심 설계:** 웹사이트는 Vercel에서 독립적으로 제공하고, AI 추론만 맥북에서 수행합니다.
> 챗봇이 멈춰도 포트폴리오의 모든 핵심 정보는 그대로 볼 수 있습니다.

**현재 상태:** 1단계 진행 중. Next.js 초기 세팅까지 마쳤으며, 아래 화면과 챗봇은 설계 기준의 구현 예정 내용입니다.

[주요 기능](#주요-기능) · [기술 스택](#기술-스택) · [아키텍처](#아키텍처) · [시작하기](#시작하기) · [로드맵](#로드맵) · [설계서](<./포트폴리오 설계서.md>)

## 주요 기능

| 기능 | 설명 |
|---|---|
| 포트폴리오 | 자기소개, 경력, 기술 스택, 프로젝트 목록과 상세, 시연 영상, 연락처 |
| 콘텐츠 관리 | MDX 파일을 단일 원본으로 사용하고, 빌드할 때 형식을 검증 |
| AI 챗봇 | 공개된 콘텐츠만 근거로 답변하고 관련 프로젝트 링크를 함께 제공 |
| 오프라인 대응 | AI 서버가 꺼져 있으면 정적 FAQ로 대체 |

### 화면 구성

| 경로 | 내용 |
|---|---|
| `/` | 소개, 주요 경력, 대표 프로젝트, 빠른 연락 |
| `/about` | 전체 경력, 역량과 기술 경험 |
| `/projects` | 프로젝트 목록, 분야별 필터 |
| `/projects/[slug]` | 담당 범위, 문제 해결 과정, 스크린샷, 영상 |
| `/contact` | 공개 연락 수단 |

챗봇은 모든 화면에서 접고 펼칠 수 있는 패널로 제공합니다.

## 기술 스택

| 영역 | 기술 | 상태 |
|---|---|---|
| 웹 | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 | 적용 |
| 콘텐츠 | MDX, Frontmatter, Zod | 예정 |
| 배포 | GitHub, Vercel | 예정 |
| AI 서버 | Python, FastAPI, Ollama, Qwen3.5 9B (초기 후보) | 예정 |
| 네트워크 | Cloudflare DNS, Tunnel, Access | 예정 |
| 영상 | YouTube 임베드 | 예정 |

## 아키텍처

```mermaid
flowchart LR
  Visitor["방문자"] -->|HTTPS| Web

  subgraph Vercel
    Web["Next.js 웹사이트"] --> Static["프로젝트 · FAQ"]
    Web --> API["/api/chat"]
  end

  API -->|서비스 토큰| CF["Cloudflare<br/>Access · Tunnel"]

  subgraph Mac["MacBook M4 Pro"]
    Gateway["FastAPI"] --> Ollama["Ollama · Qwen"]
  end

  CF --> Gateway
```

- **분리:** 웹페이지 표시와 빌드는 맥북이 꺼져 있어도 동작합니다.
- **접근 제한:** 브라우저는 Vercel API만 호출하며, FastAPI와 Ollama에 직접 접근할 수 없습니다.
- **정보 보호:** 검수를 마친 공개 문서만 챗봇에 전달하고, 질문과 답변 원문은 기본적으로 저장하지 않습니다.

## 시작하기

Node.js 20.9 이상이 필요합니다.

```bash
git clone -b develop https://github.com/jaepil02/jaepil_portfolio.git
cd jaepil_portfolio/ljp_portfolio
npm install
npm run dev
```

브라우저에서 <http://localhost:3000>을 엽니다.

| 명령 | 용도 |
|---|---|
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 프로덕션 빌드 |
| `npm run start` | 빌드 결과 실행 |
| `npm run lint` | 코드 검사 |

## 폴더 구조

```text
jaepil_portfolio/
├── ljp_portfolio/          # Next.js 웹 애플리케이션
│   ├── src/app/            # 페이지와 레이아웃
│   └── public/             # 정적 파일
├── 포트폴리오 설계서.md    # 전체 설계 문서
└── README.md
```

## 로드맵

| 단계 | 작업 | 완료 기준 | 상태 |
|---|---|---|---|
| 1. 포트폴리오 골격 | 디자인, MDX 구조, Notion 콘텐츠 이전 | 챗봇 없이 포트폴리오 열람 가능 | 진행 중 |
| 2. 영상 및 운영 | 영상 임베드, 검수 흐름, 자동 배포 | 커밋으로 자동 배포, 영상 정상 재생 | 예정 |
| 3. 로컬 AI PoC | Ollama, Qwen, FastAPI | 공개 지식 기반으로 테스트 질문에 응답 | 예정 |
| 4. 웹 챗봇 연동 | API, 지식 인덱스, 스트리밍 UI | 웹에서 질문하고 답변 확인 | 예정 |
| 5. 외부 연결과 보호 | 도메인, Tunnel, Access, 요청 제한 | 외부 접속, 인증, 오프라인 대응 검증 | 예정 |
| 6. 운영과 평가 | 성능 실측, 장애 복구, 문서화 | 배포·관리 절차와 회귀 검증 확보 | 예정 |

## 문서

API 형식, 보안 정책, 장애 대응, 검증 체크리스트는 [포트폴리오 설계서](<./포트폴리오 설계서.md>)에 정리되어 있습니다.
