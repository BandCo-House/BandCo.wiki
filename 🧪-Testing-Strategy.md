
# ⚒️ 테스트 도구

| 구분 | 도구 | 주요 테스트 범위 |
|------|------|------------------|
| **Frontend** | ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) <br> ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)  | - 컴포넌트 단위 테스트 (Vitest)<br>- 훅 및 유틸 함수 테스트 (Vitest)<br> - 실제 브라우저 기반 시나리오 테스트 (PlayWright)<br>- WebKit/Chromium/Firefox 자동화 (PlayWright)<br>- UI 상호작용 및 네트워크 요청 검증(PlayWright) |
| **Backend** | ![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white) | - 서비스 계층 단위 테스트<br>- 유틸 함수/비즈니스 로직 검증<br>- Mock/실제 DB 기반 통합 테스트 |


<br/>

# ♟️ 테스트 전략

## 1. 단위(Unit) 테스트

### 목적
- 개별 기능이 단독으로 정확히 동작하는지 검증  
- 빠른 피드백 제공 및 회귀 오류 방지

### 범위
- **Frontend**
  - 컴포넌트 렌더링 및 동작 테스트
  - 사용자 이벤트 처리(onClick, onChange 등)
  - 커스텀 훅의 상태 변화
  - 순수 유틸 함수
- **Backend**
  - 서비스/비즈니스 로직 검증
  - Edge case 처리 테스트
  - 외부 의존성 제거(Mock 활용)

### 기준
- 기능/컴포넌트가 완성되면 단위 테스트 작성하여 검증
- 기능 하나당 최소 1개의 단위 테스트 작성  
- 한 테스트는 하나의 동작만 검증  
- 정상/실패 케이스 모두 포함  
- Mock/Stubs로 외부 의존성을 제거해 순수 기능만 검증

---

## 2. 통합(Integration) 테스트

### 목적
- 여러 모듈이 연결된 상태에서 정상적으로 협력하는지 검증  
- 실제 운영 플로우와 가까운 로직 흐름 점검

### 범위
- **Frontend**
  - 여러 컴포넌트 조합 테스트
  - 상태관리(Store)와의 상호작용
  - Mock API 기반 데이터 처리 흐름
- **Backend**
  - Route → Controller → Service → Repository 흐름 테스트
  - MySQL 기반 통합 테스트
  - 비즈니스 로직 + DB 트랜잭션 검증

### 기준
- Mock 최소화, 실제 모듈 중심  
- 비즈니스 플로우 전체에 영향 있는 기능 우선  
- 단위 테스트로 확인하기 어려운 협력 동작을 검증

---

## 3. E2E(End-to-End) 테스트

### 목적
- 사용자 시나리오 기반으로 전체 시스템이 정상 동작하는지 확인  
- 프론트–백엔드–DB까지 완전한 흐름 검증

### 범위
- 로그인 → 페이지 이동 → CRUD 기반 시나리오  
- 브라우저 기반 테스트

### 기준
- 핵심 사용자 흐름(Happy Path) 위주  
- 치명적 장애 가능성이 큰 Critical Flow 우선  
- 실행 비용이 크므로 최소 시나리오에 집중