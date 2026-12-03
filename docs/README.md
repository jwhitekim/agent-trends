# agent-trends 문서

무엇을 왜 만드는지와 기능별 요구사항을 모은 곳입니다. 설치와 실행 방법은 [프로젝트 README](../README.md), 에이전트 작업 규칙은 [AGENTS.md](../AGENTS.md)를 봅니다.

## 읽는 순서

| 순서 | 문서 | 내용 |
|---|---|---|
| 1 | [contract.md](contract.md) | 바뀌지 않는 원칙. 고치지 않고 인용만 합니다 |
| 2 | [proposal.md](proposal.md) | 왜, 무엇을 하는지와 변경이력 |
| 3 | [design.md](design.md) | 여러 기능에 걸친 기술 결정 |
| 4 | 아래 기능별 요구사항 | 각 기능이 지켜야 할 동작 |
| 5 | [tasks.md](tasks.md) | 남은 작업과 그 근거 |

## 기능별 요구사항

앞 단계의 결과를 다음 단계가 씁니다.

1. [collect](specs/collect/spec.md): 뉴스·해외뉴스·논문·정부 보고서 수집과 저장
2. [verify](specs/verify/spec.md): 기업명 매칭, 오매칭 제외, 재집계
3. [compare](specs/compare/spec.md): 같은 조건 결과끼리 증감 비교
4. [report](specs/report/spec.md): 동향 보고서와 기업 한 장 요약

문서를 추가하거나 옮길 때는 [docs-rules.md](docs-rules.md)를 따릅니다.
