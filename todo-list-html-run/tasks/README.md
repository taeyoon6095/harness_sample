# Tasks 사용 규칙

`tasks`는 운영형 하네스의 공유 작업판입니다. 사람에게는 투두리스트이고, 멀티에이전트에게는 **누가 무엇을 어디까지 했는지 확인하는 상태판**입니다.

## tasks가 필요한 이유

에이전트가 여러 개로 나뉘면 각자 자기 역할만 보고 움직이기 쉽습니다. `tasks`는 다음 정보를 한곳에 모읍니다.

- 어떤 업무가 생겼는가
- 누가 담당하는가
- 지금 상태가 무엇인가
- 무엇에 막혀 있는가
- 완료 기준은 무엇인가
- 어떤 산출물이 나와야 하는가

## 언제 task를 만드는가

- 사용자 요청이 구현 가능한 일감으로 확정되었을 때
- Planner가 요구사항을 작업 단위로 분해했을 때
- Backend/Frontend 작업 중 후속 작업이 생겼을 때
- QA가 버그, 미검증 항목, 회귀 위험을 발견했을 때
- Release Manager가 배포 전 체크 항목을 발견했을 때
- handoff의 Next Actions가 2개 이상의 실행 단위로 나뉠 때

## 누가 task를 만드는가

- `planner`: `sprint-current.md`, `backlog.md`에 기능 작업 생성
- `backend`: API, 데이터, 서버 테스트 작업 갱신
- `frontend`: UI, 상태, 접근성, API 연동 작업 갱신
- `qa`: `bugs.md`와 검증 작업 생성
- `release-manager`: `release.md`에 배포 전 작업 생성

## 파일 역할

- `sprint-current.md`: 이번 스프린트에서 실제로 처리할 작업판
- `backlog.md`: 나중에 처리할 개선과 아이디어
- `bugs.md`: 발견된 결함, 재현 절차, 심각도
- `release.md`: 릴리스 전에 반드시 확인할 작업

## 상태 값

- `TODO`: 아직 시작하지 않음
- `IN_PROGRESS`: 담당자가 진행 중
- `BLOCKED`: 선행 작업, 질문, 환경 문제로 막힘
- `REVIEW`: 구현 후 검토 또는 QA 대기
- `DONE`: 완료 기준과 검증 기준 충족

## task 작성 형식

```text
- [ ] T-001 작업 제목
  - Owner: planner | backend | frontend | qa | release-manager
  - Status: TODO
  - Depends on: 선행 작업 또는 질문
  - Source: 사용자 요청, 요구사항, 버그, QA, handoff
  - Output: 생성 또는 갱신할 파일
  - Done: 검증 가능한 완료 기준
```

## handoff와의 관계

`tasks`는 상세 작업판이고 `handoff.md`는 현재 상황 요약입니다.

- task가 새로 생기면 handoff의 Next Actions에 반영합니다.
- task가 막히면 handoff의 Open Questions 또는 Risks에 반영합니다.
- task가 완료되면 handoff의 Completed와 Verification에 반영합니다.

## 멀티에이전트 예시

```text
A-101 앱 목적 정리               Owner: planner          Status: DONE
A-102 화면 설계                  Owner: frontend         Status: DONE
A-103 앱 구현                    Owner: frontend         Status: IN_PROGRESS
A-104 QA 검증                    Owner: qa               Status: BLOCKED
A-105 릴리스 체크                Owner: release-manager  Status: TODO
```
