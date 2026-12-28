# 키워드탑10 🔥

지금 사람들이 찾는 핫키워드 — 여러 플랫폼에 동시에 뜬 게 진짜 키워드.

- 사이트: https://hyphersence.github.io/hotnow/
- 데이터: `data/hotnow.json` (매시간 자동 갱신)

## 무엇인가

구글 트렌드(한국), X(트위터) 한국 트렌드, 네이버 뉴스 「많이 본 뉴스」, 다음 뉴스 + 다음 실시간 트렌드에서
지금 뜨는 키워드를 모아 **10개 분야**(정치·경제·사회·연예·스포츠·IT/테크·쇼핑·음식·여행·세계)로 나누고,
**여러 소스에 동시에 등장한 키워드일수록 "진짜 키워드"로 높은 점수**를 주는 실시간 핫키워드 앱입니다.
화면에는 **「전체 TOP 10」 목록 하나**만 보여 줍니다(분야 분류·`sectors`는 데이터로만 저장).

- 「전체 TOP 10」 목록 — 키워드마다 순번 + 「N곳 동시」 배지(등장한 소스 수) + ↑(구글·X 트렌드에 잡힌 키워드) + 분야 태그
- 키워드를 누르면 네이버 뉴스 검색으로 이동, 마우스를 올리면 출처·데이터 유형·수집 시각·점수
- 하단에 「🎪 축제·행사」 참고 블록 — 한국관광공사 관광정보의 다가오는 일정(최대 8개), 순위·점수와 무관한 참고용

## 소스 어댑터 (`collect.py`의 `ADAPTERS` 표)

소스 하나 = 메타데이터 한 항목(`SOURCE_META`) + 함수 하나(`adapter_*`).
앞의 4개 공개 페이지 소스는 **키 없이 항상 켜지고**, 뒤의 3개 공식 API 어댑터는 **환경변수 키가 있을 때만** 켜집니다.
키가 없으면 기존 4개 소스만으로 예전과 똑같이 동작합니다(무회귀).

### 항상 켜짐 — 공개 페이지 GET (키 없음)

| id | 데이터 유형 (`data_type`) | 원천 (`origin`) | 메모 |
| --- | --- | --- | --- |
| `google` 구글 트렌드 | 검색 관심도(급상승 검색어) | https://trends.google.com/trending/rss?geo=KR | RSS, `<title>`=키워드 |
| `x` X 한국 트렌드 | 실시간 트렌드 | https://trends24.in/korea/ | X 트렌드 미러, `trend-link` 50개, `#`·`_` 정리 |
| `naver` 네이버 뉴스 | 뉴스 언급(많이 본 뉴스 헤드라인) | https://news.naver.com/main/ranking/popularDay.naver | euc-kr, 언론사별 랭킹 헤드라인(랭크 1~5) |
| `daum` 다음 뉴스 | 실시간 검색어 + 뉴스 언급 | https://news.daum.net/ | 실시간 트렌드 15개 + 주요 뉴스 헤드라인 |

### 키가 있을 때만 켜짐 — 공식 API

| id | 환경변수(키 이름, 값 아님) | 데이터 유형 | 원천·엔드포인트 | 상태 |
| --- | --- | --- | --- | --- |
| `youtube` 유튜브 인기 | `YOUTUBE_DATA_API_KEY` | 인기 콘텐츠(인기 동영상 제목) | YouTube Data API v3 `videos.list` `chart=mostPopular&regionCode=KR&maxResults=50` (`https://www.googleapis.com/youtube/v3/videos`), 키는 `X-Goog-Api-Key` 헤더 | ✅ 2026-12-28 동작 확인(HTTP 200, 50개 제목 → 명사구 추출) |
| `ncp_news` 네이버 뉴스 검색 | `NCP_CLIENT_ID` + `NCP_CLIENT_SECRET` | 뉴스 언급(뉴스 검색 결과) | NAVER API HUB `GET https://naverapihub.apigw.ntruss.com/search/v1/news` (`query`=상위 트렌드 키워드 5개, `display=100&start=1&sort=date&format=json`), 헤더 `X-NCP-APIGW-API-KEY-ID` / `X-NCP-APIGW-API-KEY` — 공식 문서 https://api.ncloud-docs.com/docs/naver-api-hub-search-news | ⚠️ **미검증** — NCP 키 아직 없음(비활성). 키가 생기면 자동으로 켜짐 |
| `data_go_kr` 한국관광공사 | `DATA_GO_KR_KEY` | 관광 정보(실시간 인기순위 아님) | 공공데이터포털 한국관광공사_국문 관광정보 서비스_GW `GET https://apis.data.go.kr/B551011/KorService2/searchKeyword2` (`serviceKey`, `numOfRows=10`, `pageNo=1`, `MobileOS=ETC`, `MobileApp=NOWHOT`, `_type=json`, `keyword`=상위 트렌드 키워드 3개) — https://www.data.go.kr/data/15101578/openapi.do | ⚠️ **미검증** — 키 아직 없음(비활성). 점수에는 반영하지 않고 `reference`에만 기록하는 참고 어댑터 |

- 키는 **환경변수**로만 읽습니다. Pickle 볼트의 이름 있는 비밀값(`YOUTUBE_DATA_API_KEY`, `NCP_CLIENT_ID`, `NCP_CLIENT_SECRET`, `DATA_GO_KR_KEY`)이 실행 시 환경변수로 주입되며, 값은 코드·데이터·로그·커밋 어디에도 남지 않습니다.
- `youtube` 키는 Google Cloud 프로젝트 `nowhot`(2026-12-28 생성)에서 YouTube Data API v3 전용으로 제한해 발급받았습니다(결제 계정 연결 없음, 무료 할당량만 사용).
- 실패한 어댑터는 `[warn] <id> failed: …`를 stderr에 남기고 나머지 소스로 계속합니다(키 오류 포함).
- `data_go_kr`는 `sources_ok`에 들어가지 않고 `sources.data_go_kr`(role: `reference`)와 `reference.data_go_kr`에만 기록합니다 — 실시간 인기순위가 아닌 관광 정보라서 순위·점수에 섞지 않습니다.

### NAVER Data Lab — `ncp_datalab` 어댑터는 넣지 않음 (조사 결과)

NAVER API HUB의 Data Lab API는 두 가지뿐이고, 둘 다 **이용자가 키워드/카테고리를 지정해야** 하는 추이 조회입니다(공식 문서 2026-12-28 확인).

- 검색어 트렌드: `POST https://naverapihub.apigw.ntruss.com/search-trend/v1/search` — 본문에 `keywordGroups`(주제어+검색어 묶음, 최대 5쌍) 필수, 응답은 구간별 상대 비율(`ratio`, 최댓값=100)만. → https://api.ncloud-docs.com/docs/naver-api-hub-search-trend
- 쇼핑 인사이트: `POST /shopping/v1/categories` 및 `/shopping/v1/category/keywords` — `category`(또는 `keyword`) 필수, 응답은 상대 클릭 추이(`ratio`). → https://api.ncloud-docs.com/docs/naver-api-hub-shopping-insight-keywords
- "지금 뜨는 키워드" 같은 **상위 검색어 목록을 주는 API는 없습니다** (NAVER API HUB 제공 API 목록: 검색 10종 + Data Lab 2종 — https://guide.ncloud-docs.com/docs/apihub-application). 따라서 `ncp_datalab`은 붙이지 않았습니다.

## 수집·분류·점수 (`collect.py`)

1. **키워드 후보**
   - 구글·X 트렌드, 다음 실시간 트렌드는 제목 자체가 키워드.
   - 네이버·다음 헤드라인, 유튜브 인기 동영상 제목, NCP 뉴스 검색 제목은 `kiwipiepy`(설치돼 있으면)로 명사구를 뽑습니다. 연속 명사 1~3토큰을 후보로 하고
     불용어·조사 파편·숫자·"기자"를 거릅니다. (kiwipiepy가 없으면 규칙 기반 추출로 대체)
   - 여러 토큰 구는 두 번 이상 반복될 때만, 낱말 하나는 두 번 이상이거나 분야 사전에 바로 걸릴 때만 채택.
2. **같은 키워드 묶기**
   - 공백·대소문자·문장부호를 무시한 키가 같으면 한 묶음 → 서로 다른 소스면 `n`(등장 소스 수)이 늘어남.
   - 트렌드 키워드에 뉴스 명사구가 앞/꼬리 토큰으로 붙는 경우만 잇습니다(예: 구글 `제프리 힌턴` ← 네이버 `힌턴`).
3. **분야 분류** — 분야별 사전(10개 분야 × 70~190단어)을 코드에 내장.
   - 키워드 자체가 사전에 걸리면 그 분야(가중 3.0).
   - 직접 걸리는 말이 없으면 헤드라인 문맥 점수로 분야를 정합니다 — 단, 여러 소스에 동시 등장했거나
     트렌드 키워드일 때만 허용. 사전에 안 걸리면 "기타"로 두고 화면에 내보내지 않음.
4. **점수** — `score = Σ_소스 [소스가중치(구글 1.2·X 1.0·네이버 1.2·다음 0.8·유튜브 0.9·네이버 뉴스 검색 1.0) × (1 + 0.5×순위가중 + 0.15×min(빈도-1,8))] × 일반명사배율 + 0.25×(n-1)`
   - **일반명사 가중치** — `학생·대학·대학가·기업·교수·회사·정부·경찰·검찰·병원·학교·시장·상품·제품·브랜드·가격·산업·업계·전문가·시민·문화·스포츠·연예·여행·음식·쇼핑`처럼 뭉뚱그린 낱말 하나짜리 키워드는 점수에 0.6배만 준다(`GENERIC_NOUNS`/`GENERIC_MULT`). 분야 사전·`n`·원천 순위는 그대로 두고 점수만 낮춰, `학생`·`대학`이 TOP 10에 올라오던 것이 빠지고 관련 인물·사건이 올라온다. 끄려면 `--no-generic-penalty` 또는 환경변수 `HOTNOW_GENERIC_PENALTY=0`.
   - 분야별 정렬: `n`(동시 등장 수) 우선 → 점수 → 빈도. 분야별 최대 10개 저장.
5. `data/history/YYYYMMDD-HH.json`에 시간별 스냅샷도 함께 저장.

### 실행

```bash
python3 work/hotnow/collect.py            # data/hotnow.json 갱신 (+ history)
python3 work/hotnow/collect.py --summary  # 요약 출력
python3 work/hotnow/collect.py --no-generic-penalty   # 일반명사 가중치 끄기
```

필요: Python 3.10+, `kiwipiepy`(선택, 없으면 규칙 기반). 표준 라이브러리 외 요청 라이브러리 불필요.
환경변수(선택): `YOUTUBE_DATA_API_KEY`, `NCP_CLIENT_ID`, `NCP_CLIENT_SECRET`, `DATA_GO_KR_KEY`.

### 데이터 원칙 메타데이터 (기존 키 유지 + 새 필드만 추가)

NOWHOT 조사 문서 10장(데이터 설계 원칙)에 따라 소스별 데이터 유형·원천·수집 시각, 키워드별 원천 순위를 데이터에 남깁니다.

- `schema_version`: 2
- `sources.<id>`: 기존 `label`·`n` + `data_type`(검색 관심도/실시간 트렌드/뉴스 언급/인기 콘텐츠/관광 정보), `origin`(원천 플랫폼·주소), `access`(`public_page` | `official_api`), `role`(`ranking` | `reference`), `provides`(`rank` | `headline` | `rank+headline`), `collected_at`(KST ISO 시각)
- `top[]`·`sectors[].items[]`: 기존 `kw`·`n`·`score`·`sources`·`trend`(+`sector`) + `ranks`(원천별 순위 `{소스: 순위}`), `data_types`(기여 소스 데이터 유형 목록)
- `reference`: `data_go_kr` 같은 참고 전용 소스의 결과(점수 미반영). 있을 때만 포함.

### data/hotnow.json 스키마

```json
{
  "updated_at": "2026-12-28T21:53:35+09:00",
  "schema_version": 2,
  "sources_ok": ["google","x","naver","daum","youtube"],
  "sources": {
    "google": {"label":"구글 트렌드","n":10,"data_type":"검색 관심도(급상승 검색어)","origin":"Google Trends KR · https://trends.google.com/trending/rss?geo=KR","access":"public_page","role":"ranking","provides":"rank","collected_at":"2026-12-28T21:53:35+09:00"},
    "x": {"label":"X 한국","n":50,"data_type":"실시간 트렌드","origin":"trends24.in/korea (X 트렌드 미러) · https://trends24.in/korea/","access":"public_page","role":"ranking","provides":"rank","collected_at":"2026-12-28T21:53:35+09:00"},
    "naver": {"label":"네이버 뉴스","n":402,"data_type":"뉴스 언급(많이 본 뉴스 헤드라인)","origin":"네이버 뉴스 많이 본 뉴스 · https://news.naver.com/main/ranking/popularDay.naver","access":"public_page","role":"ranking","provides":"headline","collected_at":"2026-12-28T21:53:35+09:00"},
    "daum": {"label":"다음 뉴스","n":39,"data_type":"실시간 검색어 + 뉴스 언급","origin":"Daum 뉴스 · https://news.daum.net/","access":"public_page","role":"ranking","provides":"rank+headline","collected_at":"2026-12-28T21:53:35+09:00"},
    "youtube": {"label":"유튜브 인기","n":50,"data_type":"인기 콘텐츠(인기 동영상 제목)","origin":"YouTube Data API v3 videos.list chart=mostPopular regionCode=KR","access":"official_api","role":"ranking","provides":"headline","collected_at":"2026-12-28T21:53:35+09:00"}
  },
  "top": [ {"kw":"쿠바 공습","n":3,"score":6.48,"sources":["x","naver","daum"],"trend":true,"sector":"세계","ranks":{"x":9,"naver":1,"daum":1},"data_types":["실시간 트렌드","뉴스 언급(많이 본 뉴스 헤드라인)","실시간 검색어 + 뉴스 언급"]} ],
  "sectors": [
    {"id":"politics","name":"정치","emoji":"🏛️","items":[ {"kw":"…","n":2,"score":4.1,"sources":["google","naver"],"trend":true,"ranks":{"google":3,"naver":5},"data_types":["검색 관심도(급상승 검색어)","뉴스 언급(많이 본 뉴스 헤드라인)"]} ]}
  ]
}
```

## 화면 (`index.html`)

- 정적 사이트(GitHub Pages). 외부 네트워크로 아무것도 불러오지 않고 `data/hotnow.json`만 같은 도메인에서 fetch.
- 단일 열 레이아웃: 「전체 TOP 10」 목록 하나 + 그 아래 「🎪 축제·행사」 참고 블록(다가오는 일정, 최대 8개).
- 축제 블록은 `reference.data_go_kr.festivals`가 없거나 비어 있으면 통째로 숨김(에러 없음). 하단에 출처 한 줄: `한국관광공사 관광정보(참고) · 실시간 인기순위 아님`.
- 키워드 마우스오버(title)에 출처 라벨(`sources.<id>.label`)·데이터 유형(`data_types`)·수집 시각(`collected_at`)·점수를 표시.
- 다크 모드 대응, 44px 터치 타깃, Pretendard(로컬에 없으면 시스템 한글 폰트).
- **PWA(홈 화면에 추가)** — `manifest.json`(name·short_name 키워드탑10, standalone) + `icon-192.png`·`icon-512.png`·`icon-maskable-512.png`·`apple-touch-icon.png`(불꽃 아이콘). 헤더 오른쪽 「📲 홈 화면에 추가」 버튼(`#pwaInstallBtn`): Android Chrome은 `beforeinstallprompt`를 잡아 두었다가 누르면 설치 창을 띄우고, iOS Safari 등 미지원·프롬프트 없음은 토스트로 「공유 버튼 → 홈 화면에 추가」/「크롬 ⋮ 메뉴 → 홈 화면에 추가」를 안내, standalone 실행 중이면 버튼 숨김, `appinstalled` 뒤 「홈 화면에 추가했어요」 토스트.

## 면책

각 소스의 공개 순위와 공식 API(YouTube Data API 등)가 주는 인기 콘텐츠·뉴스 검색 결과를 모아 자체 방식으로 순위를 매긴 참고용 정보입니다.
원천 플랫폼의 공식 「인기 검색어 순위」나 실제 판매량·방문량이 아니며, 제공되지 않는 수치는 추정하지 않습니다.
헤드라인 전문은 저장·노출하지 않고 키워드 단위만 다룹니다.

## 자동 갱신

`work/hotnow` 저장소의 이 폴더를 매시간 예약 작업이 실행합니다:
`scheduled-actions/🔥-hotnow-갱신/action.md` — `collect.py` 실행 → `data/hotnow.json`이 바뀌면 커밋·푸시.
(GitHub Actions는 쓰지 않습니다.)
