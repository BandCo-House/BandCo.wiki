## 1. Status (상태)

- 상태: ✅ Accepted
- 작성자: [DevJunz](https://github.com/DevJunz)


## 2. Context (배경)

- Controller에서 Prisma 객체를 그대로 반환하면 DB 스키마 변경이 API 응답 계약에 즉시 노출된다.
- `passwordHash`, `deletedAt` 같은 내부 필드가 실수로 클라이언트에 노출될 위험이 있다.
- 프론트엔드가 일관된 응답 구조(`{ success, data, ... }`)를 기대할 때, 엔드포인트마다 다른 형태를 반환하면 클라이언트 처리 코드가 복잡해진다.
- NestJS Global Interceptor로 응답을 후처리하는 방식도 있지만, 타입 안전성이 떨어진다.


## 3. Decision (결정)

- 모든 Controller는 `ApiSuccessResponse<T>`로 감싸서 반환한다.
- Prisma 모델 객체를 직접 반환하는 것을 금지한다.
- Service는 내부 반환 타입(`*.type.ts`)으로 결과를 반환하고, Controller에서 응답 형태로 변환한다.

```typescript
// Controller
@Get(':id')
async getBand(@Param('id') id: string): Promise<ApiSuccessResponse<GetBandResult>> {
  const result = await this.bandsService.getBand(id);
  return { success: true, data: result };
}
```


## 4. Rationale (근거)

- 응답 계약이 `ApiSuccessResponse<T>`로 고정되므로 프론트엔드 클라이언트 코드가 단순해진다.
- Prisma 객체와 API 응답을 분리해 DB 스키마 변경이 클라이언트에 직접 영향을 주지 않는다.
- 내부 필드(`passwordHash`, `deletedAt` 등)가 응답에 노출되는 실수를 구조적으로 방지한다.


## 5. Alternatives (대안)

- **Global Interceptor로 래핑**: 전역 인터셉터가 모든 응답을 자동으로 감싸는 방식. 일괄 처리가 가능하지만 타입 추론이 안 되고, 특정 엔드포인트에서 예외 처리가 복잡해진다.
- **Prisma 객체 직접 반환**: 설정이 없지만 DB 스키마가 API 계약에 그대로 노출되어 변경에 취약하다.
- **class-transformer + @Exclude()**: DTO 직렬화로 민감 필드를 제외할 수 있지만, 모든 응답 DTO에 데코레이터를 관리해야 한다.


## 6. Consequences (결과)

**긍정적 영향**
- API 응답 형태가 일관되어 클라이언트 통합이 단순해진다.
- 민감 필드 노출 사고를 구조적으로 방지한다.

**부정적 영향**
- Controller마다 Service 결과를 `ApiSuccessResponse<T>`로 변환하는 코드가 반복된다.
- 서비스 내부 타입(`*.type.ts`)을 별도로 정의해야 하므로 파일이 늘어난다.


## 7. 작성일자

- 2026-05-28
