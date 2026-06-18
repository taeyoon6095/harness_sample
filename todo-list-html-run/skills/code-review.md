# Skill: Code Review

코드 리뷰는 스타일보다 결함, 회귀, 운영 위험을 먼저 본다.

## Review Order

1. 요구사항과 작업 범위가 일치하는지 확인한다.
2. 사용자에게 보이는 동작 변경을 찾는다.
3. API 계약, 데이터 모델, UI 상태, 테스트 누락을 확인한다.
4. 오류 처리와 경계값을 확인한다.
5. 운영 위험과 롤백 가능성을 확인한다.

## Output Format

- Findings: 심각도 순서로 파일과 위치를 포함한다.
- Open Questions: 판단에 필요한 질문만 남긴다.
- Test Gaps: 실행하지 못했거나 빠진 테스트를 적는다.
- Summary: 변경 요약은 마지막에 짧게 적는다.

## Templates

- 별도 리뷰 문서로 저장할 때는 `templates/qa-report-template.md`가 아니라 리뷰 전용 형식을 본문 `Output Format`에 맞춰 작성한다.
- 리뷰 후 인수인계가 필요하면 `templates/handoff-template.md` 구조를 따른다.

## Severity

- P0: 배포 차단, 데이터 손실, 보안 사고
- P1: 핵심 기능 실패, 높은 회귀 위험
- P2: 일반 버그, 사용성 저하
- P3: 개선 제안
