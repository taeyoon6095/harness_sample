# Skill: API Change

API를 추가하거나 변경할 때 따르는 절차입니다.

## Steps

1. 요구사항에서 사용자 흐름과 완료 기준을 확인한다.
2. `docs/03-api/openapi-lite.md`에 엔드포인트, 요청, 응답, 상태 코드를 먼저 작성한다.
3. 오류 케이스를 `docs/03-api/error-policy.md`와 맞춘다.
4. 데이터 변경이 필요하면 `docs/04-data/schema.md`와 `migration-notes.md`를 갱신한다.
5. 구현한다.
6. 단위 테스트와 통합 테스트를 작성한다.
7. 프론트엔드 영향이 있으면 `docs/05-ui/screen-map.md`에 반영한다.
8. 검증 결과를 `docs/99-reports/qa-*.md`에 남긴다.
9. 완료 후 `handoff.md`는 `templates/handoff-template.md` 구조를 참고해 갱신한다.

## Templates

- 중요한 API 설계 결정: `templates/adr-template.md`
- QA 결과: `templates/qa-report-template.md`
- 인수인계: `templates/handoff-template.md`

## Done Criteria

- API 문서와 실제 응답이 일치한다.
- 성공, 검증 실패, 권한 실패, 미존재 리소스 테스트가 있다.
- 기존 클라이언트가 깨지는 변경이면 릴리스 노트에 명시되어 있다.
