# QA: TodoList HTML Run

## 범위

`app/index.html`에 있는 정적 TodoList 앱.

## 환경

- Runtime: browser
- Backend: none
- Storage: localStorage

## 요약

앱 파일은 생성되었고 내장 JavaScript 문법 검사를 통과했습니다. 브라우저 수동 QA는 아직 대기 중입니다.

## 테스트 결과

| 시나리오 | Status | 증거 | 메모 |
| --- | --- | --- | --- |
| JavaScript 문법 검사 | PASS | 내장 스크립트에 `node --check` 실행 | 완료 |
| 브라우저에서 `app/index.html` 열기 | NOT RUN | 수동 QA 대기 | 필수 |
| 빈 상태 표시 | NOT RUN | 수동 QA 대기 | 필수 |
| Todo 생성 | NOT RUN | 수동 QA 대기 | 필수 |
| 빈 제목 검증 | NOT RUN | 수동 QA 대기 | 필수 |
| 완료 상태 변경 | NOT RUN | 수동 QA 대기 | 필수 |
| 제목 수정 | NOT RUN | 수동 QA 대기 | 필수 |
| Todo 삭제 | NOT RUN | 수동 QA 대기 | 필수 |
| 전체/진행/완료 필터 | NOT RUN | 수동 QA 대기 | 필수 |
| 새로고침 후 localStorage 유지 | NOT RUN | 수동 QA 대기 | 필수 |
| 모바일 레이아웃 겹침 없음 | NOT RUN | 수동 QA 대기 | 필수 |

## 발견한 버그

아직 기록된 런타임 버그는 없습니다.

## 테스트 공백

- 브라우저 수동 QA가 완료되지 않았습니다.
- 모바일 화면 폭에서 시각 검증하지 않았습니다.
- 스크린 리더 접근성 동작은 검증하지 않았습니다.
- 이 환경에서 브라우저 자동 확인을 시작하지 못해 브라우저 시나리오는 NOT RUN으로 남겼습니다.

## 릴리스 판단

Conditional Block.

Reason: 정적 문법 검사는 통과했지만 브라우저 수동 QA가 완료되지 않았습니다.
