> **Unit → Integration → E2E** 3단계 테스트 전략을 따릅니다.

<br>

## 1️⃣ Unit Test (단위 테스트)

### 목적

* 개별 기능의 정확성 검증
* 빠른 피드백
* 리팩토링 안전망 확보

<br>

### 범위

#### Frontend (Vitest)

* 컴포넌트 렌더링 검증
* 이벤트 처리 (onClick, onChange 등)
* 커스텀 훅 상태 변화
* 순수 유틸 함수

#### Backend (Jest)

* 서비스 계층 로직
* 비즈니스 규칙 검증
* Edge Case 테스트
* 외부 의존성 Mock 처리

<br>

### 작성 기준

* 기능 완성 시 단위 테스트 작성
* 하나의 테스트는 하나의 동작만 검증
* 정상/예외 케이스 모두 포함
* 외부 의존성은 Mock으로 제거
* 최소 1개 이상 테스트 작성

<br>

## 2️⃣ Integration Test (통합 테스트)

### 목적

* 모듈 간 협력 동작 검증
* 실제 서비스 흐름에 가까운 테스트

<br>

### 범위

#### Frontend

* 여러 컴포넌트 조합 테스트
* 상태 관리(Store) 연동
* Mock API 기반 데이터 흐름 검증

#### Backend

* Route → Controller → Service → Repository 흐름
* DB 트랜잭션 검증
* 실제 DB 기반 테스트 (테스트 전용 DB)

<br>

### 작성 기준

* 단위 테스트로 검증하기 어려운 협력 로직 대상
* Mock 최소화
* 비즈니스 플로우 중심

<br>

# 3️⃣ E2E Test (End-to-End)

### 목적

* 사용자 시나리오 전체 흐름 검증
* 실제 배포 환경과 유사한 조건 테스트

<br>

### 범위 (Playwright)

* 로그인
* 페이지 이동
* CRUD 핵심 시나리오
* 네트워크 요청 및 응답 검증
* WebKit / Chromium / Firefox 브라우저 자동화

<br>

### 작성 기준

* Happy Path 중심
* Critical Flow 우선
* 시나리오 최소화 (실행 비용 고려)

<br>

## 📌 테스트 우선순위 원칙

1. 핵심 도메인 로직 → Unit Test 필수
2. 사용자 주요 흐름 → E2E 보호
3. 리팩토링 전 → 테스트 먼저 작성
4. 버그 발생 시 → 재현 테스트 추가 후 수정

<br>

## 🚀 CI 기준

* PR 시 Unit Test 필수 통과
* main 병합 전 Integration/E2E 통과
* 테스트 실패 시 병합 불가

<br>

## 🎯 테스트 철학

* 모든 코드를 테스트하지 않는다.
* 실패 시 서비스에 영향을 주는 코드만 보호한다.
* 테스트는 구현의 증명이 아니라 **안전망**이다.