> **pnpm 멀티레포 구조** 기반, **React + NestJS**로 개발합니다.

<br/>

## 🏗 Common Infrastructure

| Category              | Tech                                                                                                                                                                                       | Version    | Reason         |
| :-------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------- | :------------- |
| **Monorepo**          | <img src="https://img.shields.io/badge/TurboRepo-000000?style=flat&logo=vercel&logoColor=white"> <img src="https://img.shields.io/badge/pnpm-F69220?style=flat&logo=pnpm&logoColor=white"> | pnpm `9.x` | 멀티패키지 관리·빌드 캐싱 |
| **Language**          | <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white">                                                                                      | `5.x`      | 타입 안정성 확보      |
| **Lint**              | <img src="https://img.shields.io/badge/ESLint-4B32C3?style=flat&logo=eslint&logoColor=white">                                                                                              | `9.x`      | 코드 품질 유지       |
| **Formatter**         | <img src="https://img.shields.io/badge/Prettier-F7B93E?style=flat&logo=prettier&logoColor=black">                                                                                          | `3.x`      | 코드 스타일 통일      |
| **Commit Convention** | <img src="https://img.shields.io/badge/Commitizen-3F4F75?style=flat&logo=git&logoColor=white">                                                                                             | -          | 커밋 규칙화         |
| **Code Review Bot**   | <img src="https://img.shields.io/badge/CodeRabbit-111827?style=flat">                                                                                                                      | -          | PR 자동 리뷰       |

<br/>

## 🖥 Backend (NestJS)

| Category         | Tech                                                                                                         | Version | Reason      |
| :--------------- | :----------------------------------------------------------------------------------------------------------- | :------ | :---------- |
| **Framework**    | <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white">                | `10.x`  | 모듈 기반 구조    |
| **Logger**       | <img src="https://img.shields.io/badge/Winston-000000?style=flat&logo=node.js&logoColor=white">              | -       | 운영 로그 관리    |
| **ORM**          | TBD                                                                                                          | -       | 도메인 설계 후 결정 |
| **Database**     | TBD                                                                                                          | -       | 확장성 고려      |
| **Server**       | <img src="https://img.shields.io/badge/AWS-FF9900?style=flat&logo=amazonaws&logoColor=white">                | -       | 클라우드 운영     |
| **File Storage** | <img src="https://img.shields.io/badge/Amazon_S3-569A31?style=flat&logo=amazonaws&logoColor=white">          | -       | 객체 스토리지     |
| **Infra**        | <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white">                | -       | 환경 일관성      |
| **CI/CD**        | <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white"> | -       | 자동화         |
| **API Docs**     | <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black">              | -       | API 명세      |
| **Test**         | <img src="https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white">                    | -       | Node 테스트    |

<br/>

## 🎨 Frontend (React + Vite)

| Category          | Tech                                                                                                                                                                                  | Version      | Reason     |
| :---------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------- | :--------- |
| **Core**          | <img src="https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white"> | React `19.x` | 빠른 개발환경    |
| **Routing**       | <img src="https://img.shields.io/badge/TanStack_Router-FF4154?style=flat">                                                                                                            | -            | 타입 기반 라우팅  |
| **Data Fetching** | <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=flat&logo=reactquery&logoColor=white">                                                                             | `5.x`        | 서버 상태 관리   |
| **HTTP Client**   | <img src="https://img.shields.io/badge/Axios-5A29E4?style=flat&logo=axios&logoColor=white">                                                                                           | -            | 인터셉터 기반 통신 |
| **Styling**       | <img src="https://img.shields.io/badge/TailwindCSS-38B2AC?style=flat&logo=tailwindcss&logoColor=white">                                                                               | v4           | 유틸리티 스타일링  |
| **UI Library**    | <img src="https://img.shields.io/badge/Shadcn_UI-000000?style=flat">                                                                                                                  | -            | 커스터마이징 DS  |
| **Validation**    | <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat&logo=zod&logoColor=white">                                                                                               | -            | 스키마 검증     |
| **Assets**        | <img src="https://img.shields.io/badge/SVGR-FFB13B?style=flat&logo=svg&logoColor=black">                                                                                              | -            | SVG 컴포넌트화  |
| **Unit Test**     | <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white">                                                                                         | -            | 빠른 단위 테스트  |
| **E2E Test**      | <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white">                                                                                 | -            | 사용자 흐름 검증  |

<br/>

## 📈 Monitoring Stack

| Category          | Tech                                                                                                  | Version | Reason    |
| :---------------- | :---------------------------------------------------------------------------------------------------- | :------ | :-------- |
| **Metrics**       | <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white"> | -       | 메트릭 수집    |
| **Logs**          | <img src="https://img.shields.io/badge/Loki-F46800?style=flat&logo=grafana&logoColor=white">          | -       | 로그 중앙화    |
| **Collector**     | <img src="https://img.shields.io/badge/Grafana_Alloy-F46800?style=flat&logo=grafana&logoColor=white"> | -       | 로그·메트릭 수집 |
| **Visualization** | <img src="https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white">       | -       | 통합 대시보드   |