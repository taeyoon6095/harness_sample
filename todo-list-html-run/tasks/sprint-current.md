# 현재 스프린트

## 목표

TodoList V1을 정적 HTML 앱으로 구현하고 검증 가능한 상태로 만든다.

## 작업판

- [x] TL-001 앱 형태와 저장 방식 확정
  - Owner: planner
  - Status: DONE
  - Source: `docs/02-architecture/system-overview.md`
  - Output: `docs/02-architecture/system-overview.md`, `docs/04-data/schema.md`
  - Done: Static HTML + localStorage로 결정

- [x] TL-002 TodoList 요구사항 확정
  - Owner: planner
  - Status: DONE
  - Depends on: TL-001
  - Output: `docs/01-product/requirements-v1.md`
  - Done: V1 포함/제외 기능과 Acceptance Criteria 확정

- [x] TL-003 TodoList 화면 설계
  - Owner: frontend
  - Status: DONE
  - Depends on: TL-002
  - Output: `docs/05-ui/screen-map.md`, `docs/05-ui/accessibility-checklist.md`
  - Done: 생성/목록/수정/완료/삭제 화면 상태 정의

- [x] TL-004 TodoList 앱 구현
  - Owner: frontend
  - Status: DONE
  - Depends on: TL-003
  - Output: `app/index.html`
  - Done: 핵심 Todo 흐름 구현 완료

- [x] TL-005 정적 검사
  - Owner: qa
  - Status: DONE
  - Depends on: TL-004
  - Output: `docs/99-reports/qa-html-run.md`
  - Done: JavaScript 문법 검사 통과

- [ ] TL-006 브라우저 수동 QA
  - Owner: qa
  - Status: TODO
  - Depends on: TL-004
  - Output: `docs/99-reports/qa-html-run.md`
  - Done: 핵심 시나리오 PASS/FAIL/NOT RUN 기록

- [ ] TL-007 릴리스 판단
  - Owner: release-manager
  - Status: BLOCKED
  - Depends on: TL-006
  - Output: `docs/99-reports/release-html-run.md`
  - Done: 릴리스 가능 여부와 known issues 정리

## 완료 기준

- TodoList V1 범위가 명확하다.
- 실제 앱 파일이 `app/`에 있다.
- QA 리포트와 handoff가 갱신된다.

## 작업판 규칙

- optional 기능은 V1 포함 여부를 명확히 한 뒤 task로 만든다.
- 구현하지 않은 기능은 DONE으로 표시하지 않는다.
- task 상태가 바뀌면 `handoff.md`도 갱신한다.
