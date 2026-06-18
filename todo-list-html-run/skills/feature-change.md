# Skill: Feature Change

새 기능 요청을 받았을 때 사용하는 상위 절차입니다.

이 스킬은 직접 구현 절차라기보다 planner, backend, frontend, qa, release-manager가 같은 작업판을 보고 움직이도록 기능 작업을 여는 절차입니다.

## When To Use

- 새 사용자 기능 요청이 들어왔을 때
- 기존 기능에 필드나 상태가 추가될 때
- API, DB, UI, QA 중 둘 이상에 영향이 있는 변경일 때
- 실제 코드가 아직 없어도 문서 계약과 작업판을 먼저 정리해야 할 때

## Steps

1. `AGENTS.md`, `handoff.md`, `tasks/README.md`, `tasks/sprint-current.md`를 읽는다.
2. 요구사항 문서에서 사용자 가치와 Acceptance Criteria를 확인한다.
3. 기능 범위와 제외 범위를 나눈다.
4. 필요한 결정이 있으면 `templates/adr-template.md`로 ADR을 작성한다.
5. `tasks/sprint-current.md`에 Owner, Status, Depends on, Output, Done 기준이 있는 task를 만든다.
6. API 영향이 있으면 `skills/api-change.md`를 따른다.
7. UI 영향이 있으면 `skills/ui-change.md`를 따른다.
8. QA 기준을 `docs/06-qa/*`와 `templates/qa-report-template.md`에 맞춰 갱신한다.
9. 실제 코드가 없거나 실행할 수 없으면 구현/검증 task를 `BLOCKED`로 표시한다.
10. 완료 내용, 막힌 일, 다음 액션을 `handoff.md`에 반영한다.

## Required Outputs

- 갱신된 `tasks/sprint-current.md`
- 필요한 요구사항, API, 데이터, UI, QA 문서
- 필요한 경우 ADR
- QA 리포트 또는 QA 예정 리포트
- 갱신된 `handoff.md`

## Done Criteria

- 새 기능의 범위와 제외 범위가 명확하다.
- 작업판에서 담당자, 상태, 의존성, 산출물, 완료 기준이 보인다.
- 문서 계약과 QA 기준이 서로 일치한다.
- 실제 구현이 안 된 경우 release ready로 표시하지 않는다.
