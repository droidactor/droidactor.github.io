# Google Search Console 운영 문서 — droidactor.github.io

마지막 갱신 2026-12-24 12:16 KST. **12-24에 vocal 홍보글·제품 페이지 한·영 4건을 접수했다**(원장 320 · live sitemap 327 · 대기 8·보류 1, §2.1). 12-23에 초기 블로그 글 5건과 phonehealth·sound 홍보글 4건을 접수했고(원장 316 · live sitemap 315개 · 대기 0·보류 1), 19:00 URL 검사에서 홈 `/`·초기 블로그 글 5건·12-21 요청 4건·sound 홍보글 2건의 **색인을 확인**했다(§2.3). 보고서 기준일은 **12-18**(색인 **259**·미색인 **48**)이며, 12-21 전수 재집계 원본은 `.review/gsc-20261221/2025/`에 있다. 다음 정기 회차는 §1을 본다. 이번 원본 `.review/gsc-20261223/1900/`.

이 문서에는 **다음 작업에 필요한 것만** 담는다. 지난 회차 기록·판독 근거·철회된 해석은 git 이력에 있다.

- 11-14까지의 전체본(회차별 §2.7~§2.26, 일별 §10, CDP 절차 상세): `git show 9214b90:todo-update-google-search.md`
- 08-14~09-17 로그: `git show cc532b1:todo-update-google-search.md`
- 회차별 원본(사전 점검·URL 검사·접수 대화상자): 커밋 제외 폴더 `.review/gsc-*/`

**갱신 규칙** — 회차가 끝나면 §1 상태, §2.1 남은 목록, §4 원장만 고친다. 회차 경과는 문서에 쌓지 않고 커밋 메시지와 `.review/`에 남긴다.

다른 문서가 가리키는 옛 절 번호: 옛 §3.2(하지 않는 것) → §5.2, 옛 §7.4(sitemap 복사본 실험) → §7.1(상세는 `9214b90`).

---

2026-12-17 clock 후속: 사이트 `cb85ce1` 배포 성공 뒤 신규 한영 홍보글 `(ko/)blog/products/customizable-desk-clock-widgets/`의 HTTP 200·본문·QR을 확인했다. live sitemap은 309개다. Google은 **12-21 07:03~07:04 KST에 2건 접수**(§4). 네이버는 영어 **12:35:25**, 한국어 **12:35:46 KST** 수집 요청이 목록에 등록된 것을 확인했다. 수집·색인 완료와는 구분한다. 근거: mobile 공용 `_media/work/clock-post-release-20261217/naver-index-requests.json`.

## 1. 현재 상태 (2026-12-24)

| 항목 | 값 |
|---|---|
| 속성 | `https://droidactor.github.io/` (URL 접두어). 새 속성은 만들지 않는다 |
| live sitemap | **327개**(12-24 11:59 KST, live와 HEAD `4c8c23d`의 `sitemap.xml` 해시 일치. 12-23 저녁 이후 추가 12개·삭제 0개, 목록은 §2.1). 직전 12-23 18:59 KST 재대조는 315개: fetch 후 HEAD = origin/main = `1d1baf7`. HEAD와 live의 두 파일이 바이트까지 일치한다(각 194,962바이트). 11:04 재대조(`20f27d1`, 311개) 이후 새 `<loc>`는 phonehealth·sound 홍보글 한·영 4개뿐이고 모두 접수했다. 삭제 0개다. 로컬 작업 사본은 `core.autocrlf` 때문에 줄바꿈만 CRLF라 해시가 다를 수 있으니 `git show HEAD:sitemap.xml`로 비교한다. 다른 세션 문서에서 원장에 없는 새 접수 기록은 찾지 못했다(`.review/gsc-20261223/1900/`). |
| Sitemaps 보고서 | **3행**(`/sitemap.xml`·`/sitemap-all.xml`·12-23 제출한 `/sitemap.txt`) 모두 `가져올 수 없음` · 발견 0 · 마지막 읽은 날짜 없음 · 유형 `알 수 없음`. 기존 두 행은 12-23 주간 재확인에서 변화가 없고, 새 행은 제출 직후라 판별력이 없다(§7.1). 다음 주간 확인 12-30. 원본 `.review/gsc-20261223/1900/{sitemaps-tree.txt,sitemap-submit-rows.json}` |
| Page indexing 보고서 | 기준일 **12-18**(12-21 전수 재집계), 색인 **259** · 미색인 **48** (리디렉션 4 · 크롤링됨 42 · 다른 표준 2). 12-21 20:25 KST(`ego-browser`)에 `최종 업데이트: 26. 12. 18.`을 확인해 재집계했다. 12-23 11:09와 19:00에도 기준일·수치가 같았다(`.review/gsc-20261223/1900/report-overview-tree.txt`). 확인 계정 `droidactor@gmail.com`, 원본·전수 목록·직전 대비 차이 `.review/gsc-20261221/2025/{report-overview-tree.txt,report-summary.json,indexed-compare.json}`. |
| 최근 접수 URL 검사 | **12-23 19:00~19:01 KST**(`ego-browser`, 읽기 전용, 요청 없음) 최근 요청분 20건 검사: **색인 12** · 미색인 8(모두 `아직 알려지지 않은 URL`, 크롤 기록 없음). 목록은 §2.3, 원본 `.review/gsc-20261223/1900/{inspect-readonly.json,inspect_*.txt}`. 접수 당시 원본은 §4의 각 행에 적은 폴더에 있다 |
| Google 실적 | 11-16 재판독 완료. 최근 28일 `10-18~11-14`, 페이지 표 136행 합계 **77클릭·2,582노출**. 헤드라인은 76클릭·약 2.53천 노출로 기준을 섞지 않는다 |
| 네이버 서치어드바이저 | **12-16 `kw****` 계정의 `https://droidactor.github.io` 등록(26.12.10)·요약 접근 확인**. finder 신규 글 en 18:08:23·ko 18:10:10 KST 및 mycar 신규 글 en 20:10:24·ko 20:10:27 KST 수집 요청 등록을 목록에서 확인. 12-17 clock 신규 글도 en 12:35:25·ko 12:35:46 KST 수집 요청 등록 확인(위 clock 후속). 수집·색인 완료는 별도 확인 |
| 접수 원장 | **320개** (§4). 12-24 vocal 홍보글·제품 페이지 4건 접수 반영. 12-23 초기 블로그 글 5건과 phonehealth·sound 홍보글 2건씩 접수 반영. 12-11 삭제된 경제 글 11편은 sitemap 밖·live 404지만 요청 이력이라 원장에 남긴다. |
| 남은 요청 | 배포 완료·미접수 **8개**(12-24 12:16 기준, §2.1) + 보류 **1개**(`/hi/blog/`). 이하 12-23 기록: live sitemap 315개 중 원장 밖 10개는 보류 1과 요청 전에 이미 색인돼 있던 9개다(12-18 보고서에서 9개 모두 색인). 12-23 추가된 4개 중 `(ko/)blog/products/phone-health-check-app/`과 `(ko/)blog/products/tone-generator-frequency-app/` 모두 접수했다. |
| 마지막 제출 시도 | **12-24 12:14:58 KST** 시도 → **12:15:10 접수**(`/ko/apps/vocal/`, 닫기 후 지연 재확인 12:15:15; `ego-browser`, 이 문서에 기록된 직전 24시간 창 안 합계 4건). 다음 정기 회차는 **12-25 12:20 KST 이후**다. 직전 기록: **12-23 11:50:52 KST** 시도 → **11:51:14 접수**(`/ko/blog/products/tone-generator-frequency-app/`, 닫기 후 지연 재확인 11:51:19; `ego-browser`, 직전 24시간 창 안 합계 9건). 마지막 시도 + 24시간 + 여유 5분을 적용한 다음 정기 회차는 **12-24 11:56 KST 이후**다. |

12-14 → 12-18 보고서 재대조(12-21 20:26 KST 전수 수집):

- **색인 259개** — live sitemap(311개) 안 **251개**, 밖 **8개**(12-11 삭제한 경제 글 7개와 sitemap 밖 `/privacy/`). sitemap 중 이 색인 스냅샷에 없는 URL은 **60개**(크롤링됨 31 · 보고서에 없음 29)이며 실시간 미색인 수는 아니다.
- **색인 진입 15개** — 12-15~12-17에 요청한 `(ko/)apps/{finder,mycar,sound}/` 6개, `(ko/)blog/products/{find-parked-car-app,find-saved-documents-app,magnifier-small-print-app,scan-sheet-music-app}/` 8개, `/privacy/` 1개(크롤 12-15~12-17).
- **색인 이탈 8개** — 모두 크롤링됨으로 옮겨졌고 마지막 크롤이 08-08~08-11로 오래됐다. 요청한 적 없는 초기 영문 블로그 글 `/blog/{find-and-connect-to-ssh-hosts-from-android,find-ls-plc-ip-address,identify-industrial-devices-by-port,type-korean-over-bluetooth-hid}/` 4개(12-23 요청, §4)와 옛 스텁 `/bt-keyboard/`·`(ko/)ssh-scout/`·`/wifi-scout/` 4개(§5.1, 요청 대상 아님)다.
- **크롤링됨 42개**(최신 크롤 12-19) — 진입 9개는 위 이탈 8개와 `/ko/privacy/`(12-19 크롤, sitemap 밖)다. 이탈 7개는 모두 색인으로 옮겨졌다. 리디렉션 **4개**·다른 표준 **2개**(옛 `(ko/)lgtv/`)는 변동이 없다.
- 홈 `/`은 크롤링됨(최근 크롤 11-09)이지만 기준일이 12-21 요청 전이다(12-23 URL 검사에서는 색인됨, §2.3). `(ko/)apps/phonehealth/`(12-16 요청)·`(ko/)blog/products/snore-sleep-recorder/`(12-14)·`(ko/)blog/products/free-android-tools-no-account/`(12-12)는 아직 보고서에 없다. `(ko/)apps/lgtv/`·`/ko/apps/wifi-scout/`는 색인 유지다.

12-14~12-17에 색인 요청 24건이 있었고, 12-21 요청 5건은 기준일 이후다. 요청을 보고서 변화의 원인으로 섞거나 개별 조치의 효과로 단정하지 않는다. 색인 표는 100행씩 3쪽(100/100/59), 크롤링됨 표는 1쪽(42), 리디렉션 4행·다른 표준 2행을 전수 수집했다. 아이콘 글꼴 문자(U+E000~F8FF)를 제거하고 중복·사유 간 겹침 0을 검사했다. 드릴다운에는 기준일보다 최신 크롤 값이 들어 있다. 삭제된 경제 글은 과거 보고서에 남은 값이며 현재 live 상태와 합산하지 않는다. 원본·전수 목록·차이는 `.review/gsc-20261221/2025/`에 있다. §2.3의 과거 관찰 기록보다 이 재집계가 최신이며, 기존 URL은 자동 재요청하지 않는다.

실적 비교(각 28일, **페이지 표 전수 합**): 옛·새 URL은 §5.1의 7개 제품 한·영 쌍만 센다. 첫 구간은 9-17 기록과 이번 재조회 결과가 일치한다.

| 구간 | 표 행 수 | 전체 클릭 | 전체 노출 | 옛 URL 노출 | 새 `/apps/` URL 노출 |
|---|---|---|---|---|---|
| 08-18~09-14 | 50 | 28 | 932 | 89 | 111 |
| 09-20~10-17 | 99 | 40 | 2,107 | 45 | 96 |
| 10-18~11-14 | 136 | 77 | 2,582 | 41 | 207 |

직전 28일 대비 옛 URL 노출은 약 9% 감소했고 새 URL은 약 116% 늘었다. 새 URL 증가분은 주로 bt-keyboard(44→158)다. lgtv는 옛 URL 15→11·새 URL 0으로 미해결이며, 옛 주소 전체가 새 주소로 교체된 것은 아니다. 그 사이 **기술 글 28 URL(09-17~19 세 회차) 요청**, 경제 글·신규 제품·다국어 글 배포와 후속 요청이 함께 진행돼 변화를 개별 조치의 효과로 단정하지 않는다. 실적 원본과 네이버 목록 확인 근거는 `.review/search-reports-20261116/`에 있다.

---

## 2. 할 일

### 2.1 남은 요청 — 대기 14건·보류 1건

| 구분 | URL·다음 작업 |
|---|---|
| 대기 (12-24 sitemap 대조) | `(ko/)apps/{kalimba,pianomidi,voicelog,denoise}/` · `(ko/)blog/products/{sheet-music-to-kalimba-tabs,piano-recording-to-midi-app,voice-recording-noise-remover-app}/` — 12-23 저녁 이후 새 `<loc>` 18개 중 아직 접수 기록이 없는 14개다(`piano-recording-to-midi-app` 한·영은 12-24 14:13 게재, IndexNow 전송. `denoise` 제품 페이지·`voice-recording-noise-remover-app` 한·영은 12-24 14:36 배포, 14:46 IndexNow 전송). 요청 전에 다른 세션의 접수 기록과 출시 여부를 다시 확인한다 |
| 보류 | `/hi/blog/` — 11-04 제출 오류 뒤 접수 여부를 확인하지 못했다. 11-18 19:05 KST에도 `아직 알려지지 않은 URL`. **12-21 사용자 결정: 보류 유지.** 사용자가 다시 지시할 때까지 요청하지 않고, 회차마다 다시 묻지도 않는다 |

12-23 11:05~11:08 KST 초기 블로그 글 5건(`/blog/{find-and-connect-to-ssh-hosts-from-android,find-ls-plc-ip-address,identify-industrial-devices-by-port}/` · `(ko/)blog/type-korean-over-bluetooth-hid/`)을 접수했다. 사전 점검·hreflang 5/5 통과, 접수·닫기 후 지연 재확인 5/5 통과다(`.review/gsc-20261223/1103/{preflight-output.json,requests.jsonl}`). 원장에 없던 URL의 첫 요청이며, 사용자가 12-21 질문의 권장안을 받아들였다(12-23 답). 기존 접수 URL과 `/hi/blog/`는 재요청하지 않는다. `/privacy/`·`/ko/privacy/`는 sitemap 밖이라 후보가 아니다.

### 2.2 회차 절차 (daily 재대조 포함)

1. **새 배포 확인** — `git fetch` 후 HEAD·`origin/main`을 본다. 직전 기록 이후 커밋은 `git log --stat`으로 파일 목록을 끝까지 읽는다(§6).
2. **sitemap 대조** — 로컬 두 파일과 live 두 파일이 바이트까지 같은지 본다(어긋나면 §6). 후보는 `sitemap.xml` 기준으로, 새 `<loc>`가 새 후보다. 기존 페이지의 본문·`lastmod`만 바뀐 것은 재요청 사유가 아니다.
3. **다른 세션 기록 확인** — 사이트 `README.md`, `F:/Git/kwak/mobile/**/todo-google-search.md`, `**/apps/*/play/README.md`에서 접수 기록을 찾아 §4에 옮긴다.
4. **사전 점검** — 후보마다 HTTP 200 · 최종 URL 동일 · self canonical · `noindex`/`X-Robots-Tag` 없음 · live sitemap 포함 · hreflang 상호 참조. 출시 전(`Coming soon`) 페이지도 대상이다(yt-downloader·pedometer 선례). 11-14 스크립트 `.review/gsc-20261114/preflight.mjs`를 고쳐 쓴다(커밋 제외 파일이라 없으면 같은 항목으로 다시 짠다).
5. **시작 시각** — **KST 09:00 이후**, 그리고 §1의 마지막 제출 시도(거절 포함, 두 계정 합산) + 24시간 + 여유 5분 뒤. **00:00 daily 재대조는 대조와 목록 갱신만 하고 제출하지 않는다.**
6. **제출** — §3 절차로 ego-browser(`ego lite`)에서 한다. 접수 즉시 기록하고, 원본은 회차 중에도 저장소 `.review/gsc-YYYYMMDD/`에 저장한다.
7. **문서 갱신** — §1·§2.1·§4.
8. **보고서 재집계** — 기준일이 §1의 기준일을 넘었을 때만 한다(§2.4).

### 2.3 관찰 중 — 재요청하지 않는다

| 대상 | 상태 |
|---|---|
| `/ko/blog/techs/wezterm-shortcut-menu/` | 11-13 요청, 같은 날 11:55:08 크롤 후 미색인 |
| `/hi/blog/products/seoul-subway-map-app/` | 11-12 요청, 크롤 후 미색인 |
| 12-23 URL 검사에서 색인 확인(12개) | 홈 `/`(11-09부터 미색인, 12-21 요청) · 초기 블로그 글 5개(12-23 요청) · `(ko/)blog/products/{lunar-calendar-2027,customizable-desk-clock-widgets}/`(12-21 요청) · `(ko/)blog/products/tone-generator-frequency-app/`(12-23 요청). 다음 보고서(기준일 12-23 이후)에서 색인 목록에 들어왔는지만 확인하고 이 행을 지운다 |
| 12-23 URL 검사에서 아직 알려지지 않은 URL(8개) | `(ko/)blog/products/free-android-tools-no-account/`(12-12 요청) · `(ko/)blog/products/snore-sleep-recorder/`(12-14) · `(ko/)apps/phonehealth/`(12-16) · `(ko/)blog/products/phone-health-check-app/`(12-23). 모두 크롤 기록이 없다. 다음 회차 URL 검사에서 다시 본다 |
| 오래 미발견(11-23 보고서에도 없음) | `(ko/)manual/bt-keyboard/`(08-17) · `(ko/)tech-notes/{bt-ppt,bt-mouse,wifi-scout,ssh-scout}/`(08-31) · `(ko/)apps/yt-downloader/`(09-05) · `(ko/)blog/use-android-phone-as-{bluetooth-mouse,powerpoint-remote}/`(09-10) · `(ko/)blog/products/learn-korean-numbers/`(10-30) |
| 11-23 보고서에서 새로 크롤링됨 | `/ko/blog/products/photo-document-file-vault/`(11-18 요청·크롤, 영문은 색인) |
| 11-16 보고서에서 새로 크롤링됨(11-23 유지) | `(ko/)blog/techs/everything-file-search-guide/`(11-17 요청·크롤) · `/ko/apps/counter/`(11-15 요청, 영문은 색인) · `/ko/manual/lgtv/`(11-17 크롤) |
| 그 밖의 크롤링됨 | 허브 `/apps/`·`/ko/apps/`·`/manual/` · `/ko/blog/` · `/ko/tech-notes/bt-keyboard/`와 상세 4편 · `/ko/tech-notes/receipt/` · 국문 기술 글 6편 · `/blog/techs/what-to-delegate-to-ai/` · 경제 트렌딩 4편(12-11 삭제, live 404) · `/sitemap.xml` · 옛 스텁 `/ko/bt-ppt/`. 전수 목록은 `.review/gsc-20261127/0900/crawled-rows.json` |

국문만 미색인이고 영문 짝은 색인된 묶음이 많다. 원인은 확인되지 않았다.

### 2.4 판독 규칙

- **보고서는 기준일 스냅샷이다.** 요청 결과는 실시간 URL 검사로 보고, 두 값을 합산하지 않는다. 드릴다운 표는 기준일보다 최신 값을 담을 수 있다.
- **재집계는 기준일이 바뀌었을 때만, 하루 한 번 이하로 한다.** 색인 목록 전수(§3.3)를 live sitemap과 대조해 색인 ∩ sitemap, 미색인의 들어오고 나간 URL을 적는다.
- **Sitemaps 상태는 주 단위로 본다.** 판별점은 §7.1.
- 재판독 때 그 사이 움직인 변수(요청 묶음·새 배포)를 함께 적는다.
- 요청에서 색인까지 걸리는 시간은 편차가 크다(몇 분 뒤 크롤되는 것부터 몇 주째 미발견까지). "며칠이면 색인된다"로 일반화하지 않는다.

### 2.5 사용자 결정 대기

| # | 사안 | 현재 |
|---|---|---|
| 1 | `/hi/blog/` 재요청 | 보류 (§2.1) |
| 2 | 오래 미발견인 URL 18개(§2.3, 8-31 tech-notes 8개 포함) 재요청 | 재요청하지 않음 |
| 3 | 형식이 다른 최소 sitemap(예: `sitemap.txt`)을 새 행으로 제출하는 실험 | **12-23 결정(권장안): 실행.** 같은 날 배포·제출했고 결과를 기다린다 (§7.1) |
| 4 | `/blog/techs/`·`/ko/blog/techs/`가 live 404 | **12-23 결정: `meta refresh`로 `/blog/`·`/ko/blog/`**(0초 이동 + canonical, sitemap 제외). 같은 이유로 404이던 `/blog/products/`·`/ko/blog/products/`도 같은 날 권장안으로 같이 처리했다. 색인 요청 대상이 아니다 |
| 5 | `(ko/)manual/roman/`에 `manual-meta`(앱 버전 점검 문구) 추가 | **12-23 결정(권장안): 그대로 둔다.** 점검하지 않은 버전을 적지 않는다 |
| 6 | sitemap 이미지 확장(`image:image`) | 넣지 않는다. sitemap 처리부터 성공해야 의미가 있다 |
| 7 | `datePublished` 규약(배포일)과 기술 글 28편·경제 트렌딩 11편(초고일)의 차이 | 09-17 결정 "그대로 둔다". 경제 11편은 12-11 삭제돼 기술 글 28편만 남았다. 다음 글을 낼 때 규약이나 배포본 중 하나로 맞춘다 |
| 8 | 홍보글 `(ko/)blog/products/id-photo-app/`에 AI 생성 인물 고지 없음(제품 페이지에는 있음) | **12-23 결정: 그대로 둔다** |
| 9 | 공지 페이지 `/notices/`·`/ko/notices/`(`ea11f83`, 11-20) | **12-23 결정(권장안): 앱 안 공지 전용으로 보고 그대로 둔다.** sitemap에 넣지 않고 색인 요청도 하지 않는다 |
| 10 | 초기 블로그 글 5개 첫 색인 요청 | 12-23 사용자 결정(권장안): 요청. 12-23 접수(§4) |

4·5·8·9번은 12-23에 항목별로 정했다(5·9번은 답이 없어 권장안 적용). 상황이 바뀌지 않으면 다시 묻지 않는다.

실적 보고서 재판독은 **11-16 완료**(§1). 네이버는 **11-17 네이버 홈과 서치어드바이저의 로그인 계정이 일치함**을 확인했다. 등록 사이트는 0개이고 기존 사이트 요약 직접 조회도 주소 끝 `/` 유무와 관계없이 권한이 거부된다. 8-10 등록·소유확인·sitemap 제출 완료는 `687f2cd`·`dda70f7` 기록으로 확인되지만 당시 아이디가 없어 동일 계정인지는 확정하지 못했다. [공식 안내](https://help.naver.com/service/30010/bookmark/17591?lang=ko&osType=PC)는 소유확인을 1년마다 갱신한다고 하므로 통상적인 기간 만료로 단정할 근거도 없다. 사이트가 보이지 않는 원인과 기존 등록 권한을 확인한 뒤 보고서를 읽는다. 이번 확인 근거는 `.review/naver-account-20261117/`에 있다.

---

## 3. 색인 생성 요청

### 3.1 규칙

- **ego-browser(`ego lite`, 실제 브라우저)로 제출한다.** 12-17 사용자 지시 "ego browser 로 지침 바꾸고, 시작"으로 변경했다. headless CDP로 낸 요청은 코드 7·일반 제출 오류로 거절된 이력이 있다(11-12). ego-browser를 쓸 수 없으면 미루고 사용자에게 알린다.
- **같은 URL은 다시 요청하지 않는다.** 판정은 §4 원장으로만, 언어 접두사까지 포함한 전체 URL로 한다. `/blog/techs/`와 `/ko/blog/techs/`는 슬러그가 같으니 슬러그로 찾지 않는다. 재요청은 효과도 없다(GSC가 대기열 순위가 바뀌지 않는다고 명시).
- **KST 09:00 이후에만 제출한다.** 이 제한의 해제는 그 회차에 한해 사용자 승인으로만 한다.
- **할당량** — 속성 단위로 보이고(추정), 24시간이 굴러가는 창이다. 날짜가 바뀌어도 초기화되지 않는다. 24시간 안 시도 11~12건 뒤 다음 건이 `할당량 초과`로 거절된 사례가 여러 번 있다.
- **하루 상한은 접수 10개다.** 다음 회차 시작 시각은 거절된 시도까지 포함한 마지막 시도로 계산하고, 두 소유 계정을 합친다(§2.2 5번). 회차가 거절로 끝나면 그 시각을 §1에 적는다.
- **`할당량 초과`나 일반 제출 오류가 나오면 그날은 바로 멈춘다.**
- 직전 결과 뒤 **25초 이상** 두고 다음 건을 낸다.
- 요청 직전 검사에서 이미 `URL이 Google에 등록되어 있음`이면 요청하지 않는다.
- 옛 URL(§5.1)에는 요청하지 않는다.
- **성공 판정은 두 단계다.** ① `색인 생성 요청됨` + `우선순위 크롤링 대기열` 문구 ② 그 대화상자를 닫은 뒤 `할당량` 문구가 뒤따르지 않음. 결과 카드의 `✓ 색인 생성 요청됨`은 거절돼도 남으므로 근거가 아니다.

### 3.2 ego-browser 절차

- 시작 전에 `ego-browser` 스킬과 `ego-browser skill` 출력을 읽는다. 보이는 `ego` 창이 없으면 전역 지침대로 `session-desktop.ps1 launch`로 띄운다. 조작은 `ego-browser nodejs`로 하며 PowerShell에서는 UTF-8 `.mjs` 파일을 실행한다.
- 회차마다 `createTaskSpace(이름)`으로 격리 공간을 만들고 `p1`을 재사용한다. 다음 호출은 같은 이름의 `useTaskSpace(이름)`으로 이어 간다. JavaScript 변수는 호출마다 초기화되므로 공통 코드는 현재 회차 파일에 두고 다시 불러온다.
- **계정** — `/u/0/` = `droidactor@gmail.com`. 매 회차 `page.snapshot({scope: "full_page"})` 트리에 이 주소가 있는지 확인한다. 두 번째 소유자 계정의 이메일은 공개 저장소라 적지 않는다.
- 개요 URL: `https://search.google.com/u/0/search-console/index?resource_id=https%3A%2F%2Fdroidactor.github.io%2F&hl=ko`
- **한 호출에 한 건**씩 낸다. 원본과 시도·접수 시각은 저장소 `.review/`에 즉시 저장하고, 결과가 확인되지 않은 요청은 다시 실행하지 않는다.

| 단계 | 하는 일 | 실패 시 |
|---|---|---|
| 0 | 개요로 `goto`. 계정 확인. 검사창이 안 보이면 banner의 `검색` 버튼 ref를 눌러 펼친다 | 중단 |
| 1 | 검사창 `page.click(selector)` → `page.fill(selector, url)` → `page.evaluate()`로 읽은 입력값이 url과 같은지 확인 | 입력 게이트 실패 — 누르지 않는다 |
| 2 | `page.press(selector, 'Enter')` → snapshot에 `text "<url>"`과 URL 검사 결과가 뜰 때까지 확인 | 착지 게이트 실패 — 누르지 않는다 |
| 3 | 요청 전 상태를 기록. 이미 색인이면 건너뛴다 | — |
| 4 | 같은 트리에서 요청 버튼 ref를 정규식으로 뽑아 클릭. 시도 기록을 먼저 저장 | 버튼 없음 → 중단 |
| 5 | `우선순위 크롤링 대기열`이 뜰 때까지 3초 × 50회(150초). `할당량`이 보이면 그날 끝 | 끝까지 결과 문구가 없으면 접수 불명으로 기록하고 그날 끝. 재요청하지 않는다(`/hi/blog/` 선례) |
| 6 | **접수 시각을 바로 기록**(할당량 재확인보다 먼저) | — |
| 7 | `닫기` ref 클릭 → 4초 → 다시 snapshot해 `할당량`·`문제가 발생했습니다`가 없는지 확인 | 그날 끝 |

```
검사창   : loc=css:input[aria-label*="모든 URL 검사"]
요청 버튼: /button "색인 생성 요청[^"]*" \[ref=(\d+)/
닫기 버튼: /button "닫기" \[ref=(\d+)/ 또는 button ref 바로 아래의 text "닫기"
클릭     : page.click(`@${ref}`)
```

**함정**

- 요청을 마치면 GSC가 검사창을 접는다. 매 건 개요로 `goto`해서 시작한다.
- 버튼은 텍스트 selector로 잡히지 않는다. ref는 snapshot마다 바뀌므로 착지한 그 트리에서 뽑아 바로 쓴다.
- 판정은 `page.snapshot({scope: "full_page"})` 트리로 한다. `textContent()`에는 직전 화면의 잔재가 섞인다. 트리를 잘라 판정하지 말고 전체에서 정규식으로 찾는다.
- Playwright의 `locator()`·`isVisible()`·`count()`를 사용하지 않는다. 요소 확인과 입력값 읽기는 `page.evaluate()`로 하고, 이동은 `page.goto()`로 한다.
- 착지 게이트에 `사용자 선언 표준 URL`을 쓰지 않는다(신규 URL은 `해당사항 없음`이다). `데이터 가져오는 중` 모달은 무시한다.
- 대기열 문구까지 1~2분 걸릴 수 있다(최대 150초 관측). 버튼을 다시 누르지 않는다.
- `실제 URL 테스트` 버튼을 먼저 누르지 않는다(모달이 5분 넘게 멈춘다). 요청 버튼이 테스트를 자동으로 한다.
- 버튼에 보이는 라벨(`색인 생성 요청`/`다시 요청`)로 요청 이력을 판정하지 않는다.
- 브라우저 재시작·연결 오류 뒤에는 공간과 저장한 `requests.jsonl`부터 확인한다. 접수 불명 요청을 다시 누르지 않는다.
- 회차를 마치면 별도 호출에서 같은 공간을 열어 `await task.finish({keep: []})`로 작업 탭을 정리한다. 로그인·CAPTCHA 등 사용자 조작이 필요하면 `task.handOff()` 후 알린다.

### 3.3 읽기 작업 (보고서·Sitemaps)

- 보고서 딥링크(`…/index?resource_id=…`, `…/sitemaps?resource_id=…`)는 그대로 열린다. URL 검사는 딥링크가 없어 검사창을 거친다.
- **색인 목록 전수** — 보고서 → `색인이 생성된 페이지에 대한 데이터 보기` → `페이지당 행 수`를 보이는 쪽 컨트롤에서 100으로 → 행 수집 → 직전 표 잔재를 걷어낸 뒤 sitemap `<loc>`와 대조한다. 미색인은 사유 행을 눌러 같은 방법으로 받는다.
- `사이트맵 필터링`은 비활성이라 쓸 수 없다(처리된 sitemap이 없어서).
- CDP는 읽기 전용 폴백으로만 쓴다. 실적 보고서·`sitemaps.get` 조작법과 CDP 입력 요령은 `9214b90` 전체본 §6.1~§6.4에 있다.

---

## 4. 요청 원장 — 재요청 금지 판정의 유일한 근거

**고유 URL 320개.** 표기: `(ko/)x/` = `/x/`와 `/ko/x/`, `{a,b}` = 각각. 시각은 KST.
거절·실패·접수 불명(`/hi/blog/`)은 원장에 넣지 않는다. 중복 요청 3건(08-24 2건, 09-14 1건)은 합계에서 뺐다.
12-23 19:01 재검산(`.review/gsc-20261223/1900/ledger-check.json`): 행 합계 316 = 고유 316. 305개는 live sitemap(315개) 안에 있고, 밖 11개는 12-11 삭제된 경제 글(`/ko/blog/trending/economy/*`, live 404)이다. 삭제된 URL도 요청 이력이라 원장에서 빼지 않는다. sitemap에서 원장 밖인 10개는 보류 1(`/hi/blog/`)과 요청 전에 이미 색인돼 있던 9개다: `/ko/tech-notes/`, `/apps/tokyometro/`, `(ko/)blog/{control-lg-webos-tv-over-wifi,find-devices-on-wifi-from-android}/`, `/ko/blog/{find-and-connect-to-ssh-hosts-from-android,find-ls-plc-ip-address,identify-industrial-devices-by-port}/`. 성공 기록은 고유 URL당 한 번만 센다.

| 날짜 (KST) | 접수 | URL |
|---|---|---|
| 08-14 | 11 | `(ko/)apps/` · `(ko/)manual/` · `(ko/)apps/bt-keyboard/` · `(ko/)apps/wifi-scout/` · `(ko/)apps/lgtv/` · `/tech-notes/` |
| 08-17 | 10 | `(ko/)manual/{bt-keyboard,wifi-scout,lgtv}/` · `(ko/)apps/{bt-ppt,bt-mouse}/` |
| 08-24 | (2) | `(ko/)apps/lgtv/` — 08-14 중복 요청. 합계에서 뺀다 |
| 08-31 | 10 | `(ko/)tech-notes/{bt-keyboard,bt-ppt,bt-mouse,wifi-scout,ssh-scout}/` |
| 09-02 | 10 | `(ko/)tech-notes/lgtv/` · `(ko/)apps/ssh-scout/` · `(ko/)manual/{bt-ppt,bt-mouse,ssh-scout}/` |
| 09-05 | 10 | `(ko/)apps/yt-downloader/` · `(ko/)tech-notes/bt-keyboard/{why-google-tv-does-not-detect-bluetooth-hid,why-korean-english-key-labels-drift,sharing-one-bluetooth-hid-session}.html` · `/ko/` · `/blog/` |
| 09-10 | 5 | `/ko/blog/` · `(ko/)blog/use-android-phone-as-{bluetooth-mouse,powerpoint-remote}/` |
| 09-14 | 1 | `/apps/roman/` — 같은 URL 중복 요청 1건은 합계에서 뺀다 |
| 09-15 | 7 | `/ko/apps/roman/` · `(ko/)manual/roman/` · `(ko/)apps/{currency,numpad}/` |
| 09-16 | 2 | `(ko/)apps/unit/` |
| 09-17 | 10 | `/blog/techs/{windirstat-find-disk-hogs,windows-package-manager,makefile-as-command-list,explorer-vs-terminal,claude-desktop-vs-code-cli,alias-function-script,git-bash-windows-symlink,wezterm-unix-domain-persistence,wezterm-leader-cheatsheet,what-to-delegate-to-ai}/` |
| 09-18 | 10 | `/blog/techs/{wezterm-windows-korean-tmux,git-worktree-linear-merge,git-worktree-basics,claude-codex-shared-instructions}/` · `/ko/blog/techs/{windirstat-find-disk-hogs,windows-package-manager,makefile-as-command-list,explorer-vs-terminal,claude-desktop-vs-code-cli,alias-function-script}/` |
| 09-19 | 8 | `/ko/blog/techs/{git-bash-windows-symlink,wezterm-unix-domain-persistence,wezterm-leader-cheatsheet,what-to-delegate-to-ai,wezterm-windows-korean-tmux,git-worktree-linear-merge,git-worktree-basics,claude-codex-shared-instructions}/` |
| 09-22 | 10 | `/ko/blog/trending/economy/{gift-tax-exemption-limit,deposit-protection-combination,crypto-tax-timing,nonghyup-short-term-deposit,civil-servant-pay-raise-2027,tontine-pension-explained,parking-account-rates,irp-account-opening,early-reemployment-allowance,us-stock-market-hours}/` — 12-11 글 삭제(live 404) |
| 09-23 아침 | 2 | `/ko/blog/trending/economy/severance-pay-calculation-check/` · `/tech-notes/bt-keyboard/voice-input-over-bluetooth-hid.html` — 경제 글은 12-11 삭제(live 404) |
| 09-23 저녁 | 8 | `/ko/tech-notes/bt-keyboard/voice-input-over-bluetooth-hid.html` · `(ko/)apps/{receipt,namecard}/` · `(ko/)tech-notes/receipt/` · `/tech-notes/namecard/` |
| 09-25 | 10 | `/ko/tech-notes/namecard/` · `(ko/)blog/products/{scan-receipts-on-android-without-uploading,scan-business-cards-into-android-contacts}/` · `(ko/)apps/idphoto/` · `(ko/)tech-notes/idphoto/` · `/blog/products/make-korean-id-photos-on-android/` |
| 09-26 | 7 | `/ko/blog/products/make-korean-id-photos-on-android/` · `(ko/)blog/products/{receipt-scanner-app,business-card-scanner-app,id-photo-app}/` |
| 10-27 | 6 | `(ko/)apps/{morse,hannum,hangul}/` |
| 10-28 | 2 | `(ko/)blog/products/learn-hangul-app/` |
| 10-29 | 10 | `(ko/)apps/{seoulmetro,busanmetro}/` · `/{ja,zh-Hant,vi,es,fr,de}/blog/` |
| 10-30 | 4 | `(ko/)blog/products/{learn-korean-numbers,morse-code-decoder-app}/` — 다른 세션 |
| 10-31 | 2 | `(ko/)blog/products/seoul-subway-map-app/` — 다른 세션 |
| 11-04 | 10 | `(ko/)blog/products/{tokyo-subway-map-app,save-places-record-routes,alarm-snooze-schedule}/` — 다른 세션 · `/{it,pt-BR}/blog/` · `/{ja,zh-Hant}/blog/products/learn-hangul-app/` |
| 11-05 | 3 | `/{es,de,it}/blog/products/learn-hangul-app/` |
| 11-06 | 7 | `/{pt-BR,hi}/blog/products/learn-hangul-app/` · `/ko/apps/daegumetro/` · `(ko/)apps/gwangjumetro/` · `/{ja,es}/blog/products/seoul-subway-map-app/` |
| 11-12 11:30~11:47 | 9 | `(ko/)apps/{pedometer,gps}/` · `/{fr,de,it,pt-BR,hi}/blog/products/seoul-subway-map-app/` |
| 11-13 11:50~11:59 | 10 | `/ko/apps/koreametro/` · `/vi/blog/products/seoul-subway-map-app/` · `(ko/)blog/techs/wezterm-shortcut-menu/` · `(ko/)apps/alarm/` · `(ko/)blog/products/quick-nap-alarm/` · `/{vi,fr}/blog/products/learn-hangul-app/` |
| 11-14 12:07~12:15 | 10 | `/apps/daegumetro/` · `/ko/apps/tokyometro/` · `/zh-Hant/blog/products/seoul-subway-map-app/` · `/apps/koreametro/` · `(ko/)apps/{lunar,remote,vault}/` |
| 11-15 18:52~18:59 | 8 | `(ko/)apps/{daejeonmetro,qr,macropad,counter}/` |
| 11-16 06:56 | 2 | `(ko/)blog/products/flashlight-camera-app/` — 다른 세션 기록 합산. 이번 회차 재요청 없음 |
| 11-17 12:39~12:41 | 4 | `(ko/)blog/techs/everything-file-search-guide/` · `(ko/)apps/light/` |
| 11-18 14:42~14:43 | 2 | `(ko/)blog/products/photo-document-file-vault/` |
| 11-20 13:15~13:24 | 10 | `(ko/)blog/products/{qr-barcode-scanner-app,pc-youtube-remote,review-walking-route-details,korea-subway-regions}/` · `(ko/)blog/techs/herdr-in-wezterm/` |
| 11-26 09:02~09:09 | 8 | `(ko/)apps/{mountain,tuner,musicalnote,bike}/` |
| 11-27 09:30~09:39 | 10 | `(ko/)apps/{magnifier,calendar,trail,noise}/` · `(ko/)blog/products/sound-meter-spectrum-app/` |
| 11-27 14:50 | 1 | `/blog/products/korea-dullegil-trails-app/` — 다른 세션(`apps/trail/play/release-checklist.md`). 같은 시각 국문 글은 거절돼 원장 밖 |
| 11-29 10:56~10:59 | 5 | `/ko/blog/products/korea-dullegil-trails-app/` · `(ko/)apps/textscanner/` · `(ko/)blog/products/copy-text-from-image-app/` |
| 12-04 09:45~09:46 | 2 | `(ko/)blog/techs/wezterm-color-scheme-theme/` |
| 12-08 14:05~14:06 | 2 | `(ko/)blog/products/edit-a-melody-score-draft/` — 다른 세션(`README.md`·`apps/audio/musical-note/play/README.md`·`.review/gsc-20261208/requests.jsonl`, `ego lite`) |
| 12-09 12:30~12:31 | 2 | `(ko/)apps/sheetplayer/` — `ego lite`, 사용자 시각 규칙 예외 승인 |
| 12-09 15:52 | 1 | `/ko/blog/products/bluetooth-macro-pad-app/` — 다른 세션(`README.md` `33e5c9a`, 12-10 07:26 URL 검사 색인 완료 확인). 같은 회차 영문 글은 `TIMEOUT` 접수 미확정으로 보류 후 12-10 접수 |
| 12-10 07:37 | 1 | `/blog/products/bluetooth-macro-pad-app/` — `ego lite`, 사용자 결정 및 시각 규칙 예외 승인 |
| 12-10 11:41~11:43 | 4 | `(ko/)apps/compass/` · `(ko/)blog/products/digital-compass-level-gps-app/` — `ego lite`, 4/4 접수·닫기 재확인 완료(`.review/gsc-20261210/1142/`) |
| 12-10 12:05~12:06 | 4 | `(ko/)apps/hud/` · `(ko/)blog/products/gps-speedometer-hud-app/` — 다른 세션(`README.md` `315b2a8`, `QUEUED` 확인) |
| 12-11 16:28~16:33 | 6 | `(ko/)apps/{clock,calc}/` · `(ko/)blog/products/expression-voice-photo-calculator-app/` — `ego lite`, 6/6 접수·닫기 재확인 완료(`.review/gsc-20261211/1630/`) |
| 12-12 19:05~19:06 | 2 | `(ko/)blog/products/free-android-tools-no-account/` — `ego lite`, 2/2 접수·닫기 재확인 완료(`.review/gsc-20261212/1900/`) |
| 12-14 09:02~09:06 | 4 | `(ko/)apps/vibration/` · `(ko/)blog/products/vibration-meter-app/` — `ego lite`, 4/4 접수·닫기 재확인 완료(`.review/gsc-20261214/0902/`) |
| 12-14 15:04~15:08 | 4 | `(ko/)blog/products/snore-sleep-recorder/` · `(ko/)apps/snore/` — `Aside`, 사용자 지시로 이번 추가 회차 시각 예외 적용. 4/4 대기열 접수·닫기 후 지연 재확인 완료(`.review/gsc-20261214/1500/`) |
| 12-15 14:47~14:51 | 4 | `(ko/)blog/products/{magnifier-small-print-app,scan-sheet-music-app}/` — `Aside`, 사용자 지시로 이번 회차 시각 예외 적용. 4/4 대기열 접수·닫기 후 지연 재확인 완료(`.review/gsc-20261215/1443/`) |
| 12-16 06:58~07:01 | 4 | `(ko/)apps/{finder,phonehealth}/` — `Aside`, 사용자 지시로 이번 회차 KST 09시·24시간+5분 대기 예외 적용. 4/4 대기열 접수·닫기 후 지연 재확인 완료(`.review/gsc-20261216/0657/`) |
| 12-17 11:10~11:16 | 8 | `(ko/)blog/products/{find-saved-documents-app,find-parked-car-app}/` · `(ko/)apps/{mycar,sound}/` — `ego-browser`, 8/8 대기열 접수·닫기 후 지연 재확인 완료(`.review/gsc-20261217/1107/`) |
| 12-21 06:55~06:56 | 1 | `/` — `ego-browser`, 사용자 결정·이번 회차 KST 09시 예외 승인. 요청 직전 미색인(크롤링됨, 최근 크롤링 11-09). 대기열 접수·닫기 후 지연 재확인 완료(`.review/gsc-20261221/0645/`) |
| 12-21 07:01~07:04 | 4 | `(ko/)blog/products/{lunar-calendar-2027,customizable-desk-clock-widgets}/` — `ego-browser`, 사용자 예외 승인(KST 09시·24시간+5분 대기). 4/4 대기열 접수·닫기 후 지연 재확인 완료(`.review/gsc-20261221/0705/`) |
| 12-23 11:05~11:08 | 5 | `/blog/{find-and-connect-to-ssh-hosts-from-android,find-ls-plc-ip-address,identify-industrial-devices-by-port}/` · `(ko/)blog/type-korean-over-bluetooth-hid/` — `ego-browser`, 사용자 결정(12-21 질문 권장안). 요청 직전 모두 미색인(최근 크롤링 08-10~08-11). 5/5 대기열 접수·닫기 후 지연 재확인 완료(`.review/gsc-20261223/1103/`) |
| 12-23 11:46~11:48 | 2 | `(ko/)blog/products/phone-health-check-app/` — `ego-browser`, 출시 홍보글 배포 뒤 요청. 요청 직전 모두 미색인. 2/2 대기열 접수·닫기 후 지연 재확인 완료(`.review/gsc-20261223/1146-phonehealth/`) |
| 12-23 11:49~11:51 | 2 | `(ko/)blog/products/tone-generator-frequency-app/` — `ego-browser`, 출시 홍보글 배포 뒤 요청. 요청 직전 모두 미색인. 2/2 대기열 접수·닫기 후 지연 재확인 완료(`.review/gsc-20261223/sound/`) |
| 12-24 12:00~12:01 | 2 | `(ko/)blog/products/vocal-remover-practice-app/` — `ego-browser`, 출시 홍보글 배포 뒤 요청. 요청 직전 모두 미색인(아직 알려지지 않은 URL). 2/2 대기열 접수·닫기 후 지연 재확인 완료(`.review/gsc-20261224/vocal/`) |
| 12-24 12:14~12:15 | 2 | `(ko/)apps/vocal/` — `ego-browser`, 사용자 지시(하루 상한 여분이 있으면 바로 요청)로 24시간+5분 대기 예외 적용. 요청 직전 모두 미색인(아직 알려지지 않은 URL). 2/2 대기열 접수·닫기 후 지연 재확인 완료(`.review/gsc-20261224/vocal/`) |

---

## 5. 고정 정책 — 바꾸려면 사용자 결정이 필요하다

### 5.1 옛 URL 이동 신호

같은 속성 안의 경로 이동이다. GitHub Pages는 서버 301을 못 쓰므로 옛 URL에는 **0초 `meta refresh` + 새 URL canonical**만 둔다. 옛 URL은 sitemap과 내부 링크에서 뺐다. `noindex`는 08-14(`d6e04f0`)에 14개 모두 지웠다(이동 신호를 죽이므로). 서버 redirect가 되는 호스팅으로 옮기면 301/308로 바꾼다.

| 옛 URL (한·영) | 새 URL |
|---|---|
| `(ko/)bt-keyboard/` · `(ko/)bt-ppt/` · `(ko/)bt-mouse/` · `(ko/)wifi-scout/` · `(ko/)ssh-scout/` · `(ko/)yt-downloader/` · `(ko/)lgtv/` | 각각 `(ko/)apps/<같은 이름>/` |

### 5.2 하지 않는 것

- 옛 URL을 404로 만들거나, 홈·허브로 몰아 보내거나, 다단계 redirect로 잇지 않는다. **옛 URL 호환 페이지는 최소 2027-08-14까지 지우지 않는다.**
- 옛 URL을 sitemap에 다시 넣거나 색인 요청하지 않는다.
- 새 속성 생성, 주소 변경(Change of Address) 도구, 삭제(Removals) 도구를 쓰지 않는다.
- **Sitemaps 행 삭제·재제출은 사용자가 지시할 때만 한다.** 버릴 때는 GSC 행 삭제 → 파일 삭제 순서다.
- **소유권 확인 파일 3개를 지우지 않는다** — `googlec8773d84a9d25688.html`, `google6e10b6b19ade6d42.html`(각각 다른 소유자), `naver291cd179e909bd205a8a0bf7179d3588.html`.
- Play Console `스토어 설정 > 웹사이트`의 루트 URL을 `/apps/<app>/`로 바꾸지 않는다.
- 처리방침 정본은 `/privacy/`·`/ko/privacy/`이며 앱별 주소는 그 아래 `#privacy-*`다. 옛 `/#privacy-*`·`/ko/#privacy-*`와 `#data-deletion`은 홈의 자동 이동 코드로 호환한다. 홈에는 푸터의 정본 링크만 둔다(2026-12-18 홈 사본·안내 블록 제거). 앵커 URL은 sitemap에 넣지 않으며, 처리방침 페이지 자체의 sitemap 추가는 아직 보류다.
- `noindex` 일률 금지는 아니다. 시험용·임시 페이지에는 넣어도 된다.

---

## 6. 반복된 함정

- **`lastmod`는 페이지가 바뀐 날, `dateModified`는 글(본문)이 바뀐 날이다.** 링크 `href`만 바뀌면 `lastmod`만 올린다. 날짜만 고친 커밋은 날짜를 당기지 않는다. 혼합 커밋은 본문이 바뀐 파일만 골라 판단한다. `lastmod`를 고칠 때는 같은 URL의 `dateModified`·화면 날짜를 함께 본다.
- **`lastmod`와 다른 `dateModified` 30건은 정상이다**(08-31 코호트 28 · `(ko/)manual/roman/` 2). 단순 대조 스크립트 결과로 일괄 정정하지 않는다.
- CSS 토큰 `assets/site.css?v=20260817-blog-play-link`의 날짜 오기는 일부러 둔다. 이것을 08-17 배포의 증거로 읽지 않는다.
- 처리방침 `Effective date`는 처리방침 본문이 실질적으로 바뀐 배포에서만 올린다.
- **배포 커밋은 `--stat` 파일 목록을 끝까지 읽고 판단한다**(09-16 오판 사례).
- **새 배포가 `sitemap.xml`만 고치고 `sitemap-all.xml`을 빠뜨린 일이 다섯 번 있었다.** 어긋나면 `cp sitemap.xml sitemap-all.xml`(README '고칠 때')로 맞추고, 커밋은 다음 배포에 묶거나 사용자 지시를 받는다.
- GSC 화면에서 신호로 읽지 않는 것: URL 검사의 `Sitemaps` 칸, `페이지가 변경되었나요?` 문구, Sitemaps 상세 화면의 날짜(제출일일 뿐), 버튼 라벨.
- **요청 자동화는 입력 게이트·착지 게이트·즉시 기록이 한 세트다.** 빠지면 직전 URL을 다시 요청하거나(09-14 중복), 접수 후 기록 전에 죽었을 때 재요청한다.

---

## 7. 미해결 문제

### 7.1 sitemap이 처리되지 않는다

- 08-06 이후 네 번 제출했는데(`/sitemap.xml` 09-12 재제출, 복사본 `/sitemap-all.xml` 09-20 제출) 모두 `가져올 수 없음` · 발견 0이다. 제출하는 순간 한 번 시도하고 그 뒤 재시도가 없다.
- 사이트 쪽 결함은 없다(10-27 재확인: 200 · `application/xml` · 리디렉션 0 · XML·namespace·hreflang 정상 · `robots.txt` 정상). 크롤링 통계상 일반 크롤러는 08-31에 `/sitemap.xml`을 200으로 받아 갔다.
- 복사본 실험으로 **경로·제출 행은 원인이 아님**이 정해졌다. 남은 변수는 내용·형식이다.
- **형식 실험(12-23 시작)** — 고정 URL 5개만 담은 텍스트 sitemap `/sitemap.txt`를 `6d0c90b`로 배포하고(live 200 · `text/plain` · HEAD와 바이트 일치) **12-23 19:12:45 KST에 한 번 제출**해 `사이트맵이 제출됨`을 받았다. `robots.txt`와 기존 두 행은 건드리지 않았다. 실험 중에는 이 파일을 고치거나 다시 제출하지 않는다. 주간 확인만 하고, 복사본 실험과 같은 37일째인 **2027-01-29에 판정**한다. 처리되면 원인은 XML의 내용·형식 쪽이고, 그때까지 그대로면 형식도 원인이 아니다. 원본 `.review/gsc-20261223/1900/{sitemap-submit.jsonl,sitemap-submit-*.txt}`.
- 가장 유력한 설명은 Google이 밝힌 "크롤 수요가 낮으면 sitemap을 건너뛸 수 있다"이지만, 이 사이트에 적용됐다는 증거는 없다. 단정하지 않는다.
- **판별점** — `lastDownloaded`(읽은 날짜)가 생기거나, `isPending: false`와 `type`·`contents`가 나타나면 진전이다. 제출 직후의 `가져올 수 없음`은 판별력이 없다.
- 복사본 `sitemap-all.xml`만 처리되면 버리지 않고 `robots.txt`의 `Sitemap:` 줄을 그쪽으로 옮겨 정본으로 삼는다. Search Central 커뮤니티 문의는 작성·승인 전이다.
- 실무 영향은 작다. 새 페이지마다 색인 요청을 하는 지금 운용이 sitemap의 몫을 대신한다.

### 7.2 lgtv 새 URL을 옛 URL이 잠식한다

- **11-23 보고서에서 추가 진전**: 옛 스텁 `/lgtv/`·`/ko/lgtv/`(08-13 크롤)가 색인 목록에서 빠지고 `중복 페이지, Google에서 사용자와 다른 표준을 선택함`(2개)으로 이동했다. 새 URL `(ko/)apps/lgtv/`는 색인 유지 상태로 표준 역할이 완전히 뒤바뀌었다. 새 URL 노출 전환 여부는 다음 실적 판독에서 확인한다.
- **11-16 보고서에서 진전**: `/apps/lgtv/`·`/ko/apps/lgtv/`가 11-16 크롤 후 색인 목록으로 옮겨졌고 `다른 표준` 사유는 0이 됐다. 아래는 그 전까지의 기록이다.
- `/apps/lgtv/`·`/ko/apps/lgtv/`의 Google 선택 표준이 옛 스텁 `/lgtv/`·`/ko/lgtv/`다(08-15 감지, 마지막 크롤 08-24, 11-09에도 같다). 실적에서도 새 URL 노출이 0이고 옛 스텁이 노출을 가져갔다(09-17 판독).
- 배제된 가설: 본문 중복, 한·영 상호 중복, 내부 링크 잔재. 사이트 태그도 모두 정확하다.
- 재요청은 이미 써 봤고 효과가 없었다(08-24). `noindex` 재도입·404·삭제 도구는 §5가 금지한다. **남은 조치는 재크롤을 기다리는 것뿐이다.**
- `다른 표준` 사유가 2개에 머무는지 본다. 옛 스텁 14개 전체가 위험 모집단이다.

---

## 8. 공식 참고 자료

- [Site Moves and Migrations](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes) · [Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects) · [Change of Address tool](https://support.google.com/webmasters/answer/9370220)
- [URL Inspection tool](https://support.google.com/webmasters/answer/9012289) · [Page indexing report](https://support.google.com/webmasters/answer/7440203)
- [Build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap) · [Sitemaps report](https://support.google.com/webmasters/answer/7451001) · [Sitemaps API get](https://developers.google.com/webmaster-tools/v1/sitemaps/get)
- [Canonicalization](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) · [Removals tool](https://support.google.com/webmasters/answer/9689846)
- sitemap `Couldn't fetch` 관련 Google 발언(2차 출처): [Search Engine Journal, 2026-10-06](https://www.searchenginejournal.com/google-explains-couldnt-fetch-sitemap-errors/) · 같은 증상 사례: [dev.to](https://dev.to/hexisteme/google-cant-fetch-your-github-pages-sitemap-but-bing-can-a-diagnosis-and-workaround-playbook-512k)
