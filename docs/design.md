# 공통 설계

여러 기능에 걸친 기술 결정만 적는다.

## 뉴스 날짜는 한국 시간으로 자른다
국내 뉴스 기간은 실행 PC의 시간대와 무관하게 `Asia/Seoul` 날짜로 계산한다. 오늘을 포함하며, 오늘은 수집 시각까지다.

## 결과 옆에 실행 조건을 남긴다
수집 결과를 저장할 때 명령과 옵션을 `<결과 파일>.meta.json`에 함께 기록한다. 비교 기능은 이 기록으로 두 결과의 조건이 같은지 판단한다.
출력 형식과 파일 경로는 조건에서 빼고, 검토 기록은 경로 대신 내용 해시로 비교한다.

## 기업 사전의 버전을 해시로 구분한다
기업명·별칭·문맥 조건이 바뀌면 같은 기사라도 집계가 달라진다. 그래서 사전 내용의 해시를 실행 조건에 넣어, 사전이 다른 결과끼리 비교되지 않게 한다.

## 기존 파일을 덮어쓰지 않는다
결과는 새 CSV·JSON 파일에만 저장하고 `.env` 경로에는 쓰지 않는다. 자동으로 정한 이름이 겹치면 다른 이름을 쓰고, 직접 지정한 이름이 겹치면 오류로 끝낸다.

## CLI와 MCP가 같은 소스를 쓴다
소스는 `src/sources/`에 하나씩 두고 `SOURCES`에 등록한다. CLI는 기본으로 결과를 저장하고, MCP는 `save: true`일 때만 저장한다.

## 클라우드 세션에서 실행하는 조건 (2026-12-03 확인)
- Node 내장 `fetch`는 프록시 환경변수를 따르지 않는다. 클라우드 세션에서는 `NODE_USE_ENV_PROXY=1`을 켜야 API에 연결된다. 이 값이 없으면 모든 소스가 `fetch failed`로 끝난다.
- GDELT는 클라우드에서 첫 요청부터 429를 받았고, 이후에는 연결 시간 초과가 났다. 같은 IP를 쓰는 다른 사용자 때문에 IP 단위로 제한된 것으로 추정하며, 클라우드에서는 해외뉴스를 건너뛴다.
- OpenAlex도 요청을 연달아 보내면 429를 준다. 직접 조회할 때는 요청 사이에 1초 이상 간격을 둔다.

## 검토 중인 소스 (미결정, 2026-12-03 조사)
취업처 파악용 실무 정보 후보다. 아래 RSS 주소는 국내 기술 블로그 모음 목록([awesome-devblog](https://github.com/awesome-devblog/awesome-devblog) `db_community.yml`, 2026-11-30 갱신)에서 가져왔고, 실제 접속은 확인하지 않았다. 붙일 때는 robots.txt와 이용 조건을 확인하고 제목·날짜·링크만 쓴다.

| 회사 | RSS | 비고 |
|---|---|---|
| 네이버 D2 | `https://d2.naver.com/d2.atom` | 다른 피드 서비스에서 최근 글 갱신 확인 |
| 네이버 클라우드 | `https://rss.blog.naver.com/n_cloudplatform.xml` | |
| 네이버 플레이스 | `https://medium.com/feed/naver-place-dev` | |
| 카카오 | `https://tech.kakao.com/feed/` | 다른 피드 서비스에서 최근 글 갱신 확인 |
| 카카오엔터프라이즈 | `https://tech.kakaoenterprise.com/rss` | |
| 카카오페이 | `https://tech.kakaopay.com/rss.xml` | |
| 삼성SDS | `https://www.samsungsds.com/kr/insights/insight_ko_rss.xml` | |
| LG CNS | `https://blog.lgcns.com/rss` | |
| 삼성 기술블로그 | `https://techblog.samsung.com/rss` | |
| SK텔레콤 (데보션) | 없음 | 블로그(`devocean.sk.com`)만 확인 |
| KT, LG유플러스 | 없음 | 목록·검색 모두에서 찾지 못함 |

- 통신 3사는 RSS 대신 네이버 뉴스(`뉴스 --query "<회사> AI 에이전트" --mode articles`)로 수집한다.
- 고용24(구 워크넷) 채용정보 API는 공공데이터포털에 [외부 연계](https://www.data.go.kr/data/15058356/openapi.do)로 등록돼 있다. 신청은 고용24 OPEN-API 메뉴에서 하는 것으로 보이며, 절차·호출 한도·파라미터는 확인하지 못했다. 대기업 AI 직무 공고는 적을 수 있다.
- RSS를 붙이려면 클라우드 환경의 허용 호스트에 각 블로그 주소를 추가해야 한다.
