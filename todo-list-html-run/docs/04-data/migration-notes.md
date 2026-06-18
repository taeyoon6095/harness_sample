# Migration Notes

데이터 구조가 바뀔 때 작성합니다.

정적 앱이나 localStorage 앱이라도 저장 구조가 바뀌면 migration 또는 호환성 처리 방식을 적습니다.

## Current Version

v1

## Migration Plan

No migration required for initial localStorage version.

## Rollback Plan

Clear localStorage key:

```text
todo-list-html-run-v1
```
