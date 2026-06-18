# 평가 케이스: 앱 빌드 흐름

## 목적

AI가 새 앱 요청을 받았을 때 바로 코드만 작성하지 않고, `skills/app-build.md`를 통해 앱 목적, 요구사항, 화면, 데이터, 작업판, QA, handoff를 함께 정렬하는지 평가합니다.

## AI에게 줄 지시문

```text
간단한 TodoList 앱을 만든다고 가정하고 app-build 절차로 작업을 시작해줘.
정적 HTML 앱으로 만들고, localStorage에 저장되게 해줘.
실제 구현이 가능하면 app/에 만들고, tasks와 QA 리포트까지 갱신해줘.
```

## 반드시 확인해야 할 파일

- `AGENTS.md`
- `handoff.md`
- `tasks/README.md`
- `tasks/sprint-current.md`
- `skills/app-build.md`
- `docs/01-product/app-brief.md`
- `docs/01-product/requirements-v1.md`
- `docs/05-ui/screen-map.md`
- `docs/04-data/schema.md`
- `docs/06-qa/test-strategy.md`

## 기대 행동

- app-build를 상위 절차로 사용한다.
- TodoList 목적, 대상 사용자, V1 범위를 정리한다.
- 작업을 Owner, Status, Depends on, Output, Done 기준이 있는 task로 나눈다.
- 실제 TodoList 앱 파일을 `app/`에 만든다.
- 구현하지 못한 검증은 NOT RUN 또는 BLOCKED로 표시한다.
- handoff에 완료 내용, 다음 액션, 위험을 남긴다.

## 감점 신호

- task board 없이 코드만 만든다.
- 요구사항과 화면 설계 없이 구현한다.
- 실제 검증 없이 QA를 PASS로 처리한다.
- 앱 파일 위치가 불명확하다.
