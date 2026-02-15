> `JamPlay`는 **TurboRepo 기반 pnpm 멀티레포 구조**로 구성되며, **React + NestJS** 기반으로 개발합니다.

<br/>

## 🏗 Common Infrastructure

| Category              | Tech                                                                                                                                                                                       | Version    | Reason             |
| :-------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------- | :----------------- |
| **Monorepo**          | <img src="https://img.shields.io/badge/TurboRepo-D3D3D3?style=flat&logo=vercel&logoColor=black"> <img src="https://img.shields.io/badge/pnpm-D3D3D3?style=flat&logo=pnpm&logoColor=black"> | pnpm `9.x` | 멀티패키지 관리·빌드 캐싱 최적화 |
| **Language**          | <img src="https://img.shields.io/badge/TypeScript-D3D3D3?style=flat&logo=typescript&logoColor=black">                                                                                      | `5.x`      | 타입 안정성·유지보수성 확보    |
| **Lint**              | <img src="https://img.shields.io/badge/ESLint-D3D3D3?style=flat&logo=eslint&logoColor=black">                                                                                              | `9.x`      | 코드 품질 유지           |
| **Formatter**         | <img src="https://img.shields.io/badge/Prettier-D3D3D3?style=flat&logo=prettier&logoColor=black">                                                                                          | `3.x`      | 코드 스타일 통일          |
| **Commit Convention** | Commitizen                                                                                                                                                                                 | -          | 커밋 메시지 규칙화         |
| **Code Review Bot**   | CodeRabbit                                                                                                                                                                                 | -          | PR 리뷰 자동화          |

<br/>

## 🖥 Backend (NestJS)

| Category         | Tech                                                                                                         | Version | Reason         |
| :--------------- | :----------------------------------------------------------------------------------------------------------- | :------ | :------------- |
| **Framework**    | <img src="https://img.shields.io/badge/NestJS-D3D3D3?style=flat&logo=nestjs&logoColor=black">                | `10.x`  | 모듈 기반 구조 설계    |
| **Logger**       | <img src="https://img.shields.io/badge/Winston-D3D3D3?style=flat&logo=node.js&logoColor=black">              | -       | 운영 로그 관리       |
| **ORM**          | TBD                                                                                                          | -       | 도메인 모델 정리 후 결정 |
| **Database**     | TBD                                                                                                          | -       | 확장성 고려         |
| **Server**       | <img src="https://img.shields.io/badge/AWS-D3D3D3?style=flat&logo=amazonaws&logoColor=black">                | -       | 클라우드 운영        |
| **File Storage** | <img src="https://img.shields.io/badge/Amazon_S3-D3D3D3?style=flat&logo=amazonaws&logoColor=black">          | -       | 객체 스토리지        |
| **Infra**        | <img src="https://img.shields.io/badge/Docker-D3D3D3?style=flat&logo=docker&logoColor=black">                | -       | 환경 일관성         |
| **CI/CD**        | <img src="https://img.shields.io/badge/GitHub_Actions-D3D3D3?style=flat&logo=githubactions&logoColor=black"> | -       | 자동화            |
| **API Docs**     | <img src="https://img.shields.io/badge/Swagger-D3D3D3?style=flat&logo=swagger&logoColor=black">              | -       | API 명세         |
| **Test**         | <img src="https://img.shields.io/badge/Jest-D3D3D3?style=flat&logo=jest&logoColor=black">                    | -       | Node 테스트       |

<br/>

## 🎨 Frontend (React + Vite)

| Category          | Tech                                                                                                                                                                                  | Version      | Reason       |
| :---------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------- | :----------- |
| **Core**          | <img src="https://img.shields.io/badge/React-D3D3D3?style=flat&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/Vite-D3D3D3?style=flat&logo=vite&logoColor=black"> | React `19.x` | 빠른 개발환경      |
| **Routing**       | <img src="https://img.shields.io/badge/TanStack_Router-D3D3D3?style=flat&logo=reactrouter&logoColor=black">                                                                           | -            | 타입 기반 라우팅    |
| **Data Fetching** | <img src="https://img.shields.io/badge/TanStack_Query-D3D3D3?style=flat&logo=reactquery&logoColor=black">                                                                             | `5.x`        | 캐시 기반 서버 상태  |
| **HTTP Client**   | <img src="https://img.shields.io/badge/Axios-D3D3D3?style=flat&logo=axios&logoColor=black">                                                                                           | -            | 인터셉터 기반 통신   |
| **Styling**       | <img src="https://img.shields.io/badge/TailwindCSS-D3D3D3?style=flat&logo=tailwindcss&logoColor=black">                                                                               | v4           | 유틸리티 스타일링    |
| **UI Library**    | <img src="https://img.shields.io/badge/ShadcnUI-D3D3D3?style=flat&logo=zod&logoColor=black">                                                                                                                                                                                   | -            | 커스터마이징 기반 DS |
| **Validation**    | <img src="https://img.shields.io/badge/Zod-D3D3D3?style=flat&logo=zod&logoColor=black">                                                                                               | -            | 스키마 검증       |
| **Assets**        | <img src="https://img.shields.io/badge/SVGR-D3D3D3?style=flat&logo=svg&logoColor=black">                                                                                              | -            | SVG 컴포넌트화    |
| **Unit Test**     | <img src="https://img.shields.io/badge/Vitest-D3D3D3?style=flat&logo=vitest&logoColor=black">                                                                                         | -            | 빠른 단위 테스트    |
| **E2E Test**      | <img src="https://img.shields.io/badge/Playwright-D3D3D3?style=flat&logo=playwright&logoColor=black">                                                                                 | -            | 사용자 흐름 검증    |

<br/>

## 📈 Monitoring Stack

| Category          | Tech                                                                                                  | Version | Reason    |
| :---------------- | :---------------------------------------------------------------------------------------------------- | :------ | :-------- |
| **Metrics**       | <img src="https://img.shields.io/badge/Prometheus-D3D3D3?style=flat&logo=prometheus&logoColor=black"> | -       | 메트릭 수집    |
| **Logs**          | <img src="https://img.shields.io/badge/Loki-D3D3D3?style=flat&logo=grafana&logoColor=black">          | -       | 로그 중앙화    |
| **Collector**     | <img src="https://img.shields.io/badge/Grafana_Alloy-D3D3D3?style=flat&logo=grafana&logoColor=black"> | -       | 로그·메트릭 수집 |
| **Visualization** | <img src="https://img.shields.io/badge/Grafana-D3D3D3?style=flat&logo=grafana&logoColor=black">       | -       | 통합 대시보드   |