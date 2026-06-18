# Tasks 사용 규칙

`tasks`는 앱 하네스의 공유 작업판입니다. 사람으로 치면 투두리스트이고, 멀티에이전트 구조에서는 Planner, Backend, Frontend, QA가 같은 진행 상황을 보기 위한 기준입니다.

## 언제 task를 만드는가

- 기능 요청이 새로 들어왔을 때
- 요구사항을 구현 가능한 단위로 나눌 때
- Backend, Frontend, QA 중 다른 역할에 넘길 일이 생겼을 때
- QA 중 버그나 미검증 항목이 발견되었을 때
- 릴리스 전에 남은 체크가 생겼을 때

## 파일 역할

- `sprint-current.md`: 이번에 실제로 처리할 작업
- `backlog.md`: 이번 범위가 아닌 후속 개선
- `bugs.md`: 발견된 버그와 재현 절차

## agent별 책임

- `planner`: 작업을 만들고 우선순위를 정한다.
- `backend`: API, DB, 서버 테스트 관련 task를 갱신한다.
- `frontend`: 화면, 상태, API 연동 관련 task를 갱신한다.
- `qa`: 검증 task와 버그 task를 만든다.

## task 상태

- `TODO`: 아직 시작하지 않음
- `IN_PROGRESS`: 진행 중
- `BLOCKED`: 다른 작업이나 질문 때문에 막힘
- `DONE`: 완료 기준 충족

## 권장 형식

```text
- [ ] T-001 Todo 생성 API 구현
  - Owner: backend
  - Status: TODO
  - Depends on: requirements 확정
  - Output: docs/designs/backend-design.md, code, tests
  - Done: 생성 성공/실패 케이스 검증
```

## handoff와의 관계

`tasks`는 작업별 상세 상태이고, `handoff.md`는 전체 상황 요약입니다. task 상태가 바뀌면 handoff의 Current, Next, Risk도 함께 맞춥니다.
