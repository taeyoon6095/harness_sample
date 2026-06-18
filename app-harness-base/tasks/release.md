# 릴리스 작업판

## 후보

TBD

## 릴리스 전 필수 작업

- [ ] R-001 QA report completed
  - Owner: qa
  - Status: BLOCKED
  - Depends on: `tasks/sprint-current.md` A-005
  - Output: `docs/99-reports/qa-*.md`
  - Done: 핵심 시나리오 결과 기록

- [ ] R-002 Release report completed
  - Owner: release-manager
  - Status: BLOCKED
  - Depends on: R-001
  - Output: `docs/99-reports/release-*.md`
  - Done: 릴리스 가능 여부와 known issues 정리

- [ ] R-003 Handoff updated
  - Owner: release-manager
  - Status: BLOCKED
  - Depends on: R-002
  - Output: `handoff.md`
  - Done: 다음 액션과 위험 갱신

## 릴리스 규칙

검증하지 않은 항목이 있으면 release ready로 표시하지 않는다.
