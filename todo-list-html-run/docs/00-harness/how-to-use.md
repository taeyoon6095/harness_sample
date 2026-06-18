# How To Use This Harness

## 이 하네스의 목적

이 폴더는 TodoList 앱을 만들 때 AI가 단발성 답변으로 끝나지 않고, 요구사항, 작업판, 구현, QA, 인수인계를 함께 남기도록 돕습니다.

좋은 하네스는 다음 질문에 답합니다.

- 어떤 앱을 만들 것인가?
- 누가 담당하고, 어디까지 진행되었는가?
- 어떤 문서를 먼저 읽어야 하는가?
- 어떤 역할로 판단해야 하는가?
- 완료 기준은 무엇인가?
- 실제 앱 파일은 어디에 있는가?
- 작업 후 어디에 결과를 남겨야 하는가?

## 새 앱을 시작할 때

AI에게 다음처럼 지시합니다.

```text
AGENTS.md와 handoff.md를 먼저 읽고, skills/app-build.md 절차로 TodoList 앱 작업을 시작해줘.
TodoList 요구사항을 requirements, screen-map, tasks로 나누고 실제 앱 파일은 app/에 만들어줘.
```

## tasks를 쓰는 방식

`tasks`는 사람의 투두리스트와 비슷하지만, 멀티에이전트가 함께 보는 공유 작업판입니다.

- 새 앱 요청이 들어오면 planner가 작업 단위로 나눕니다.
- 각 작업에는 Owner, Status, Depends on, Output, Done 기준을 적습니다.
- frontend, backend, qa, release-manager는 자기 task 상태를 갱신합니다.
- 막힌 작업은 BLOCKED로 표시하고 이유를 handoff에도 남깁니다.
- 완료된 작업은 task를 체크하고 검증 결과를 문서에 남깁니다.

예:

```text
- [ ] A-004 앱 구현
  - Owner: frontend
  - Status: TODO
  - Depends on: A-003
  - Output: app/
  - Done: 핵심 사용자 흐름이 동작함
```

## 앱 코드와 연결할 때

1. 실제 앱 파일 위치를 `app/`에 둡니다.
2. 앱 형태가 정적 HTML인지, 프론트엔드 프로젝트인지, 백엔드 포함인지 `docs/02-architecture/system-overview.md`에 적습니다.
3. 저장 방식은 `docs/04-data/schema.md`에 적습니다.
4. 화면 흐름은 `docs/05-ui/screen-map.md`에 적습니다.
5. 첫 작업은 사용자가 바로 써볼 수 있는 작은 핵심 흐름으로 시작합니다.

## 문서 갱신 기준

- 앱 목적이 바뀌면 `docs/01-product/app-brief.md`
- 요구사항이 바뀌면 `docs/01-product/requirements-v1.md`
- 시스템 구조가 바뀌면 `docs/02-architecture/*`
- API가 바뀌면 `docs/03-api/*`
- 데이터 구조가 바뀌면 `docs/04-data/*`
- 화면 흐름이 바뀌면 `docs/05-ui/*`
- 테스트 기준이 바뀌면 `docs/06-qa/*`
- 중요한 선택을 했으면 `docs/08-decisions/adr-*.md`

## 좋은 작업 지시 예시

```text
app-build 절차로 TodoList 앱을 만들어줘.
정적 HTML로 만들고, localStorage에 저장되게 해줘.
tasks와 QA 리포트까지 갱신해줘.
```

```text
qa agent 역할로 현재 app/ 구현을 검증해줘.
docs/06-qa/test-strategy.md 기준으로 확인하고 docs/99-reports/qa-001.md를 작성해줘.
```

## 하네스 유지 보수 원칙

- 문서는 다음 작업자가 바로 움직일 수 있게 씁니다.
- 완료된 작업은 task만 체크하지 말고 인수인계에도 반영합니다.
- 검증하지 않은 내용은 PASS로 쓰지 않습니다.
- 불확실한 내용은 결정한 척하지 말고 질문으로 남깁니다.
