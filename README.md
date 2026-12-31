# droidactor.github.io

Developer site for the droidactor Android apps — app listing, per-app product pages, bilingual user
manuals and tech notes, support contact, privacy policy, and the host for `app-ads.txt`.

## Metro 빌드 데이터 보관

`data/metro/<city>/`는 앱 다운로드와 원본 캐시 없는 재빌드를 위한 최종 데이터팩을 보관한다.
`<city>-<version>.zip`·`<city>-<version>.manifest.json`·`<city>-<version>.manifest.json.sig`를 함께
Git으로 관리하며 기존 버전의 바이트를 덮어쓰지 않는다. Mobile의 `make -C apps/metro data-archive`가
현재 고정 해시를 검증해 여기에 추가하며 커밋·push는 수행하지 않는다. 서명 개인키와 수집 원본은 보관하지 않는다.

`manifest.json`·`manifest.json.sig`는 앱이 확인하는 현재 버전 포인터다. 빌드용 버전을 보관하는 것만으로
이 포인터를 바꾸지 않는다. Mobile 빌드는 로컬 checkout의 고정 버전을 우선 사용하고, 없으면 같은 버전별
공개 URL에서 받으므로 다른 PC에서 쓰려면 보관 파일도 사이트 저장소에 커밋·게시해야 한다.

`https://droidactor.github.io/` 로 게시되는 GitHub Pages 사이트다. Play Console · App Store Connect 에
**개발자 웹사이트**로 등록하는 주소이며, AdMob 의 `app-ads.txt` 크롤러가 읽는 도메인 루트도 여기다.

## 구조

영문(`/`)과 국문(`/ko/`)이 **별도 URL** 이다. 예전처럼 한 페이지에 두 언어를 넣고 CSS 로 감추지 않는다 —
`display:none` 뒤의 텍스트는 검색엔진이 비중을 크게 낮춰서 한글 검색에 잡히지 않았다.

### 다국어 홍보글 (2026-10-29)

`hangul` 홍보글은 11개 언어다. 기존 `/blog/products/learn-hangul-app/`·`/ko/blog/products/learn-hangul-app/`를
유지하고, `ja`·`zh-Hant`·`vi`·`es`·`fr`·`de`·`it`·`pt-BR`·`hi` 접두 경로에 같은 slug의 글과 `/blog/` 목록을 둔다.
`seoulmetro` 홍보글(`seoul-subway-map-app`)도 2026-11-02 에 같은 11개 언어가 됐다. 번역 원고 날짜는 2026-11-02 이고,
새 언어 스크린샷은 `assets/shots/seoulmetro/{es-ES,fr-FR,de-DE,it-IT,pt-BR,vi,hi-IN}/` 의 01·03·05 다(ja-JP·zh-TW 는 기존 그림).
각 페이지의 본문·목록·접근성 안내는 해당 언어이며, 언어 선택·자기 canonical·상호 hreflang·사이트맵은 실제로 존재하는
번역 전체를 가리킨다. QR과 설치 URL은 소개 다음, 본문 첫 절 앞에 둔다. QR은 모든 언어에서 `hl` 없는 공통 주소다.

원고 정본은 `blogger` 저장소의 `<locale>/products/*-learn-hangul-app.md`다. 본문 사본을 만들지 않는다.
기본 한·영 생성 경로는 유지하고, 번역 묶음은 `blogger` 저장소에서 명시해 생성한다:

```sh
./pages.sh en/products/2026-10-28-learn-hangul-app.md --locales en,ko,ja,zh-Hant,vi,es,fr,de,it,pt-BR,hi
```

생성기는 같은 slug의 원고를 언어별로 하나씩 찾고, 제목·날짜가 언어마다 달라도 공통 slug·app·section·banner는 대조한다.
기존 번역 일부를 빠뜨린 재생성은 거부한다. 원래 발행일은 보존하고 수정일과 사이트맵 lastmod를 함께 갱신한다.
새 언어 목록을 포함한 모든 글 목록과 `sitemap.xml`·`sitemap-all.xml`은 같은 작업에서 갱신된다.

이번 확장은 **홍보글과 글 목록**이다. 제품 페이지·홈·매뉴얼은 기존 한·영 경로를 사용한다. 새 언어 글에서 아직 번역되지
않은 제품 안내나 공용 목록으로 가는 링크는 실제 영어 페이지로 연결하고, 링크 문구에도 영어임을 표시한다.

```
/                       영문 홈 (앱 목록 · 지원 · 옛 처리방침 주소 이동)
/privacy/               개인정보 처리방침 전문 (2026-12-11 홈에서 옮김)     + /ko/privacy/
/ko/                    국문 홈 (같은 구성, 같은 앵커)
/apps/                  제품 목록 — 21종 앱                           + /ko/apps/
/apps/bt-keyboard/      제품 페이지 — Dotori Bluetooth Keyboard      + /ko/apps/bt-keyboard/
/apps/bt-ppt/           제품 페이지 — Dotori Bluetooth PPT Remote    + /ko/apps/bt-ppt/
/apps/bt-mouse/         제품 페이지 — Dotori Bluetooth Mouse         + /ko/apps/bt-mouse/
/apps/wifi-scout/       제품 페이지 — Dotori WiFi Scanner             + /ko/apps/wifi-scout/
/apps/ssh-scout/        제품 페이지 — Dotori SSH Terminal             + /ko/apps/ssh-scout/
/apps/yt-downloader/    제품 페이지 — Dotori YouTube Downloader      + /ko/apps/yt-downloader/
/apps/lgtv/             제품 페이지 — Dotori LG TV Remote            + /ko/apps/lgtv/
/apps/numpad/           제품 페이지 — Dotori Bluetooth Numpad        + /ko/apps/numpad/
/apps/roman/            제품 페이지 — Dotori Roman Numerals          + /ko/apps/roman/
/apps/currency/         제품 페이지 — Dotori Currency Converter      + /ko/apps/currency/
/apps/unit/             제품 페이지 — Dotori Unit Converter          + /ko/apps/unit/
/apps/receipt/          제품 페이지 — Dotori Receipt Scanner         + /ko/apps/receipt/
/apps/namecard/         제품 페이지 — Dotori Business Card Scanner   + /ko/apps/namecard/
/apps/idphoto/          제품 페이지 — Dotori ID Photo Maker          + /ko/apps/idphoto/
/apps/morse/            제품 페이지 — Dotori Morse                   + /ko/apps/morse/
/apps/hannum/           제품 페이지 — Dotori Learn Korean Numbers    + /ko/apps/hannum/
/apps/hangul/           제품 페이지 — Dotori Learn Hangul            + /ko/apps/hangul/
/apps/seoulmetro/       제품 페이지 — Dotori Seoul Metro             + /ko/apps/seoulmetro/
/apps/busanmetro/       제품 페이지 — Dotori Busan Metro             + /ko/apps/busanmetro/
/apps/daegumetro/       제품 페이지 — Dotori Daegu Metro             + /ko/apps/daegumetro/
/apps/gwangjumetro/     제품 페이지 — Dotori Gwangju Metro           + /ko/apps/gwangjumetro/
/manual/                사용 설명서 목록 — 6종 앱                     + /ko/manual/
/manual/<앱>/           6종 앱 영문 사용 설명서                       + /ko/manual/<앱>/
                        (bt-keyboard · bt-ppt · bt-mouse · wifi-scout · ssh-scout · lgtv)
/tech-notes/            개발 기술 노트 목록 — 9종 앱                 + /ko/tech-notes/
/tech-notes/<앱>/       9종 앱 영문 기술 노트                        + /ko/tech-notes/<앱>/
                        (bt-keyboard · bt-ppt · bt-mouse · wifi-scout · ssh-scout · lgtv · receipt · namecard · idphoto)
/tech-notes/<앱>/<slug>.html  주제별 상세 조사 글                    + /ko/tech-notes/<앱>/<slug>.html
/blog/                  글 목록 — Field notes                        + /ko/blog/ (현장 노트)
/blog/<slug>/           글 1편 — 먼저 발행된 8편                     + /ko/blog/<slug>/
/blog/<갈래>/<slug>/    글 1편 — 새 글 (products · techs)            + /ko/blog/<갈래>/<slug>/
/blog/<갈래>/           갈래 목록은 없다 — `/blog/` 로 0초 이동 + canonical. sitemap 제외 + /ko/blog/<갈래>/ → /ko/blog/
                        (techs · products. 2026-12-23 사용자 결정. 그 전에는 404였다. 새 갈래를 만들면 같이 둔다)
/blog/_post-template.html  글 템플릿 — noindex · sitemap 제외. 페이지가 아니다
/hermes-secretary/      개인 비서 Hermes Secretary 의 Google OAuth 동의 화면 등록용 홈페이지 + privacy.html
                        (처리방침, 한국어는 #ko). Android 앱이 아니다 — 앱 허브·sitemap 제외, noindex
/at/                    공유된 위치 열기 — Dotori GPS 공유 링크(`#1,<위도>,<경도>[,<이름>]`)를 받아 지도 앱 버튼을 보인다.
                        한 파일·외부 요청 없음·noindex·sitemap 제외. 링크 형식은 영구 약속이라 바꾸지 않는다
                        한국어/English 전환, URL `?lang=ko|en` > 저장된 선택 > 브라우저 언어. 영문 촬영은 `?lang=en#1,...`.
                        Google·Apple·카카오·네이버·TMAP 연결. iPhone/iPad는 Apple 먼저, 영문 그 밖의 기기는 Google 먼저
                        (정본: mobile 저장소 `apps/outdoors/gps/docs/gps-app-design.md` §3-3)
/assets/icons/maps/     `/at/` 버튼의 지도 앱 아이콘(각 앱의 공개 Google Play 등록정보 아이콘, 96px). gps 앱
                        `res/drawable-nodpi/ic_map_*` 와 같은 파일이고 네이버만 사이트에 따로 받았다
                        Apple은 공식 App Store의 Apple Inc. `915056765` 아이콘을 96px PNG로 저장했다(2026-11-05, iTunes Lookup API)
/assets/site.css        전 페이지 공용 스타일
/assets/brand/og-default.png  사이트 대표 공유 그림(1200×630) — 앱 아이콘이 없는 페이지의 og:image
/favicon.ico  /apple-touch-icon.png  사이트 아이콘 — 루트에 있어야 한다
/assets/shots/<앱>/<로케일>/  앱 허브·제품 페이지 공용 800px WebP 축소본. 발행 자산이 아니라 파생물이다
/404.html               없는 주소 → 양 언어 홈으로 안내 (GitHub Pages 가 도메인 전역에 사용)
/robots.txt  /sitemap.xml  /llms.txt
/sitemap.txt            Search Console 형식 실험용(고정 5줄) — 페이지를 추가해도 고치지 않는다. `robots.txt` 에도 넣지 않는다
                        (`todo-update-google-search.md` §7.1)
/3d5c18f183364e0c214f24b0f7625971.txt  IndexNow 소유권 확인 키 파일 — **지우면 IndexNow 핑이 실패한다**
/app-ads.txt            AdMob 판매자 선언 (반드시 도메인 루트)
/.nojekyll              Jekyll 빌드 우회
/.gitignore             작업 메모(doit.txt)·리뷰 산출물이 공개 커밋에 딸려가지 않게 막는다
/googlec8773d84a9d25688.html   Google Search Console 소유권 확인 파일 — **지우면 소유권이 풀린다**
/naver291cd179e909bd205a8a0bf7179d3588.html  네이버 서치어드바이저 소유확인 파일 — 같은 이유로 **지우지 않는다**
```

제품의 예전 `/<앱>/` · `/ko/<앱>/` 주소는 이미 외부에 공개됐으므로 삭제하지 않는다. 각 주소에는
0초 `meta refresh`·새 canonical·본문 1:1 링크를 담은 호환 HTML을 두고, sitemap과 내부 링크는 새
`/apps/<앱>/` · `/ko/apps/<앱>/` 주소만 사용한다. GitHub Pages 정적 호스팅이라 서버 301은 쓸 수 없다.

**이 호환 페이지에 `noindex`를 넣지 않는다.** Google은 같은 사이트 안의 canonical 선택 수단으로
`noindex`를 권장하지 않고 redirect 또는 `rel="canonical"`을 쓰라고 안내한다. 셋을 같이 걸면 이동
신호가 서로 섞인다. 최초 개편 때 들어갔던 `noindex,follow`는 2026-08-14에 14개 전부 제거했다.

| 파일 | 역할 |
|---|---|
| `index.html` · `ko/index.html` | 홈(2026-12-13 개편). 히어로·대표 앱(`#featured`)·분류별 앱 카드(`#apps` 의 `<div class="cat">`)·가이드·지원. 처리방침은 푸터에서 연결하고 옛 주소(`/#privacy-<key>`)는 스크립트가 `/privacy/` 로 보낸다(아래 "등록하는 URL") |
| `privacy/index.html` · `ko/privacy/index.html` | **개인정보 처리방침 전문**. 처리방침 앵커의 정본이다(2026-12-11 홈에서 옮김) |
| `apps/index.html` · `ko/apps/index.html` | 제품 목록 허브. 홈과 같은 8개 분류(`<div class="cat">`, 2026-12-13)로 카드를 묶는다. 제품 상세와 매뉴얼·기술 노트로 연결하고, 출시 앱 카드에는 스크린샷 2장을 싣는다(각 장이 그 앱의 Play 스토어 링크) |
| `apps/<앱>/index.html` · `ko/apps/<앱>/index.html` | 제품 상세. 기능·요구사항·개인정보 요약을 담고, 처리방침 **전문은 앵커로 링크**한다(중복 금지). 링크는 `/privacy/#privacy-<key>`(한국어 페이지는 `/ko/privacy/#privacy-<key>`)다. 옛 홈 앵커(`/#privacy-<key>`)는 2026-12-11 모두 새 주소로 바꿨고, 밖에 남은 옛 링크는 홈 스크립트가 옮겨 준다 |
| `manual/index.html` · `ko/manual/index.html` | 7종 사용 설명서 목록 허브. `yt-downloader`·`numpad`·`currency` 는 대상이 아니다 |
| `manual/<앱>/index.html` · `ko/manual/<앱>/index.html` | 7종 앱의 한·영 사용 설명서. 실제 UI 문구·검증 앱 버전·빠른 시작·설정·문제 해결을 담고 해당 제품·기술 글과 상호 링크한다. `yt-downloader`·`numpad`·`currency` 는 대상이 아니다 |
| `tech-notes/index.html` · `ko/tech-notes/index.html` | 기존 6종(`bt-keyboard`·`bt-ppt`·`bt-mouse`·`wifi-scout`·`ssh-scout`·`lgtv`)과 `receipt`·`namecard`·`idphoto` 의 9종 개발 기술 노트 목록 허브 |
| `tech-notes/<앱>/index.html` · `ko/tech-notes/<앱>/index.html` | 9종 앱의 한·영 기술 노트. 소스 기준 버전과 구조·protocol·핵심 설계 결정·안전 경계·확인된 제약을 기록하고 제품·매뉴얼·현장 노트와 연결한다 |
| `blog/index.html` · `ko/blog/index.html` | 글 목록. **손으로 관리한다** — 이 리포에 생성기는 없다. 열 편쯤 넘어 손이 아프면 그때가 도입 신호다 |
| `blog/_post-template.html` | 글 템플릿. slug·경로·JSON-LD·CTA 규약을 머리주석에 담고 있으며 **글 추가 절차의 정본**이다 |
| `assets/site.css` | 전 페이지 공용. 외부 CDN·폰트·스크립트 없음(자기완결) |
| `sitemap.xml` | 홈 2 + 앱 허브 2 + 제품 28 + 매뉴얼 허브 2 + 매뉴얼 14 + 기술 노트 허브 2 + 기술 노트 18 + 기술 노트 상세 8 + 블로그 허브 2 + 블로그 61 = 139개 URL(2026-09-23 기준). 모든 한·영 쌍에 `xhtml:link` hreflang 3개를 둔다 |
| `robots.txt` | AI 검색 크롤러(`OAI-SearchBot`·`ChatGPT-User`·`PerplexityBot`·`Claude-SearchBot`·`Bingbot`) 및 전체 허용 + sitemap 위치 |
| `llms.txt` | AI 검색·크롤러용 전 앱 색인 요약(`Mobile` 저장소 `make site-geo-sync` 로 재생성, 정본 규약은 `promotion/strategy/ai-search.md`) |
| `3d5c18f183364e0c214f24b0f7625971.txt` | IndexNow 키 파일. 사이트 push 후 `Mobile` 저장소에서 `make site-indexnow` 로 Bing·ChatGPT Search 색인 알림을 보낸다 |
| `404.html` | 루트 절대경로만 쓴다 — 어느 깊이의 주소에서든 서빙되기 때문이다. `noindex` |
| `app-ads.txt` | **AdMob 콘솔이 생성한 줄을 그대로** 넣는다 — 손으로 만들지 않는다 |
| `.nojekyll` | GitHub Pages 의 Jekyll 빌드 우회. 파일이 손대지 않은 채 그대로 서빙되게 한다 |

`app-ads.txt` 는 **도메인 루트에 있어야 한다.** 그래서 이 리포 이름이 `droidactor.github.io` 여야 하고
(User site → 루트 서빙), 이름이 다르면 `/<리포명>/app-ads.txt` 로 밀려 검증이 실패한다.

## 등록하는 URL

| 용도 | URL |
|---|---|
| 개발자 웹사이트 | `https://droidactor.github.io/` |
| 개인정보 처리방침 (영문) | `https://droidactor.github.io/privacy/` |
| 개인정보 처리방침 (국문) | `https://droidactor.github.io/ko/privacy/` |
| 데이터 삭제 안내 | `https://droidactor.github.io/privacy/#data-deletion` (국문 `/ko/privacy/#data-deletion`. 옛 `/#data-deletion`·`/ko/#data-deletion` 은 홈 스크립트가 옮긴다) |
| 앱별 처리방침 | `/privacy/#privacy-<app key>` (국문 `/ko/privacy/#privacy-<app key>`) — `keyboard` · `ppt` · `mouse` · `numpad` · `wifi` · `ssh` · `ytdl` · `lgtv` · `roman` · `currency` · `gas` · `apartment` · `calendar` · `unitconverter` · `unit` · `receipt` · `namecard` · `idphoto` · `hangul` · `morse` · `hannum` · `seoulmetro` · `busanmetro` · `daegumetro` · `gwangjumetro` · `tokyometro` · `gps` · `koreametro` · `alarm` · `pedometer` · `lunar` · `mountain` · `tuner` · `musicalnote` · `bike` · `magnifier` · `trail` · `noise` · `textscanner` · `sheetplayer` · `hud` · `compass` · `clock` · `calc` (`apps.tsv` 등재 앱은 그 key 와 같다. 등재되지 않은 `gas`·`apartment`·`calendar`·`unitconverter` 는 이 표가 정본. 구 앱 `com.app.unitconverter` 는 `#privacy-unitconverter`, 새 앱 `com.droidactor.unit` 은 `#privacy-unit`) |
| app-ads.txt 검증 | `https://droidactor.github.io/app-ads.txt` |

**`#privacy-*` 앵커와 `#data-deletion` 은 이름을 바꾸지도, 앵커를 지우지도 않는다(`/privacy/` 두 페이지).** 스토어 리스팅에 이미 등록된 주소다 —
구 앱 항목이라도 지우려면 그 앱의 Play Console 처리방침 URL 을 **먼저** 총칙으로 옮겨야 하고, 게시 중인
앱이면 그 작업이 앵커 삭제보다 크다(2026-09-15 에 구 앱 4종으로 시도했다가 되돌렸다). Play Console 의
처리방침 URL 은 앱마다 하나다(App content). 국문 주소로 등록한 앱은 `numpad`·`roman`·`unit` 이다.

**옛 주소 `/#privacy-<key>`·`/ko/#privacy-<key>`·`/#data-deletion`**: 2026-12-11 까지의 주소다. 설치된 앱 코드와
일부 스토어 설명문·Mobile 문서가 아직 이 주소를 연다. 홈 `<head>` 의 스크립트가 같은 앵커의 `/privacy/`(`/ko/privacy/`)로
보낸다 — **이 이동 스크립트는 지우지 않는다**. 홈에는 처리방침 본문·앱별 앵커 목록을 두지 않고 푸터의 정본 링크만 둔다.
JS 없는 방문자도 푸터에서 정본을 열 수 있다. 새 앱의 처리방침 항목은 `/privacy/` 두 페이지에만 추가한다.
`play.sh` 의 로컬 등재 검증은 사이트 `privacy/index.html`, 게시본 검증은 `/privacy/` 의 앵커를 본다.
2026-12-18 대전 지하철 승인 후 공개 앱 53개의 공식 Play 처리방침 링크가 새 주소와 일치하는 것을 확인했다
(`numpad`·`roman`·`unit` 의 `/ko/privacy/` 포함, mismatch=0). 홈의 임시 사본(머리·요약·1~6·8절과 남은 4개 앱 본문)은
제거했고, 같은 날 사용자 지시로 안내·앱별 링크 블록도 제거했다. `unitconverter` 는 게시 취소 상태이며 정본의 앵커만 유지한다.
처리방침 전문은 `/privacy/` 두 페이지에서만 고친다(검증: `.review/privacy-split-20261218/`·`.review/privacy-home-remove-20261218/`, 후속: Mobile `todo/privacy-split.md`).

크롤러의 출발점은 **스토어 앱 페이지의 "개발자 웹사이트" 필드**다. 그 칸이 비어 있으면 파일이 정상이어도
검증되지 않는다.

## 검색 노출

사이트가 새로 만들어졌고(2026-07-28) 외부 링크가 없어서 구글이 발견하지 못하는 상태였다. 아래를 갖췄다.

- `robots.txt` · `sitemap.xml`
- 페이지마다 `canonical`, `og:*`, `hreflang`(en / ko / x-default 상호 참조), JSON-LD
  (홈 = `WebSite`+`Organization`+`ItemList`, 제품 = `SoftwareApplication`)
- 홈 2개, 앱 허브 2개, 제품 28개, 매뉴얼 허브 2개와 6종 한·영 매뉴얼 12개, 기술 노트 허브 2개와
  9종 한·영 기술 노트 18개, 주제별 한·영 상세 조사 글 8개. 매뉴얼과 기술 노트는 `TechArticle`, 제품은 `SoftwareApplication`으로
  역할을 분리하고 같은 언어끼리 상호 링크한다.
- `/blog/` · `/ko/blog/` 는 글을 두 곳에서 받는다(2026-09-16).
  - **사이트 전용 기술 글** — 제품 페이지보다 깊은 **기술 설명·정량 실측·원리·재현 가능한 상세 사용법**.
    측정 수치는 환경·방법·시점을 함께 적고, 적용 범위와 제약을 생략하지 않는다. 원고는 `MyApps/Mobile`
    저장소 기준 `../blogs/<app|갈래>/<slug>/site.{en,ko}.md` 다.
  - **`blogger` 저장소의 원고 쌍** — 네이버·Blogger·Medium 으로 나가는 `blogger` 저장소(`F:\Git\kwak\blogger`)의
    `<ko|en>/<갈래>/` 원고를 사본 없이 그대로 `blog/<갈래>/<slug>/` 에 싣는다. `blog/techs/` 14편(2026-09-16)과
    `blog/products/` 의 제품 홍보글 3쌍(2026-09-24 receipt·namecard·idphoto)이 여기서 왔다. ko·en 의 `date`·`slug`·
    `app`·`section`·`banner` 가 같은 쌍만 실을 수 있고(`to_pages.py` 의 `SHARED`), 그 전 제품 글은 날짜·slug 가
    다르거나 `app` 이 없어 싣지 않았다.
- **먼저 발행된 평면 8편(`/blog/<slug>/`)에는 원고가 없다.** HTML 로 직접 쓰던 시절의 글이라, 고칠 일이 생기면 그 글만
  발행본에서 원고를 복원한 뒤 생성기를 쓴다(`blogger` 저장소 `CLAUDE.md` "사이트 페이지 만들기").
- 네이버·Blogger·Medium 의 제품 홍보글은 사이트 글이 없어도 된다. 사이트 전용 기술 글을 그쪽으로 그대로
  옮기지 않는다.
- 이 저장소에는 발행 HTML과 발행 자산만 둔다. 원고가 있는 글은 발행 후 본문 수정도 원고를 먼저 고친 뒤 HTML에
  반영한다. 생성기는 `blogger` 저장소의 `pages.sh`(`to_pages.py`)다.
  채널별 역할은 `MyApps/Mobile/promotion/README.md` §2, 발행 순서는 같은 문서
  §5, 채널별 세부 규약은 `promotion/rules/*.md`가 정본이다. 앱 출시 후 작업 순서는 `MyApps/Mobile` 의
  `/post-release` 스킬이고, 2026-08 계획과 그 뒤 실무가 바꾼 결정은 `docs/todo-promotion.md` §0 이다.

**남은 것은 사람이 해야 한다 — Google Search Console 등록.** 이게 없으면 색인까지 몇 주가 걸린다.

1. <https://search.google.com/search-console> 에서 속성 추가 → **URL 접두어** 로
   `https://droidactor.github.io/` 입력 (도메인 속성은 DNS 를 요구하므로 `github.io` 에서는 불가)
2. 소유권 확인은 **HTML 파일 업로드** 방식이 이 리포에 맞는다. 현재 `googlec8773d84a9d25688.html` 이
   루트에 있다. **이 파일은 지우지 않는다** — 지우면 소유권이 풀리고 색인 요청 권한도 사라진다.
   확인 파일을 다시 발급받으면 옛 파일은 지우지 말고 새 파일을 함께 둔다(둘 다 유효하다).
3. 좌측 **Sitemaps** 에 `sitemap.xml` 제출
4. **URL 검사**에 `https://droidactor.github.io/` 를 넣고 **색인 생성 요청**. 주요 제품 페이지도 같은 방식으로
   한 번씩 요청한다(하루 할당량이 있어 16개를 한 번에 다 넣지는 못한다)

### 네이버 서치어드바이저

Google Search Console 과 **별개 경로**다. 한국어 검색 유입의 상당 부분을 네이버 통합검색이 받으므로
같은 사이트를 여기에도 등록한다. 네이버 블로그 운영과도 별개다 — 이것은 자체 도메인을 네이버 색인에
넣는 작업이다.

1. <https://searchadvisor.naver.com> → **웹마스터 도구** → 사이트 등록에
   `https://droidactor.github.io/` 를 입력한다
2. 소유확인은 **HTML 파일 업로드** 방식을 쓴다(네이버 권장이고 Google 확인 파일과 같은 방식이라
   이 리포에 맞는다). 현재 `naver291cd179e909bd205a8a0bf7179d3588.html` 이 루트에 있다.
   **이 파일은 지우지 않는다** — 지우면 소유권이 풀린다.
   **파일을 push 한 뒤 GitHub Pages 배포가 끝난 것을 확인하고 나서 "소유확인" 을 누른다.**
   배포 전에 누르면 실패한다(Google 사이트맵에서 실제로 겪은 것과 같은 함정이다).
   버튼을 누르면 **자동등록 방지 캡차**가 뜬다 — 사람이 통과해야 하는 단계다
3. 소유확인이 통과하면 **요청 → 사이트맵 제출**에 사이트맵을 넣는다.
   **입력 필드는 경로가 아니라 전체 URL 을 받는다.** `sitemap.xml` 만 넣으면 확인을 눌러도
   오류 메시지 하나 없이 입력칸만 비워지고 목록에는 아무것도 남지 않는다(2026-08-10 실측 —
   "제출됐는데 목록이 늦게 반영되나" 로 오해하기 딱 좋다). placeholder 가 도메인 전체 URL 인 것이
   그 신호다. `https://droidactor.github.io/sitemap.xml` 을 통째로 넣는다
4. **요청 → 웹 페이지 수집**이 Google 의 "색인 생성 요청" 에 해당하는 자리다. 사이트맵과 별개 경로이고
   **한 건씩 넣는다.** 입력 필드는 사이트맵 제출과 같이 **전체 URL 을 받고**, 등록되면 목록에는 경로만
   표시된다(`https://droidactor.github.io/ko/` → `/ko/`). 콘솔은 "요청 횟수는 사이트별로 제한될 수
   있으며, 최근 한 달 이내의 요청 결과만 제공합니다" 라고만 안내하고 한도를 밝히지 않는다.
   **자동화 함정** — 이 입력칸은 Chromium 이 UIA `ValuePattern` 쓰기를 거부하므로 클립보드 붙여넣기가
   유일한 주입 경로이고, `확인` 버튼은 **UIA `Invoke` 로는 Vue 핸들러가 걸리지 않아 물리 클릭이 필요하다.**
   등록 직후 UIA 트리로 목록을 읽으면 갱신 전 상태(`데이터가 없습니다.`)가 잡히므로 **성공 판정을
   트리 읽기로 하지 말고 잠시 뒤 다시 읽는다** (2026-08-11 실측, 셋 다 실제로 겪었다).

가장 강한 유입 경로는 여전히 **Play Store 앱 페이지의 "개발자 웹사이트" 링크**다. 앱이 출시되면
그 칸을 반드시 채운다.

## 남은 일

- [x] **홈 처리방침 사본 정리 (2026-12-18).** 대전 지하철 승인 및 공개 앱 53개의 공식 처리방침 링크 전환을 확인한 뒤
  한·영 홈의 중복 본문과 처리방침 안내·앱별 목록 블록을 제거했다. 푸터의 처리방침 링크와 옛 주소 이동 스크립트는 유지한다.
  전문과 앱별·삭제 안내 앵커는 `/privacy/`·`/ko/privacy/` 에 있고 출시 검증도 이 정본을 본다.
  검증 원본 `.review/privacy-split-20261218/`·`.review/privacy-home-remove-20261218/`.
- [x] **홈 개편 (2026-12-13).** 한·영 홈(`index.html`·`ko/index.html`)을 앱 나열에서 홈 구성으로 바꿨다 — 히어로(문구·신뢰 표시
  3개·`앱 둘러보기`·개발자 페이지로 가는 공식 Play 배지 1개·앱 아이콘 모자이크), 대표 앱 4개(`#featured`: 채보, 알람, 튜너·메트로놈,
  소음 측정기 순. 스크린샷 카드), 분류 8개(`#apps`: PC·TV 리모컨, 카메라·스캐너, 소리·음악, 아웃도어·GPS, 지하철, 생활 도구, 배우기, 네트워크 도구)의
  작은 카드(아이콘·이름·한 줄 설명·`Google Play` 글자 링크·자세히. 패키지명·개인정보 링크는 카드에서 뺐다), 가이드 띠(사용 설명서·기술
  노트·현장 노트). 홈만 헤더 메뉴를 두고 폭을 1080px 로 넓혔다(`body.home`, `assets/site.css` 끝 블록). 당시에는 처리방침 사본·`<head>` 이동
  스크립트·`#privacy-*` 53개·`#data-deletion` 을 맨 아래에 보존했다(`<section id="privacy" class="legal">`). 당시 옛 주소로 등록된
  4개 앱의 JS 없는 검토를 위해 사본의 글자 크기·색도 유지했다. 사본은 위 12-18 작업에서 제거했다.
  JSON-LD `ItemList` 에 빠져 있던 GPS 기록기(1번)를 홈과 허브 4곳에 넣었고, 아이콘 7개를 채워 홈 카드 전부가 PNG 아이콘이다. 두
  홈의 CSS 링크에 `?v=20261213-home` 를 달았다. 한 줄 설명은 기존 홈 카드 문구를 줄인 것이다. 히어로 제목은 처리방침(앱이
  이 사이트에서 공지 JSON 을 받는다)과 어긋나지 않게 "계정도 구독도 없는" 으로 두고, 서버 이야기는 "데이터가 지나가는 자체 서버를
  두지 않는다" 는 옛 단서 그대로 부제에 둔다. 같은 날 블루투스 앱 스크린샷 24장의 PC 이름을 `MY-PC` 로 바꿨다(아래 "고칠 때").
  같은 날 앱 허브(`/apps/`·`/ko/apps/`)도 같은 8개 분류로 묶고(카드 원문은 그대로, 순서와 묶음만), 개수가 틀려 있던 소개 문구를
  개수 없는 문구로 바꿨다.
- [x] **calc(도토리 수식 계산기) 출시 배지 교체·공용 QR·블로그 배너·하우스 광고 카탈로그·한영 홍보글 반영 (2026-12-10).** 로그아웃 Play `200`(한·영, `1.0.0+1`) 및 Console 프로덕션 활성(`1 (1.0.0)`, `최근 게시일: 2026년 12월 10일`, 178개 국가/지역, 검토·미제출 0건) 확인 후 홈 2(`index.html`·`ko/index.html`)·제품 페이지 2(`apps/calc/`·`ko/apps/calc/`)에 한·영 Google Play 배지(`utm_source=site`)·상태 행·제품 푸터 상표 고지를 반영했다. 앱 허브 2(`apps/index.html`·`ko/apps/index.html`)의 `badge soon`을 떼고 기존 800px WebP 샷 2장(`01-editor.webp`·`02-history.webp`, `utm_source=site`)을 연결했다. 매뉴얼·CTA 블로그 글은 없다. 손댄 6개 URL(`/`, `/ko/`, `/apps/`, `/ko/apps/`, `/apps/calc/`, `/ko/apps/calc/`)의 `sitemap.xml`·`sitemap-all.xml` `<lastmod>`는 `2026-12-10` 동일함을 확인했고, `make site-geo-sync`(JSON-LD·`llms.txt`)·`site-geo-check`를 통과했다. 공용 Play QR 사본(`assets/qr/calc/play-store-qr.png`), QR 합성 블로그 배너 한·영(`assets/banner/{,en/}calc-qr.png`, blogger `make_banner.py calc`), 서명된 하우스 광고 카탈로그(`data/house-ads/catalog.json` revision 5 · 46개 앱)를 반영했다(`9b971db`). 이어서 `blogger` 한·영 원고 쌍(`2026-12-10-expression-voice-photo-calculator-app.md`)으로 `/blog/products/expression-voice-photo-calculator-app/`·`/ko/blog/products/expression-voice-photo-calculator-app/`, 목록·사이트맵·RSS·512px 아이콘(`blog/expression-voice-photo-calculator-app/assets/icon.png`), 채널 QR·배너(`site`·`naver_blog`·`blogger`·`medium`) 및 네이버 `half/` 축소본 6장을 반영(`7ec40fd`)해 공개 HTTP 200과 IndexNow 핑(HTTP 200)을 확인했다. [네이버](https://blog.naver.com/kwak52/224511230357)·[Blogger](https://zzunkong.blogspot.com/2026/12/expression-calculator-voice-photo.html) 발행 후 공개본 read-back을 확인해 `blogger/publish-ledger.json`에 기록했다(Medium은 최근 24시간 2편 한도로 2026-12-10 15:49 KST 해제 대기). 데모 영상과 Google Search Console 신규 2 URL 색인 요청은 후속 작업이다.

- [x] **hud(도토리 HUD 속도계) 사이트 등재·공용 QR·배너·하우스 광고 카탈로그·한영 홍보글 반영 (2026-12-10).** 로그아웃 Play `200`(한·영) 및 Console 프로덕션 게시(`최근 게시일: 2026년 12월 10일`, 대기·검토 0건) 확인 후 한·영 제품 페이지(`/apps/hud/`·`/ko/apps/hud/`, 800px WebP 4장·JSON-LD·`og:image`·Google Play 배지 `utm_source=site`·상표 고지·1.0.0 하우스 광고 전용 안내), 홈·앱 허브 카드(카드 샷 2장 `01-cluster.webp`·`02-hud-mirror.webp`·`ItemList` 45번·`numberOfItems` 45), `#privacy-hud` 제품 링크, 86개 역방향 링크, 아이콘(`assets/icons/hud.png`), 800px WebP 14장(`assets/shots/hud/{en-US,ko-KR}/`), 공용 Play QR 사본(`assets/qr/hud/play-store-qr.png`), 서명된 하우스 광고 카탈로그(`data/house-ads/catalog.json` revision 3 · 43개 앱)를 반영했다. 이어서 QR 합성 블로그 배너 한·영(`assets/banner/{,en/}hud-qr.png`, blogger `make_banner.py hud`)과 `blogger` 한·영 원고 쌍(`2026-12-10-gps-speedometer-hud-app.md`)으로 `/blog/products/gps-speedometer-hud-app/`·`/ko/blog/products/gps-speedometer-hud-app/`, 목록·사이트맵·512px 아이콘(`blog/gps-speedometer-hud-app/assets/icon.png`), 채널 QR·배너(`site`·`naver_blog`·`blogger`·`medium`) 및 네이버 `half/` 축소본 5장을 반영(`6016c25`)해 공개 HTTP 200을 확인했다. [네이버](https://blog.naver.com/kwak52/224510953042)·[Blogger](https://zzunkong.blogspot.com/2026/12/gps-speedometer-hud-app-for-android.html) 발행 후 공개본 read-back을 확인해 `blogger/publish-ledger.json`에 기록했다(Medium은 최근 24시간 2편 한도로 2026-12-10 15:49 KST 해제 대기). Google Search Console 색인 요청은 신규 4 URL(`/apps/hud/` 12:05 KST, `/ko/apps/hud/`·`/blog/products/gps-speedometer-hud-app/`·`/ko/blog/products/gps-speedometer-hud-app/` 12:06 KST) 모두 `색인 생성 요청됨`(우선순위 크롤링 대기열 추가 `QUEUED`)을 확인했으며 기존 URL과 위 4 URL은 재요청하지 않는다.

- [x] **macropad(도토리 블루투스 매크로 패드) 출시 배지 교체·공용 QR·배너·한영 홍보글 반영 (2026-12-09).** 로그아웃 Play `200`(한·영, `1.0.1`) 및 Console 프로덕션 활성(`2 (1.0.1)`, 178개 국가/지역, 정책 상태 `발견된 문제 없음`) 확인 후 홈 2(`index.html`·`ko/index.html`)·제품 페이지 2(`apps/macropad/`·`ko/apps/macropad/`)에 한·영 Google Play 배지(`utm_source=site`)와 제품 푸터 상표 고지를 반영했다. 앱 허브 2(`apps/index.html`·`ko/apps/index.html`)의 `badge soon`을 떼고 기존 800px WebP 샷 2장(`01-edit.webp`·`04-set-grid.webp`, `utm_source=site`)을 연결했다. 매뉴얼·CTA 블로그 글은 없다. 손댄 6개 URL(`/`, `/ko/`, `/apps/`, `/ko/apps/`, `/apps/macropad/`, `/ko/apps/macropad/`)의 `sitemap.xml`·`sitemap-all.xml` `<lastmod>`를 `2026-12-09`로 갱신했다. 공용 Play QR 사본(`assets/qr/macropad/play-store-qr.png`)과 QR 합성 블로그 배너 한·영(`assets/banner/{,en/}macropad-qr.png`, blogger `make_banner.py macropad`)을 추가했다(서명된 하우스 광고 카탈로그 `data/house-ads/catalog.json` revision 2 에는 `macropad`가 이미 포함됨). 이어서 `blogger` 한·영 원고 쌍(`2026-12-09-bluetooth-macro-pad-app.md`)으로 `/blog/products/bluetooth-macro-pad-app/`·`/ko/blog/products/bluetooth-macro-pad-app/`과 목록·사이트맵·512px 아이콘(`blog/bluetooth-macro-pad-app/assets/icon.png`), 채널 QR·배너(`site`·`naver_blog`·`blogger`·`medium`) 및 네이버 `half/` 축소본 4장을 반영(`9c7b572`)해 공개 HTTP 200을 확인했다. [네이버](https://blog.naver.com/kwak52/224509975942)·[Blogger](https://zzunkong.blogspot.com/2026/12/bluetooth-macro-pad-app-for-pc-shortcuts.html)·[Medium](https://medium.com/@droidactor/bluetooth-macro-pad-app-for-pc-shortcuts-2017d8315285) 발행 후 공개본 read-back을 확인해 `blogger/publish-ledger.json`에 기록했다. Google Search Console 색인 요청은 `/ko/blog/products/bluetooth-macro-pad-app/` `색인 생성 요청됨`(15:52 KST `QUEUED`) 확인, `/blog/products/bluetooth-macro-pad-app/`은 요청 클릭 후 결과 문구 감지 창(600자) 절단으로 `TIMEOUT`(접수 여부 미확정 · 중복 요청 방지 규약에 따라 재요청 보류). 네이버 서치어드바이저는 로그인 계정(`kw****`)의 사이트 목록이 비어 있어 수집 요청 보류.

- [x] **sheetplayer(도토리 악보 스캐너) 사이트 등재·출시 배지·공용 QR·하우스 광고 카탈로그 반영 (2026-12-08).** 로그아웃 Play `200`(한·영) 및 Console 프로덕션 활성(`1 (1.0.0)`, 178개 국가/지역) 확인 후 한·영 제품 페이지(`/apps/sheetplayer/`·`/ko/apps/sheetplayer/`, 800px WebP 4장·JSON-LD·`og:image`·상표 고지·1.0.0 하우스 광고 전용 안내), 홈·앱 허브 카드(카드 샷 2장·`ItemList` 44번·`numberOfItems` 44), `#privacy-sheetplayer` 제품 링크, 86개 역방향 링크, `sitemap.xml`·`sitemap-all.xml`(신규 2 URL·손댄 URL `lastmod` 2026-12-08), 아이콘(`assets/icons/sheetplayer.png`), 800px WebP 10장(`assets/shots/sheetplayer/`), 공용 Play QR 사본(`assets/qr/sheetplayer/play-store-qr.png`), 서명된 하우스 광고 카탈로그(`data/house-ads/catalog.json` revision 2 · 아이콘)를 반영했다.

- [x] **bike·magnifier·daejeonmetro 출시 배지 교체 (2026-12-02).** 비로그인 공개 Play 한·영 URL이 모두 HTTP 200임을 확인했습니다. 한국 자전거길·돋보기의 한·영 홈·제품 페이지와 대전 지하철의 한국어 홈·한·영 제품 페이지에 Google Play 배지를 반영했습니다(대전 영문 홈은 기존 배지 유지). 자전거길·돋보기 제품의 미출시 설명·JSON-LD를 정리하고 상표 고지를 추가했으며, 한·영 앱 허브의 출시 준비 표식을 제거하고 기존 화면 두 장씩을 연결했습니다. 대상 3종의 매뉴얼·CTA 블로그 글과 대전 지하철 캡처는 없습니다. 변경한 10개 URL의 사이트맵 날짜를 갱신하고 두 사이트맵 사본을 맞췄습니다. macropad·yt-downloader는 한·영 공개 Play가 404라 출시 예정 표시를 유지합니다.

- [x] **textscanner(도토리 텍스트 스캐너) 출시 배지 교체·QR·배너 반영 (2026-11-27).** 로그아웃 Play `200`(한·영) 및 Console 프로덕션 활성(`1 (1.0.0)`, `Google Play에 제공됨`, 178개 국가/지역) 확인 후 홈 2·제품 페이지 2에 한·영 Google Play 배지를 넣고, 제품 페이지의 `Coming soon`/`출시 준비 중` 문구(설명·og·JSON-LD·본문·`Status`/`상태` 행)를 정리하고 상표 고지를 더했다. 앱 허브 2의 `badge soon`을 떼고 카드 샷 2장(`en-01-pick`·`en-02-edit` / `ko-01-pick`·`ko-02-edit`)을 연결했다. 매뉴얼·CTA 블로그 글은 없다. 공용 Play QR 사본(`assets/qr/textscanner/play-store-qr.png`)과 QR 합성 블로그 배너 한·영(`assets/banner/{,en/}textscanner-qr.png`, blogger `make_banner.py textscanner`)을 준비했다. 손댄 6개 URL(`/`, `/ko/`, `/apps/`, `/ko/apps/`, `/apps/textscanner/`, `/ko/apps/textscanner/`)의 `sitemap.xml`·`sitemap-all.xml` `<lastmod>` 는 이미 `2026-11-27` 이라 그대로 두었다. 이어서 `blogger` 한·영 원고 쌍(`2026-11-27-copy-text-from-image-app.md`)으로 `/blog/products/copy-text-from-image-app/`·`/ko/blog/products/copy-text-from-image-app/`과 목록·사이트맵·아이콘(`blog/copy-text-from-image-app/assets/icon.png`) 및 네이버용 `assets/shots/textscanner/ko-KR/half/` 5장을 반영했다.

- [x] **trail(도토리 한국 둘레길) 출시 배지 교체·QR·배너·한영 홍보글 반영 (2026-11-27).** 로그아웃 Play `200`(기본·한·영) 및 Console 프로덕션 활성(`1 (1.0.0)`, 178개 국가/지역) 확인 후 홈 2·제품 페이지 2에 한·영 Google Play 배지와 제품 상표 고지·`og:image`를 넣고(`Coming soon`/`출시 준비 중` 문구 정리), 앱 허브 2의 `badge soon`을 떼고 카드 샷 2장(`en-01-trails`·`en-02-map` / `ko-01-trails`·`ko-02-map`)을 연결했다. 매뉴얼·CTA 블로그 글은 없다. 공용 Play QR 사본(`assets/qr/trail/play-store-qr.png`)과 QR 합성 블로그 배너 한·영(`assets/banner/{,en/}trail-qr.png`)을 준비했고, 손댄 6개 URL(`/`, `/ko/`, `/apps/`, `/ko/apps/`, `/apps/trail/`, `/ko/apps/trail/`)의 `sitemap.xml`·`sitemap-all.xml` `<lastmod>`를 `2026-11-27`로 갱신했다. 이어서 `blogger` 한·영 원고 쌍(`2026-11-27-korea-dullegil-trails-app.md`)으로 `/blog/products/korea-dullegil-trails-app/`·`/ko/blog/products/korea-dullegil-trails-app/`과 목록·사이트맵·아이콘(`blog/korea-dullegil-trails-app/assets/icon.png`) 및 네이버용 `assets/shots/trail/ko-KR/half/` 4장을 반영(`e12bc5e`)해 공개 HTTP 200을 확인했다. [네이버](https://blog.naver.com/kwak52/224494621800)·[Blogger](https://zzunkong.blogspot.com/2026/11/korea-dullegil-forest-trails-gpx-app.html) 발행 후 공개 본문·이미지·Play 링크·태그/라벨·피드를 확인해 `blogger/publish-ledger.json`에 기록했다(Medium은 24시간 한도 2026-11-27 17:27 KST 해제 대기). Google Search Console 색인 요청은 `/blog/products/korea-dullegil-trails-app/`이 14:50 KST `색인 생성 요청됨`(대기열 추가), `/ko/blog/products/korea-dullegil-trails-app/`은 14:50 KST `할당량 초과`로 거절돼 2026-11-28 09:00 KST 이후 한국어 1건만 재요청한다(영문 및 기존 URL은 재요청 금지).

- [x] **noise(도토리 소음 측정기) 출시 배지 교체·QR·배너·한영 홍보글 반영 (2026-11-27).** 로그아웃 Play `200`(기본·한·영) 및 Console 프로덕션 활성(`1 (1.0.0)`, 178개 국가/지역) 확인 후 홈 2·제품 페이지 2에 한·영 Google Play 배지와 제품 상표 고지를 넣고(`Coming soon`/`출시 준비 중` 문구 정리), 앱 허브 2의 `badge soon`을 떼고 카드 샷 2장(`en-01-measure`·`en-02-spectrum` / `ko-01-measure`·`ko-02-spectrum`)을 연결했다. 매뉴얼·CTA 블로그 글은 없다. 공용 Play QR 사본(`assets/qr/noise/play-store-qr.png`)과 QR 합성 블로그 배너 한·영(`assets/banner/{,en/}noise-qr.png`)을 준비했고, 손댄 6개 URL(`/`, `/ko/`, `/apps/`, `/ko/apps/`, `/apps/noise/`, `/ko/apps/noise/`)의 `sitemap.xml`·`sitemap-all.xml` `<lastmod>`를 `2026-11-27`로 갱신했다. 이어서 `blogger` 한·영 원고 쌍(`2026-11-27-sound-meter-spectrum-app.md`)으로 `/blog/products/sound-meter-spectrum-app/`·`/ko/blog/products/sound-meter-spectrum-app/`과 목록·사이트맵·아이콘(`blog/sound-meter-spectrum-app/assets/icon.png`) 및 네이버용 `assets/shots/noise/ko-KR/half/` 5장을 반영했다.

- [x] **tuner(도토리 튜너·메트로놈) 출시 배지 교체 (2026-11-25).** 10:42 로그아웃 Play `200`(한영) 확인 후 홈·제품 한영 Play 배지,
      제품 페이지 상표 고지, 앱 허브의 `badge soon` 떼기와 카드 샷 2장(`01-guitar-tuned`·`04-metronome`)을 넣었다. 제품 페이지에
      `Screens`/`화면` 절(01~04 4장, 05 설정 화면은 4장 기준이라 뺐다)·JSON-LD `screenshot`·`og:image`(앱 아이콘, `twitter:card`
      `summary`)를 더했다. 축소본은 `_media/screenshot/tuner/{en-US,ko-KR}/` 에서 뽑은 800px WebP 8장(`assets/shots/tuner/`)이다. 사양표가
      없어 `Status`/`상태` 행은 해당 없고 매뉴얼·기술 노트·블로그 CTA 도 없다(`grep -rl 'apps/tuner/' blog/ ko/blog/` 는 목록 페이지
      둘만 잡는다). 공용 Play QR 사본은 `assets/qr/tuner/`. 손댄 페이지의 sitemap `lastmod` 는 이미 같은 날이라 그대로다.

- [x] **vault(도토리 파일 금고) 한영 홍보글·출시 배지 준비 (2026-11-17).** 공개 Play `200`을 확인하고 제품 페이지 한영·한국어 홈의 Play 배지와 제품 상표 고지를 반영했습니다(영어 홈 배지는 이미 반영됨). 한영 앱 허브의 `badge soon`을 제거하고 금고 목록·PDF 화면 2장을 연결했습니다. blogger 원고 쌍에서 `/blog/products/photo-document-file-vault/`·`/ko/blog/products/photo-document-file-vault/`를 생성하고 글 목록·사이트맵을 갱신했습니다. 블로그 앱 아이콘은 `blog/photo-document-file-vault/assets/icon.png`이며 한영 원고·태그·발행 결과는 blogger와 Mobile `apps/vault/play/README.md`가 정본입니다. 로컬 자산·QR 배너·YouTube 링크·canonical·hreflang 검증을 마쳤습니다.

- [x] **light(도토리 손전등 카메라) 출시 배지 교체 (2026-11-16).** 로그아웃 Play `200`(한영)·Console 프로덕션 활성 확인 후
      홈·제품 한영 Play 배지, 제품 페이지 상표 고지, 앱 허브의 `badge soon` 떼기와 카드 샷 2장(`assets/shots/light/{en-US,ko-KR}/`
      의 02 홈·01 촬영 화면 800px WebP), 공용 Play QR 사본 `assets/qr/light/`, 홍보글 서두용 QR 합성 배너 한영
      (`assets/banner/{,en/}light-qr.png`, blogger `make_banner.py light`). 매뉴얼·CTA 블로그 글은 없다. 손댄 허브 2곳의 sitemap
      `lastmod` 갱신(제품·홈은 이미 같은 날). 같은 날 한영 제품 홍보글 `/blog/products/flashlight-camera-app/`·
      `/ko/blog/products/flashlight-camera-app/` 을 blogger 원고 쌍으로 게재했다(목록·sitemap 포함, 앱 아이콘은
      `blog/flashlight-camera-app/assets/icon.png`). 네이버·Blogger·Medium 발행과 새 URL 색인 요청 결과의 정본은 Mobile light
      worktree 의 `apps/light/play/release-checklist.md` 다. 같은 날 촬영 화면 샷 `01-camera.webp`(한영)와 `ko-KR/half/01-camera.webp`
      를 사용자 촬영 스크린샷의 미리보기를 넣은 판으로 교체했다(사용자 요청). 파일명이 같아 글·허브·네이버·Blogger 가 그대로 새 그림을
      쓴다. 표시 전용 변경이라 `<lastmod>` 는 올리지 않았다.

- [x] **알람 출시 후 홍보 자료 게시 (2026-11-04).** 공개 Play·Console 프로덕션 활성 확인 후 한영 홈·제품 배지, 제품 상태·스크린샷, 허브, 공용 QR·배너와 한영 제품 글 `alarm-snooze-schedule`·목록·사이트맵을 게시했습니다 (`446d341`). 공개 글·이미지 HTTP 200과 PC/모바일 검수 통과. [네이버](https://blog.naver.com/kwak52/224465027786)·[Blogger](https://zzunkong.blogspot.com/2026/11/preview-each-alarms-snooze-schedule.html) 발행 후 공개 본문·이미지·설치 링크·RSS를 확인했습니다. 새 사이트 홍보글 en 19:14·ko 19:17 KST에 Google `색인 생성 요청됨`을 확인했으며, 다시 요청하지 않습니다. 기존 홈·제품·허브와 사이트맵은 재제출하지 않았습니다. [한국어 영상](https://www.youtube.com/watch?v=EFr9peSIQIc)·[영어 영상](https://www.youtube.com/watch?v=SN-RjUjITCA)을 공개했고, 한영 홍보글과 네이버/Blogger에 같은 언어 영상 링크·장면 요약을 추가했습니다. Play 동영상 변경 2건은 검토 전송 완료, Medium은 최근 24시간 한도로 기존 초안에서 대기합니다. 전체 상태와 남은 작업은 Mobile alarm worktree의 `apps/alarm/play/README.md`가 정본입니다.

- [x] **GPS 출시 후 홍보 자료 게시 (2026-11-04).** 공개 Play `200`, 프로덕션 1.0.0+2·100%를 확인했습니다. 홈·제품 한영 공식 Play 배지와 앱 허브, 현재 검수 화면, 공용 QR·배너·한영 제품 홍보글(`save-places-record-routes`)을 `12189dd`로 배포했습니다. 공개 글 URL·QR 응답을 확인했고 네이버·Blogger·Medium 발행도 확인했습니다. 원고 정본은 `blogger` 저장소의 2026-11-04 한영 제품 글입니다.
- [x] **GPS 최신 소스 화면 재촬영 (2026-11-04).** source HEAD `ff609b46`·GPS 소스 `a504f233`에서 release APK를 재빌드(157개 작업 모두 실행)하고 설치본 SHA-256 일치를 확인했습니다. 공공장소 합성 기록으로 한영 5장씩 다시 촬영해 `assets/shots/gps/`의 원본 10장과 네이버 half 3장을 교체했습니다. 빌드·촬영 출처는 Mobile의 `apps/gps/play/README.md`를 따릅니다.
- [x] **GPS 새 홍보글 Google 색인 요청 2건 (2026-11-04).** `/blog/products/save-places-record-routes/`, `/ko/blog/products/save-places-record-routes/` 각각 URL 검사 후 `색인 생성 요청됨`·우선순위 크롤링 대기열 추가 문구를 확인했습니다. 기존 제품 URL은 재요청하지 않았으며 크롤·색인 완료는 아직 확인하지 않았습니다.
- [ ] **GPS 새 홍보글 네이버 수집 요청.** 현재 로그인 계정의 사이트 목록이 비어 있어 요청하지 못했습니다. 기존 소유확인 파일을 유지하고 등록 계정을 확인한 뒤 새 글 두 URL만 요청합니다.

- [x] **도쿄 지하철(`tokyometro`) 출시 후 홍보 (2026-11-04).** 공개 Play `200`, 프로덕션5를 확인하고 홈·제품 한/영 배지와 허브 출시 상태·화면을 갱신했다. 현재 운임 조회·도쿄메트로/도에이 좌표 기반 가까운 역·신주쿠 기본역 및 기기 내 최근 기록/즐겨찾기에 맞춰 제품 설명·처리방침을 보완했다. QR·배너·현재 한/영 스크린샷·제품 홍보글 쌍(`tokyo-subway-map-app`)은 `db5d415`로 배포했고 공개 URL을 확인했다. 원고는 `blogger` 저장소의 2026-11-04 한/영 제품 글이 정본이며 네이버·Blogger·Medium도 발행했다.
- [x] **도쿄 지하철 새 홍보글 Google 색인 요청 2건 (2026-11-04 11:08 KST).** `/ko/blog/products/tokyo-subway-map-app/`, `/blog/products/tokyo-subway-map-app/` 각 URL을 검사한 뒤 `색인 생성 요청됨`·우선순위 크롤링 대기열 추가 대화상자를 확인했다. 기존 제품 URL은 재요청하지 않았다. 보고서 최종 업데이트는 2026-10-23(색인116·미색인25)이므로 이번 요청 결과를 반영하지 않는다. 크롤·색인 완료는 아직 확인하지 않았다.

- [x] **seoulmetro 출시 후 홍보 자료 게시 (2026-10-31).** 한·영 제품 홍보글 `/blog/products/seoul-subway-map-app/`·
      `/ko/blog/products/seoul-subway-map-app/`, 블로그 배너 `assets/banner/{,en/}seoulmetro.webp`, 1.0.0+6 화면으로 다시 찍은
      `assets/shots/seoulmetro/{ko-KR,en-US}/`(ko 05 는 한국어 화면에 한글 카드가 없어 시간표), 앱 허브 카드 샷 2장을 넣었다.
      제품 페이지 한·영은 실제 앱에 맞게 고쳤다 — 화면 12개 언어, 역명 언어 선택(한국어·영어·내 언어), 첫차·막차와
      다음 열차·경로 막차, 자료 없는 환승 10분 가산, 검색 결과의 '보기' 버튼 제거. 홈 2곳의 배지는 앞선 `89022ef` 에서 끝났다.
      새 URL 2개는 22:44 KST 에 색인 요청(대기열 추가 확인)했다. 같은 날 공개 v6 에 공식 요금 조회가 들어간 것을 확인해
      "요금은 제공하지 않는다" 문장을 제품 페이지·홍보글에서 뺐다(기능 보완 중이라 요금은 소개하지 않는다).
      **남은 것**: 제품 페이지 `Screens`/`화면` 절과 JSON-LD `screenshot`.
- [x] **hannum 한·영 제품 홍보글 배포·색인 요청 (2026-10-30).** `8377b56`으로
      `/blog/products/learn-korean-numbers/`·`/ko/blog/products/learn-korean-numbers/`와 배너·네이버용 축소본을 게시했다.
      공개 HTTP200 확인 후 Google Search Console에서 두 신규 URL만 각각1회 요청했고,
      영문23:07:25·국문23:08:12 KST에 ‘색인 생성 요청됨’·‘우선순위 크롤링 대기열’ 수락을 확인했다.
      기존 제품·홈·목록 URL과 사이트맵은 재요청하지 않았다. 같은 홍보글 정본에 한·영 YouTube 영상 링크를 추가했다.

- [x] Google Search Console 등록 + 소유권 확인 (2026-08-02, URL 접두어 속성 + HTML 파일 방식)
- [x] **sitemap 재제출 (2026-08-06).** 최초 제출분(2026-08-02)이 `가져올 수 없음` 으로 굳어 있었다 —
      발견된 페이지 0, "마지막으로 읽은 날짜" 비어 있음. `sitemap.xml` 커밋(`efee63e`)과 제출이 같은
      날이라 GitHub Pages 배포 전에 크롤이 시도돼 실패했고, 그 뒤 재시도가 성공한 기록이 없었다.
      파일 자체는 정상이었다(2026-08-06 실측 `HTTP 200` · `application/xml` · 22 URL). 같은 URL 을
      다시 제출해 "사이트맵이 제출됨" 을 받았다. **기존 행은 지우지 않았다** — 같은 URL 재제출이면
      항목이 갱신되고, 이력이 남아야 재크롤 성공 시점을 비교할 수 있다.
      (이 항목이 적은 "배포 전 크롤" 원인 진단은 2026-08-08 에 반증됐다 — 바로 아래 항목.)
- [x] **`가져올 수 없음` 원인 규명 (2026-08-08).** 서버·파일 결함이 아니라 **크롤 미도달**이다.
      URL 검사의 실시간 테스트에서 Googlebot 이 `sitemap.xml` 을 그 자리에서 가져왔는데
      (11:34, "페이지 색인을 생성할 수 있음"), 예약 크롤 쪽은 "최근 크롤링: 해당사항 없음",
      "감지된 참조 사이트맵이 없습니다" 였다 — **가져오려다 실패한 것이 아니라 가지러 온 적이 없다.**
      사이트맵 유형이 계속 `알 수 없음` 인 것도 같은 뜻이다(한 번이라도 파싱했다면 `사이트맵` 으로 바뀐다).
      페이지 색인 생성 보고서도 색인됨 `1` · 색인 안 됨 `0` — 22개 URL 중 루트 하나만 알려져 있었다.
      서버는 실측 정상(`HTTP 200` · `application/xml` · BOM 없음 · 유효 XML · 22 URL · `robots.txt` 200 ·
      http→https 301 · A/AAAA 정상). `droidactor@gmail.com` 과 `hugemail2me@gmail.com` 두 계정에서
      같은 속성·같은 상태였으므로 계정 문제도 아니다. 배경은 등록 6일차 신규 `github.io` 서브도메인이라
      크롤 예산이 0 에서 시작한다는 것 — `github.io` 는 Public Suffix List 등재라 도메인 신뢰도를
      상속받지 못한다. **그래서 재제출을 반복해도 상태는 바뀌지 않는다. 크롤을 부르는 것이 유일한 수단이다.**
- [x] **색인 생성 요청 10건 (2026-08-08).** URL 검사에 하나씩 넣어 요청했고 전부
      "URL이 우선순위 크롤링 대기열에 추가되었습니다" 를 받았다:
      `/ko/` `/blog/` `/ko/blog/` `/bt-keyboard/` `/bt-mouse/` `/lgtv/` `/bt-ppt/` `/wifi-scout/`
      `/ssh-scout/` `/yt-downloader/`. 루트 `/` 는 이미 색인돼 있어 제외했다.
      **효과 확인 (2026-08-10 실측): 이 전략은 작동한다.** 알려진 URL 이 `1` → `9` 로 늘었다.
      요청한 10건 중 8건에 실제로 크롤이 왔다(전부 8-08 크롤) — 색인됨 `6`
      (`/` `/bt-keyboard/` `/bt-mouse/` `/lgtv/` `/wifi-scout/` `/ssh-scout/`), 크롤됐지만 색인 대기 `3`
      (`/ko/` `/blog/` `/ko/blog/`, 사유 "크롤링됨 - 현재 색인이 생성되지 않음" · 유효성 검사 "시작되지 않음").
      아직 크롤이 닿지 않은 요청분은 `/bt-ppt/` `/yt-downloader/` 둘이다.
      색인 대기 3건이 하필 한국어 홈과 블로그 허브인 것은 우연이 아니다 — 허브 2개는 발췌 목록뿐이라
      본문이 제품 페이지의 1/3 이고(9.4KB · 10.2KB 대 28~30KB) 링크 대상인 블로그 글 16편이 아직
      한 편도 크롤되지 않아 목록으로서 실체가 없다. `/blog/` 는 홈에서 들어오는 내부 링크도 1회뿐이다
      (제품 페이지는 각 3회). **이 3건은 결함이 아니라 판정 대기이므로 손대지 않고 기다린다.**
- [x] **색인 생성 요청 10건 (2026-08-10).** 블로그 글 5종을 **en/ko 짝으로** 넣었다. 전부
      "URL이 우선순위 크롤링 대기열에 추가되었습니다" 를 받았고 할당량 경고는 없었다:
      `type-korean-over-bluetooth-hid` · `use-android-phone-as-powerpoint-remote` ·
      `use-android-phone-as-bluetooth-mouse` · `find-devices-on-wifi-from-android` ·
      `find-and-connect-to-ssh-hosts-from-android` (각각 `/blog/<slug>/` 와 `/ko/blog/<slug>/`).
      **짝으로 넣은 이유** — 양쪽 허브가 동시에 실체를 갖고 hreflang 쌍이 한 번에 확정된다.
      한쪽 언어만 몰아넣으면 반대쪽 허브는 다음 차례까지 계속 빈 목록으로 남는다.
- [x] **색인 생성 요청 2건 추가 + 일일 할당량 실측 (2026-08-10 오후).**
      `control-lg-webos-tv-over-wifi` 의 en/ko 짝을 넣어 둘 다 "우선순위 크롤링 대기열에 추가" 를
      받았다. 이어서 넣은 `/blog/find-ls-plc-ip-address/` 에서 **"일일 할당량을 초과하여 이 요청을
      처리할 수 없습니다. 내일 다시 제출해 주세요."** 가 떴다.
      **그래서 이 계정·이 사이트의 하루 할당량은 12건이다**(오전 10 + 오후 2 통과, 13번째 거부).
      위 항목들이 "10건 안팎" 으로 적어 온 값이 실측으로 좁혀진 것이다. 다만 Google 이 공개한
      수치가 아니므로 12를 보장값으로 쓰지 않는다 — 거부 메시지가 나오면 그날은 멈춘다.
      같은 시점 보고서는 색인됨 `6` · 색인 안 됨 `3` 으로 오전과 같았다. 당일 요청분이 아직
      반영되지 않은 것은 정상이다.
- [x] **색인 생성 요청 1건 + 할당량 리셋 시점 실측 (2026-08-11 05:37).**
      `/blog/find-ls-plc-ip-address/` 가 "우선순위 크롤링 대기열에 추가" 를 받았고, 바로 이어 넣은
      그 한국어 짝 `/ko/blog/find-ls-plc-ip-address/` 에서 8-10 과 같은 **"일일 할당량을 초과하여 이
      요청을 처리할 수 없습니다"** 가 떴다. UIA 트리에서 그 창을 직접 확인했으므로 오탐이 아니다.
      **그래서 할당량은 KST 자정에 리셋되지 않는다** — 날짜가 바뀐 뒤인데 잔여가 1건뿐이었다.
      같은 날 **09:11 에 재개하니 10건이 연속으로 통과했다**(거부 없음). 즉 경계는
      **UTC 자정 = KST 09:00** 이고, **색인 요청 작업은 09:00 이후에 시작한다**가 실행 규칙이다.
      **상한과 회복 방식은 여전히 미확정이고 단순 일일 카운터도 아니다** — 8-10 15:07 에 13번째가
      거부됐는데(⇒ 상한 12) 05:37 에 한 건이 통과했다(⇒ 13번째 통과). 그 사이 14시간 반 동안 한
      건분이 회복된 것처럼 보이나 관측 세 점으로 단정하지 않는다. **12 도 13 도 보장값으로 쓰지 않고
      거부 메시지가 나오면 그날은 멈춘다.** 09:00 이후에도 10건까지만 확인됐다.
      같은 시점 보고서는 색인됨 `6` · 색인 안 됨 `3` 으로 8-10 과 같았는데, 이번에 그 이유를 찾았다 —
      보고서 상단에 **`최종 업데이트: 26. 8. 7.`** 이 붙어 있다. 데이터가 나흘 지연돼 있으니 8-08
      이후의 크롤은 아직 이 화면에 나올 수 없다. **다음부터 수치보다 이 날짜를 먼저 읽는다.**
- [x] **sitemap 34 URL 전부 색인 요청 완료 (2026-08-11 09:26).** 09:11~09:26 에 남은 10건을 넣어
      전부 "우선순위 크롤링 대기열에 추가" 를 받았다 — 블로그 3개(`find-ls-plc-ip-address` 의 한국어
      짝과 `identify-industrial-devices-by-port` 의 en/ko 짝)로 블로그 8종 16 URL 을 끝내고, 한국어
      제품 7개(`/ko/bt-keyboard/` `/ko/bt-ppt/` `/ko/bt-mouse/` `/ko/wifi-scout/` `/ko/ssh-scout/`
      `/ko/yt-downloader/` `/ko/lgtv/`)를 이어 넣었다.
      요청 이력을 합치면 sitemap 과 정확히 맞는다 — **이미 색인된 루트 1 + 8-08 의 10 + 8-10 의 12 +
      8-11 의 11 = 34.**
      `/bt-ppt/` `/yt-downloader/` 는 크롤이 아직 닿지 않았지만 8-08 에 이미 요청했으므로 다시 넣지
      않았다(대화상자가 명시한다 — "페이지를 여러 번 제출해도 대기열 위치나 우선순위가 변경되지
      않습니다"). **단 할당량으로 거부된 요청은 이 규칙의 대상이 아니다** — 대기열에 들어가지 못했으니
      다시 넣는 것이 맞고, 8-11 05:37 에 거부된 한국어 짝을 그렇게 처리했다.
      자동화에서 2건이 한 번 실패했다. 원인은 타이밍이 아니라 **"요청 버튼이 보이면 누른다" 는 판정이
      어느 URL 의 화면인지 묻지 않는다**는 구조였다 — 앞 단계가 실패해 화면이 앞 URL 에 머물면 그것을
      재요청한다. 화면의 URL 을 먼저 확인하도록 고쳐 10건을 연속 통과시켰다(URL 당 22~25초).
      절차와 스크립트 정본은 `MyApps/Mobile/admob/todo-google-search.md` §4 다.
      (숫자의 이력 — 처음의 "남은 11개" 는 sitemap 이 22 URL 이던 시점 기준이다. 8-08 에 블로그
      6종이 추가돼 34 URL 이 되면서 "남은 13개" 가 됐고, 8-10 오후 2건으로 11개, 8-11 05:37 의 1건으로
      10개, 그리고 09:26 에 0 이 됐다. **중간의 11 은 맨 처음의 11 과 기준이 다르다 — 우연히 같은
      숫자였다.** 34개 중 Google 이 아는 것은 아직 9개다 — 2026-08-11 재확인, 단 보고서 기준일 8-07.)
- [ ] **경로 개편 전 요청한 34 URL 의 크롤·색인 도달 관찰.** 이 항목은 2026-08-14 경로 개편 전
      색인 이력을 추적하는 기록이다. 당시 기준으로는 넣을 것이 없었으므로 남은 일은 기다림이었다.
      크롤이 닿지 않은 URL 이 있어도 **재요청하지 않는다**(대기열 우선순위가 바뀌지 않는다).
      볼 순서는 `todo-google-search.md` §5-2 — **보고서 최종 업데이트 날짜를 먼저 읽고**, 그것이
      움직였을 때만 수치를 본다.
- [ ] sitemap 상태가 `성공` · 발견된 페이지 `34` 로 바뀌는지 확인. 위 색인 요청으로 사이트 크롤이
      살아나면 사이트맵 페치도 따라온다. **사이트맵 행을 지우고 다시 제출하지 않는다** — 이력만 잃고
      크롤 우선순위는 그대로다.
      **2026-08-10 에 이 규칙을 어기고 삭제 후 재제출을 실행했다** — 에이전트가 이 항목과 위 8-08
      진단을 읽지 않은 채 "고착된 실패 레코드를 비우는 유일한 경로" 라고 잘못 권고했고 그대로 실행됐다.
      결과는 이 항목이 예측한 그대로다: "마지막으로 읽은 날짜" 만 `26. 8. 6.` → `26. 8. 10.` 으로
      바뀌었을 뿐 상태 `사이트맵을 읽을 수 없음` · 유형 `알 수 없음` · 발견된 페이지 `0` 은 그대로였다.
      8-06 이력만 잃었다. **재제출·삭제재제출은 이것으로 두 번 반증됐다. 다시 시도하지 않는다.**
      같은 날 라이브 테스트도 다시 돌렸는데 8-08 과 동일하게 통과했다(`오전 7:11`,
      "URL을 Google에 등록할 수 있음") — 서버·파일은 여전히 결백하고 문제는 예약 크롤 미도달뿐이다.
- [x] **한국 스토어 등록정보의 개인정보 처리방침 URL 을 `/ko/#privacy-<key>` 로 교체 — 해당 없음, 전제 오류 (2026-12-11 확인).**
      언어를 자동 전환하던 JS 를 없애고 `/` 를 영문 고정으로 바꿨으므로, 지금 등록된 `/#privacy-*` 는
      한국 사용자에게 영문 처리방침만 보여준다는 항목이었다. Play Console 의 처리방침 URL 은 앱마다 하나(App content)라
      언어별로 나눌 수 없다. 2026-12-11 처리방침을 `/privacy/` 로 옮기며 47개 앱의 주소를 기존 언어대로 새 주소로
      바꿨고, 나머지는 Mobile `todo/privacy-split.md` 에서 이어 간다.
- [x] **`badge soon` → 스토어 배지 교체 완료 (2026-08-14).** `bt-ppt` · `bt-mouse` · `ssh-scout` 가
      프로덕션에 올라 6종(`bt-keyboard` `bt-ppt` `bt-mouse` `wifi-scout` `ssh-scout` `lgtv`)이 모두
      출시 상태가 됐다. 교체 전에 6종의 `play.google.com/store/apps/details?id=…` 가 **로그아웃
      상태에서 `200`** 인지 확인했다(`yt-downloader` 만 `404`). **이 항목이 적어둔 "앱당 4곳" 은
      2026-08-02 당시 구조에서만 맞는 값이었다** — 8-10 에 블로그 글 CTA 로 배지가 들어가고
      8-14 경로 개편으로 매뉴얼이 생기면서 어긋났는데 그때 이 줄을 갱신하지 않았다.
      **곳 수는 앱마다 다르다** — 이번 세 앱은 각 8곳, `wifi-scout` 은 CTA 블로그가 3편이라 12곳,
      매뉴얼도 CTA 글도 없는 `yt-downloader` 는 4곳이다. 그래서 고정 숫자 대신 판정 규칙을
      "고칠 때 → 앱이 출시되면" 에 적었다. 홈 2곳은 세 앱이 같은 파일을 공유하므로 이번에 고친 파일은
      앱 전용 18개(제품·매뉴얼·블로그 각 2 × 3앱) + 홈 2개 = 20개다.
      남은 미출시 앱은 `yt-downloader` 하나뿐이다.
- [x] **`badge soon` → 스토어 배지 교체 2차 (2026-09-15).** `numpad` · `roman` · `currency` · `unit`
      4종을 출시 상태로 돌렸다. 고친 곳은 **14개 파일** — 제품 페이지 8(한·영 4앱, `<div class="status">`
      배지 + 사양표 `Status`/`상태` 행) + 홈 2 + 앱 목록 2 + 매뉴얼 2 다. 매뉴얼은 4앱 중 `roman` 에만
      있고(`manual/roman/` · `ko/manual/roman/`), **블로그 CTA 는 0곳이다** —
      `grep -rl 'apps/{numpad,roman,currency,unit}/' blog/ ko/blog/` 가 한 편도 잡지 않는다.
      앱 목록 2곳은 배지를 넣은 것이 아니라 `unit` 카드에만 남아 있던 `badge soon` 을 **뗀** 것이다
      (이 페이지는 출시 앱에도 Play 배지를 두지 않고 링크만 둔다 — 다른 3앱 카드에는 애초에 배지가 없었다).
      배지를 새로 넣은 10개 페이지에는 푸터 `<p class="tm">` 상표 고지를 함께 넣었다.
      **`unit` 은 이 규칙의 유일한 예외였다** — 실측 2026-09-15 에 `com.droidactor.currency` ·
      `com.droidactor.roman` · `com.droidactor.bt_numpad` 는 로그아웃 `200` 인데
      `com.droidactor.unit` 은 **`404`** 였다. 아직 스토어에 없는데 "정식 출시된 걸로 간주하고 작업하라"는
      지시(2026-09-15)를 받아 배지를 걸었다. **2026-11-15 에 `unit` 도 로그아웃 `200` 을 확인해 이 예외는
      해소됐다** — 지금 `unit` 배지는 정상 링크다. 당시 남은 미출시 앱은 `yt-downloader` 와 `unit` 이었다.
- [x] **`badge soon` → 스토어 배지 교체 3차 (2026-10-27).** `receipt` · `namecard` · `idphoto` 3종이
      로그아웃 `200` 인 것을 확인하고 출시 상태로 돌렸다. 고친 곳은 **10개 파일** — 홈 2 + 제품 페이지 6
      (`<div class="status">` 배지 + 사양표 `Status`/`상태` 행 + 푸터 `<p class="tm">`) + 앱 목록 2 다.
      매뉴얼은 세 앱 모두 없고, **블로그 CTA 6편×2언어는 처음 게시할 때부터 Play 배지가 걸려 있어 손댈
      것이 없었다.** 앱 목록 2곳은 `badge soon` 을 떼고, 그 자리에 출시 앱 패턴대로 카드 샷 2장
      (receipt·namecard 는 `01-home`·`02-review`, idphoto 는 `00-intro`·`01-home`)을 넣었다 —
      namecard·idphoto 는 `todo-update-google-search.md` 가 "허브 카드 샷은 출시 배지 교체와 한 묶음" 으로
      미뤄 둔 몫이고, receipt 는 같은 패턴으로 함께 넣었다.
      idphoto 가 얼굴이 나오는 샷을 쓰지 않은 이유: 인물이 찍힌 샷(02~04)은 AI 가상 인물이라 제품 페이지처럼
      고지 문장이 필요한데 허브 카드에는 캡션 자리가 없고, `02-passport-crop` 에는 앱에서 없어진 확인란도 찍혀 있다.
- [x] **`badge soon` → 스토어 배지 교체 4차 (2026-10-27).** `morse` · `hannum` 2종이 로그아웃 `200` 인 것을
      확인하고 출시 상태로 돌렸다. 고친 곳은 **8개 파일** — 홈 2 + 제품 페이지 4(`<div class="status">` 배지 +
      푸터 `<p class="tm">`. 두 앱의 제품 페이지에는 사양표가 없어 `Status`/`상태` 행은 해당 없음) + 앱 목록 2 다.
      매뉴얼과 블로그 CTA 는 두 앱 모두 없다(`grep -rlE 'apps/(morse|hannum)/' blog/ ko/blog/` 는 목록 페이지
      `index.html` 둘만 잡는다). 앱 목록 2곳은 `badge soon` 을 떼고, `hannum` 에만 카드 샷 2장
      (`01-compare`·`03-lesson` — 비교 화면과 수업 화면으로 기능이 겹치지 않게 골랐다)을 넣었다.
      **`morse` 는 캡처(`_media/screenshot/morse/`)가 있지만 허브 샷을 넣지 않았다** — 그 축소본 10장이
      `release-morse` 브랜치(`5726813`)에만 있고 main 의 `/assets/shots/morse/` 에는 아직 없어서다.
      그 브랜치가 main 에 합쳐지면 허브 두 곳의 주석("morse is on Play but its thumbnails …")을 지우고 샷 2장을 넣는다
      (아래 미완 항목).
      남은 미출시 앱은 `yt-downloader` 하나다.
- [x] **`badge soon` → 스토어 배지 교체 5차 (2026-11-15).** `pedometer` · `lunar` · `qr` · `counter` 4종이
      로그아웃 `200` 인 것을 확인하고 출시 상태로 돌렸다(같은 날 `ytdownloader` · `daejeonmetro` · `vault` ·
      `bt_macropad` 는 `404`). 고친 곳은 **10개 파일** — 홈 2 + 제품 페이지 6(`lunar`·`qr`·`counter` 의
      `<div class="status">` 배지 + 푸터 `<p class="tm">`. 사양표가 없어 `Status`/`상태` 행은 해당 없음. `pedometer`
      제품 페이지 2곳은 이미 출시 상태였다) + 앱 목록 2 와 `sitemap.xml`·`sitemap-all.xml` 이다. 매뉴얼과 블로그 CTA 는
      네 앱 모두 없다(`grep -rlE 'apps/(pedometer|lunar|qr|counter)/' blog/ ko/blog/` 는 목록 페이지 둘만 잡는다).
      앱 목록 2곳은 `badge soon` 을 떼고 네 앱 모두 카드 샷 2장을 넣었다 — pedometer `01-today`·`02-history`,
      qr `01-link`·`02-wifi`, lunar `{en,ko}-01-lunar-age`·`{en,ko}-02-leap-month`, counter `01-count`·`02-counters`.
      lunar·counter 는 `/assets/shots/` 축소본이 없어 이번에 `_media/screenshot` 원본에서 그 두 장만 만들었다(lunar 원본
      파일명의 언어 접두사는 그대로 뒀다). 같은 날 영문 홈 `index.html` 본문에서 무지개 색이 빠진 `Dotori` 32곳에
      `<span class="dotori">` 를 넣었다. 남은 미출시 앱은 `yt-downloader` · `daejeonmetro` · `vault` · `macropad` 4종이다.
- [x] **morse 홍보 자료 게시 (2026-10-30).** 기존 폰 촬영 원본에서 800px WebP 10장, 네이버 절반 사본,
      허브 카드 `01-sound`·`03-text`, 한영 배너와 제품 홍보글을 게시했다. 공개 글 두 URL과 이미지 HTTP 200을 확인했다.
      실제 게시한 한영 YouTube 데모 링크도 원고에서 생성해 포함했다. Play QR은 기존 공통 공개 PNG를 쓴다.
- [x] **도토리 한글 배우기(`hangul`) 사이트 등재 (2026-10-27).** 2026-10-26 에 처리방침(`#privacy-hangul`)만 먼저 게시하고
      홈·제품 페이지·허브 카드는 만들지 않은 채 출시됐다(로그아웃 `200`). "앱을 추가하면" 절차 1~8 을 한 번에 했다 —
      홈 카드 2 + 홈·허브 JSON-LD `ItemList` 17번 4 + 제품 페이지 2(신규, 출시 배지·상표 고지 포함) + 허브 카드 2(샷
      `01-home`·`03-giyeok`) + 역방향 링크(제품 페이지 32 · 블로그 목록 2 · `404.html`) + `sitemap.xml`·`sitemap-all.xml`
      URL 2개. 권한은 새로 생기지 않았다(위험 권한 없음 — 처리방침 §4 표는 10-26 게시 때 이미 반영). 매뉴얼·블로그 CTA 는 없다.
      **같은 게시에서 앱 이름을 바꿨다** — `Dotori Hangul Origins`/`도토리 훈민정음` → `Dotori Learn Hangul`/`도토리 한글 배우기`.
      앱 저장소(`mobile/hangul`) `docs/hangul-app-design.md` §8 "1.0.0+2 반영 순서" 1단계 그대로, 두 홈에서 옛 이름 7곳씩을
      바꾸고(영문 본문은 전체 이름) `#privacy-hangul` 의 기기 저장 설정에 발음 표기를 더했다. 아이콘
      (`assets/icons/hangul.png`)도 새 '한글' 아이콘(`play/store-listing/icon-512.png`)이다. **Play 등록정보는 이 시점에
      아직 옛 이름·옛 아이콘이다** — 같은 §8 의 3~4단계(Console 등록정보 교체와 1.0.0+2 검토 제출)가 남아 있다.
      제품 페이지는 출시된 기능만 적었다 — 스토어 문안 초안에 있는 손글씨·사진 "한글 읽어 주기" 는 1.1 기능이라 넣지 않았다.
- [x] **도토리 서울 지하철(`seoulmetro`) 사이트 등재 — 출시 전 (2026-10-28).** 처리방침(`#privacy-seoulmetro`)은 10-27 `9e1ea00` 으로
      먼저 게시됐고, Play 프로덕션 승급 전에 "앱을 추가하면" 절차 1~8 을 한 번에 했다 — 홈 카드 2 + 홈·허브 JSON-LD `ItemList` 18번 4
      (허브 `numberOfItems` 18) + 제품 페이지 2(신규. `badge soon` 과 사양표 `Status`/`상태` 행 "출시 준비 중", 스토어 링크·Play 배지·상표
      고지 없음) + 허브 카드 2(`badge soon`, 샷 없음) + 역방향 링크(제품 페이지 34 · 블로그 목록 2 · `404.html`) + `sitemap.xml`·
      `sitemap-all.xml` URL 2개(151→153)와 손댄 40 URL 의 `<lastmod>`. 아이콘(`assets/icons/seoulmetro.png`)은 앱 저장소(`mobile/metro`)
      `apps/metro/seoul/play/store-listing/icon-512.png` 를 그대로 복사했다. `#privacy-seoulmetro` 본문은 고치지 않고 끝에 제품 링크만 더했다.
      **권한은 새로 생기지 않았다** — 앱 매니페스트에 위험 권한이 없고, release 병합 매니페스트의 권한은 광고 SDK 가 넣는
      `INTERNET`·`ACCESS_NETWORK_STATE`·`AD_ID`·`ACCESS_ADSERVICES_*`·`WAKE_LOCK`·`FOREGROUND_SERVICE` 와 AndroidX 수신자 권한뿐이다.
      그래서 처리방침 §4 표는 앱 이름을 나열하는 두 행(`INTERNET`/`ACCESS_NETWORK_STATE`, `AD_ID`)에만 이름을 더했고, 처리방침을
      고쳤으므로 머리의 시행일을 두 언어 모두 2026-10-28 로 올렸다. 매뉴얼·기술 노트·블로그 CTA 는 없다.
      제품 페이지는 1.0.0+2 에 실제로 있는 기능만 적었다 — **역번호(표시·검색)는 쓰지 않았다**(이 버전에서 표시를 숨겼다. 앱 저장소
      `apps/metro/seoul/play/release-checklist.md` 의 다음 버전 과제). 경로 탐색·실시간 도착·요금은 없다고 "알려진 한계" 에 적었다.
      노선도 출처는 사양표 `Map source`/`노선도 출처` 행에 서울 열린데이터광장 OA-22535(공공누리 제1유형, 출처표시)로 밝혔다 — 앱
      `seoul.map.json` 의 `source.attribution`(앱의 정보 및 출처 화면)과 같은 내용이다. `Screens`/`화면` 절은 만들지 않았다(캡처는 따로 넣는다).
      미출시 앱은 다시 `yt-downloader`·`seoulmetro` 둘이 됐다.
      **출시 뒤 남은 것** — 로그아웃 `200` 이 되면 "앱이 출시되면" 절차로 배지를 바꾼다(홈 2 · 제품 2 와 `Status`/`상태` 행 · 허브 2 의
      `badge soon` 떼기 · 상표 고지). 캡처가 생기면 제품 페이지 화면 절·JSON-LD `screenshot` 과 허브 카드 샷 2장을 넣는다. 앱의 노선도
      자산이 `geometry=official_pdf`(OA-22535)가 아닌 것으로 바뀌면(앱 저장소 release-checklist 의 OA-22535 이용조건 재확인 항목)
      사양표의 노선도 출처 행을 함께 고친다.
- [x] **네이버 서치어드바이저 등록 · 소유확인 · 사이트맵 제출 (2026-08-10).** 웹마스터 도구에
      `https://droidactor.github.io/` 를 등록하고 HTML 파일 방식으로 소유확인을 마쳤다. 확인 파일을
      `687f2cd` 로 push 한 뒤 `https://droidactor.github.io/naver291cd179e909bd205a8a0bf7179d3588.html`
      이 `200`(67바이트, 내용 일치)을 돌려주는 것을 확인하고 눌렀다. 사이트맵은 `26.08.10 14:47:50` 에
      등록됐다. 첫 제출이 조용히 실패한 원인은 위 "네이버 서치어드바이저" 절 3번에 적었다.
      **네이버는 사이트맵을 즉시 처리하지 않는다** — 처음 소유확인한 사이트는 리포트 생성까지 시간이
      걸린다고 콘솔이 안내한다. 수집·색인 현황은 며칠 뒤에 본다
- [x] **네이버 웹 페이지 수집 요청 34건 = 사이트맵 전량 (2026-08-11 06:52~06:57).**
      한국어 17개를 먼저 넣고(`/ko/` → `/ko/blog/` → `/ko/wifi-scout/` → 나머지 제품·글) 영문 홈 `/` 에
      이어 영문 16개를 넣었다. **한 건도 거부되지 않았고 목록에 34건이 그대로 남았다** —
      Google 색인 요청이 12~13건에서 막히는 것과 대조된다. 다만 콘솔이 한도를 밝히지 않으므로
      "34건은 통과한다" 를 보장값으로 쓰지 않는다. 한국어를 먼저 넣은 이유는 네이버 통합검색이
      받는 것이 한국어 문서이고, 그중에서도 유일 출시 앱인 `wifi` 계열을 앞에 두었기 때문이다.
      같은 날 요약 화면은 노출/클릭·진단·수집 세 카드 모두 `정보가 없습니다` 였다(소유확인 다음날이라
      리포트 미생성). **수집 결과는 며칠 뒤에 본다.**
- [ ] 네이버 수집·색인 현황 확인. 위 34건 중 실제로 수집된 것이 몇 개인지 `요약 → 수집 현황` 과
      `리포트` 에서 확인하고, Google 쪽 진행과 나란히 비교한다.
- [x] **제품 페이지에 스크린샷 추가 (2026-08-27).** `bt-keyboard`·`bt-ppt`·`bt-mouse`·`wifi-scout` 한·영
      8페이지에 `Screens`/`화면` 절을 넣고 4장씩 실었다(`ssh-scout` 은 이미 6장이 있어 그대로 뒀다).
      `ko/apps/lgtv/` 는 국문 자산이 멀쩡해 함께 넣었다. `og:image` 는 그 앱 아이콘으로 12페이지에 채웠고
      제품 JSON-LD 에 `screenshot` 배열을 더했다.
- [x] **`apps/lgtv/`(영문)의 스크린샷 (2026-08-27).** 제품 페이지가 발행 PNG 대신 `_media/screenshot` 에서
      만든 `/assets/shots/` 축소본을 쓰게 되면서 막고 있던 사유가 사라졌다 — 새 캡처에는
      `App 현재 방송` 한글이 없다.
- [x] **lgtv 발행 그림을 `_media/screenshot` 기준으로 갱신 (2026-08-27).** `blog/control-lg-webos-tv-over-wifi/`
      `assets/` 의 en·ko 12장을 교체해 6개 앱 발행 자산이 전부 `_media/screenshot` 과 byte 동일해졌다
      (예외는 원본이 없는 `bt-mouse/01-home` 과 원본명이 `01-mouse-control` 인 `06-mouse-control` 둘).
      옛 캡처의 `App 현재 방송` 은 TV 가 돌려준 소스 이름이 TV 언어를 따른 것인데 영문 글·매뉴얼에서
      오식으로 읽혔다. **그 줄이 있던 것은 `01-remote`·`03-tv-picker` 이고 `06-language` 가 아니다** —
      `06-language` 의 옛 영문 캡션은 그 두 장을 해설하던 문장이라 그림을 설명하는 문구로 바꿨다.
      제품 페이지는 이때 이미 `_media/screenshot` 에서 만든 축소본을 쓰고 있어 영향을 받지 않았다.
- [ ] **lgtv 캡처를 현행 앱(`1.0.0+3`)에서 재촬영.** 지금 발행된 12장은 두 가지가 어긋난다.
      1. **광고를 끈 store screenshot mode 로 찍혀 `Privacy options`(개인정보 옵션)가 없다.**
         그 항목은 `SettingsScreen.kt` 의 `if (runtime.adsEnabled)` 안에 있어 배포본에는 나오지만
         `STORE_SCREENSHOT_MODE=true` 빌드에서는 가려진다. 처리방침이 약속하는 동의 철회 경로라
         문서용 그림은 **광고를 켠 debug 빌드**로 찍어야 한다
      2. **`settings_section_tv`(TV 연결)·`settings_section_appearance`(겉모습) 절이 없다.** 두 절은
         2026-08-12 에 들어왔는데 캡처는 그 이전 빌드다. 매뉴얼 본문이 두 절을 안내하므로 그림과
         어긋난다(옛 발행 캡처도 같았다 — 교체가 만든 문제가 아니라 그대로 남은 문제다)
      재촬영하면 `_media/screenshot` → 발행 PNG 12장 → `assets/shots/lgtv/` webp 8장을 함께 다시 뽑는다.
      그때까지 `05-settings-about` 캡션 4곳(en·ko × 글·매뉴얼)은 개인정보 옵션·겉모습을 언급하지 않는다.
- [ ] **`manual/lgtv/` 의 검증 앱 버전 갱신.** 현재 `1.0.0 (1)` 인데 앱은 `1.0.0+3` 이다. 위 재촬영과
      함께 실제로 다시 확인하고 올린다(그림의 About 카드도 `1.0.0` 이라 지금은 그림과 모순은 없다).
- [ ] **`yt-downloader` 의 스크린샷·`og:image`.** 미출시라 `_media/screenshot` 에도 발행 자산에도 캡처가 없고
      아이콘도 없다(블로그 글이 없어서다). 출시 준비와 함께 처리한다.
- [ ] **2026-08-14 경로 개편 배포 확인.** 배포 뒤 `/apps/`·`/manual/` 허브, 7종 새 제품 URL,
      6종 새 매뉴얼 URL과 기존 제품 URL 14개의 호환 이동이 실제 도메인에서 `200`인지 확인한다.
      sitemap 주소 자체는 그대로이므로 삭제·재제출하지 말고 Search Console의 재수집을 기다린다.
      URL 검사는 우선 `/apps/`, `/ko/apps/`, `/manual/`, `/ko/manual/`과 이미 색인됐던 제품의 새 주소부터
      요청한다. 네이버도 같은 새 canonical URL을 수집 요청하되 콘솔이 거부하면 그날은 중단한다.

지원·개인정보 문의 주소는 `droidactor@gmail.com` 이다(홈의 Support 섹션과 §8).
개인정보 처리방침의 연락처는 Play 정책상 필수 항목이므로 비워두지 않는다.

## 고칠 때

- **`sitemap.xml` 을 고치면 마지막에 `cp sitemap.xml sitemap-all.xml` 로 복사본을 맞춘다.** 두 파일은
  바이트 동일해야 한다(제출 경로 실험, `todo-update-google-search.md` §7.4). 손 편집으로 한쪽만 고쳐
  갈라진 적이 있다(`a5a0b16`). `blogger` 저장소의 `pages.sh` 는 두 파일을 함께 쓰고, 이미 다르면 멈춘다.
- **앱을 추가하면** 다음을 한 묶음으로 처리한다. 하나라도 빠지면 링크가 깨지거나 색인에서 누락된다.
  1. 홈 카드 2개 — `index.html`, `ko/index.html` 의 맞는 분류 `<div class="cat">` 안에 `<article class="app">`
     (아이콘 `assets/icons/<키>.png`·이름·한 줄 설명·`<div class="links">`). 맞는 분류가 없으면 새 `<div class="cat">` 과
     `nav.cat-nav` 칩을 함께 더한다. 대표 앱(`#featured`)은 따로 골라 두는 자리라 새 앱마다 고치지 않는다.
     앱 허브 2곳(`apps/index.html`, `ko/apps/index.html`)도 같은 분류 `<div class="cat">` 의 `<div class="cards shots">`
     안에 `<article class="card">` 를 넣는다 — 분류를 새로 만들면 홈과 허브 4곳에 같은 id 로 만든다
  2. 처리방침 앱별 항목 2개 — `privacy/index.html`, `ko/privacy/index.html` 의 `<div class="policy" id="privacy-…">`.
  3. 제품 페이지 2개 — `apps/<앱>/index.html`, `ko/apps/<앱>/index.html`
  4. `sitemap.xml` 에 URL 2개 (hreflang 3줄씩)
  5. 새 권한이 생기면 처리방침(`/privacy/` 두 페이지) §4 권한 표에 행 추가 (두 언어 모두). 기존 권한을 쓰는 앱이라도
     그 행의 "해당 앱" 칸에 이름을 더한다
  6. JSON-LD `ItemList` 에 `ListItem` 4개 — 홈 `index.html` · `ko/index.html` 과 허브 `apps/index.html` ·
     `ko/apps/index.html`. 홈과 허브의 목록 순서는 서로 다르므로 position 은 **각 목록의 마지막 번호 다음**으로
     매겨 각자 끝에 더한다(홈은 분류별로 보여 주지만 목록 순서는 그대로다). 허브는 `numberOfItems` 도 올린다
  7. **역방향 링크** — 기존 모든 페이지의 `<div class="also">` 에 새 앱을 넣는다. 기존 한·영 제품 페이지 전부 + 앱·블로그 목록
     + `404.html` 이고, 새 제품 페이지 쪽에는 나머지 앱 전부를 넣는다. 여기를 빠뜨리면 홈 카드 외에는
     새 앱으로 들어가는 내부 링크가 없어 크롤러가 한 경로로만 본다(bt-mouse 를 붙일 때 실제로 빠뜨렸다)
  8. 손댄 페이지의 `<lastmod>` 갱신
  9. **새 앱 이름의 브랜드 낱말은 무지개로 감싼다** — 영문 `<span class="dotori">Dotori</span>`, 국문
     `<span class="dotori-ko"><span>도</span><span>토</span><span>리</span></span>`. 자리는 홈·허브 카드 제목,
     제품·매뉴얼·기술 노트의 `<h1>`·경로 표시(`nav.crumb`), 처리방침 제목(`h3`·`h4`)·본문·권한 표, 모든
     `<div class="also">` 링크, 제품 페이지 푸터의 앱 링크다. 블로그 본문·목록 설명·매뉴얼 문장은 감싸지 않는다
     (`blogger` 저장소 `to_pages.py` 의 `brand()` 도 앱 이름 자리만 감싼다). `<title>`·meta·JSON-LD 에는 넣을 수 없다.
     2026-10~11 에 추가한 앱 여럿이 이것을 빠뜨려 2026-11-16 에 73개 파일 490곳을 일괄 보정했다. 글자·링크가
     그대로인 표시 전용 변경이라 그 페이지들의 `<lastmod>` 는 올리지 않았다
- **앱이 출시되면** `badge soon` 을 스토어 배지로 바꾼다. **곳 수를 숫자로 외우지 말고 아래 규칙으로
  센다** — 앱마다 다르다(2026-08-14 기준 `bt-keyboard`·`bt-ppt`·`bt-mouse`·`ssh-scout`·`lgtv` 는 8곳,
  `wifi-scout` 은 12곳, `yt-downloader` 는 4곳). 홈과 제품 페이지만 고치고 끝내면 매뉴얼·블로그에는
  여전히 배지가 없다.
  1. 홈 카드 2곳 — `index.html`, `ko/index.html` 카드의 `<div class="links">`. **항상 있다.** 홈은 배지 그림이
     아니라 글자 링크 `<a class="gp" href="…">Google Play</a>` 로 바꾼다(공식 배지는 히어로에 한 번만 둔다)
  2. 제품 페이지 2곳 — `apps/<앱>/`, `ko/apps/<앱>/` 의 `<div class="status">`. **항상 있다.**
     같은 파일의 사양표 `Status`/`상태` 행도 함께 발행 문구로 바꾼다
  3. 매뉴얼 2곳 — `manual/<앱>/`, `ko/manual/<앱>/` 의 `<div class="manual-actions">` 맨 끝.
     **그 앱의 매뉴얼이 있을 때만이다** — `yt-downloader` 에는 매뉴얼도 기술 노트도 없다
  4. 그 앱을 CTA 로 두는 **블로그 글 전부**(글 1편당 en/ko 2곳) — 마무리 `<div class="note">` 안에
     배지 문단을 더한다. **1편이라고 가정하지 말고 센다** — `wifi-scout` 은 3편(`find-devices-on-wifi-
     from-android` · `find-ls-plc-ip-address` · `identify-industrial-devices-by-port`)이라 6곳이다.
     `grep -rl 'apps/<앱>/' blog/ ko/blog/` 로 뽑는 것이 확실하다
  5. 손댄 페이지의 `sitemap.xml` `<lastmod>` 갱신
  6. 앱 허브 2곳 — `apps/index.html`, `ko/apps/index.html` 카드의 `badge soon` 을 **뗀다**(이 페이지는 출시
     앱에도 Play 배지를 두지 않는다). 그 앱 캡처가 있으면 아래 "앱 허브의 카드 스크린샷" 규칙대로 샷 2장을 넣는다
  - **배지를 새로 넣은 페이지에는 푸터 `<p class="tm">` 상표 고지가 반드시 함께 들어간다.** Google 의
    배지 가이드라인 요구사항이고, 배지만 넣고 고지를 빠뜨린 페이지가 생기기 쉽다
  - **사이트의 모든 Play 링크(배지·글 링크)는 출처 꼬리표 `&amp;referrer=utm_source%3Dsite` 를 단다**
    (2026-12-08 — 예: `…details?id=<패키지>&amp;hl=en&amp;referrer=utm_source%3Dsite`). 사이트로 들어온 방문이
    Play Console `UTM 소스` 의 `site` 로 잡힌다. 블로그 페이지는 `blogger` 저장소 `to_pages.py` 가 붙이고, 손으로
    쓰는 홈·제품·매뉴얼 페이지는 직접 붙인다. 화면에 보이는 URL 글자와 JSON-LD 의 주소에는 붙이지 않는다.
    값의 정본은 Mobile 저장소 `promotion/strategy/utm.md` 다
  - 이미지 경로는 페이지 깊이마다 다르다 — 홈 `assets/`(`/ko/` 는 `../assets/`), 그 외 영문은
    `../../assets/`, 국문은 `../../../assets/`. 파일은 영문 `-en`, 국문 `-ko` 를 쓴다
  - **교체 시점의 판정은 로그아웃 상태에서 스토어 URL 이 `200` 인지 하나뿐이다.** Console 이 "게시됨"
    으로 보여도 내부 테스트 트랙이면 테스터 외에는 `404` 라 배지가 죽은 링크가 된다
    (2026-09-15 에 `unit` 만 이 판정을 건너뛰었다 — `404` 인 채로 배지를 걸라는 지시였다. 예외이지
    선례가 아니다. 2026-11-15 에 `200` 이 되어 해소됐고, 경위는 위 "남은 일" 의 2차 교체 항목에 있다)
- **6종 앱 매뉴얼을 고치면** 제품 소개나 블로그 설명과 섞지 않고 다음을 한 묶음으로 처리한다.
  1. `manual/<앱>/index.html`과 `ko/manual/<앱>/index.html`을 같은 목차·같은 기능 범위로 갱신
  2. 화면의 실제 버튼명은 앱 리소스 문자열, 동작·권한은 앱 코드와 `AndroidManifest.xml`을 근거로 확인
  3. 문서 머리의 검증 앱 버전과 `dateModified`, `sitemap.xml`의 `<lastmod>`를 함께 갱신
  4. 제품 페이지의 매뉴얼 CTA와 해당 기술 글의 관련 글 링크가 양방향으로 살아 있는지 확인
  5. 스크린샷은 기존 블로그 자산을 참조한다. 발행된 자산 경로를 매뉴얼 때문에 이동하거나 복제하지 않는다
- **앱 허브(`/apps/`·`/ko/apps/`)의 카드 스크린샷을 고치면** 다음을 지킨다.
  1. 원본은 `<Mobile-worktree>/../_media/screenshot/<앱>/<로케일>/`이다. 공용 루트의 실제 위치는 Mobile `CLAUDE.md`의 "스크린샷" 절을 따른다. 사이트의 다른 샷과 같은 출처다
  2. 허브는 **1080px 발행 PNG 를 직접 가리키지 않는다.** 카드에서 156~340px 폭으로 그려지는데
     발행본을 그대로 쓰면 페이지가 2.0MB 가 되고, 카드가 촘촘해 `loading="lazy"` 가 한 장도 미루지
     못한다(실측). 대신 `/assets/shots/<앱>/<로케일>/<이름>.webp` 를 쓴다 —
     **제품 페이지가 참조하는 것과 같은 파일**이고, 800px 한 벌이 양쪽을 덮는다
  3. 이것은 위 매뉴얼 규칙의 예외가 아니다 — 발행 자산의 **복제가 아니라 다른 해상도의 파생물**이라
     경로가 따로 있다. 블로그·매뉴얼은 계속 1080px 발행본을 참조한다
  4. `<img>` 의 `width`/`height` 는 축소본의 실제 치수(세로 800×1422 · 800×1733, 가로 1200×675)로 적는다
  5. 링크 대상 앱이 **로그아웃 상태에서 스토어 200** 인지 확인한다. 미출시 앱에는 샷을 넣지 않는다
     (링크가 404 가 된다 — `yt-downloader` 가 그 경우다)
  6. `sitemap.xml` 의 두 허브 `<lastmod>` 갱신
- **제품 페이지(`/apps/<앱>/`·`/ko/apps/<앱>/`)의 스크린샷을 고치면** 자산은 허브와 같고 배치 규칙이 더 붙는다.
  1. **허브와 같은 `/assets/shots/<앱>/<로케일>/<이름>.webp` 를 참조한다.** 발행 PNG 를 그대로
     가리키면 제품 페이지가 0.5~1.3MB 가 된다(실측 `apps/wifi-scout` 1,060KB → 276KB, -74%).
     **폭은 셀 폭이 아니라 실제로 그려지는 폭으로 정한다.** 셀은 2열에서 391px, `max-width:600px`
     1열 분기에서 538px 인데, 세로 캡처는 `max-height:680px`+`contain` 이 걸려 어느 쪽이든
     382.6px(800×1422) · 313.9px(800×1733) 로 수렴하므로 800px 이면 DPR 2 를 덮는다.
     **가로 캡처는 cap 에 걸리지 않아 538px 까지 그려지므로 1200px 로 뽑는다**(실측: 800px 이면
     DPR 2 에 0.74배라 키 글자가 뭉개진다). 허브 카드는 최대 342.5px 로 800px 이면 충분하다
  2. 4장을 기준으로 하고 `<h2>Screens</h2>`/`<h2>화면</h2>` 절을 **첫 콘텐츠 절 바로 뒤**에 둔다
  3. **한 행에 종횡비가 다른 두 장을 두지 않는다.** `.screenshot-grid` 는 2열이고 `align-items:start`
     라서 가로 캡처가 세로 캡처 옆에 오면 칸이 비어 보이고, 1080×1920 과 1080×2340 을 나란히 두면
     `max-height` cap 때문에 렌더 폭이 382px 대 314px 로 갈린다. 같은 비율끼리 짝지어 배열한다
  4. alt·figcaption 은 **그 앱 블로그 글의 문구를 그대로** 가져온다. 같은 그림에 세 가지 설명이 생기지
     않게 한다. 캡션을 고칠 때는
     `grep -rl "<파일명>" blog/ ko/blog/ manual/ ko/manual/ apps/ ko/apps/` 로 전 참조를 함께 고친다
  5. 페이지에 그림이 생기면 `og:image` 를 **그 앱 아이콘**(`/blog/<slug>/assets/icon.png`)으로 채우고
     `twitter:card` 는 `summary` 로 둔다. 앱 샷은 1:2.17 이라 `summary_large_image` 에 넣으면 잘린다
  6. 제품 JSON-LD(`SoftwareApplication`)의 `screenshot` 배열도 그 페이지가 싣는 샷으로 함께 갱신한다
  7. `sitemap.xml` 의 해당 `<lastmod>` 갱신
- **공유 그림(`og:image`)은 두 가지뿐이다**(2026-12-11). 앱 아이콘을 쓰는 페이지(제품·앱 글·앱별 매뉴얼)는 그 앱
  아이콘 + `twitter:card` `summary`(위 5번)이고, 아이콘이 없는 페이지(홈·허브·목록·앱 없는 글·기술 노트·공지,
  `roman` 매뉴얼)는 사이트 대표 그림 `/assets/brand/og-default.png`(1200×630) +
  `summary_large_image` 다. 대표 그림의 다섯 줄은 `blogger` 저장소 `to_pages.py` 의 `SITE_OG` 가 정본이고, 손으로
  쓰는 페이지도 그 줄을 그대로 쓴다 — 새 페이지를 손으로 만들 때 빠뜨리지 않는다. 단 기술 노트(`tech-notes/**`)는
  head 의 태그를 한 줄에 몰아 쓰므로 같은 다섯 태그를 개행 없이 잇는다(일괄 검색은 태그 하나씩 한다).
  옛 주소 호환 페이지(`meta refresh`)와 소유 확인 파일에는 넣지 않는다. head 의 공유 줄만 바꾼 경우에는
  `<lastmod>` 를 올리지 않았다(2026-11-16 브랜드 보정과 같은 판단). 그림은 `blogger` 저장소의
  `.claude/skills/blog/scripts/make_site_og.py` 가 만든다(아래 줄의 앱 아이콘 목록도 거기 있다).
  같은 날 제품 페이지 8곳(`roman`·`currency`·`numpad`·`unit` 의 한·영)이 가리키던, 저장소에 없던 아이콘
  `assets/icons/<키>.png` 를 Mobile 원본으로 채웠다 — `currency`·`unit` 은 `play/store-listing/icon-512.png`,
  `numpad` 는 같은 폴더의 `icon.png`(512px), `roman` 은 `play/store-listing/drafts/concept-01/icon-512.png`
  (런처 아이콘과 같은 그림이라 확인했다). 2026-12-13 홈 개편 때 남은 7개도 채웠다 — `bt-keyboard`·`bt-ppt`·
  `bt-mouse`·`wifi-scout`·`ssh-scout` 는 `play/store-listing/icon-512.png`, `lgtv` 는 발행본
  `blog/control-lg-webos-tv-over-wifi/assets/icon.png`, `yt-downloader` 는 스토어 아이콘이 아직 없어
  적응형 아이콘 층(`android/app/src/main/res/drawable-xxxhdpi/ic_launcher_{background,foreground}.png`, 432px)을 합쳐 런처가
  보여 주는 가운데 72dp(288px)를 512px 로 키웠다(iOS 1024px 아이콘은 Flutter 기본 그림이라 쓰지 않는다). 스토어 아이콘이 나오면
  그것으로 바꾼다. 이것으로 제품 페이지의 `yt-downloader` `og:image` 도 열린다. `bt-mouse` 는 스토어 아이콘이 모서리를 흰색으로
  미리 둥글게 칠해 두어 사이트 사본만 모서리를 배경색(`#071321`)으로 채웠다 — Play 아이콘은 정사각이어야 하므로 Mobile
  `apps/bluetooth/mouse/play/store-listing/icon-512.png` 도 같은 처리 뒤 다시 올려야 한다. 파일명은 제품 페이지 경로의 키다.
- **favicon 은 루트의 `/favicon.ico`(16·32·48px)와 `/apple-touch-icon.png`(180px)다**(2026-12-11). 브라우저와 iOS 가
  이 이름을 루트에서 직접 찾으므로 옮기지 않는다. `<link rel="icon">` 은 Google 이 보는 홈 2곳에만 둔다.
  만드는 곳은 공유 그림과 같은 `make_site_og.py` 다.
- **블루투스 앱 스크린샷의 PC 이름은 `MY-PC` 다**(2026-12-13). 원래 캡처에는 개발 PC 의 실제 이름이 찍혀 있어
  발행 이미지 24장(`assets/shots/{bt-keyboard,bt-mouse,bt-numpad}/` 의 한·영 18장과
  `blog/use-android-phone-as-bluetooth-mouse/assets/` 의 한·영 6장)에서 글자를 `MY-PC` 로 다시 그렸다(Roboto, 뒤 글자는
  당겨 붙임). 같은 날 Play 등록용 `_media/screenshot/{bt-keyboard,bt-mouse,bt-numpad}/` 의 원본 18장(27곳)도 같은 방법으로
  고치고 `tools/store-screenshots/render.py` 로 액자본을 다시 만들었다(이름이 없던 카드는 바이트까지 같게 나왔다). 바꾸기 전
  파일은 각 앱 폴더의 `_backup_pcname-20261213/` 에 있다. 이제 `<로케일>/` 원본에서 다시 만들어도 이름이 되살아나지 않지만,
  `_backup_*` 폴더(`_backup_legacy`·`_backup_2340` 포함)의 옛 캡처에는 이름이 그대로 있으니 거기서 뽑지 않는다. 새로 찍을 때는
  PC 이름을 일반 이름으로 바꾼 뒤 찍는다.
- **축소본을 만들거나 다시 만들 때**는 정본인 `<Mobile-worktree>/../_media/screenshot/<원본폴더>/<로케일>/`에서 뽑는다.
  `magick <src>.png -resize 800x -strip -quality 88 <dst>.webp` (가로 캡처만 `-resize 1200x`).
  허브와 제품 페이지가 이 한 벌을 공유하므로 같은 그림이 두 해상도로 갈리지 않는다. 이 명령의 정본은
  여기 한 곳이다 — 페이지 주석에 사본을 두지 않는다(720px 시절 사본이 갈린 적이 있다).
  어긋나는 이름 셋을 조심한다.
  1. **`_media/screenshot` 폴더명이 앱 key 와 다르다** — `ssh-scout` → `_media/screenshot/ssh/`,
     `wifi-scout` → `_media/screenshot/wifi/`. 나머지 넷은 같다
  2. `bt-mouse/01-home` 은 `_media/screenshot` 에 없다. 발행본에서 뽑는다
  3. `_media/screenshot/bt-mouse/*/01-mouse-control.png` 의 발행명은 `06-mouse-control` 이다
- **`assets/shots/<앱>/<로케일>/half/` 는 네이버 블로그 판 절반 크기 사본이다**(2026-10-28). 위의 800px webp 를
  `blogger` 저장소 `to_naver.py`(`shots.py`)가 절반으로 줄여 만들고 네이버 글이 그 URL 을 참조하므로 **글·페이지에 없다고
  지우지 않는다**. 800px 원본을 다시 만들었으면 `half/` 의 같은 이름을 지우고 `to_naver.py` 를 다시 돌린다(내용이 달라졌으면
  그쪽이 멈춘다). 사이트 페이지와 Blogger 는 이 사본을 쓰지 않는다.
- **`/blog/<slug>/assets/<로케일>/` 는 그 글의 자산이 아니라 그 앱의 발행 자산 저장소다.** 글·매뉴얼·제품
  페이지가 함께 참조한다(실측: 제품 페이지 12개가 이 경로의 `icon.png` 를 쓴다).
  그래서 글이 쓰지 않는 그림도 여기 둔다 — `06-mouse-control.png` 가 그 예로,
  마우스 조작 화면은 글에 실리지 않았지만 제품 페이지가 쓴다. **글에 없다고 지우지 않는다.**
  **앱이 있는 글의 자산은 갈래와 무관하게 이 평면 경로에 그대로 둔다** — 생성기
  (`to_pages.py` 의 `asset_root()`)가 앱 유무로 갈라 찾는다. 앱이 없는 글의 자산만 글 옆
  (`blog/<갈래>/<slug>/assets/`)에 둔다. 그 글의 자산은 공유되지 않기 때문이다(2026-09-16).
- **9종 앱 기술 노트를 고치면** 사용법이 아니라 구현 근거를 유지한다.
  1. `tech-notes/<앱>/index.html`과 `ko/tech-notes/<앱>/index.html`을 같은 목차·같은 기술 범위로 갱신
  2. 구조·protocol·수치·제약은 `MyApps/Mobile/master`의 현재 앱 소스와 test를 근거로 확인
  3. 머리의 source 기준 버전과 `dateModified`, `sitemap.xml`의 `<lastmod>`를 함께 갱신
  4. 제품·매뉴얼·관련 현장 노트로 가는 같은 언어 링크가 살아 있는지 확인
  5. 미출시 기능이나 source에서 확인하지 않은 동작을 확정형으로 기록하지 않는다
- **블로그 글을 추가하면** 다섯 가지를 한 묶음으로 처리한다. 자리표시자와 세부 규약의 정본은
  `blog/_post-template.html` 머리주석이며, 작성 원고는 `MyApps/Mobile` 저장소 기준
  `../blogs/<app|갈래>/<slug>/site.{en,ko}.md`(사이트 전용 글) 또는 `blogger` 저장소의 `<ko|en>/<갈래>/` 원고 쌍
  (techs·products — 위 "검색 노출" 절의 두 원천)에서 가져온다. 생성기 `pages.sh` 가 아래 1~4 의 기계적인 부분을 한다.
  1. `blog/<갈래>/<slug>/index.html`(`lang="en"`) · `ko/blog/<갈래>/<slug>/index.html`(`lang="ko"`) —
     **slug 는 두 언어가 같은 문자열이다.** 그래야 hreflang 쌍이 기계적으로 맞는다.
     **갈래(`products`·`techs`)는 2026-09-16 에 생겼고 새 글에만 붙인다** — 먼저 발행된 8편은
     `blog/<slug>/` 평면 그대로다. 그 URL 들은 Google·네이버 색인 요청을 마쳤는데 GitHub Pages 는
     `.nojekyll` 이라 301 을 낼 수단이 없어, 옮기면 되돌릴 방법 없이 색인을 잃는다.
     **앱을 가리키지 않는 글에는 앱 카드·CTA·앱 아이콘 `og:image` 가 붙지 않는다**(원고에 `app` 이 없을 때).
     그 자리에는 사이트 대표 그림이 들어간다(아래 '공유 그림' 항목)
  2. 두 목록 페이지에 `<li>` 추가 — `blog/index.html`, `ko/blog/index.html`
  3. `sitemap.xml` 에 글 URL 2개. **첫 글이라면 주석 처리된 블로그 목록 쌍도 이때 함께 푼다**
  4. 손댄 페이지의 `<lastmod>` 갱신
  5. 글 끝 CTA 는 **앱 하나만** 가리킨다. 다섯 개를 나열하면 아무 데도 가지 않는다.
     **앱을 가리키지 않는 글에는 CTA 자체가 없다**(원고에 `app` 이 없을 때. 2026-09-16) —
     없다고 아무 앱이나 붙이지 않는다
- **전역 네비게이션 항목이 늘면**(블로그나 매뉴얼처럼 새 섹션이 생기면) 푸터가 있는 **모든 페이지**를 고친다 —
  홈 2 + 허브 8 + 제품 14 + 매뉴얼 12 + 기술 노트 12 + 블로그 글 16 + `404.html`. 홈만 고치면 나머지 페이지에서 그 섹션에 닿을 길이 없고,
  크롤러도 홈 한 곳에서만 링크를 본다. 블로그를 붙일 때 실제로 여기서 한 번 빠뜨렸다.
- **개인정보 처리방침을 고치면** 섹션 머리의 "최종 갱신 / Effective date" 날짜를 함께 고친다. **두 언어 모두다.**
- **제품 페이지에 처리방침 전문을 복사하지 않는다.** 요약 + 처리방침 앵커 링크만 둔다(새 링크는 `/privacy/#privacy-<key>`). 두 벌이 되면 반드시 어긋난다.
- 권한 설명은 추측하지 않고 각 앱의 `AndroidManifest.xml` 을 근거로 쓴다. 위치 권한 없음,
  `NEARBY_WIFI_DEVICES` 의 `neverForLocation` 처럼 심사에서 문제되는 항목은 매니페스트가 근거다.
- 앱 목록·패키지명·출시 상태·버전·minSdk 의 정본은 이 리포가 아니라 `MyApps/Mobile/master/apps.tsv` 다.
- 스타일을 고칠 일이 있으면 `assets/site.css` 한 곳만 고친다. 페이지에 `<style>` 을 다시 넣지 않는다.

## 확인

내부 링크가 `/apps/bt-keyboard/` 같은 **절대경로**라 `file://` 로 열면 링크가 동작하지 않는다. 로컬 확인은
정적 서버로 한다.

```sh
python -m http.server 8000     # 그리고 http://localhost:8000/ 을 연다
```

게시 설정은 `Settings → Pages → Source = Deploy from a branch`, `main` / `/ (root)`.

AdMob 콘솔의 app-ads.txt 상태가 "확인됨" 으로 바뀌는 데 하루 이상 걸린다. 반영이 늦다고 파일을 계속
고치지 말고, `https://droidactor.github.io/app-ads.txt` 가 브라우저에 그대로 보이는지만 확인한다.


## 도토리 모스 출시 준비 (2026-10-27)

`apps/morse/`·`ko/apps/morse/`, 두 홈의 `#privacy-morse`, 홈/앱 허브 카드·JSON-LD·역방향 링크·sitemap을 함께 추가했습니다. Android 8.0+, 국제/한글/일본 와문, 소리·화면 누름·텍스트 입력입니다. 원시 마이크 음원은 저장·전송하지 않고 기록과 설정은 기기에 남으며 백업은 비활성입니다. 공개 스토어 URL이 200으로 확인되기 전에는 출시 준비 중 배지를 유지합니다. 스크린샷은 추가하거나 수정하지 않았습니다.
→ 같은 날 저녁 스토어 `200` 을 확인해 출시 상태로 돌렸다("남은 일" 4차 교체). 허브 샷은 미완 항목으로 남았다.

## 한국어 숫자 학습 앱 (2026-10-27)

/apps/hannum/ 과 /ko/apps/hannum/ 에 제품 안내를 두고, 양 언어 홈의 #privacy-hannum 에 앱별 처리방침을 게시한다. 패키지는 com.droidactor.hannum 이다. 공개 Play 페이지가 확인되기 전에는 출시 준비 중 표시를 유지한다.
→ 같은 날 저녁 출시 상태로 돌렸다("남은 일" 4차 교체).

### Hannum 스토어 화면 (2026-10-27)

- 사용자 후속 요청에 따라 실제 release 앱에서 한·영 4장씩 촬영했다. 원본은 공용 `_media/screenshot/hannum/{en-US,ko-KR}/`에 보관한다.
- `assets/shots/hannum/`에는 같은 원본의 800px WebP를 두고, 한·영 제품 페이지의 화면 절·SoftwareApplication screenshot 배열·아이콘 og:image를 함께 반영했다.
- 공개 Play 출시 전이므로 제품 페이지의 출시 준비 상태를 유지하고, 미출시 스토어로 연결하는 링크나 허브 샷은 추가하지 않는다.
  → 같은 날 저녁 스토어 `200` 을 확인해 출시 상태로 돌리고 허브 샷을 넣었다("남은 일" 4차 교체).

2026-10-31 Tokyo Metro 출시 준비: 한·영 제품 페이지(`/apps/tokyometro/`, `/ko/apps/tokyometro/`)와 앱별 처리방침(`#privacy-tokyometro`)을 추가했다. 13개 노선의 지도·검색·노선도 경로를 제공하며 시간·운임·시간표는 제공하지 않는다. 가까운 역 찾기는 실제 좌표가 있는 도에이 역으로 제한된다. 공개 Play 200 확인 전까지 출시 준비 중 표시를 유지한다.


- 2026-11-04: 도토리 알람 출시 준비. 한영 제품·홈·허브·개인정보처리방침 `#privacy-alarm`, 권한표, JSON-LD, 역방향 링크와 사이트맵을 추가했습니다. 공개 스토어 확인 전까지 Coming soon을 유지합니다.
- 2026-11-12: 도토리 만보기 출시 준비. 한영 제품·홈·허브·개인정보처리방침 `#privacy-pedometer`, 권한표 `ACTIVITY_RECOGNITION` 행, JSON-LD, 역방향 링크와 사이트맵을 추가했습니다. 공개 스토어 확인 전까지 Coming soon을 유지합니다.

- 2026-11-12: 도토리 날짜·음력 계산기 개발 자료. 한영 제품·홈·허브·처리방침 `#privacy-lunar`, 권한표, JSON-LD·역방향 링크·사이트맵을 추가했습니다. 앱의 Play 공개 전까지 Coming soon을 유지합니다.

## PC 영상 리모컨 — 최초 출시 준비 (2026-11-12)

`remote` / `com.droidactor.bt_remote`: 도토리 PC 영상 리모컨 / Dotori PC Video Remote.
한영 제품 페이지는 `/apps/remote/`와 `/ko/apps/remote/`, 개인정보 처리방침은 양 언어 홈의
`#privacy-remote`다. PC 웹 브라우저 YouTube 전용이며 일반 영상 사이트·미디어 플레이어·TV 앱은
지원한다고 주장하지 않는다. 공개 Play URL이 확인될 때까지 `badge soon`을 유지한다.
2026-11-14 로그아웃 Play URL `200`을 확인하고 홈 2·제품 페이지 2에 Play 배지를 넣고(제품 페이지 푸터 상표 고지 포함)
앱 허브 2의 `badge soon`을 떼고 카드 샷 2장을 넣었다. 매뉴얼·이 앱을 CTA로 둔 블로그 글은 없다.
같은 날 공용 QR `assets/qr/remote/`와 합성 배너 `assets/banner/{,en/}remote-qr.png`를 게시했다.
출시 상태의 정본은 Mobile `apps/bluetooth/remote/play/release-checklist.md`다.

## Bluetooth Macro Pad 출시 준비 (2026-11-14)

`/apps/macropad/`·`/ko/apps/macropad/`, 한영 홈·허브·처리방침 `#privacy-macropad`, 권한 표·JSON-LD·역방향 링크·사이트맵을 추가했습니다. 공개 Play URL 확인 전까지 출시 예정 표시를 유지합니다. 실제 제출 상태는 Mobile `apps/bluetooth/macropad/play/release-checklist.md`가 정본입니다.
→ 2026-12-09 `1.0.1+2` 로그아웃 Play `200`(한·영) 확인 후 홈 2·제품 2·허브 2 출시 배지 및 허브 샷 2장 교체, `sitemap.xml`·`sitemap-all.xml` 갱신, 공용 QR(`assets/qr/macropad/`)·블로그 배너(`assets/banner/{,en/}macropad-qr.png`) 반영 완료.

## 도토리 채보·한국 산행 출시 반영 (2026-11-25)

`musicalnote` / `com.droidactor.musicalnote` (`Dotori Music Notes` / `도토리 채보`)와 `mountain` / `com.droidactor.mountain` (`Dotori Korea Hiking` / `도토리 한국 산행`)의 공개 Play URL이 비로그인 HTTP200임을 확인했습니다. `1a2136d`에서 두 앱의 한영 홈·제품 페이지에 Google Play 배지와 상표 고지를 반영하고, 앱 허브의 출시 준비 표식을 없애 공개 화면 두 장씩을 연결했습니다. 채보 제품 페이지의 개발 중·출시 예정 문구도 정리했습니다.

채보는 무반주 단선율 채보·편집·비교 재생·MIDI/MusicXML/PDF 내보내기 범위이며 혼합곡·화음·코드·가사 인식은 지원하지 않습니다. 실제 기기 화면과 공용 Play QR(`assets/qr/musicalnote/play-store-qr.png`)을 추가했습니다. 사이트 전용 한영 원고는 별도 blogs의 `musicalnote/edit-a-melody-score-draft/site.{ko,en}.md`에 있습니다. 공개 배포 확인은 Mobile `todo/musicalnote-app.md`, Play 출시 상태는 앱 `play/release-checklist.md`가 정본입니다.

2026-12-08 `765a0f5`에서 그 원고를 `/blog/products/edit-a-melody-score-draft/`·`/ko/blog/products/edit-a-melody-score-draft/`로 게시했습니다. 같은 날 두 URL의 Google 색인 생성 요청이 영문 14:05·국문 14:06 KST에 접수됐습니다(`ego lite`, 요청 전 `아직 알려지지 않은 URL`, 닫은 뒤 할당량·오류 문구 없음, 원본 `.review/gsc-20261208/requests.jsonl`). `todo-update-google-search.md` §4 원장에 옮길 대상이며 재요청하지 않습니다. blogger 저장소 제품 홍보글(한 네이버, 영 Blogger·Medium)도 같은 날 발행했고, 그 글이 쓰는 배너·채널 QR·스크린샷은 `1a7fde3`로 올렸습니다.

## 도토리 한국 자전거길 출시 준비 (2026-11-25)

`bike` / `com.droidactor.bike` (`Dotori Korea Bike` / `도토리 한국 자전거길`). `/apps/bike/`·`/ko/apps/bike/`, 한영 홈·앱 허브 카드·JSON-LD(허브 `numberOfItems` 37)·처리방침 `#privacy-bike`·권한 표(위치·위치 포그라운드 서비스·알림·진동 행 신설, `INTERNET`·`AD_ID` 행에 앱 이름 추가)·역방향 링크·`sitemap.xml`/`sitemap-all.xml`을 추가했습니다. 아이콘 `assets/icons/bike.png`는 앱 `play/store-listing/icon-512.png`를 그대로 복사했습니다. 국토종주 13대 자전거길(14개 코스) 동반 라이딩 범위이며 공식 사이버 인증 대체·턴바이턴 길안내·전국 모든 자전거도로·완전 오프라인 지도는 주장하지 않습니다. 출처는 행정안전부 자전거길 DB(3038533, 기준일 2024-02-29)와 한국수자원공사 자전거종주인증센터 현황(15006196, 기준일 2026-09-14)입니다. 공개 Play URL 200 확인 전까지 `badge soon`(출시 준비 중)을 유지합니다. 같은 날 실기기 스토어 화면 한영 4장씩(`_media/screenshot/bike/{en-US,ko-KR}/`)에서 800px WebP(`assets/shots/bike/`)를 만들어 제품 페이지 화면 절·JSON-LD `screenshot`에 실었습니다(채보 선례 `2cd6106`처럼 첫 절 앞, `og:image` 없음). 허브 카드 샷은 출시 뒤에 넣습니다. 실제 제출 상태는 Mobile `apps/bike/play/release-checklist.md`가 정본입니다.

## 도토리 돋보기 출시 준비 (2026-11-26)

`magnifier` / `com.droidactor.magnifier` (`Dotori Magnifier` / `도토리 돋보기`). `/apps/magnifier/`·`/ko/apps/magnifier/`, 한영 홈·앱 허브 카드·JSON-LD(허브 `numberOfItems` 38)·처리방침 `#privacy-magnifier`·권한 표(`CAMERA`·`WRITE_EXTERNAL_STORAGE`≤9·`INTERNET`·`AD_ID`)·역방향 링크·`sitemap.xml`/`sitemap-all.xml`을 추가했습니다. 아이콘 `assets/icons/magnifier.png`는 앱 `play/store-listing/icon-512.png`의 사본이며 실기기 화면 축소본은 `assets/shots/magnifier/{en-US,ko-KR}/`에 둡니다. 출시 상태는 Mobile `apps/magnifier/play/release-checklist.md`가 정본입니다.

## 도토리 음력 달력 제품 페이지 (2026-11-26)

`calendar` / `com.droidactor.DrCalendar` (`Dotori Lunar Calendar` / `도토리 음력 달력`). 기존 출시 앱이라 처리방침 `#privacy-calendar`와 권한 표 행(`READ_CALENDAR`·`WRITE_CALENDAR`)은 이미 있었고 고치지 않았습니다. `/apps/calendar/`·`/ko/apps/calendar/`, 한영 홈·앱 허브 카드(공개 Play URL 비로그인 200 확인, 홈은 Play 배지, 허브는 화면 두 장)·JSON-LD(허브 `numberOfItems` 39)·역방향 링크·`sitemap.xml`/`sitemap-all.xml`을 추가했습니다. 아이콘 `assets/icons/calendar.png`는 앱 `play/store-listing/icon-512.png`의 사본이고, 화면은 `617e969`에서 올린 `assets/shots/calendar/{en-US,ko-KR}/` 5장을 씁니다. 캡션은 같은 날 `blogger` 저장소의 `{ko,en}/products/2026-11-26-lunar-birthday-calendar-app.md` 그림 설명과 같습니다.

## 도토리 텍스트 스캐너 출시 준비 (2026-11-27)

`textscanner` / `com.droidactor.textscanner` (`Dotori Text Scanner` / `도토리 텍스트 스캐너`). 공개 Play 전 상태로 "앱을 추가하면" 1~9 를 한 번에 했습니다 — 제품 페이지 `/apps/textscanner/`·`/ko/apps/textscanner/`(신규. `badge soon`, 사양표 `Status`/`상태` 행 "출시 준비 중", Play 링크·배지·상표 고지 없음. 화면 절은 돋보기·소음 측정기 선례대로 첫 절 앞에 5장, JSON-LD `screenshot`, 아이콘 `og:image`), 한영 홈 카드와 처리방침 `#privacy-textscanner`, 앱 허브 카드(`badge soon`, 샷 없음), JSON-LD `ItemList` 43번 4곳, 역방향 링크(제품 페이지 78 · 블로그 목록 2 · `404.html` 두 블록 · `hermes-secretary`), `sitemap.xml`/`sitemap-all.xml` URL 2개(266→268)와 손댄 84 URL 의 `<lastmod>`. 권한은 새 행 없이 `CAMERA`·`INTERNET`/`ACCESS_NETWORK_STATE`·`AD_ID` 행에 앱 이름을 더했고(앱 자체 권한은 `CAMERA` 하나, 저장소 권한 없음. 나머지는 광고 SDK 병합), 처리방침 머리 시행일을 두 언어 모두 2026-11-27 로 올렸습니다. 같은 작업에서 허브 2곳 JSON-LD 에 빠져 있던 `trail`(41)·`noise`(42)를 넣고 `numberOfItems` 를 39→43 으로 맞췄습니다. 아이콘 `assets/icons/textscanner.png` 는 앱 `play/store-listing/icon-512.png` 사본이고, 화면은 `_media/screenshot/textscanner/{en-US,ko-KR}/` 에서 뽑은 800px WebP 10장(`assets/shots/textscanner/`. 영문 원본 파일명에는 언어 접두가 없지만 국문·최근 앱과 짝을 맞춰 `en-` 를 붙였습니다)입니다. 문안 근거는 Mobile `apps/text-scanner/play/store-listing/*.md`·`privacy/*.md` 이고, 하지 않을 주장(유일·렌즈보다 낫다·정확히 읽는다·손글씨·번역·광고 없음·수집 데이터 없음·완전 오프라인·모든 언어·PDF 스캔)은 `promotion/strategy/positioning.md` 의 textscanner 절을 따랐습니다. 매뉴얼·기술 노트·CTA 블로그 글은 없습니다.
**출시 뒤 남은 것** — 로그아웃 Play `200` 이 되면 "앱이 출시되면" 절차로 홈 2·제품 2 의 Play 배지(제품 페이지 사양표 상태 행과 푸터 상표 고지 포함)를 넣고, 허브 2 의 `badge soon` 을 떼고 카드 샷 2장(예: `en-01-pick`·`en-02-edit` / `ko-01-pick`·`ko-02-edit`)을 넣습니다. 출시 상태는 Mobile `apps/text-scanner/play/release-checklist.md` 가 정본입니다.

## 도토리 진동 측정기 출시 준비 (2026-12-13)

`apps/vibration/`·`ko/apps/vibration/` 제품 페이지(출시 예정 상태, 샷 4장 `assets/shots/vibration/`), 처리방침 `#privacy-vibration`(한·영, 권한 표 `HIGH_SAMPLING_RATE_SENSORS` 행 신설), 홈·허브 생활 도구 카드·JSON-LD·역방향 링크·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — 1.0.1 에서 AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.

## 도토리 코골이·잠꼬대 녹음 출시 준비 (2026-12-14)

`apps/snore/`·`ko/apps/snore/` 제품 페이지(출시 예정 상태, 샷 4장 `assets/shots/snore/` — 원본 `_media/screenshot/snore/` 의 `01-result`·`02-precheck`·`03-play`·`06-stopped`), 처리방침 `#privacy-snore`(한·영, 권한 표 `FOREGROUND_SERVICE_MICROPHONE` 행 신설, `RECORD_AUDIO`·`POST_NOTIFICATIONS`·`FOREGROUND_SERVICE`·`INTERNET`/`ACCESS_NETWORK_STATE` 행에 앱 이름 추가), 홈·허브 소리·음악 카드·JSON-LD 50번·역방향 링크·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.

## 도토리 내차 찾기 출시 준비 (2026-12-16)

`apps/mycar/`·`ko/apps/mycar/` 제품 페이지(출시 예정 상태, 샷 6장 `assets/shots/mycar/` — 원본 `_media/screenshot/mycar/` 7장에서 뽑은 800px WebP), 처리방침 `#privacy-mycar`(한·영, 권한 표 `ACCESS_FINE_LOCATION`/`ACCESS_COARSE_LOCATION`·`CAMERA`·`INTERNET`/`ACCESS_NETWORK_STATE` 행에 앱 이름 추가 및 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에 1.0.0 추가), 홈·허브 아웃도어·GPS 카드·JSON-LD 51번·역방향 링크·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.

## 도토리 종일 녹음·받아쓰기, 피아노 MIDI 변환 출시 준비 (2026-12-23)

`apps/voicelog/`·`apps/pianomidi/`(한·영, 출시 예정 상태), 홈·허브 소리·음악 카드, JSON-LD 52·53번, 역방향 링크, `llms.txt`, sitemap 을 함께 추가했다. 출시된 형제 앱의 배너가 `apps/<키>/` 를 여는데 `voicelog` 주소가 404 였고, `pianomidi` 도 다음 형제 앱 출시부터 같은 문제가 생기기 때문이다. `voicelog` 처리방침은 12-20 에 이미 있었고 샷 4장은 `_media/screenshot/voicelog/` 에서 뽑았다. `pianomidi` 는 처리방침 `#privacy-pianomidi` 를 새로 넣고(권한 표 행에 이름 추가) 샷 5장과 오프라인 변환 문답은 2026-12-24 에 추가했다. 두 앱 모두 1.0.0 은 하우스 배너만 쓴다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.

**2026-12-24 `pianomidi` 출시 반영.** 로그아웃 Play 한·영 `200`(1.0.0)과 Console 프로덕션 활성(178개 국가/지역)을 확인하고 홈 2·제품 페이지 2(배지·상태 행·상표 고지·JSON-LD)·허브 2(샷 2장)의 출시 예정 표시를 바꿨다. 공용 QR·한영 배너·하우스 광고 목록(판 14, `pianomidi` 추가)·`llms.txt` 를 함께 갱신했다. 매뉴얼과 이 앱을 CTA 로 두는 블로그 글은 없다.

**2026-12-26 `voicelog` 출시 반영.** 로그아웃 Play 한·영 `200`(1.0.0)과 Console 프로덕션 활성(178개 국가/지역, 미게시 변경 없음)을 확인하고 홈 2·제품 페이지 2(배지·상태 행·상표 고지·JSON-LD)·허브 2(샷 2장)의 출시 예정 표시를 바꿨다. 공용 QR·한영 배너·`llms.txt`·sitemap 날짜(손댄 6개 URL)를 함께 갱신했다. 하우스 광고 목록에는 판 15 부터 이미 들어 있다. 한·영 홍보글(`blog/products/voice-activated-recorder-transcription-app/`)을 함께 실었다. 매뉴얼은 없다.

## 도토리 노래 반주 만들기 출시 준비 (2026-12-23)

`apps/vocal/`·`ko/apps/vocal/` 제품 페이지(출시 예정 상태, 샷 5장 `assets/shots/vocal/` — 원본 `_media/screenshot/vocal/` 의 `01-backing`·`02-key-speed`·`03-loop`·`04-start-early`·`06-save-share`), 처리방침 `#privacy-vocal`(한·영, 권한 표 `FOREGROUND_SERVICE_MEDIA_PLAYBACK` 행 신설, `FOREGROUND_SERVICE`·`INTERNET`/`ACCESS_NETWORK_STATE` 행과 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에 앱 이름 추가), 홈·허브 소리·음악 카드·JSON-LD 54번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. 실제 가수·곡명·앨범 그림을 쓰지 않고, 권리가 있는 음원만 쓰라는 안내를 FAQ 에 둔다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.


**2026-12-24 출시 반영.** 로그아웃 Play 한·영 `200`(1.0.0)과 Console 프로덕션 활성(178개 국가/지역)을 확인하고 홈 2·제품 페이지 2(배지·상태 행·상표 고지·JSON-LD)·허브 2(샷 2장)의 출시 예정 표시를 바꿨다. 공용 QR·한영 배너·하우스 광고 목록(판 13, `vocal`·`kalimba`·`voicelog` 추가)·`llms.txt`·sitemap 을 함께 갱신했다. 매뉴얼과 이 앱을 CTA 로 두는 블로그 글은 없다.

## 도토리 칼림바 악보 만들기 출시 준비 (2026-12-24)

`apps/kalimba/`·`ko/apps/kalimba/` 제품 페이지(출시 예정 상태, 샷 4장은 2026-12-24 추가), 처리방침 `#privacy-kalimba`(한·영, `INTERNET`/`ACCESS_NETWORK_STATE`·`FOREGROUND_SERVICE` 행과 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에 앱 이름 추가), 홈·허브 소리·음악 카드·JSON-LD 55번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. "정확한 변환"·"어떤 악보든"·최신 가요 제공은 쓰지 않는다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.

**2026-12-24 출시 반영.** 로그아웃 Play 한·영 `200`(1.0.0)과 Console 프로덕션 활성(178개 국가/지역)을 확인하고 홈 2·제품 페이지 2(배지·상태 행·상표 고지·JSON-LD)·허브 2(샷 2장)의 출시 예정 표시를 바꿨다. 공용 QR·한영 배너·`llms.txt` 를 함께 갱신했다. 하우스 광고 목록은 판 13에 이미 들어 있다. 매뉴얼은 없다. 홍보글 `sheet-music-to-kalimba-tabs` 한·영을 같은 날 사이트·네이버·Blogger·Medium 에 발행했다(주소는 `blogger` 저장소 `publish-ledger.json`). 같은 날 1.0.1 재배포에 맞춰 제품 페이지의 공유 문구(PDF·그림)와 외부 광고 미사용 범위("1.0.1까지")를 고치고, `assets/shots/kalimba/` 12장(네이버용 `half/` 5장 포함 재생성)과 `assets/shots/sheetplayer/` 의 01-home·02-review 를 새 화면으로 바꿨다.

## 도토리 잡음 제거 출시 준비 (2026-12-24)

`apps/denoise/`·`ko/apps/denoise/` 제품 페이지(출시 예정 상태, 샷 5장 `assets/shots/denoise/` — 원본 `_media/screenshot/denoise/` 의 `01-compare`·`02-before-after`·`03-strength`·`04-video-save`·`05-home`), 처리방침 `#privacy-denoise`(한·영, `INTERNET`/`ACCESS_NETWORK_STATE`·`FOREGROUND_SERVICE` 행과 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에 앱 이름 추가), 홈·허브 소리·음악 카드·JSON-LD 56번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. 받아쓰기 향상, 음악·노래용, "완벽한 제거"는 쓰지 않는다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.

**2026-12-24 출시 반영.** 로그아웃 Play 한·영 `200`(1.0.0)을 확인하고 홈 2·제품 페이지 2(배지·상태 행·상표 고지)·허브 2(샷 2장)의 출시 예정 표시를 바꿨다. 공용 QR·YouTube 용 QR·한영 배너·`llms.txt` 를 함께 갱신하고, 하우스 광고 목록을 판 15(57개)로 올려 이 앱을 넣었다. 매뉴얼은 없다. 홍보글 `voice-recording-noise-remover-app` 한·영을 사이트에 함께 싣는다.

## 도토리 음정·음역대 측정기 출시 준비 (2026-12-26)

`apps/vocalpitch/`·`ko/apps/vocalpitch/` 제품 페이지(출시 예정 상태, 샷 5장 `assets/shots/vocalpitch/` — 원본 `_media/screenshot/vocalpitch/` 의 `01-live`·`02-compare`·`03-range`·`04-target`·`05-saved` 에서 아래 제스처 막대 63px 을 뺐다), 처리방침 `#privacy-vocalpitch`(한·영, `RECORD_AUDIO`·`INTERNET`/`ACCESS_NETWORK_STATE`·`FOREGROUND_SERVICE` 행과 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에 앱 이름 추가), 홈·허브 소리·음악 카드·JSON-LD 57번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. "가장 정확한", 점수·발성 교정, 가수와의 비교는 쓰지 않는다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.

## 도토리 시계 오차 측정기 출시 준비 (2026-12-26)

`apps/timegrapher/`·`ko/apps/timegrapher/` 제품 페이지(출시 예정 상태, 샷 7장 `assets/shots/timegrapher/` — 원본 `_media/screenshot/timegrapher/`), 처리방침 `#privacy-timegrapher`(한·영, `RECORD_AUDIO`·`VIBRATE`·`INTERNET`/`ACCESS_NETWORK_STATE`·`FOREGROUND_SERVICE` 행과 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에 앱 이름 추가), 홈·허브 일상 도구 카드·JSON-LD 58번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. 전용 측정기 대체, 쿼츠·스마트워치 지원, 진폭 측정, 조건 없는 정확도 수치는 쓰지 않는다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.

## 도토리 색온도·플리커 측정기 출시 준비 (2026-12-26)

`apps/flicker/`·`ko/apps/flicker/` 제품 페이지(출시 예정 상태, 샷 5장 `assets/shots/flicker/` — 원본 `_media/screenshot/flicker/` 의 `01-measure`·`02-bulb`·`03-shutter`·`04-compare`·`07-calibrate`), 처리방침 `#privacy-flicker`(한·영, `CAMERA`·`INTERNET`/`ACCESS_NETWORK_STATE`·`FOREGROUND_SERVICE` 행과 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에 앱 이름 추가), 홈·허브 카메라·스캔 카드·JSON-LD 59번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. 시력 보호·두통 예방, "플리커 프리" 인증, 전문 측정기 대체, 최초·유일은 쓰지 않는다. 2026-12-28 에 로그아웃 Play `200`(한·영)을 확인하고 홈 2·허브 2·제품 2 의 `badge soon` 을 Play 링크로 바꿨다. `llms.txt`·JSON-LD 설치 주소·공용 QR·블로그 배너·하우스 광고 목록·한·영 소개글(`blog/products/check-light-color-temperature-flicker/`)도 함께 반영했다.

## 도토리 강아지 짖음 녹음 출시 준비 (2026-12-26)

`apps/dogbark/`·`ko/apps/dogbark/` 제품 페이지(출시 예정 상태, 샷 5장 `assets/shots/dogbark/` — 원본 `_media/screenshot/dogbark/` 의 `02-clips`·`01-result`·`03-timeline`·`05-stopped`·`04-precheck` 에서 아래 내비게이션 막대 120px 을 뺐다), 처리방침 `#privacy-dogbark`(한·영, `RECORD_AUDIO`·`INTERNET`/`ACCESS_NETWORK_STATE`·`FOREGROUND_SERVICE`·`POST_NOTIFICATIONS`·`FOREGROUND_SERVICE_MICROPHONE` 행과 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에 앱 이름 추가), 홈·허브 소리·음악 카드·JSON-LD 60번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. 짖음 100% 구분, 우리 강아지만 구분, 분리불안 진단·치료, 실시간 원격 알림, 법적 증거는 쓰지 않는다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.

## 도토리 음성 프롬프터 출시 준비 (2026-12-26)

`apps/prompter/`·`ko/apps/prompter/` 제품 페이지(출시 예정 상태, 샷 5장 `assets/shots/prompter/` — 원본 `_media/screenshot/prompter/` 의 `01-follow`·`02-result`·`03-mirror`·`04-modes`·`06-edit` 에서 `02`·`06` 은 아래 내비게이션 막대 120px, 전체 화면인 나머지는 위 120px 을 뺐다), 처리방침 `#privacy-prompter`(한·영, `CAMERA`·`RECORD_AUDIO`·`WRITE_EXTERNAL_STORAGE`·`INTERNET`/`ACCESS_NETWORK_STATE`·`FOREGROUND_SERVICE` 행과 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에 앱 이름 추가), 홈·허브 카메라·스캔 카드·JSON-LD 61번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. 유일한 무료, 완벽하게 따라감, 모든 폰의 음성 인식, 녹화 길이 무제한, 완전 오프라인, 광고 없음은 쓰지 않는다. 2026-12-28 에 로그아웃 Play `200`(한·영)을 확인하고 홈 2·허브 2·제품 2 의 `badge soon` 을 Play 링크로 바꿨다. `llms.txt`·JSON-LD 설치 주소·공용 QR·하우스 광고 목록도 함께 반영했다.

## 도토리 노래 코드 따기 출시 준비 (2026-12-26)

`apps/chord/`·`ko/apps/chord/` 제품 페이지(출시 예정 상태, 샷 5장 `assets/shots/chord/` — 원본 `_media/screenshot/chord/` 의 `01-flow`·`02-fix`·`03-loop`·`04-capo`·`06-save`), 처리방침 `#privacy-chord`(한·영, `INTERNET`/`ACCESS_NETWORK_STATE`·`FOREGROUND_SERVICE`·`FOREGROUND_SERVICE_MEDIA_PLAYBACK` 행과 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에 앱 이름 추가), 홈·허브 소리·음악 카드·JSON-LD 62번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. 정확도 숫자, 완벽한 악보, 모든 노래, 유일, 다른 앱과의 비교, 7화음·타브·가사, 유튜브·스트리밍 지원, 완전 오프라인, 광고 없음은 쓰지 않는다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.

## 도토리 사다리타기·돌림판 뽑기 출시 준비 (2026-12-27)

`apps/randompicker/`·`ko/apps/randompicker/` 제품 페이지(출시 예정 상태, 샷 5장 `assets/shots/randompicker/` — 원본 `_media/screenshot/randompicker/` 의 `01-archery`~`05-slips`), 처리방침 `#privacy-randompicker`(한·영, `INTERNET`/`ACCESS_NETWORK_STATE`·`VIBRATE` 행과 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에 앱 이름 추가), 홈·허브 생활 도구 카드·JSON-LD 63번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 1.0.0 은 하우스 배너만 쓰고 외부 광고 네트워크를 쓰지 않는다 — AdMob 을 연결하면 제품 페이지 광고 문구와 처리방침 AD_ID·ADSERVICES 제외 목록을 고친다. 유일·최초, 카지노·베팅·돈내기 연상, 실제 활쏘기 훈련 효과, 결과 조작 기능, 광고 없음은 쓰지 않는다. 스토어 URL 이 200 이 되면 `badge soon` 을 교체한다.

## 도토리 동영상·사진 용량 줄이기 출시 준비 (2026-12-30)

`apps/compress/`·`ko/apps/compress/` 제품 페이지(출시 예정 상태, 샷 6장 `assets/shots/compress/` — 원본 `_media/screenshot/compress/` 의 `01-target`~`06-done`), 처리방침 `#privacy-compress`(한·영, `WRITE_EXTERNAL_STORAGE`·`INTERNET`/`ACCESS_NETWORK_STATE`·`FOREGROUND_SERVICE`·`POST_NOTIFICATIONS`·`WAKE_LOCK` 행에 추가하고 `FOREGROUND_SERVICE_MEDIA_PROCESSING`/`DATA_SYNC` 행을 새로 만듦), 홈·허브 생활 도구 카드·JSON-LD 64번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 1.0.0 부터 Google AdMob 배너를 쓰므로 `AD_ID`·`ACCESS_ADSERVICES_*` 제외 목록에는 넣지 않는다. 화질 손실 없음, ZIP 압축, MP3 저장, 정확히 같은 크기, 확대·움직이는 GIF 지원을 약속하는 문구는 쓰지 않는다. 2026-12-31 에 로그아웃 Play `200`(한·영)을 확인하고 홈 2·허브 2·제품 2 의 `badge soon` 을 Play 링크로 바꿨다. `llms.txt`(`## Media Tools`)·JSON-LD 설치 주소·상표 고지·공용 QR 도 함께 갱신했다. 1.0.2 는 Android 8~11 에서 동영상·음악 줄이기가 꺼져서 1.0.3 이 공개된 뒤에 이 변경을 올린다.

## 도토리 음악 잡음 제거 출시 준비 (2026-12-30)

`apps/musicdenoise/`·`ko/apps/musicdenoise/` 제품 페이지(출시 예정 상태, 샷 5장 `assets/shots/musicdenoise/` — 원본 `_media/screenshot/musicdenoise/`), 처리방침 `#privacy-musicdenoise`(한·영, `INTERNET`/`ACCESS_NETWORK_STATE` 행에 앱 이름 추가), 홈·허브 소리·음악 카드·JSON-LD 65번·역방향 링크·`llms.txt`·sitemap 을 함께 추가했다. 이 앱은 1.0.0 부터 Google AdMob 배너를 쓰므로 `AD_ID`·`ACCESS_ADSERVICES_*` 행의 1.0.0 제외 목록에 넣지 않는다. 모델을 쓰지 않으니 AI 라고 쓰지 않고, 박수·말소리 제거, 음질 향상, 복원, 테이프 옮기기, 유일·최고는 쓰지 않는다. 2026-12-30 에 로그아웃 Play `200`(한·영)을 확인하고 홈 2·허브 2·제품 2 의 `badge soon` 을 Play 링크로 바꿨다. `llms.txt`·JSON-LD 설치 주소·공용 QR·하우스 광고 목록도 함께 반영했고, `apps/denoise/`(한·영)의 맞지 않는 상황에 이 앱 링크를 넣었다.
