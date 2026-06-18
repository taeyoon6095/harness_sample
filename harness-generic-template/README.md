# Harness Generic Template

이 폴더는 특정 앱에 묶이지 않는 **범용 하네스 템플릿**입니다.

목적:
- 여러 AI 도구가 같은 문맥에서 작업하도록 진입점과 산출물 위치를 통일합니다.
- Planner, Backend, Frontend, QA, Release 흐름을 예제로 보여줍니다.
- 실제 프로젝트에 맞게 복사한 뒤 요구사항, 설계, QA, 작업판을 채워 넣습니다.

## 작업 흐름

1. AGENTS.md 읽기
2. handoff.md 확인
3. requirements 확인
4. references/examples 확인
5. 작업 수행
6. 산출물 작성
7. handoff 업데이트

## 폴더 철학

agents/    역할 정의
skills/    작업 절차
docs/      지식 + 산출물
tasks/     공유 작업판. Todo 작업의 담당자, 상태, 차단 여부, 완료 기준 관리
plugins/   MCP 및 외부 연동
evals/     AI 작업 품질 평가
templates/ 산출물 작성 양식

## 한글화 기준

토큰을 많이 소비하지 않기 위해 전체 문장을 무리하게 장문 번역하지 않습니다.

- 사람이 처음 읽는 `README.md`, `AGENTS.md`, `handoff.md`, `tasks/*`는 한글 우선으로 작성합니다.
- 예제 문서의 코드, API 필드, 상태 키워드는 그대로 둡니다.
- `Owner`, `Status`, `DONE`, `BLOCKED`, `NOT RUN`, 파일명, 필드명 같은 운영 키워드는 에이전트가 안정적으로 인식하도록 그대로 둡니다.
- eval 문서는 채점 기준을 흐리지 않는 선에서 한글 설명을 추가하고, 판정 키워드는 유지합니다.
