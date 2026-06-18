# Skill: App Build

새 앱을 만들 때 사용하는 상위 절차입니다.

## When To Use

- 사용자가 새 앱을 만들고 싶다고 말했을 때
- 아이디어를 실제 앱 구조와 첫 구현으로 바꿔야 할 때
- 정적 HTML, 프론트엔드 앱, 백엔드 앱 중 어떤 형태로 만들지 정해야 할 때

## Steps

1. `AGENTS.md`, `handoff.md`, `tasks/README.md`, `tasks/sprint-current.md`를 읽는다.
2. 앱 아이디어, 대상 사용자, 핵심 가치를 `docs/01-product/app-brief.md`에 정리한다.
3. V1 기능과 Acceptance Criteria를 `docs/01-product/requirements-v1.md`에 작성한다.
4. 앱 형태를 결정한다: static HTML, frontend app, backend app.
5. 화면 흐름을 `docs/05-ui/screen-map.md`에 작성한다.
6. 저장 구조를 `docs/04-data/schema.md`에 작성한다.
7. `tasks/sprint-current.md`를 앱별 작업판으로 갱신한다.
8. 실제 앱 파일을 `app/`에 구현한다.
9. QA 기준을 `docs/06-qa/*`와 `docs/99-reports/qa-*.md`에 남긴다.
10. 완료/미완료/위험을 `handoff.md`에 반영한다.

## Required Outputs

- `docs/01-product/app-brief.md`
- `docs/01-product/requirements-v1.md`
- `docs/05-ui/screen-map.md`
- `docs/04-data/schema.md`
- `tasks/sprint-current.md`
- `app/`
- `docs/99-reports/qa-*.md`
- `handoff.md`

## Done Criteria

- 앱의 첫 화면과 핵심 행동이 명확하다.
- 실제 앱 파일이 `app/`에 있다.
- 검증하지 않은 항목은 NOT RUN 또는 BLOCKED로 남긴다.
