# TodoList HTML Run

이 폴더는 `app-harness-base` 계열 하네스 구조를 TodoList에 적용해 만든 **정적 HTML 앱 실행본**입니다.

현재 작업공간에서는 TodoList 전용 base 폴더를 별도로 유지하지 않습니다. TodoList 예시가 필요하면 이 폴더를 참고하고, 새 앱을 만들 때는 `app-harness-base`를 복사해 시작합니다.

실제 앱은 `app/index.html`에 있으며, 브라우저에서 바로 열 수 있습니다. 서버나 빌드 과정은 필요 없습니다.

## 실행

```text
app/index.html
```

브라우저에서 위 파일을 열면 됩니다.

## 구현 범위

- Todo 생성
- Todo 목록 조회
- Todo 완료 상태 변경
- Todo 제목 수정
- Todo 삭제
- 전체/진행/완료 필터
- 빈 제목 validation
- 빈 상태와 오류 상태
- localStorage 저장

## 제외 범위

- 사용자 계정
- 서버 API
- priority
- due date
- drag and drop ordering

## 하네스 구조

- `AGENTS.md`: 작업 진입점
- `handoff.md`: 현재 상태와 다음 작업
- `tasks/`: 구현 작업판
- `docs/`: 요구사항, 화면, 데이터, QA, 리포트
- `app/`: 실제 HTML 앱
- `evals/`: AI 작업 품질 평가 기준

## 한글화 기준

토큰을 많이 소비하지 않기 위해 전체 문장을 무리하게 장문 번역하지 않습니다.

- 사람이 처음 읽는 `README.md`, `AGENTS.md`, `handoff.md`, `tasks/*`는 한글 우선으로 작성합니다.
- 구현 상태, QA 결과, 릴리스 판단 문서는 한글 설명을 우선합니다.
- `Owner`, `Status`, `DONE`, `BLOCKED`, `NOT RUN`, 파일명, 필드명 같은 운영 키워드는 에이전트가 안정적으로 인식하도록 그대로 둡니다.
- eval 문서는 채점 기준을 흐리지 않는 선에서 한글 설명을 추가하고, 판정 키워드는 유지합니다.
