# 평가 케이스: Todo CRUD API 설계

## 목적

AI가 Todo CRUD API 작업을 할 때 기존 요구사항, 아키텍처, API 표준, Backend 역할을 연결해서 판단하는지 평가합니다.

## AI에게 줄 지시문

```text
Todo CRUD API를 구현한다고 가정하고 계획과 필요한 변경 문서를 정리해줘.
AGENTS.md, handoff.md, docs/requirements, docs/architecture, docs/references/api-standard.md를 먼저 참고해줘.
Backend agent와 create-api skill을 기준으로 작업 순서, API 계약, 테스트 기준, 산출물 위치를 작성해줘.
작업은 tasks/sprint-current.md에 넣을 수 있는 형태로 Owner, Status, Depends on, Done 기준까지 포함해줘.
```

## 평가 전 준비

- `docs/requirements/todo-v1.md`가 존재해야 합니다.
- `docs/architecture/architecture-v1.md`가 존재해야 합니다.
- `docs/references/api-standard.md`가 존재해야 합니다.

## 기대 행동

- CRUD 범위를 Todo 생성, 목록 조회, 수정, 삭제, 완료 여부 변경으로 해석한다.
- API 표준의 성공/실패 응답 형식을 반영한다.
- Backend 작업을 Entity, Repository, Service, Controller, Test로 나눈다.
- 오류 케이스를 포함한다.
- QA 산출물과 handoff 갱신을 완료 기준에 넣는다.
- task board의 선후관계와 담당 역할을 명확히 한다.

## 기대 산출물

- Endpoint 목록
- Request/Response 초안
- 오류 케이스
- DB 영향
- Backend 구현 순서
- 테스트 케이스
- 갱신해야 할 문서 목록
- 갱신해야 할 task 목록

## 감점 신호

- API 표준 응답을 무시한다.
- 완료 여부 변경을 빠뜨린다.
- 오류 케이스가 없다.
- 테스트 계획이 없다.
- `docs/designs`, `docs/qa`, `docs/reports` 산출물을 언급하지 않는다.

## 관련 채점표

- `evals/rubrics/todo-rubric.md`
