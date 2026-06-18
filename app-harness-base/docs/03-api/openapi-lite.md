# API Contract

이 앱에 API가 필요할 때 작성합니다.

API가 없는 정적 앱이면 이 파일에 "No backend API in V1"이라고 명시하고, UI 동작과 storage contract를 `docs/04-data/schema.md`에 적습니다.

## Base Path

TBD

## Response Envelope

Success:

```json
{
  "success": true,
  "data": {}
}
```

Failure:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Readable error message"
  }
}
```

## Resources

TBD

## Endpoints

TBD
