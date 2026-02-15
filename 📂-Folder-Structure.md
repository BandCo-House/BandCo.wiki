> JamPlay는 **Frontend / Backend가 분리된 멀티 프로젝트 구조**를 따릅니다.

<br>

## 📦 Repository Structure

```bash
root
├── 📂 frontend        # React (FSD)
├── 📂 backend         # NestJS
│
├── 📄 package.json    # 루트 dev tools (commitizen 등)
├── 📄 .czrc           # commitizen 설정
├── 📄 .gitignore
└── 📄 README.md
```

* `frontend`와 `backend`는 **완전히 독립적인 프로젝트**
* 루트에는 공통 개발 도구만 위치
* FE / BE 간 직접 import 금지
* API를 통한 통신만 허용

<br>

## 🎨 Frontend Structure (FSD)

> 프론트엔드는 Feature-Sliced Design(FSD) 아키텍처를 따릅니다.

```bash
📂 frontend/src
├── 📂 app                 # 앱 초기화 영역
│   ├── 📄 App.tsx
│   ├── 📄 main.tsx
│   └── 📂 providers
│
├── 📂 pages               # 라우트 단위
│
├── 📂 widgets             # 화면 구성 블록
│
├── 📂 features            # 사용자 액션 단위 기능
│
├── 📂 entities            # 도메인 모델
│   ├── 📂 jam
│   ├── 📂 song
│   └── 📂 session
│
├── 📂 shared              # 공통 영역
│   ├── 📂 api
│   ├── 📂 ui
│   ├── 📂 lib
│   └── 📂 types
```

* shared → 어디서든 사용 가능
* entities → shared만 의존
* features → entities, shared 사용 가능
* widgets → features, entities 사용 가능
* pages → 하위 레이어 전부 사용 가능
* 하위 → 상위 참조 금지

<br>

## 🖥 Backend Structure (NestJS)

> 백엔드는 NestJS 모듈 기반 구조를 따릅니다.

```bash
📂 backend/src
├── 📄 main.ts
├── 📄 app.module.ts
│
├── 📂 config              # 환경 설정
│
├── 📂 common              # 전역 공통 로직
│   ├── 📂 filters
│   ├── 📂 interceptors
│   ├── 📂 guards
│   └── 📂 pipes
│
├── 📂 modules
│   ├── 📂 jam
│   ├── 📂 song
│   └── 📂 session
│
└── 📂 shared              # 도메인 간 공용 로직
```

* 모든 비즈니스 로직은 `modules` 하위에 위치
* Controller → Service 계층 분리
* 도메인 간 강한 결합 방지
* 공통 기능은 `common`에 위치