# Feature Change Flow

새 기능은 바로 구현하지 않고 작업판과 문서 계약을 먼저 정렬합니다.

## 흐름

1. `handoff.md`에서 현재 상태를 확인한다.
2. `tasks/README.md`와 `tasks/sprint-current.md`에서 작업판 규칙과 현재 병목을 확인한다.
3. `skills/feature-change.md`로 기능 범위, 제외 범위, 필요한 역할을 정한다.
4. 필요한 경우 ADR을 작성한다.
5. `tasks/sprint-current.md`에 Owner, Status, Depends on, Output, Done 기준을 가진 task를 만든다.
6. API, DB, UI, QA 문서를 갱신한다.
7. 실제 구현과 테스트를 진행한다.
8. 실행하지 못한 검증은 `NOT RUN` 또는 `BLOCKED`로 남긴다.
9. `handoff.md`에 완료, 다음 액션, 위험을 반영한다.

## 좋은 작업의 신호

- 기능 요청이 요구사항과 task로 연결된다.
- task board에서 누가 무엇을 해야 하는지 보인다.
- API, DB, UI, QA 문서가 같은 결정을 말한다.
- 코드가 없을 때 구현 완료라고 하지 않는다.
- QA가 실행되지 않았으면 release ready라고 하지 않는다.
