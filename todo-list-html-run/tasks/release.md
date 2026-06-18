# 릴리스 작업판

## 후보

TodoList HTML Run

## 릴리스 전 필수 작업

- [ ] R-001 Browser QA completed
  - Owner: qa
  - Status: TODO
  - Depends on: `tasks/sprint-current.md` TL-006
  - Output: `docs/99-reports/qa-html-run.md`
  - Done: 핵심 브라우저 시나리오 PASS/FAIL 기록

- [ ] R-002 Release report completed
  - Owner: release-manager
  - Status: BLOCKED
  - Depends on: R-001
  - Output: `docs/99-reports/release-html-run.md`
  - Done: 릴리스 가능 여부와 known issues 정리

- [ ] R-003 Handoff updated
  - Owner: release-manager
  - Status: BLOCKED
  - Depends on: R-002
  - Output: `handoff.md`
  - Done: 다음 액션과 위험 갱신

## 릴리스 규칙

브라우저 수동 QA가 완료되기 전에는 release ready로 표시하지 않는다.
