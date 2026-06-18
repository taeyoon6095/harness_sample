# Skill: Release Check

배포 직전 확인 절차입니다.

## Steps

1. `tasks/sprint-current.md`에서 이번 릴리스 범위를 확인한다.
2. 모든 완료 항목의 QA 결과가 있는지 확인한다.
3. `docs/07-operations/release-checklist.md`를 채운다.
4. 데이터베이스, 환경 변수, 외부 연동 변경을 확인한다.
5. 알려진 이슈와 사용자 영향도를 적는다.
6. 롤백 방법을 확인한다.
7. `docs/99-reports/release-*.md`를 작성한다.
8. `handoff.md`는 `templates/handoff-template.md` 구조를 참고해 갱신한다.

## Templates

- QA 리포트 확인: `templates/qa-report-template.md`
- 인수인계: `templates/handoff-template.md`
- 릴리스 관련 주요 결정: `templates/adr-template.md`

## Blockers

- 핵심 사용자 흐름 실패
- 데이터 마이그레이션 검증 누락
- 롤백 불가능한 변경인데 승인 기록 없음
- 미해결 P0 또는 P1 버그
