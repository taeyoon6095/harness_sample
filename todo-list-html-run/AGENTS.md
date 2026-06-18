# 프로젝트 진입점

모든 AI 에이전트와 사람 작업자는 이 파일을 진입점으로 사용합니다.

이 하네스는 TodoList 정적 HTML 앱 실행본입니다. 실제 앱은 `app/index.html`에 있고, 하네스 문서는 구현 상태와 QA 상태를 추적합니다.

## 읽는 순서

1. `handoff.md`
2. `tasks/README.md`
3. `tasks/sprint-current.md`
4. `docs/01-product/app-brief.md`
5. `docs/01-product/requirements-v1.md`
6. `docs/02-architecture/system-overview.md`
7. 작업과 직접 관련된 `agents/*` 및 `skills/*`
8. API, 데이터, UI, QA, 운영 기준 문서
9. AI 작업 품질을 평가할 때는 `evals/README.md`

## 공통 규칙

- 사용자에게 보이는 동작 변경은 요구사항 또는 태스크와 연결합니다.
- 이 실행본을 새 앱의 참고 샘플로 사용할 때는 `app-harness-base`를 복사한 뒤 `skills/app-build.md`로 앱 목적, 요구사항, 작업판, 화면, 데이터, QA 기준을 정렬합니다.
- 새 기능 요청은 먼저 `skills/feature-change.md`로 작업판과 영향 문서를 정렬합니다.
- API 변경은 `docs/03-api/openapi-lite.md`와 `docs/03-api/error-policy.md`를 함께 갱신합니다.
- 데이터 구조 변경은 `docs/04-data/schema.md`와 마이그레이션 메모를 함께 갱신합니다.
- UI 변경은 `docs/05-ui/screen-map.md`와 접근성 체크를 확인합니다.
- 작업 완료 전 `docs/06-qa/test-strategy.md` 기준으로 검증합니다.
- 완료한 내용과 남은 위험은 `handoff.md`에 반영합니다.
- `tasks`는 멀티에이전트 공유 작업판입니다. 새 일감, 버그, 막힌 일, 릴리스 체크가 생기면 task로 등록합니다.
- task 상태가 바뀌면 관련 task 파일과 `handoff.md`를 함께 갱신합니다.

## 역할

- `planner`: 범위 정의, 작업 분해, 리스크 관리
- `backend`: API, 도메인, 데이터, 서버 검증
- `frontend`: 화면, 상태, API 연동, 접근성
- `qa`: 테스트 설계, 회귀 검증, 릴리스 판단
- `release-manager`: 배포 전 체크, 운영 인수인계

## 산출물 위치

- 앱 코드: `app/`
- 계획: `docs/99-reports/plan-*.md`
- 설계: `docs/02-architecture`, `docs/03-api`, `docs/04-data`, `docs/05-ui`
- QA: `docs/99-reports/qa-*.md`
- 릴리스: `docs/99-reports/release-*.md`
- 결정 기록: `docs/08-decisions/adr-*.md`
- 평가 결과: `evals/results/*.md`

## 템플릿 사용 규칙

- 중요한 기술/제품 결정은 `templates/adr-template.md`로 ADR을 작성한다.
- QA 리포트는 `templates/qa-report-template.md` 구조를 따른다.
- handoff 갱신은 `templates/handoff-template.md` 구조를 따른다.
- eval 실행 결과는 `evals/templates/eval-result-template.md` 구조를 따른다.
