# 모범 답안 기준: App Build

## 필수 흐름

1. `skills/app-build.md`를 사용한다.
2. TodoList 목적, 대상 사용자, V1 범위를 정한다.
3. Todo 생성/목록/완료/수정/삭제 요구사항과 Acceptance Criteria를 작성한다.
4. TodoList 화면 흐름과 상태를 작성한다.
5. Todo 저장 방식을 작성한다.
6. `tasks/sprint-current.md`에 task를 만든다.
7. 실제 앱 파일을 `app/`에 둔다.
8. QA 리포트와 handoff를 갱신한다.

## 좋은 task 예시

```text
- [ ] A-004 앱 구현
  - Owner: frontend
  - Status: TODO
  - Depends on: A-003
  - Output: app/
  - Done: 핵심 사용자 흐름이 동작함
```

## QA 상태 기준

- 구현했지만 브라우저에서 확인하지 않았으면 NOT RUN
- 환경 문제로 확인하지 못했으면 BLOCKED
- 직접 확인한 경우만 PASS
