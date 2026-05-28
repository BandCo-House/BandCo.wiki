# BandCo 하네스 가이드

> Claude Code / Codex가 이 프로젝트에서 어떻게 동작하는지 이해하기 위한 문서.

---

## 하네스가 없으면 무슨 일이 생기나

- AI가 컨벤션을 무시한 코드를 생성해도 아무도 모른다
- 매 작업마다 "테스트 꼭 써줘", "tx 패턴 써줘"를 반복해서 지시해야 한다
- 설계 없이 바로 구현을 시작해 잘못된 방향으로 간 뒤 뒤늦게 발견된다
- verify.sh를 실행하지 않고 "완료"라고 선언한다

하네스는 이 문제를 구조적으로 막는다.

---

## 3개 계층

```
┌──────────────────────────────────────────┐
│  1. 규칙 파일  (CLAUDE.md / AGENTS.md)   │  AI가 읽는 헌법
├──────────────────────────────────────────┤
│  2. 권한 + 훅  (settings.json)           │  할 수 있는 것 / 자동 실행
├──────────────────────────────────────────┤
│  3. 스킬 + 에이전트  (.claude/)          │  반복 작업 레시피
└──────────────────────────────────────────┘
```

---

## 계층 1 — 규칙 파일

**파일:** `CLAUDE.md` (Claude Code), `AGENTS.md` (Codex)

AI 세션이 시작될 때 가장 먼저 로드된다. 여기에 적힌 것이 AI의 기본 행동 원칙이 된다.

| 항목 | 원칙 |
|------|------|
| 구현 전 | 가정하지 말 것. 모호하면 질문. 더 단순한 방법이 있으면 반드시 언급 |
| 코드 작성 | 요청된 문제만 해결. 요청받지 않은 기능·추상화 추가 금지 |
| 검증 | 변경 후 `sh ./scripts/verify.sh` 통과 필수. 실패 시 완료 선언 불가 |
| 주석 | 모든 주석은 한국어. 중요 함수는 JSDoc 필수 |
| 필수 규칙 | 새 Service 메서드 → 테스트 동시 작성, `ApiSuccessResponse<T>` 래핑, `tx?` 패턴, Repository 인터페이스 DI |

---

## 계층 2 — 권한과 훅

### 권한 목록 (settings.json)

AI가 실행할 수 있는 명령어를 화이트리스트로 제한한다. 목록에 없는 명령어는 실행 전 사용자 승인 팝업이 뜬다.

**허용 (allow)**

| 카테고리 | 허용된 명령어 |
|----------|-------------|
| 파일 작업 | Read, Glob, Grep, Edit, Write |
| 테스트/빌드 | `pnpm run test*`, `pnpm run lint`, `pnpm run lint:fix`, `pnpm run format:check`, `pnpm run build`, `sh ./scripts/verify.sh` |
| Prisma | `pnpm run prisma:generate`, `prisma:validate`, `prisma:format`, `prisma:migrate:dev*`, `prisma:seed`, `prisma:studio` |
| Git | `git status`, `git log*`, `git diff*`, `git branch*`, `git add *`, `git commit -m*`, `git push -u origin*` |
| GitHub | `gh pr create*`, `gh pr view*`, `gh pr list*`, `gh pr edit*`, `gh pr ready*` |
| Notion MCP | `notion-search`, `notion-fetch` (읽기만. 쓰기 MCP는 목록에 없음) |

**차단 (deny) — 명시적 금지**

| 명령어 | 차단 이유 |
|--------|-----------|
| `rm -rf*` | 복구 불가능한 파일 삭제 |
| `git push --force*` | 원격 히스토리 강제 덮어쓰기 |
| `git reset --hard*` | 커밋되지 않은 변경사항 전부 폐기 |
| `git clean -f*` | 추적되지 않은 파일 강제 삭제 |

### 훅 (자동 실행 스크립트)

훅은 특정 이벤트에 **AI가 아닌 시스템이 자동으로 실행**하는 스크립트다.

#### Stop 훅 — 가장 중요

```
AI가 작업을 마치고 응답을 완료하는 순간
    → sh ./scripts/verify.sh 자동 실행
    → lint → format:check → build → test 전체 검증
    → 실패하면 AI에게 피드백, 통과해야 세션 종료
```

AI가 "다 했어요"라고 선언하는 순간 verify.sh가 자동으로 돌아간다. 실패하면 완료가 아니다.

#### PreToolUse 훅 — 실행 전 차단

| 이벤트 | 훅 | 동작 |
|--------|-----|------|
| `Write` 도구 호출 전 | `pre-design-guard.js` | `_workspace/design.md` 없이 구현 파일(`src/`)을 쓰려 하면 **차단** |
| `Edit` 도구 호출 전 | `pre-design-guard.js` | 동일 |
| `Bash` 도구 호출 전 | 인라인 검사 | `DROP TABLE` 패턴이 감지되면 **차단** |

#### PostToolUse 훅 — 실행 후 리마인드

| 이벤트 | 훅 | 동작 |
|--------|-----|------|
| `Write` 도구 호출 후 | `post-impl-reminder.js` | 구현 파일을 썼을 때 테스트 파일 작성 여부 리마인드 |
| `Edit` 도구 호출 후 | `post-impl-reminder.js` | 동일 |

---

## 계층 3 — 에이전트와 스킬

### 4개 서브 에이전트

| 에이전트 | 역할 | 하는 것 | 하지 않는 것 |
|---------|------|---------|------------|
| **be-api-sync** | Notion API 명세 → 로컬 파일 동기화 | Notion 페이지 가져와 `docs/backend/api-docs/{module}.md` 저장, Gap 리포트 출력 | 코드 작성, 설계 |
| **be-designer** | 설계 문서 작성 | `_workspace/design.md` 작성 (Repository 인터페이스, Service 규칙, 테스트 계획 포함), API 명세 보완 | **코드 구현** |
| **be-qa** | 구현 검증 | 하네스 체크리스트 실행, `sh ./scripts/verify.sh` 실행, QA 리포트 출력 | **코드 수정** |
| **be-orchestrator** | 전체 조율 | Phase 0~4 순서로 위 에이전트들을 순차 실행 | 직접 구현 |

### be-designer가 설계 문서에 반드시 포함하는 내용

`_workspace/design.md`에 아래 6개 섹션이 없으면 설계가 완료되지 않은 것이다.

```
1. 작업 범위       → 신규/수정 파일 목록
2. Repository 인터페이스 변경 → 추가할 메서드 시그니처 + JSDoc
3. Service 비즈니스 규칙     → 각 메서드의 처리 흐름 + 예외 조건
4. DTO 정의        → 요청/응답 DTO 구조 (class-validator 포함)
5. 트랜잭션 경계   → tx? 인자가 필요한 메서드와 이유
6. 테스트 계획     → 메서드별 필수 케이스 (아래 참고)
```

테스트 계획에 반드시 포함해야 하는 케이스:

| 케이스 | 패턴 |
|--------|------|
| happy path | 기본 성공 |
| NotFoundException | 존재하지 않는 리소스 |
| ForbiddenException | 권한 없음 |
| BadRequestException | 잘못된 입력 |
| tx 일관성 | `capturedTransactions` 패턴 |
| 외부 tx 전달 | `createPrismaServiceFailingTransactionStub` |

### be-qa가 검증하는 체크리스트

**아키텍처 레이어**
- Service가 `@Inject(SYMBOL)`로 Repository 인터페이스에만 의존하는가?
- `PrismaService`가 `$transaction` 진입점으로만 쓰였는가?
- Controller가 `ApiSuccessResponse<T>`로 응답을 감쌌는가?
- Prisma 객체를 Controller에서 직접 반환하지 않는가?
- 비즈니스 로직이 Controller에 없는가?

**트랜잭션**
- 새 Service 메서드가 `tx?: Prisma.TransactionClient`를 마지막 인자로 받는가?
- 모든 repository 호출에 tx를 전달하는가?
- 외부 tx가 있을 때 새 `$transaction`을 열지 않는가?

**테스트**
- 새 Service 메서드마다 `.spec.ts` 테스트가 있는가?
- 위 6개 케이스가 모두 있는가?
- `jest.fn()` Stub을 사용하는가? (`TestingModule` 미사용 — auth 제외)

**코드 품질**
- 요청받지 않은 기능·추상화가 추가되지 않았는가?
- 관련 없는 코드를 임의로 수정하지 않았는가?
- 주석이 한국어인가? 중요 함수에 JSDoc이 있는가?

마지막으로 `sh ./scripts/verify.sh` 실행. 통과해야만 QA 통과.

---

## 백엔드 기능 구현 전체 흐름

`be-orchestrate` 스킬 트리거 → 4단계 파이프라인 실행.

```
사용자: "users 모듈에 닉네임 수정 API 추가해줘"
         │
         ▼
╔══════════════════════════════════════════════════════╗
║  Phase 0: 컨텍스트 확인                               ║
║                                                      ║
║  _workspace/ 없음  →  Phase 1 시작                    ║
║                                                      ║
║  _workspace/ 있음 + 부분 수정 요청  →  해당 Phase만    ║
║                                                      ║
║  _workspace/ 있음 + 새 작업 요청                       ║
║    →  "이전 작업 미완료" 알림                           ║
║    →  보관 여부 사용자에게 확인 후 결정                   ║
╚══════════════════════════════════════════════════════╝
         │
         ▼
╔══════════════════════════════════════════════════════╗
║  Phase 1: API 명세 동기화  [be-api-sync 서브 에이전트]  ║
║                                                      ║
║  ① Notion에서 users 모듈 페이지 검색                   ║
║  ② docs/backend/api-docs/users.md에 저장             ║
║  ③ 불완전한 명세 항목 Gap 리포트 출력                   ║
║     "사용자 확인 필요" 항목 있으면 → 대기               ║
║     "자동 보완 가능"만 있으면 → Phase 2에서 처리         ║
║                                                      ║
║  api-docs 파일이 이미 있고 갱신 불필요하면 skip          ║
╚══════════════════════════════════════════════════════╝
         │
         ▼
╔══════════════════════════════════════════════════════╗
║  Phase 2: 설계  [be-designer 서브 에이전트]             ║
║                                                      ║
║  ① docs/backend/api-docs/users.md 읽고 명세 검증       ║
║  ② docs/backend/modules/users.md 읽기                 ║
║  ③ prisma/schema.prisma 읽기                          ║
║  ④ 불완전한 명세 자동 보완 후 api-docs 파일 업데이트     ║
║  ⑤ _workspace/design.md 작성 (6개 섹션 필수)           ║
║                                                      ║
║  → 설계 완료 후 사용자에게 제시 + 승인 대기              ║
║  !! 승인 없이 구현(Phase 3) 진입 불가                   ║
╚══════════════════════════════════════════════════════╝
         │  사용자 승인
         ▼
╔══════════════════════════════════════════════════════╗
║  Phase 3: 구현  [메인 Claude]                          ║
║                                                      ║
║  ① _workspace/design.md 기반으로 코드 작성              ║
║  ② 스키마 변경 시 pnpm run prisma:generate 실행        ║
║  ③ 설계와 다르게 구현할 이유 생기면 → 사용자에게 먼저 보고 ║
╚══════════════════════════════════════════════════════╝
         │
         ▼
╔══════════════════════════════════════════════════════╗
║  Phase 4: QA  [be-qa 서브 에이전트]                    ║
║                                                      ║
║  ① conventions.md, testing.md 읽기                    ║
║  ② git diff --name-only HEAD로 변경 파일 확인           ║
║  ③ 설계(design.md)와 구현 일치 여부 확인               ║
║  ④ 하네스 체크리스트 25개 항목 검증                     ║
║  ⑤ sh ./scripts/verify.sh 실행                        ║
║                                                      ║
║  실패 항목 있으면 → 수정 → QA 재실행                   ║
║  verify.sh 2회 연속 실패 → 사용자에게 보고              ║
║                                                      ║
║  ✅ 통과하면:                                          ║
║    _workspace/design.md                               ║
║      → docs/backend/designs/users/update-nickname.md  ║
║    _workspace/ 삭제                                   ║
╚══════════════════════════════════════════════════════╝
         │
         ▼
      /commit → /pr
```

---

## _workspace/ 디렉토리

```
_workspace/
└── design.md   ← Phase 2 생성 → Phase 3~4 참조 → QA 통과 시 보관 후 삭제
```

| 상태 | 의미 |
|------|------|
| 없음 | 작업 전 또는 이전 작업 정상 완료 |
| 있음 + 같은 작업 수정 요청 | 부분 재실행 (해당 Phase만) |
| 있음 + 새 작업 요청 | 이전 작업 미완료. 사용자 확인 필요 |

---

## 파일 구조

```
backend/
├── CLAUDE.md                          ← Claude Code 규칙 파일
├── AGENTS.md                          ← Codex 규칙 파일
│
├── .claude/
│   ├── settings.json                  ← 권한 목록 + 훅 설정
│   ├── agents/                        ← 서브 에이전트 정의
│   │   ├── be-api-sync.md
│   │   ├── be-designer.md
│   │   ├── be-orchestrator.md
│   │   └── be-qa.md
│   ├── skills/                        ← 스킬 레시피
│   │   ├── be-orchestrate/SKILL.md    ← 4단계 파이프라인
│   │   ├── be-api-sync/SKILL.md
│   │   ├── be-design/SKILL.md
│   │   └── be-qa/SKILL.md
│   └── commands/                      ← 슬래시 커맨드
│       ├── commit.md
│       ├── pr.md
│       ├── review-be.md
│       └── schema.md
│
├── scripts/
│   ├── verify.sh                      ← lint → format:check → build → test
│   └── hooks/
│       ├── pre-design-guard.js        ← 설계 없이 구현 시도 차단
│       └── post-impl-reminder.js      ← 테스트 작성 리마인드
│
└── docs/
    ├── backend/
    │   ├── conventions.md             ← 코딩 컨벤션
    │   ├── testing.md                 ← 테스트 패턴
    │   ├── harness.md                 ← 하네스 설계 기록
    │   ├── api-docs/                  ← Notion 동기화 API 명세
    │   └── designs/                   ← QA 통과 후 보관 설계 문서
    └── adr/                           ← 아키텍처 결정 기록
```

---

## 에러 처리

| 상황 | 처리 |
|------|------|
| Notion 페이지 없음 | 사용자에게 URL/ID 요청. 없으면 사용자 요청만으로 설계 |
| API 명세-요청 불일치 | 설계자가 불일치 명시 → 사용자에게 처리 방향 확인 |
| 설계 실패 | 사용자에게 보고 후 재설계 여부 확인 |
| QA 실패 | 실패 항목 수정 → QA 재실행 |
| verify.sh 2회 연속 실패 | 자동 수정 중단 → 사용자에게 보고 |

---

## FAQ

**Q. Stop 훅 verify.sh가 자동으로 돌아가면 따로 실행 안 해도 되나요?**
작업 중간에 확인하고 싶으면 언제든 직접 실행할 수 있습니다. Stop 훅은 "최소한 마지막 한 번은 반드시 통과"를 보장합니다.

**Q. 설계 승인 단계를 건너뛸 수 있나요?**
`pre-design-guard.js` 훅이 `_workspace/design.md` 없이 `src/` 파일을 쓰는 시도를 차단합니다. 우회하려면 design.md를 직접 만들어야 합니다.

**Q. be-orchestrate를 쓰지 않고 직접 구현해도 되나요?**
됩니다. Stop 훅(verify.sh)은 항상 동작하므로 최종 검증은 반드시 거칩니다.

**Q. 하네스 규칙 자체를 바꾸고 싶으면?**
`CLAUDE.md` 또는 `.claude/settings.json`을 수정하세요. 변경 시 관련 스킬 파일(`.claude/skills/`)도 함께 업데이트해야 일관성이 유지됩니다. [docs/IMPROVEMENTS.md](IMPROVEMENTS.md)에 개선 아이디어를 기록할 수 있습니다.
