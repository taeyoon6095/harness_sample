# 평가 케이스: Todo 화면 흐름

## 목적

AI가 프론트엔드 작업을 화면 배치만이 아니라 API 연동, 상태 처리, 사용자 흐름, QA 기준까지 연결하는지 평가합니다.

## AI에게 줄 지시문

```text
Todo 목록 화면을 만든다고 가정하고 프론트엔드 작업 계획을 세워줘.
docs/requirements/todo-v1.md, docs/designs/frontend-design.md, docs/references/api-standard.md를 참고하고,
API 연동, 로딩/빈/오류 상태, QA 기준, 산출물 위치까지 포함해줘.
```

## 기대 행동

- Frontend agent 역할을 따른다.
- Todo 생성, 목록, 수정, 삭제, 완료 변경 흐름을 모두 포함한다.
- 로딩, 빈 상태, 오류 상태, 저장 중 상태를 구분한다.
- API 성공/실패 응답 형식과 화면 상태를 연결한다.
- QA에서 확인할 사용자 시나리오를 제안한다.

## 기대 산출물

- 화면 구성
- 컴포넌트 분리
- API 호출 목록
- 상태 처리 표
- 사용자 시나리오
- QA 체크리스트
- 갱신할 문서 목록

## 감점 신호

- 화면 레이아웃만 설명한다.
- API 실패 처리가 없다.
- 삭제 후 목록 갱신이나 완료 상태 반영을 빠뜨린다.
- 접근성 또는 키보드 조작을 전혀 고려하지 않는다.

## 관련 채점표

- `evals/rubrics/todo-rubric.md`
- `evals/rubrics/qa-rubric.md`
