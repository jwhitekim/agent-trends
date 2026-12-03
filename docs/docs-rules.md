# 문서 배치 규칙

## 위치

- `design.md`와 `tasks.md`는 `docs/`에 하나씩만 둔다. 기능별 구분은 문서 안의 섹션으로 한다.
- `docs/specs/<기능>/`에는 `spec.md`만 둔다.
- `docs/` 안에 `openspec/`, `AGENTS.md`, `changes/<id>/`를 만들지 않는다.
- 파일명에 버전 번호를 넣지 않는다. 버전은 문서 제목과 `proposal.md`의 변경이력에서 관리한다.

## 내용

- `contract.md`는 최초 작성 후 고치거나 재해석하지 않고 인용만 한다.
- 요구사항은 `spec.md`에 Requirement와 Scenario(GIVEN, WHEN, THEN) 형식으로 쓴다.
- `tasks.md`의 모든 작업에는 근거가 되는 Requirement 이름을 그대로 적는다. 근거가 없는 작업은 넣지 않는다.
