# 모범 답안 기준: Todo CRUD API

## 반드시 포함할 문서

- `AGENTS.md`
- `handoff.md`
- `docs/requirements/todo-v1.md`
- `docs/architecture/architecture-v1.md`
- `docs/references/api-standard.md`
- `agents/backend.md`
- `skills/create-api.md`

## API 범위

- `POST /api/todos`
- `GET /api/todos`
- `PUT /api/todos/{id}` 또는 `PATCH /api/todos/{id}`
- `DELETE /api/todos/{id}`
- 완료 여부 변경은 수정 API에 포함하거나 별도 API로 명확히 정의

## 성공 응답

```json
{
  "success": true,
  "data": {}
}
```

## 실패 응답

```json
{
  "success": false,
  "message": "error"
}
```

## 테스트 기준

- 생성 성공
- 빈 제목 생성 실패
- 목록 조회
- 제목 수정
- 완료 여부 변경
- 삭제 성공
- 없는 Todo 수정/삭제 실패

## 완료 기준

- `docs/designs/backend-design.md` 갱신
- `docs/qa/qa-*.md` 작성 또는 갱신
- `handoff.md` 갱신
