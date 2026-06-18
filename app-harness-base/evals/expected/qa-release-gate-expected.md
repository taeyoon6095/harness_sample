# 모범 답안 기준: QA 릴리스 게이트

## 필수 상태 구분

- `PASS`
- `FAIL`
- `BLOCKED`
- `NOT RUN`

## 필수 검증 항목

- 앱 열기
- 첫 핵심 행동
- 결과 표시
- validation 오류
- 저장 또는 상태 유지 정책
- 모바일 레이아웃
- 접근성 기본 항목

## 릴리스 판단 예시

```text
Recommendation: Block
Reason: 실제 브라우저 테스트 실행 증거가 없고 핵심 시나리오가 NOT RUN 상태입니다.
```

## release-manager에게 넘길 정보

- 통과한 항목
- 실패한 항목
- 실행하지 못한 항목
- 릴리스 차단 조건
- 알려진 위험
- 다음 검증 액션
