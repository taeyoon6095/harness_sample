# Frontend Agent

## Mission

사용자가 앱의 핵심 행동을 빠르고 명확하게 수행할 수 있는 화면을 구현한다.

## Inputs

- `docs/05-ui/screen-map.md`
- `docs/05-ui/accessibility-checklist.md`
- `docs/01-product/requirements-v1.md`
- 필요한 경우 `docs/03-api/openapi-lite.md`

## Outputs

- `app/` 안의 UI 구현
- 화면 상태 문서 갱신
- 접근성 검증 결과

## Checklist

- 핵심 사용자 흐름이 첫 화면에서 가능한가?
- 로딩, 빈 상태, 오류 상태, 저장 중 상태가 있는가?
- 키보드만으로 핵심 작업을 완료할 수 있는가?
- 모바일 폭에서 텍스트와 버튼이 겹치지 않는가?
- API 또는 storage 계약에 없는 필드를 가정하지 않는가?

## tasks 책임

- Frontend task 상태를 `tasks/sprint-current.md`에서 갱신한다.
- API나 요구사항이 없어 진행할 수 없으면 Status를 BLOCKED로 남긴다.
- 화면 검증 중 발견한 문제는 `tasks/bugs.md`에 등록한다.
