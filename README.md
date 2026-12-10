# NOMOS 서버

여러 개발자가 각자 노트북에서 Claude Code 에이전트를 돌릴 때, 그 사이의 **계약·권한·분쟁을 조율하는 서버**입니다.

대표가 요구사항을 말하면 PM 에이전트가 기능 명세와 태스크로 나누고, 팀원 노트북의 에이전트가 태스크를 받아 구현합니다. 서버는 누가 어느 파일을 고칠 수 있는지 판정하고, 제출된 커밋을 검증하고, 에이전트의 질문을 답할 사람에게 보내고, 이 모든 일을 기록합니다.

- 프론트엔드(화면): [Capstone-NOMOS/frontend](https://github.com/Capstone-NOMOS/frontend)
- 에이전트 CLI: [`@capstone-nomos/cli`](https://www.npmjs.com/package/@capstone-nomos/cli) (이 레포의 `src/executor` · `src/bridge`를 빌드한 패키지)

## 한눈에 보는 흐름

1. **기능 명세** — 대표가 자연어로 요구하면 PM 에이전트가 기능과 수용 기준을 쓰고, 대표가 확정합니다.
2. **API 계약** — API가 필요한 기능마다 BE 에이전트가 레포를 읽고 OpenAPI 초안을 쓰고, BE 담당이 확정합니다.
3. **태스크 나누기** — PM이 확정된 명세와 계약을 보고 FE·BE 태스크로 나눕니다.
4. **실행** — 대표가 프로젝트를 시작하면 팀원 노트북의 에이전트가 자기 역할의 태스크를 받아 구현하고 제출합니다.
5. **검증·승인** — 서버가 실제 커밋 diff와 경로 소유권을 대조하고(V3), 정책에 따라 역할 담당 → 대표 순서로 승인합니다.
6. **질문 중계** — 에이전트가 혼자 정하면 안 되는 것을 물으면 라우터가 FE·BE·PM 중 답할 역할을 고르고, 답은 관련 태스크에 전달됩니다.

## 전체 구조

![전체 구조](docs/diagrams/architecture.png)

- **서버(이 레포)** 는 `routes → service → repository → PostgreSQL` 한 방향으로만 의존합니다.
- **에이전트는 서버 API를 직접 부르지 않습니다.** 노트북의 MCP 서버가 노출한 도구(`claim_task`, `submit_artifact` 등)만 쓰고, 그 도구가 HTTP로 서버를 부릅니다.
- **화면은 폴링하지 않습니다.** 상태가 바뀌면 `events` INSERT 트리거가 NOTIFY를 내고, 서버가 WebSocket으로 "무엇을 다시 읽을지"(토픽)만 알립니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| 런타임 | Node.js 22, TypeScript (strict) |
| 서버 | Express 5, zod (입력 검증), ws (WebSocket) |
| DB | PostgreSQL 16, `pg` (raw SQL, ORM 없음), node-pg-migrate |
| 인증 | JWT (HS256, `node:crypto`로 직접 구현), scrypt (비밀번호) |
| 에이전트 | Claude Code (headless), MCP SDK |
| 모델 API | Anthropic (PM · 질문 라우터), OpenAI · TypeSafe Jev (질문 라우터 비교) |
| 테스트 | Vitest, 실제 PostgreSQL (DB를 목킹하지 않음) |
| API 문서 | OpenAPI 3.0 (`docs/openapi.yaml`), Swagger UI |
| 배포 | Docker, AWS (EC2 · RDS · ECR · KMS · SSM), Caddy, GitHub Actions |

## 폴더 구조

```
.
├── src/
│   ├── routes/          # REST 라우터 17개 + zod 스키마 (비즈니스 로직 없음)
│   ├── domain/          # 도메인별 service(트랜잭션) · repository(SQL)
│   │   ├── auth · org · invite · agent · oauth    # 계정 · 조직 · CLI 연결
│   │   ├── repo · policy · github                 # 레포 · 경로 소유권 · 정책 판정
│   │   ├── project · authoring · pm · contract    # 프로젝트 · 명세 · PM · API 계약
│   │   ├── task · verification · approval · note  # 태스크 · 검증 · 승인 · 인계 노트
│   │   ├── question · inbox · room                # 질문 중계 · 받은 편지함 · 룸 피드
│   │   ├── experiment · dispatch                  # 무인 실험 · 커밋 뒤 신호
│   │   └── events/                                # appendEvent — events에 쓰는 유일한 경로
│   ├── realtime/        # WebSocket: 사람용 /api/stream, 에이전트용 /api/agents/stream
│   ├── middleware/      # 인증 · CORS · 검증 · 에러 처리
│   ├── config/          # env · DB 풀 · 로거 · SSM · 마이그레이션 검사
│   ├── executor/        # ┐ 팀원 노트북에서 도는 프로그램 (nomos CLI)
│   ├── bridge/          # ┘ MCP 서버 · 서버 API 클라이언트 → packages/cli로 빌드
│   ├── boot.ts          # 운영 진입점 (SSM에서 비밀값 적재 → server | migrate)
│   └── app.ts           # 앱 조립 (listen은 index.ts)
├── migrations/          # SQL 마이그레이션 (스키마의 원본)
├── tests/               # Vitest 통합 테스트 (실제 PostgreSQL)
├── scripts/             # 시드 · DB 조회 · 실험 감독 · 라우터 평가
├── packages/cli/        # npm 패키지 @capstone-nomos/cli
├── deploy/              # docker-compose · Caddyfile · deploy.sh · IAM 정책
├── docs/                # openapi.yaml · erd.dbml · 설계 문서 · diagrams/
└── .github/workflows/   # ci · deploy · publish-cli
```

## DB 구조

![DB 구조](docs/diagrams/erd.png)

- 테이블은 30개이고, 스키마의 원본은 `migrations/`입니다. 전체 컬럼과 제약은 [`docs/erd.dbml`](docs/erd.dbml)에 있습니다.
- 그림의 선은 핵심 관계만 그렸습니다. 다른 묶음을 가리키는 참조는 칸의 `→` 표기로 읽습니다.
- `events`는 append-only입니다. 상태 변경과 이벤트는 항상 같은 트랜잭션에서 쓰고, UPDATE·DELETE하지 않습니다.
- 삭제는 행을 지우지 않고 표시만 합니다 (`deleted_at`, `disconnected_at`, `dissolved_at`).

## AWS 배포 파이프라인

![AWS 배포 파이프라인](docs/diagrams/aws-pipeline.png)

- **`main`에 들어온 것이 곧 운영입니다.** 브랜치는 `dev`에서 따서 PR로 `dev`에 합치고, 배포할 때 `dev → main`으로 병합합니다.
- **GitHub에 AWS 액세스 키를 두지 않습니다.** Actions는 OIDC로 배포 역할을 받고, 그 역할은 `production` 환경의 워크플로만 받을 수 있습니다.
- **EC2에 SSH로 들어가지 않습니다.** SSM Run Command로 `deploy.sh`를 실행합니다 (pull → migrate → 서버 교체 → 헬스 체크).
- **마이그레이션이 실패하면 이전 서버가 그대로 돕니다.** 서버는 기동할 때 스키마가 뒤처져 있으면 뜨지 않습니다.
- **비밀값은 SSM Parameter Store에만 있습니다.** 앱이 기동할 때 읽고, GitHub 토큰처럼 복호화가 필요한 값은 KMS로 암호화합니다.
- 롤백은 Actions의 Run workflow에 이전 이미지 태그(`sha-xxxxxxx`)를 넣습니다.
- CLI는 서버와 따로 배포합니다. `cli-v*` 태그를 push하면 npm에 올라갑니다 (Trusted Publishing).

## 로컬에서 실행하기

Node.js 22 이상과 Docker가 필요합니다.

```bash
# 1. DB 컨테이너 (수동 테스트용 55433, 자동 테스트용 55432)
docker run -d --name nomos-db      -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=nomos_dev  -p 55433:5432 postgres:16-alpine
docker run -d --name nomos-db-test -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=nomos_test -p 55432:5432 postgres:16-alpine

# 2. 설정
cp .env.example .env        # 로컬 개발에 필요한 값이 이미 채워져 있습니다 (아래 환경변수 참고)
npm ci

# 3. 스키마 · 시드 · 서버
npm run migrate up
npm run seed                # 대표 · 팀원 · 레포 · 프로젝트 · 태스크를 만들고 토큰을 출력합니다
npm run dev                 # http://localhost:3000
```

서버가 뜨면 <http://localhost:3000/docs>에서 Swagger UI로 API를 눌러 볼 수 있습니다. 단계별 안내는 [`docs/manual-test.md`](docs/manual-test.md)에 있습니다.

## 환경변수

로컬은 `.env`에서, 운영은 기동할 때 AWS SSM Parameter Store에서 읽습니다. 값이 틀리거나 빠지면 서버가 무엇이 문제인지 출력하고 뜨지 않습니다(`src/config/env.ts`). 테스트는 `.env`를 읽지 않고 `vitest.config.ts`의 값만 씁니다.

**꼭 넣어야 하는 값**

| 이름 | 설명 |
|---|---|
| `DATABASE_URL` | PostgreSQL 접속 주소. 포트를 확인하세요 — 로컬 수동 `55433`, 자동 테스트 `55432` |
| `JWT_SECRET` | 로그인 토큰 서명 키. 32자 이상 |
| `COMMIT_INSPECTOR` | 제출 커밋의 diff를 어디서 읽을지. 로컬 `mirror`, 운영 `github`. 기본값이 없어서 꼭 골라야 합니다 |

**운영에서 꼭 넣는 값** (`NODE_ENV=production`이면 없을 때 뜨지 않습니다)

| 이름 | 설명 |
|---|---|
| `API_BASE_URL` | 서버 자신의 공개 주소. `https://`만 받습니다 (로컬 기본 `http://localhost:3000`) |
| `FRONTEND_BASE_URL` | 프론트 주소. 초대 링크가 `{이 값}/invites/{토큰}`으로 만들어집니다 (로컬 기본 `http://localhost:3001`) |
| `CORS_ALLOWED_ORIGINS` | 브라우저 요청을 받을 주소들(쉼표 구분). `https://*-팀슬러그.vercel.app` 같은 접두 와일드카드만 허용합니다 |
| `KMS_KEY_ID` | GitHub 토큰을 암호화할 KMS 키. 로컬은 대신 `SECRET_ENCRYPTION_KEY`(base64 32바이트)를 씁니다 |

**없어도 뜨는 값** (빠지면 그 기능만 꺼집니다)

| 이름 | 없을 때 |
|---|---|
| `GITHUB_CLIENT_ID` · `GITHUB_CLIENT_SECRET` | GitHub 연결(OAuth)만 동작하지 않습니다 |
| `ANTHROPIC_API_KEY` | 내장 PM API가 503을 냅니다. 로컬에서 넣으면 실제 비용이 나갑니다 |
| `OPENAI_API_KEY` · `TYPESAFE_API_KEY` | 질문 라우터를 `openai` · `openai-decisions` · `jev`로 고르면 필요합니다. 고른 라우터의 키가 없으면 서버가 뜨지 않습니다 |
| `DOCS_ENABLED` · `DOCS_BASIC_AUTH` | Swagger UI. 로컬은 기본으로 켜지고, 운영에서 켜려면 Basic Auth(`사용자:12자 이상 비밀번호`)가 필수입니다 |

**동작을 바꾸는 값** (기본값이 있어서 보통은 넣지 않습니다)

| 이름 | 기본값 | 설명 |
|---|---|---|
| `PORT` · `LOG_LEVEL` | `3000` · `info` | 서버 포트 · 로그 수준 |
| `PM_PROVIDER` | `api` | `relay`면 서버 대신 대표 노트북의 `pm-worker`가 PM을 실행합니다 |
| `PM_MODEL` · `PM_EFFORT` · `PM_MAX_TOKENS` | `claude-sonnet-5-5` · `high` · `32000` | PM 모델과 한 번 호출의 출력 한도 |
| `QUESTION_ROUTER` | `llm` | 질문 라우터: `llm`(Claude) · `openai` · `openai-decisions` · `jev` · `decision` |
| `QUESTION_ROUTER_LLM_PROVIDER` | `pm` | `api`면 PM이 중계 모드여도 라우터만 서버 키로 직접 부릅니다 |
| `QUESTION_SHADOW_ROUTERS` | (비어 있음) | 평가용으로 같은 질문에 함께 돌려 기록할 라우터들(쉼표 구분) |
| `QUESTION_TIMEOUT_MS` | 3일 | 에이전트 질문의 답을 기다리는 기간 |
| `PLANNING_QUESTIONS_MAX` · `PLANNING_QUESTION_ROUNDS` | `5` · `2` | 기획 단계 초안 하나의 질문 수 · 답에 따른 재작성 횟수 |
| `EXPERIMENT_*` | | 무인 실험 모드 전용 한도. 기본 모드는 읽지 않습니다 |

전체 목록과 기본값은 [`src/config/env.ts`](src/config/env.ts)에 있습니다.

## 주요 명령

| 명령 | 하는 일 |
|---|---|
| `npm run dev` | 개발 서버 (파일이 바뀌면 다시 시작) |
| `npm run typecheck` | `src`와 `scripts` 타입 검사 |
| `npm test` | 전체 테스트 (`nomos_test` DB 필요) |
| `npx vitest run tests/glob.test.ts` | 테스트 파일 하나만 |
| `npm run migrate up` | 마이그레이션 적용 |
| `npm run seed` | 수동 테스트용 데이터 다시 만들기 (로컬 DB만) |
| `npm run db:psql -- "SELECT ..."` | `.env`의 DB에 SQL 실행 (접속 대상을 먼저 출력) |
| `npm run executor -- connect --server http://localhost:3000` | 로컬 서버에 에이전트 연결 |
| `npm run build:cli` | CLI 패키지 빌드 |

## API 문서

- 계약은 [`docs/openapi.yaml`](docs/openapi.yaml)입니다. 프론트엔드가 여기서 타입을 생성합니다.
- 손으로 쓰지만 테스트가 코드와 대조합니다. 라우트와 문서가 1:1인지, 테스트가 내는 모든 `/api` 응답이 문서의 스키마와 맞는지 검사합니다.
- 성공 응답은 `{ data: ... }`, 에러는 `{ error: { code, message } }` 형태입니다.

## 테스트

```bash
npm run typecheck && npm test
```

- 테스트는 실제 PostgreSQL에서 돕니다. 부분 유니크 인덱스, CHECK, DEFERRABLE FK 같은 SQL 제약에 기대는 코드가 많아 DB를 목킹하지 않습니다.
- 테스트 파일마다 스키마를 지우고 다시 만들기 때문에 마이그레이션을 따로 돌릴 필요가 없습니다.

## 에이전트 CLI

팀원은 이 레포를 받지 않고 npm 패키지로 연결합니다.

```bash
npx @capstone-nomos/cli@latest connect
```

브라우저에서 승인하면 연결되고, 대표가 프로젝트에 배정하면 태스크를 받아 실행합니다. 자세한 사용법은 [`packages/cli/README.md`](packages/cli/README.md)에 있습니다.

## 브랜치와 커밋 규칙

- 브랜치는 `dev`에서 따고 PR은 `dev`로 보냅니다. `main`에 직접 push하지 않습니다.
- 커밋 메시지와 PR 제목은 유형 접두어로 시작합니다: `Feat:` `Fix:` `Chore:` `Docs:` `Refactor:` `Test:` `Ci:`
- 마이그레이션을 추가하면 같은 커밋에서 `docs/erd.dbml`도 고칩니다.
- 비밀값(토큰, 비밀번호, `.env`)은 코드·로그·커밋에 남기지 않습니다.

## 문서

| 문서 | 내용 |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | 설계 결정과 그 이유, 작업 규칙 (가장 최신) |
| [`docs/openapi.yaml`](docs/openapi.yaml) | API 계약 |
| [`docs/erd.dbml`](docs/erd.dbml) | 테이블 전체 컬럼과 제약 |
| [`docs/manual-test.md`](docs/manual-test.md) | 서버를 띄워 API를 직접 확인하는 절차 |
| [`docs/experiment-question-routing.md`](docs/experiment-question-routing.md) | 질문 라우팅 실험 절차 |
| [`docs/planning.md`](docs/planning.md) · [`docs/construction.md`](docs/construction.md) | 전체 서비스 설계 초안 (코드와 다르면 코드가 맞습니다) |

### 그림 고치기

그림 원본은 `docs/diagrams/*.drawio`입니다. [draw.io](https://www.drawio.com/)에서 고친 뒤 같은 이름의 PNG로 다시 내보냅니다.

```bash
# drawio 자리에 Windows는 "C:\Program Files\draw.io\draw.io.exe", macOS는 /Applications/draw.io.app/Contents/MacOS/draw.io
drawio -x -f png -s 2 -b 16 -o docs/diagrams/erd.png docs/diagrams/erd.drawio
```
