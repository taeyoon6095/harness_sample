# Handoff

## 현재 상태

- `app-harness-base` 계열 하네스 구조를 기준으로 TodoList HTML 실행본 정리 완료
- 정적 HTML 앱 구현 완료: `app/index.html`
- 저장 방식은 localStorage로 확정
- JavaScript 문법 검사 통과
- 브라우저 수동 QA는 아직 미실행

## 현재 초점

TodoList HTML 앱을 브라우저에서 직접 검증하고 QA 리포트를 갱신한다.

## 완료한 일

- Todo 생성, 조회, 완료 토글, 제목 수정, 삭제 구현
- 전체/진행/완료 필터 구현
- localStorage 저장 구현
- 빈 제목 validation 구현
- 빈 상태와 오류 상태 구현
- 하네스 작업판과 QA 리포트 갱신

## 다음 작업

1. 브라우저에서 `app/index.html`을 연다.
2. `docs/99-reports/qa-html-run.md`의 NOT RUN 항목을 수동 검증한다.
3. 모바일 폭에서 레이아웃 겹침을 확인한다.
4. QA 통과 후 `tasks/release.md`와 `docs/99-reports/release-html-run.md`를 갱신한다.

## 열린 질문

- 전체 삭제 기능을 추가할 것인가?
- priority 기능을 다음 스프린트에 포함할 것인가?
- export/import가 필요한가?

## 위험

- localStorage는 브라우저별 저장소라 기기 간 동기화되지 않는다.
- 브라우저 수동 QA가 아직 완료되지 않았다.

## 마지막 갱신

2026-06-18
