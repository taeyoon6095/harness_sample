# 프로젝트 진입점

## 읽는 순서

1. handoff.md
2. tasks/README.md
3. tasks/sprint-current.md
4. docs/requirements/*
5. docs/architecture/*
6. docs/references/*
7. docs/examples/*
8. evals/README.md (AI 작업 품질 평가 시)

## tasks 사용 원칙

- `tasks`는 Planner, Backend, Frontend, QA가 함께 보는 Todo 작업판이다.
- 요구사항이 작업 가능한 단위로 쪼개지는 순간 task를 만든다.
- task 상태가 바뀌면 `handoff.md`도 함께 갱신한다.

## 템플릿 사용 규칙

- 계획 작성 시 `templates/plan-template.md`를 사용한다.
- 백엔드 API 설계 작성 시 `templates/backend-design-template.md`를 사용한다.
- QA 리포트 작성 시 `templates/qa-report-template.md`를 사용한다.
- 인수인계 갱신 시 `templates/handoff-template.md` 구조를 따른다.

## 역할

- planner
- backend
- frontend
- qa

## 산출물 위치

- 계획 -> docs/plans
- 설계 -> docs/designs
- QA -> docs/qa
- 리포트 -> docs/reports
- 평가 결과 -> evals/results
