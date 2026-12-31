# 유린의 18평 & 데일리룩 — 잡지형 룩북 (GitHub Pages 배포용)

- **상태**: 배포·라이브 검증 완료 (2026-12-31 갱신) — GitHub Pages 라이브, 최상단 `01 출근룩 — 미쏘 7종 겨울 출근길 풀 코디` 추가
- **라이브 URL**: https://ishild21.github.io/yurin-lookbook/
- **리포**: https://github.com/ishild21/yurin-lookbook (public, `main` + `gh-pages` 동일 내용, Pages source = `gh-pages` /)
- **경로**: `downloads/yurin_lookbook_site/`
- **성격**: 정적 1페이지(HTML + CSS + JS 인라인 + 이미지). 빌드 도구·서버 불필요, `index.html` 하나와 `assets/` 폴더만 있으면 그대로 GitHub Pages에 올라감.

## 파일 구성

| 파일 | 설명 | 규격 |
|---|---|---|
| `index.html` | 룩북 본문 (헤더·카테고리 탭 · 카드 5세트 · 푸터, CSS/JS 인라인) | — |
| `assets/avatar.jpg` | 헤더 원형 프로필 썸네일 (홈카페 커버 얼굴 크롭) | 720×720, JPG q82 |
| `assets/mixxo_cover.jpg` | 01 출근룩 커버 — 미쏘 7종 풀 코디 전신샷 | 720×900, JPG q82 |
| `assets/mixxo_detail_bag.jpg` | 01 출근룩 디테일 — 열어 입은 코트·W 목걸이·토트백 | 720×900, JPG q82 |
| `assets/mixxo_detail_jewelry.jpg` | 01 출근룩 디테일 — W 목걸이·와이어 써클 손목시계 근접샷 | 720×900, JPG q82 |
| `assets/cafe_cover.jpg` | 02 카페룩 커버 | 720×900, JPG q82 |
| `assets/cafe_detail.jpg` | 02 카페룩 디테일 | 720×900, JPG q82 |
| `assets/homecafe_cover.jpg` | 03 집순이 커버 | 720×900, JPG q82 |
| `assets/homecafe_detail.jpg` | 03 집순이 디테일 (거실 풀샷) | 720×900, JPG q82 |
| `assets/home_cover.jpg` | 04 홈트 커버 (거울 셀카) | 720×900, JPG q82 |
| `assets/home_detail.jpg` | 04 홈트 디테일 | 720×900, JPG q82 |
| `assets/living_furniture.jpg` | 05 가구 — 18평 거실(무빙 스탠드 TV·2인 소파·원형 테이블) | 720×900, JPG q82 |
| `assets/bedroom_furniture.jpg` | 05 가구 — 18평 침실(저상형 원목 침대 프레임) | 720×405, JPG q82 |
| `README.md` | 이 문서 | — |

- 원본: `downloads/yurin_looks/outdoor_cafe_1230_cloudy/`, `homecafe_stage2_1230/`, `hometraining_2pack_1230/` 의 1080×1350 PNG → 720px 폭 LANCZOS 리사이즈 → `quality=82, optimize, progressive` JPG. 가구 2장은 `homecafe_stage2_1230/03_ig_living_wide.png`(1080×1350 → 720×900)와 `yurin_home_18py_bedroom_v4.png`(1344×756 → 720×405). 출근룩 3장은 `downloads/yurin_looks/v4_mixxo_7piece_look_1231/01_fullbody_cover_4x5.png` · `02_open_coat_bag_4x5.png` · `03_jewelry_watch_closeup_4x5.png`(1080×1350 → 720×900).
- 전체 assets 용량: 약 **1.2 MB** (12개 파일, 전부 720px 폭 JPG q82). 첫 화면 로딩분(avatar + mixxo_cover + HTML)은 약 245 KB(나머지 이미지는 `loading="lazy"`).

## 디자인 사양

- **팔레트**: 웜 크림 `#F8F5F0` · 아이보리 카드 `#FFFFFF` · 차콜 텍스트 `#22201D` · 세이지/토프 서브 `#7A7268`
- **폰트**: Pretendard Variable (jsDelivr CDN) → 실패 시 `-apple-system / Apple SD Gothic Neo / Noto Sans KR / Malgun Gothic` 폴백
- **레이아웃**: 모바일 390px 최우선 단일 컬럼(최대 480px), 데스크톱은 중앙 정렬 + 페이지 섀도
- **카테고리 탭**: `전체 · 출근룩 · 카페룩 · 집순이 · 홈트 · 가구` (6개 알약, 390px에서 1줄 · 가로 넘침 0, `gap:6px` / 좌우 패딩 16px / `font-size:13px`, 420px 이하에서는 `gap:4px`·`font-size:12px`로 축소) — 카드 5장을 DOM에 미리 렌더 후 `hidden` 토글만 하므로 전환 시 깜빡임/재로딩 0. 탭바는 상단 sticky. JS 꺼져도 전체 5장이 그대로 보임.
- **카드 구성**: `SHOP THE LOOK · 0N` + 카테고리 칩 → 제목 → 한 줄 소개 → (출근룩은) 세트 합계 칩 → 화보(커버 + 디테일) → 아이템 목록(상품명 + 색상 + `쿠팡 보기 →` 버튼, 출근룩은 관측가 표시) → 가격 안내 문구

## 상품·제휴 링크 (전부 `lptag AF6582979`, `target="_blank" rel="noopener noreferrer nofollow"`)

| 룩 | 코드 | 상품명 (노출 색상 · 관측가) | 링크 |
|---|---|---|---|
| 01 출근룩 | 01 | 미쏘 울블렌디드 테일러드 롱코트 (Dark Gray · 모 32% 블렌드) · 86,430원 | https://link.coupang.com/a/jVs8Skr6Jh |
| 01 출근룩 | 02 | 캐럿 소프트 터치 립 터틀넥 티셔츠 (블랙) · 7,480원 | https://link.coupang.com/a/jVunXRR1xI |
| 01 출근룩 | 03 | 가비진 와이드 밴딩 슬랙스 (블랙) · 17,880원 | https://link.coupang.com/a/jVuwSwX7rE |
| 01 출근룩 | 04 | 단골언니 스판 모어댄 앵클부츠 5cm (스웨이드블랙) · 32,800원 | https://link.coupang.com/a/jVuy9iKLpk |
| 01 출근룩 | 05 | 맥끌라니 916카밀 토트앤 숄더백 (블랙 · 인조가죽 100%) · 45,860원 | https://link.coupang.com/a/jVuBlCAEQm |
| 01 출근룩 | 06 | 피어니스트 패션 W 목걸이 (실버 톤 메탈) · 9,000원 | https://link.coupang.com/a/jVuMMxETPE |
| 01 출근룩 | 07 | 비아워게스트 와이어 써클 팔찌 손목시계 (실버 톤) · 8,900원 | https://link.coupang.com/a/jVuFP3xMXY |
| 02 카페룩 | A06 | 피어니스트 크롭 뽀글이 후리스 (아이보리) | https://link.coupang.com/a/jQvlnkg2ay |
| 02 카페룩 | A01 | 유어오브제 여성 부츠컷 레깅스 (블랙) | https://link.coupang.com/a/jQs6RCq8xE |
| 03 집순이 | ITEM 1 | YOUPAN 도톰한 극세사 담요 (아이보리 체크) | https://link.coupang.com/a/jSxkCdRGP6 |
| 03 집순이 | ITEM 2 | IRENE 우드 테이블 스탠드 무드등 (린넨갓) | https://link.coupang.com/a/jTyQLpGiDk |
| 03 집순이 | ITEM 3 | 곰돌이 뭉툭 머그컵 세트 (1세트) | https://link.coupang.com/a/jTyUez7wmi |
| 04 홈트 | ITEM 1 | 데이로리 스판덱스 오버핏 긴팔 (그레이) | https://link.coupang.com/a/jTgDcu8bBs |
| 04 홈트 | ITEM 2 | 에이플심플 여성 기모 조거팬츠 (블랙) | https://link.coupang.com/a/jTgAsQlf3s |
| 05 가구 | ITEM 1 | 위드라이프 구글 32인치 무빙라이프 (삼탠바이미류) | https://link.coupang.com/a/jTE9d6bPS8 |
| 05 가구 | ITEM 2 | 퍼리든 몽듀 패브릭 2인 소파 + 쿠션 + 스툴 (아이보리) | https://link.coupang.com/a/jTFbKKOHa8 |
| 05 가구 | ITEM 3 | 우드레이 소노 원형 원목 테이블 (화이트+우드) | https://link.coupang.com/a/jTFd6qrBPU |
| 05 가구 | ITEM 4 | 저상형 접이식 원목 침대 깔판 프레임 (슈퍼싱글) | https://link.coupang.com/a/jTFgo7zfWK |

- 01 출근룩 7종 합계(관측가 단순 합) **208,350원** — 2026-12-31 쿠팡 판매가 추적(로우차트·타이밍·최저가) 관측 기준, 실페이지에서 변동. 원문: `downloads/yurin_products/mixxo_full_coordi_1231/FULL_COORDI_AF6582979.md` (7/7 단축 링크 `302 · lptag=AF6582979` 검증).

- 모든 상품 버튼 라벨은 `쿠팡 보기 →` 로 표기(제휴 추적은 링크의 `lptag AF6582979`로 처리 — 페이지 본문에 코드 노출 0건). `aria-label`에 상품명·"쿠팡에서 보기 (새 창)" 포함.

## 규칙 준수 체크

- 원화 가격: 기존 4개 섹션은 가격 숫자 없음 · **01 출근룩만** 브리프 지시대로 7종 관측가 + 합계 208,350원 표기, 카드 하단에 `"가격·재고는 수시 변동됩니다. 쿠팡 파트너스 추적 관측가(2026-12-31) 기준."` + 소재 고지(코트 모 32% 블렌드·가방 인조가죽 100%·목걸이 실버 톤 메탈) 병기
- 가짜 체험기 **0건** — 사용 후기·후기 체험 표현 없음(코디 설명·상품명만)
- 고양이 **0** — 이미지·문구 모두
- 외부 링크 18개 전부 `target="_blank" rel="noopener noreferrer nofollow"` (01 출근룩 7 + 기존 11)
- 대가성 고지: 헤더 + 푸터 + 카드 하단에 쿠팡 파트너스 문구
- `AI 가상인물` 배지(헤더) + 푸터 `AI 가상인물 고지`
- 푸터 `© 유린의 18평 & 데일리룩 (@hotsell2026)`
- 메타: `<title>유린의 18평 & 데일리룩</title>` + OpenGraph(`og:title`, `og:description`, `og:image`) + Twitter Card

## GitHub Pages 배포 방법 (연결 후)

1. 저장소 루트에 이 폴더 내용(`index.html`, `assets/`, `README.md`)을 올리거나, 이 폴더 자체를 Pages 소스로 지정.
   - 예: `Settings → Pages → Build and deployment → Deploy from a branch → main / (root)`
2. **절대 URL 반영 완료** (2026-12-30): `og:image` / `twitter:image` → `https://ishild21.github.io/yurin-lookbook/assets/cafe_cover.jpg`, `og:url` → `https://ishild21.github.io/yurin-lookbook/`
3. 배포 후 모바일에서 `index.html` 열어 탭 4개 전환·링크 7개를 확인.

## 로컬 미리보기

```bash
cd downloads/yurin_lookbook_site
python3 -m http.server 8000
# http://localhost:8000/
```

## 검수 기록 (2026-12-30 완료 · PASS)

- 스크립트: `tmp/yurin_site/check_site.py` (정적 검증) · `tmp/yurin_site/render.py` (Playwright Chromium 렌더·탭 테스트)
- 스크린샷 사본: `downloads/yurin_lookbook_preview/`
  - `preview_mobile.png` — 390×844 뷰포트 첫 화면 (DPR 2)
  - `preview_mobile_full.png` — 390px 전체 페이지
  - `preview_tab_cafe.png` / `preview_tab_homecafe.png` / `preview_tab_homefit.png` — 탭 전환 후 화면
  - `preview_desktop.png` — 1280×900 중앙 정렬(480px 컬럼)
  - `check_report.json` / `report.json` — 검증·렌더 결과

### 2026-12-31 갱신 — 01 출근룩(미쏘 7종 풀 코디) 최상단 추가
- 카드 5장(출근룩·카페룩·집순이·홈트·가구), 탭 6개(`전체·출근룩·카페룩·집순이·홈트·가구`), 외부 링크 18개, 이미지 12장
- 라이브 검증 스크린샷: `downloads/yurin_looks/v4_mixxo_7piece_look_1231/ev_lookbook_mixxo_live.png`

### 결과 요약 (2026-12-30 기준 — 카드 4장 시점)
- 정적 검증 **PASS** (errors 0 · warnings 0): 링크 7개 전부 `_blank` + `noopener noreferrer nofollow`, 원화 숫자/퍼센트/가짜 체험/고양이/자동 DM 문구 0건, 이미지 7개 전부 720px 폭 JPEG, 모든 이미지 `alt`·`width/height` 존재, 외부 도메인은 `link.coupang.com`·`cdn.jsdelivr.net` 뿐
- 렌더 검증: 콘솔 에러 0 · 요청 실패 0 · 가로 스크롤 넘침 0 (`scrollWidth 390 = clientWidth 390`) · Pretendard Variable 로드 확인 · 이미지 7/7 정상 로드
- 탭: `카페룩`→cafe 1장, `집순이`→homecafe 1장, `홈트`→homefit 1장, `전체`→3장, active 표시 정상 · 탭바 sticky(`top:0`) 확인
- 페이지 높이 4493px(390px 기준) · 데스크톱 1280px에서 컬럼 x=400, w=480 중앙 정렬
- 전체 전송량(첫 화면): HTML 20.8KB + avatar 63KB + cafe_cover 132KB (+ Pretendard CDN)
