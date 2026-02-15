> 커밋, 이슈, PR, 스타일, 명명 규칙을 통합하여 팀의 모든 개발 표준을 정의합니다.

<br/>

## Naming Convention

### 📁 파일 및 디렉토리 명명 규칙

| 대상 | 규칙 | 예시 |
| :--- | :--- | :--- |
| 파일명 | `camelCase` (리액트 컴포넌트 제외) | `userApi.js`, `loginService.ts` |
| 디렉토리명 | `camelCase` | `components/`, `userProfile/` |
| 리액트 컴포넌트 파일 | `PascalCase` | `UserCard.tsx`, `LoginForm.tsx` |
| CSS 클래스 / ID | `kebab-case` | `.user-card {}`, `#main-section {}` |
| 서브패스(Suffix) | 파일명 끝에 역할 명시 | `user.api.ts`, `auth.store.ts`, `error.handler.ts` |

<br/>

### 🧩 서브패스 명명 규칙 (Subpath Naming)

| 서브패스명 | 용도 |
| :--- | :--- |
| `*.api.ts` | API 요청 함수 및 엔드포인트 정의 |
| `*.store.ts` | 상태 관리(store, context 등) |
| `*.test.ts` | 테스트 코드 |
| `*.error.ts` | 에러 정의 및 처리 로직 |
| `*.config.ts` | 설정, 환경 변수, 옵션 값 |
| `*.constant.ts` | 상수 정의 |
| `*.type.ts` | 유틸리티 타입 또는 공용 타입 |
| `*.dto.ts` | **(BE)** 데이터 전송 객체 (Data Transfer Object) |
| `*.entity.ts` | **(BE)** 데이터베이스 엔티티 클래스 |
| `*.module.ts` | **(BE)** NestJS 모듈 정의 |
| `*.service.ts` | **(BE)** 비즈니스 로직 |
| `*.controller.ts` | **(BE)** 라우팅 및 요청 핸들러 |

<br/>

### 🧩 코드 요소 명명 규칙

| 대상 | 규칙 | 예시 |
| :--- | :--- | :--- |
| 함수명 | `camelCase` | `getUserData()`, `handleSubmit()` |
| 변수명 | `camelCase` | `userName`, `isLoading` |
| 메서드명 | `camelCase` | `fetchData()`, `resetForm()` |
| 클래스명 | `PascalCase` | `UserModel`, `AuthService` |
| 인터페이스명 | `PascalCase` | `User`, `LoginResponse` |
| Enum 명 | `PascalCase` | `UserRole`, `StatusCode` |
| 상수 | `UPPER_SNAKE_CASE` | `API_BASE_URL`, `MAX_RETRY_COUNT` |

<br/>

## Style Convention

### Prettier

설정 | 값 | 설명
-- | -- | --
"singleQuote" | true | 작은따옴표(single quote) 사용
"semi" | false | 문장 끝에 세미콜론 사용 안 함
"useTabs" | false | 들여쓰기에 탭 대신 공백(space) 사용
"tabWidth" | 2 | 들여쓰기 너비를 공백 2개로 설정
"printWidth" | 150 | 한 줄 최대 길이를 150자로 설정
"trailingComma" | all | 가능한 모든 곳에 후행 쉼표 사용
"arrowParens" | avoid | 매개변수 하나면 괄호 생략
"endOfLine" | "auto" | 운영체제 기본 줄바꿈 방식 자동 사용
플러그인 "prettier-plugin-tailwindcss" | 사용 | Tailwind CSS 클래스 자동 정렬
플러그인 "prettier-plugin-sort-imports" | 사용 | import 문 자동 정렬

<br/>

### ESlint

| 항목  | 설정 값  | 설명   |
| --------- | --------------- | ------------ |
| **ESLint 버전** | 최신 (`ecmaVersion: 'latest'`)  | 최신 ECMAScript 기능을 분석하도록 설정  |
| **파서 옵션**  | `sourceType: 'module'` | ES Module 사용  |
| **플러그인** | `@typescript-eslint`, `import`, `simple-import-sort`, `prettier` | TS 분석·정렬·형식검사 기능 제공 |
| **Node Builtins 정렬**   | 활성화   | Node 내장 모듈을 최상단 그룹에 배치  |
| **패키지 정렬**  | 활성화    | npm 패키지 import들을 자동 정렬   |
| **내부 패키지 정렬** | `packages/` 우선 정렬  | 모노레포 구조 기준 그룹화  |
| **Side-effect import 처리**  | 활성화     | `import './reset.css'` 같은 케이스 감지 |
| **Relative import 정렬 규칙**  | 활성화     | `../`, `./` 등 경로 단계 별로 자동 정렬   |
| **스타일 파일 정렬**   | `.css`, `.scss`     | 스타일 파일 import는 마지막    |
| **타입 선언 import 분리**   | `*.d.ts`    | 타입 선언 파일을 마지막 그룹으로 분리  |
| **prettier/prettier**  | `error`   | Prettier 형식 불일치 → 오류 처리          |
| **simple-import-sort/imports** | `error`  | import 문 모두 정렬 강제  |
| **simple-import-sort/exports** | `error`      | export 정렬 강제   |
| **no-explicit-any**  | `warn`    | any 사용을 경고 레벨로 표시      |
| **arrow-body-style**   | `['error', 'as-needed']`     | 불필요한 중괄호 제거  |
| **prefer-arrow-callback**  | `['error']`  | 콜백은 화살표 함수로 통일    |
| **글로벌 환경**   | FE: browser / BE: node  | frontend, backend 각각의 환경을 명확히 설정 |
| **ignore 설정**  | `node_modules`, `.yarn`, `public`, `dist`, `logs` | 린팅 제외 디렉토리  |

<br/>

## 3. Commit Convention

## 📘 커밋(이슈 라벨) 목록

| 타입 | 설명 |
| :--- | :--- |
| `feat` | 새로운 기능 추가 |
| `fix` | 버그 수정 |
| `refactor` | 코드 리팩토링 (기능 변경 없음) |
| `style` | 코드 스타일, 포맷팅, 세미콜론 등 수정 |
| `docs` | 문서 수정 (README, 기획 문서 등) |
| `chore` | 빌드, 환경 설정, 패키지 매니저 변경 등 |
| `rename` | 파일명 변경 또는 경로 이동 |
| `remove` | 불필요한 파일, 코드 삭제 |
| `test` | 테스트 코드 추가 및 수정 |
| `ci` | CI/CD, 배포 파이프라인 관련 설정 변경 |
| `lint` | format, lint, fix |

<br/>

### 💡 중요 포인트
- **한 커밋에는 한 가지 목적만 포함**합니다.
- **명령형 현재 시제**로 작성합니다.  
  예: `add`, `fix`, `update`, `remove`

<br/>

### Commit Template

```
feat: 회원가입 API 검증 추가

- 회원가입 요청 시 이메일/비밀번호 유효성 검사 추가
- Joi 스키마 유효성 테스트 포함
- related to: #17
```

<br/>

## Issue Convention

### Issue Template

```
# .github/ISSUE_TEMPLATE/feature_request.yml
name: "✨ 작업 요청"
description: "이슈를 추가할 때 템플릿을 사용하여 작성해주세요"
title: "Feature Request"
labels: []

body:
  - type: textarea
    id: description
    attributes:
      label: "📝 어떤 작업인가요?"
      description: "추가/개선하려는 기능이나 수정하려는 버그에 대해 간결하게 설명해주세요."
      placeholder: "예: '로그인 페이지에 '비밀번호 찾기' 버튼 추가"
    validations:
      required: true

  - type: textarea
    id: implementation
    attributes:
      label: "💡 구현 방안 혹은 참고 자료"
      description: "이 작업을 어떻게 구현할 수 있을지에 대한 아이디어가 있다면 간단히 설명해주세요."
      placeholder: "예: '1. /find-password 라우트 생성. 2. SendGrid API를 이용해 이메일 전송...'"
    validations:
      required: false
```

<br/>

## Pull Request Convention

### PR Template

```md
## ⏱ 소요 시간

- 리뷰 예상 시간:

<br/>

## 📌 작업 요약

<br/>

## 📝 작업 내용
> 이번 PR에서 작업한 내용을 설명해주세요 (이미지 첨부 가능)

1. 
2. 
3. 

<br/>

## 🚨 주요 고민 및 해결 과정
> 주요 고민이나 문제 해결 과정 공유 

### 문제

### 해결 과정

<br/>

## 📑 참고 문서/ ADR
> 참고한 외부 문서, 레퍼런스, 기술 블로그, 공식 문서 등의 링크

<br/>

## 💬 리뷰 요구사항
> 리뷰어가 특별히 봐주었으면 하는 부분이 있다면 작성해주세요
```

<br/>

### Merge 전략

* **전략:** Merge만 사용 (Rebase, Squash x)
* **리뷰어:** 최소 3명의 리뷰어의 승인 이후 가능함