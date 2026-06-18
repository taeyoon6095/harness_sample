# 현재 스프린트

## 목표

Todo CRUD를 요구사항, API 표준, 화면, QA 기준에 맞춰 구현 가능한 작업 단위로 관리한다.

## 작업판

- [x] T-001 Requirements 작성
  - Owner: planner
  - Status: DONE
  - Output: `docs/requirements/todo-v1.md`
  - Done: Todo CRUD 범위와 Acceptance Criteria 작성

- [x] T-002 Architecture 작성
  - Owner: planner
  - Status: DONE
  - Output: `docs/architecture/architecture-v1.md`
  - Done: React, Spring Boot, PostgreSQL 구조 정리

- [ ] T-003 CRUD API 설계 및 구현
  - Owner: backend
  - Status: TODO
  - Depends on: T-001, T-002
  - Output: `docs/designs/backend-design.md`, backend code, tests
  - Done: 생성/조회/수정/삭제/완료 변경 API와 실패 케이스 검증

- [ ] T-004 React UI 설계 및 구현
  - Owner: frontend
  - Status: TODO
  - Depends on: T-003 API contract
  - Output: `docs/designs/frontend-design.md`, frontend code
  - Done: CRUD 화면 흐름과 로딩/빈/오류 상태 반영

- [ ] T-005 QA 검증
  - Owner: qa
  - Status: BLOCKED
  - Depends on: T-003, T-004
  - Output: `docs/qa/qa-*.md`
  - Done: 필수 CRUD 시나리오 PASS 또는 실패/차단 사유 기록

## 작업판 규칙

- Backend 작업이 API 계약을 바꾸면 Frontend와 QA task의 Depends on을 갱신한다.
- QA 중 발견한 문제는 `tasks/bugs.md`에 등록한다.
- 완료 또는 차단 상태 변화는 `handoff.md`에 반영한다.
