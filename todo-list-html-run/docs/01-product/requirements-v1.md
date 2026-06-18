# TodoList Requirements v1

## Functional Requirements

### FR-001 Create Todo

사용자는 제목을 입력해 Todo를 생성할 수 있다.

Acceptance Criteria:
- 제목은 필수다.
- 제목은 앞뒤 공백을 제거한 뒤 저장한다.
- 빈 제목은 저장하지 않고 오류를 보여준다.
- 생성 직후 목록에 새 Todo가 보인다.

### FR-002 List Todos

사용자는 Todo 목록을 볼 수 있다.

Acceptance Criteria:
- Todo가 없으면 빈 상태를 보여준다.
- 각 Todo는 제목, 완료 여부, 생성 시간을 가진다.
- 기본 정렬은 최신 생성 항목이 위에 보이는 방식이다.

### FR-003 Toggle Completed

사용자는 Todo의 완료 여부를 바꿀 수 있다.

Acceptance Criteria:
- 완료 상태는 true 또는 false다.
- 완료된 항목은 시각적으로 구분된다.
- 색상만으로 완료 상태를 전달하지 않는다.

### FR-004 Edit Todo

사용자는 Todo 제목을 수정할 수 있다.

Acceptance Criteria:
- 빈 제목으로 수정할 수 없다.
- 수정 취소 시 기존 제목이 유지된다.
- 수정 후 목록에 새 제목이 반영된다.

### FR-005 Delete Todo

사용자는 Todo를 삭제할 수 있다.

Acceptance Criteria:
- 삭제 후 목록에서 사라진다.
- 삭제 후 focus가 사라지지 않는다.
- 전체 삭제 기능이 있다면 실수 방지 기준을 별도로 정한다.

## Optional Requirements

### OR-001 Filter Todos

사용자는 전체, 진행 중, 완료된 Todo를 필터링할 수 있다.

### OR-002 Set Priority

사용자는 Todo에 `LOW`, `MEDIUM`, `HIGH` 우선순위를 지정할 수 있다.

## Non-functional Requirements

- 앱은 사용자가 이해할 수 있는 오류 메시지를 보여준다.
- 주요 작업은 모바일과 데스크톱에서 모두 사용할 수 있다.
- 핵심 흐름은 QA 체크리스트로 검증한다.
