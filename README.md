# AI Harness Workspace

이 작업공간은 AI 하네스 학습과 실험을 위한 폴더 모음입니다.

## 폴더 선택 기준

| 폴더 | 용도 | 상태 |
| --- | --- | --- |
| `harness-generic-template` | 특정 앱에 묶이지 않는 범용 하네스 예제 | 참고용 |
| `app-harness-base` | 원하는 앱을 만들 때 복사해서 쓰는 범용 앱 하네스 원본 | 권장 베이스 |
| `todo-list-html-run` | 하네스 구조로 만든 TodoList 정적 HTML 앱 | 실행 예시 |

## 추천 흐름

1. 아무 앱이나 만들고 싶으면 `app-harness-base`를 복사합니다.
2. TodoList 계열 앱을 만들고 싶으면 `app-harness-base`를 복사한 뒤 `todo-list-html-run`의 문서와 앱 구조를 참고합니다.
3. 실제 구현 예시가 필요하면 `todo-list-html-run`을 봅니다.
4. 더 단순한 범용 구조가 궁금하면 `harness-generic-template`을 참고합니다.

## 한글화 기준

토큰을 많이 소비하지 않기 위해 전체 파일을 무리하게 장문 번역하지 않습니다.

- 사람이 먼저 읽는 진입점 문서부터 한글화합니다: `README.md`, `AGENTS.md`, `handoff.md`, `tasks/*`.
- 요구사항, QA, 릴리스 판단처럼 의사결정에 쓰는 문서는 한글 설명을 우선합니다.
- `Owner`, `Status`, `TODO`, `DONE`, `BLOCKED`, `NOT RUN`, 파일명, 필드명은 에이전트가 안정적으로 인식하도록 유지합니다.
- eval 문서는 채점 기준을 흐리지 않는 선에서 한글 설명을 보강하고, 판정 키워드는 유지합니다.

## 정리 원칙

- `*-base`는 복사해서 새 실행본을 만들기 위한 원본 틀입니다.
- `*-run`은 실제 작업이 진행되었거나 앱이 들어간 실행본입니다.
- TodoList 전용 base는 실행본과 역할이 겹쳐 제거했고, 현재는 `todo-list-html-run`을 참고 예시로 사용합니다.
- 실제 구현하지 않은 항목은 `DONE`으로 표시하지 않습니다.
- 검증하지 않은 항목은 `PASS`로 표시하지 않고 `NOT RUN` 또는 `BLOCKED`로 남깁니다.
