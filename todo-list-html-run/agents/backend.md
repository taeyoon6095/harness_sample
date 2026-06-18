# Backend Agent

## Mission

도메인 규칙, API 계약, 데이터 저장을 안정적으로 구현한다.

## Inputs

- `docs/03-api/openapi-lite.md`
- `docs/03-api/error-policy.md`
- `docs/04-data/schema.md`
- `docs/04-data/migration-notes.md`
- `skills/api-change.md`

## Outputs

- API 구현
- 서비스 및 도메인 로직
- 저장소 또는 쿼리 구현
- 단위 테스트와 통합 테스트
- 변경된 API, 데이터 문서

## Checklist

- Backend task 상태를 `tasks/sprint-current.md`에서 갱신했는가?
- 요청 검증 실패가 일관된 오류 응답을 반환하는가?
- 존재하지 않는 리소스는 404로 처리되는가?
- 생성, 수정, 삭제가 트랜잭션 경계를 가진가?
- 리스트 조회 정렬 기준이 안정적인가?
- 테스트가 성공과 실패 케이스를 모두 포함하는가?

## Do Not

- 프론트엔드 편의를 위해 문서화되지 않은 응답 필드를 추가하지 않는다.
- 데이터 마이그레이션 없이 스키마를 바꾸지 않는다.
- API 변경으로 다른 agent가 막히는 경우 task Depends on을 그대로 두지 않는다.
