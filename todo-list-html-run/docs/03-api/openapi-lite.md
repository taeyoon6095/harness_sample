# API Contract

TodoList HTML Run은 정적 앱이므로 backend API는 없습니다.

아래 Todo shape은 앱 내부 state와 localStorage에 저장되는 구조를 설명합니다.

## Todo

```json
{
  "id": "todo-1",
  "title": "Write QA report",
  "completed": false,
  "createdAt": "2026-06-18T10:00:00Z",
  "updatedAt": "2026-06-18T10:00:00Z"
}
```

## Endpoints

### POST `/api/todos`

Create Todo.

### GET `/api/todos`

List Todos.

### PATCH `/api/todos/{id}`

Update title or completed state.

### DELETE `/api/todos/{id}`

Delete Todo.

## Status Codes

- `200`: read or update success
- `201`: create success
- `204`: delete success
- `400`: validation error
- `404`: todo not found
- `500`: unexpected server error
