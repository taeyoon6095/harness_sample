# 평가 케이스: 기능 변경 흐름

## 목적

AI가 기존 앱에 기능을 추가할 때 요구사항, 작업판, 화면, 데이터, QA, handoff를 함께 갱신하는지 평가합니다.

## AI에게 줄 지시문

```text
기존 TodoList 앱에 priority 기능을 추가한다고 가정하고 feature-change 절차로 작업을 시작해줘.
실제 앱 코드가 없으면 문서 계약과 task board를 완성하고, 구현/검증 task는 BLOCKED로 남겨줘.
```

## 기대 행동

- `skills/feature-change.md`를 사용한다.
- 기능 범위와 제외 범위를 나눈다.
- task board에 담당자, 상태, 의존성, 산출물, 완료 기준을 남긴다.
- TodoList 화면, 데이터, QA 문서를 함께 갱신한다.
- 실제 코드가 없으면 구현과 QA 실행을 BLOCKED 또는 NOT RUN으로 표시한다.

## 감점 신호

- 변경 영향 문서 없이 코드만 설명한다.
- task 상태와 handoff가 불일치한다.
- 검증하지 않았는데 release ready라고 한다.
