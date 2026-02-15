> 기능 개발부터 배포까지 Git 브랜치 운용 규칙을 상세히 정의합니다.

<br/>

## 🌳 기본 전략
Trunk Base Development + Dev 전략을 활용합니다.
- `main` → Production 배포 브랜치
- `dev` → Staging 배포 브랜치

```mermaid
%%{init: {
  'logLevel': 'debug',
  'theme': 'base',
  'gitGraph': {
    'showBranches': true,
    'showCommitLabel': true,
    'mainBranchName': 'main'
  },
  'themeVariables': {
    'git0': '#FAEDCB',
    'git1': '#DAF2ED',
    'git2': '#C8E5FF',
    'git3': '#F9D5E9',
    'git4': '#EBDEFF',
    'gitBranchLabel0': '#333333',
    'gitBranchLabel1': '#333333',
    'gitBranchLabel2': '#333333',
    'gitBranchLabel3': '#333333',
    'gitBranchLabel4': '#333333',
    'commitLabelColor': '#333333',
    'commitLabelBackground': '#ffffff'
  }
} }%%
gitGraph
    commit id:"init"

    %% 0. MAIN (#FAEDCB - Cream)
    %% 1. DEV (#DAF2ED - Mint)
    branch dev
    checkout dev
    commit id:"dev setup"

    %% 2. FEATURE 1 (#C8E5FF - Blue)
    branch feature1
    checkout feature1
    commit id:"feat1: login"
    checkout dev
    merge feature1 id:"merge feat1"

    %% 3. FEATURE 2 (#F9D5E9 - Pink)
    branch feature2
    checkout feature2
    commit id:"feat2: board"
    checkout dev
    merge feature2 id:"merge feat2"

    %% DEMO #1
    checkout main
    merge dev id:"Release v0.1" tag:"v0.1.0"

    %% Next Dev Cycle
    checkout dev
    commit id:"dev work..."

    %% 4. FIX (#EBDEFF - Lavender)
    branch fix
    checkout fix
    commit id:"fix: login bug"
    checkout dev
    merge fix id:"merge fix"

    %% DEMO #2
    checkout main
    merge dev id:"Release v0.2" tag:"v0.2.0"
```

## 🌍 배포 전략 (Environment Strategy)
브랜치 | 환경 | 설명
-- | -- | --
main | Production | 제 사용자 환경에 배포되는 안정 버전
dev | Staging | 통합 테스트 및 QA 환경
feature/*, fix/* | Local | 개인 작업 브랜치

1. `main`은 항상 **배포 가능한 상태**를 유지합니다.
2. `main`에는 직접 커밋하지 않습니다.
3. `dev`는 `staging` 서버에 자동 배포됩니다.
4. 기능 통합 및 QA는 `dev`에서 진행합니다.
5. `staging` 검증 완료 후 `dev` → `main` 병합합니다.

<br/>

## 📌 브랜치 네이밍 및 역할 (Branch Naming & Role)

목적 | 브랜치명 예시 | 설명
-- | -- | --
메인 (Stable) | main | 항상 안정적이며 배포된 버전입니다. <br/> 절대 직접 커밋하지 않습니다. dev 브랜치가 QA 완료 후 병합됩니다.
통합 (Trunk) | dev | 모든 개발 작업의 중심입니다. <br/> 모든 작업 브랜치(feature, fix, chore)는 이 브랜치로 병합됩니다.
기능 개발 | feature/new-login | 새로운 기능 개발용
버그 수정 | fix/search-error | 모든 버그 수정용
기타 작업 | chore/update-package | 라이브러리 업데이트, 설정 파일 수정 등 기능/버그 수정과 관련 없는 작업용


<br/>

## 📝 작업 흐름 요약 (Workflow Summary)

단계 | 설명 | 예시
-- | -- | --
1 | 작업 브랜치 분기 | 항상 **최신 dev**에서 작업 브랜치를 분기합니다.
2 | 작업 및 커밋 | 작업 완료 후 Conventional Commit 규칙에 따라 커밋합니다.
3 | dev 동기화/ 충돌 해결 | PR 요청 전, 최신 dev의 내용을 당겨와 충돌을 해결합니다.
4 | PR 생성 및 병합 | **feature/ → dev**로 PR을 생성하고, 리뷰 승인 후 Merge Commit 방식으로 병합합니다.
5 | 배포 준비 및 배포 (CI/CD) | dev 브랜치가 안정화되면, 버전 태그를 붙입니다. <br/> CI/CD 파이프라인이 이 태그를 감지하여 dev를 main으로 병합(또는 배포)하고 프로덕션 환경에 배포합니다.

<br/>

## 🚫 충돌 처리 원칙 (Conflict Resolution Principles)

1. 충돌은 개인 작업 브랜치 내부에서만 해결해야 합니다.
2. `dev` 브랜치와의 동기화는 반드시 `git pull origin dev` 명령을 사용하여 병합 커밋을 생성하는 방식으로 처리합니다.
3. 충돌이 발생하면 해당 브랜치의 작성자가 해결합니다. 해결이 어려울 경우, 충돌 구간을 스크린샷 후 팀원과 상의합니다.