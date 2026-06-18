# Error Policy

## Error Shape

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Readable error message"
  }
}
```

## Common Error Codes

- `VALIDATION_ERROR`: 입력값이 잘못됨
- `NOT_FOUND`: 요청한 항목이 없음
- `CONFLICT`: 현재 상태와 충돌
- `INTERNAL_ERROR`: 예상하지 못한 오류

## UI Error Rules

- 사용자가 다음 행동을 알 수 있는 메시지를 보여준다.
- 내부 stack trace, 파일 경로, secret은 노출하지 않는다.
- 입력 오류는 가능한 한 해당 입력 근처에 표시한다.
