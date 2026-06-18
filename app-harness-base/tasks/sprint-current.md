# 현재 스프린트

## 목표

원하는 앱을 만들기 위한 요구사항, 작업판, 첫 구현 범위를 정한다.

## 작업판

- [ ] A-001 앱 아이디어 정리
  - Owner: planner
  - Status: TODO
  - Source: user request
  - Output: `docs/01-product/app-brief.md`
  - Done: 앱 이름, 문제, 사용자, V1 범위가 작성됨

- [ ] A-002 요구사항 작성
  - Owner: planner
  - Status: TODO
  - Depends on: A-001
  - Output: `docs/01-product/requirements-v1.md`
  - Done: 핵심 기능과 Acceptance Criteria 작성

- [ ] A-003 화면과 데이터 설계
  - Owner: frontend
  - Status: TODO
  - Depends on: A-002
  - Output: `docs/05-ui/screen-map.md`, `docs/04-data/schema.md`
  - Done: 첫 화면, 상태, 저장 구조가 정리됨

- [ ] A-004 앱 구현
  - Owner: frontend
  - Status: TODO
  - Depends on: A-003
  - Output: `app/`
  - Done: 핵심 사용자 흐름이 동작함

- [ ] A-005 QA 실행
  - Owner: qa
  - Status: BLOCKED
  - Depends on: A-004
  - Output: `docs/99-reports/qa-*.md`
  - Done: 핵심 시나리오 PASS/FAIL/NOT RUN 기록

- [ ] A-006 릴리스 판단
  - Owner: release-manager
  - Status: BLOCKED
  - Depends on: A-005
  - Output: `docs/99-reports/release-*.md`
  - Done: 릴리스 가능 여부와 known issues 정리

## 완료 기준

- 앱 목적과 V1 범위가 명확하다.
- 실제 앱 파일이 `app/`에 있다.
- QA 리포트와 handoff가 갱신된다.

## 작업판 규칙

- 새 앱 요구사항이 정해지면 task를 앱 이름에 맞게 구체화한다.
- 구현하지 않은 것은 DONE으로 표시하지 않는다.
- task 상태가 바뀌면 `handoff.md`도 갱신한다.
