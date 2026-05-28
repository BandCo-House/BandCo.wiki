## 1. Status (상태)

- 상태: ✅ Accepted
- 작성자: [DevJunz](https://github.com/DevJunz)


## 2. Context (배경)

- Soft Delete(`deletedAt` 컬럼으로 삭제 표시)는 데이터 복구, 감사 로그, 외래 키 참조 유지 등에 유용하다.
- 그러나 모든 조회 쿼리에 `deletedAt: null` 조건을 빠뜨리면 삭제된 데이터가 노출되는 버그가 생긴다.
- 쿼리 조건 누락은 발견하기 어렵고 보안 문제로 이어질 수 있다.
- 초기 설계 당시 `User`, `Band`, `BandSpace` 모델에 Soft Delete가 적용되었다. 이는 탈퇴 사용자·삭제 밴드 데이터를 일정 기간 보존해야 하는 요구 때문이었다.


## 3. Decision (결정)

- **기본 정책: Soft Delete를 사용하지 않는다.** 신규 모델에는 특별한 이유 없이 `deletedAt` 추가를 금지한다.
- 기존 모델(`User`, `Band`, `BandSpace`)의 `deletedAt`은 유지하되, 모든 조회 쿼리에 `deletedAt: null` 조건을 반드시 포함한다.
- Soft Delete가 필요한 경우, 사용 기준(보존 기간, 복구 시나리오)을 명확히 정의한 뒤 추가한다.


## 4. Rationale (근거)

- `deletedAt: null` 조건 누락 버그는 코드 리뷰에서 잡기 어렵고, 삭제된 데이터가 조회되는 조용한 버그를 낳는다.
- 실제 삭제(Hard Delete)는 DB 제약(CASCADE)이 정합성을 보장하므로 별도 조건 관리가 필요 없다.
- 복구·감사 로그가 필요한 경우는 별도 이벤트 로그 또는 아카이브 테이블로 분리하는 것이 더 명확하다.


## 5. Alternatives (대안)

- **전체 모델에 Soft Delete 적용**: 데이터 복구가 쉽지만, 모든 쿼리에 필터 조건이 필요하고 누락 버그 위험이 상시 존재한다.
- **Prisma Middleware로 자동 필터**: `prisma.$use()`로 `deletedAt: null`을 자동 주입할 수 있지만, 의도적으로 삭제된 데이터를 조회해야 하는 경우(관리자 API 등) 우회 로직이 복잡해진다.


## 6. Consequences (결과)

**긍정적 영향**
- 신규 모델은 Hard Delete로 설계되어 쿼리가 단순해진다.
- `deletedAt: null` 조건 누락으로 인한 데이터 노출 버그 발생 경로가 줄어든다.

**부정적 영향**
- 기존 모델(`User`, `Band`, `BandSpace`)과 신규 모델 간에 삭제 방식이 다르다. 코드 리뷰 시 혼동 주의가 필요하다.
- 기존 모델 조회 시 `deletedAt: null` 조건을 빠뜨리지 않도록 별도로 주의해야 한다.


## 7. 작성일자

- 2026-05-28
