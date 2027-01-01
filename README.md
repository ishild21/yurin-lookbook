# 유린의 18평 & 데일리룩 — 잡지형 룩북 (GitHub Pages 배포용)

- **상태**: 배포·라이브 검증 완료 (2027-01-01 갱신) — 최상단 `01~04` **홈뷰티 PPL 4종**(다이슨 에어랩·드롱기 마그니피카 에보·로보락 S8 MaxV Ultra·LG 프라엘 써마샷) 추가, 기존 겨울 3세트(15종)·미쏘 7종 등 8세트는 `05~12`로 이동
- **라이브 URL**: https://ishild21.github.io/yurin-lookbook/
- **리포**: https://github.com/ishild21/yurin-lookbook (public, `main` + `gh-pages` 동일 내용, Pages source = `gh-pages` /)
- **경로**: `downloads/yurin_lookbook_site/`
- **성격**: 정적 1페이지(HTML + CSS + JS 인라인 + 이미지). 빌드 도구·서버 불필요, `index.html` 하나와 `assets/` 폴더만 있으면 그대로 GitHub Pages에 올라감.

## 파일 구성

| 파일 | 설명 | 규격 |
|---|---|---|
| `index.html` | 룩북 본문 (헤더·카테고리 탭 8개·카드 12세트·푸터, CSS/JS 인라인) | — |
| `assets/avatar.jpg` | 헤더 원형 프로필 썸네일 (홈카페 커버 얼굴 크롭) | 720×720, JPG q82 |
| `assets/ppl_dyson_cover.jpg` | 01 홈뷰티 — 아침 파우더룸, 다이슨 에어랩 코안다2x(세라믹 핑크+로즈 골드)를 든 유린 | 720×900, JPG q82 |
| `assets/ppl_dyson_detail.jpg` | 01 홈뷰티 디테일 — 블링크 클로즈업, 에어랩과 날리는 머리카락 | 720×900, JPG q82 |
| `assets/ppl_delonghi_cover.jpg` | 02 홈뷰티 — 주방 홈카페, 라떼 잔을 든 유린과 드롱기 마그니피카 에보 | 720×900, JPG q82 |
| `assets/ppl_delonghi_detail.jpg` | 02 홈뷰티 디테일 — 크롬 스파우트에서 유리잔으로 내려오는 에스프레소 | 720×900, JPG q82 |
| `assets/ppl_roborock_cover.jpg` | 03 홈뷰티 — 18평 거실 풀샷, 도크에 앉은 로보락 S8 MaxV Ultra | 720×900, JPG q82 |
| `assets/ppl_roborock_detail.jpg` | 03 홈뷰티 디테일 — 거실 바닥, 다가오는 로보락(작동 중) | 720×900, JPG q82 |
| `assets/ppl_pral_cover.jpg` | 04 홈뷰티 — 2700K 밤 화장대, 써마샷 헤드를 볼에 댄 유린 | 720×900, JPG q82 |
| `assets/ppl_pral_detail.jpg` | 04 홈뷰티 디테일 — 써마샷 디바이스 + 젤크림(코 아래만) | 720×900, JPG q82 |
| `assets/set1_cover.jpg` | 05 겨울룩 커버 — 한강 해돋이 화이트 롱패딩 전신 | 720×900, JPG q82 |
| `assets/set1_detail_scarf.jpg` | 05 겨울룩 디테일 — 차콜 비니·그레이 머플러·퍼 후드 | 720×900, JPG q82 |
| `assets/set1_detail_boots.jpg` | 05 겨울룩 디테일 — 크림 패딩부츠·롱패딩 밑단 | 720×900, JPG q82 |
| `assets/set2_cover.jpg` | 06 카페룩 커버 — 성수 벽돌 골목 카멜 무스탕 전신 | 720×900, JPG q82 |
| `assets/set2_detail_cafe.jpg` | 06 카페룩 디테일 — 카페 테이블·베이지 터틀넥 | 720×900, JPG q82 |
| `assets/set2_detail_earring.jpg` | 06 카페룩 디테일 — 로즈골드 웨이브 링 귀걸이 클로즈업 | 720×900, JPG q82 |
| `assets/set3_cover.jpg` | 07 파티룩 커버 — 호텔 라운지 야경 창가 아이보리 니트원피스 | 720×900, JPG q82 |
| `assets/set3_detail_pearl.jpg` | 07 파티룩 디테일 — 진주 귀걸이·담수진주 목걸이 | 720×900, JPG q82 |
| `assets/set3_detail_bag.jpg` | 07 파티룩 디테일 — 골드 큐빅 미니 토트백·스틸레토 힐 | 720×900, JPG q82 |
| `assets/mixxo_cover.jpg` | 08 겨울룩(출근길) 커버 — 미쏘 7종 풀 코디 전신샷 | 720×900, JPG q82 |
| `assets/mixxo_detail_bag.jpg` | 08 겨울룩 디테일 — 열어 입은 코트·W 목걸이·토트백 | 720×900, JPG q82 |
| `assets/mixxo_detail_jewelry.jpg` | 08 겨울룩 디테일 — W 목걸이·와이어 써클 손목시계 근접샷 | 720×900, JPG q82 |
| `assets/cafe_cover.jpg` | 09 카페룩 커버 | 720×900, JPG q82 |
| `assets/cafe_detail.jpg` | 09 카페룩 디테일 | 720×900, JPG q82 |
| `assets/homecafe_cover.jpg` | 10 집순이 커버 | 720×900, JPG q82 |
| `assets/homecafe_detail.jpg` | 10 집순이 디테일 (거실 풀샷) | 720×900, JPG q82 |
| `assets/home_cover.jpg` | 11 홈트 커버 (거울 셀카) | 720×900, JPG q82 |
| `assets/home_detail.jpg` | 11 홈트 디테일 | 720×900, JPG q82 |
| `assets/living_furniture.jpg` | 12 가구 — 18평 거실(무빙 스탠드 TV·2인 소파·원형 테이블) | 720×900, JPG q82 |
| `assets/bedroom_furniture.jpg` | 12 가구 — 18평 침실(저상형 원목 침대 프레임) | 720×405, JPG q82 |
| `README.md` | 이 문서 | — |

- 원본: `downloads/yurin_looks/outdoor_cafe_1230_cloudy/`, `homecafe_stage2_1230/`, `hometraining_2pack_1230/` 의 1080×1350 PNG → 720px 폭 LANCZOS 리사이즈 → `quality=82, optimize, progressive` JPG. 가구 2장은 `homecafe_stage2_1230/03_ig_living_wide.png`(1080×1350 → 720×900)와 `yurin_home_18py_bedroom_v4.png`(1344×756 → 720×405). 출근길 3장은 `downloads/yurin_looks/v4_mixxo_7piece_look_1231/01_fullbody_cover_4x5.png` · `02_open_coat_bag_4x5.png` · `03_jewelry_watch_closeup_4x5.png`(1080×1350 → 720×900). 신규 3세트 9장은 `downloads/yurin_looks/v4_winter_3sets_1231/set1_longpadding/01~03.png` · `set2_mustang_seongsu/01~03.png` · `set3_burgundy_party/01~03.png`(각 1080×1350 → 720×900). 홈뷰티 8장은 `downloads/yurin_looks/highticket_0101/ppl_cuts/ppl_01a_dyson_powderroom_4x5.png` · `ppl_01b_dyson_blink_4x5.png` · `ppl_02a_delonghi_homecafe_4x5.png` · `ppl_02b_delonghi_pour_4x5.png` · `ppl_03a_roborock_living_4x5.png` · `ppl_03b_roborock_floor_4x5.png` · `ppl_04a_pral_night_4x5.png` · `ppl_04b_pral_detail_4x5.png`(각 1080×1350 → 720×900).
- 전체 assets 용량: 약 **2.9 MB** (29개 파일, 전부 720px 폭 JPG q82). 첫 화면 로딩분(avatar + ppl_dyson_cover + HTML)은 약 290 KB(나머지 이미지는 `loading="lazy"`, 최상단 01 다이슨 커버만 `eager`/`fetchpriority=high`).

## 디자인 사양

- **팔레트**: 웜 크림 `#F8F5F0` · 아이보리 카드 `#FFFFFF` · 차콜 텍스트 `#22201D` · 세이지/토프 서브 `#7A7268`
- **폰트**: Pretendard Variable (jsDelivr CDN) → 실패 시 `-apple-system / Apple SD Gothic Neo / Noto Sans KR / Malgun Gothic` 폴백
- **레이아웃**: 모바일 390px 최우선 단일 컬럼(최대 480px), 데스크톱은 중앙 정렬 + 페이지 섀도
- **카테고리 탭 (8개)**: `전체 · 홈뷰티 · 겨울룩 · 카페룩 · 파티룩 · 집순이 · 홈트 · 가구` — 신규 `홈뷰티`(data-filter `beauty`) 탭을 `전체` 바로 뒤에 추가. 390px에서 8개 1줄 · 가로 넘침 0(각 42px, `gap:4px` / 좌우 패딩 12px / `font-size:12px`, 420px 이하 규칙) — 카드 12장을 DOM에 미리 렌더 후 `hidden` 토글만 하므로 전환 시 깜빡임/재로딩 0. 탭바는 상단 sticky. JS 꺼져도 전체 12장이 그대로 보임.
- **카드 순서/카테고리**: 01 홈뷰티(다이슨 에어랩) · 02 홈뷰티(드롱기 마그니피카 에보) · 03 홈뷰티(로보락 S8 MaxV Ultra) · 04 홈뷰티(LG 프라엘 써마샷) · 05 겨울룩(한강 해돋이 화이트 롱패딩) · 06 카페룩(성수 카멜 무스탕) · 07 파티룩(호텔 라운지 아이보리 니트원피스) · 08 겨울룩(미쏘 7종 출근길) · 09 카페룩(흐린 날 서울) · 10 집순이 · 11 홈트 · 12 가구
- **카드 구성**: `SHOP THE LOOK · 0N` + 카테고리 칩 → 제목 → 한 줄 소개 → 관측가 칩(홈뷰티 4종은 단품 가격 + 평점·로켓 / 05~08은 세트 합계) → 화보(홈뷰티·카페룩·집순이·홈트·가구는 2장, 05~08은 3장) → 아이템 목록(상품명 + 색상 + `쿠팡 보기 →` 버튼) → 가격·관측 기준 안내 문구
- **헤더 키커**: `WINTER · 2027` (2027-01-01 갱신)

## 상품·제휴 링크 (전부 `lptag AF6582979`, `target="_blank" rel="noopener noreferrer nofollow"`)

### 01~04 홈뷰티 · 유린 v4 18평 홈 고단가 PPL 4종 (2027-01-01)

| # | 상품명 (노출 색상 · 관측가) | 링크 | 평점 |
|---|---|---|---|
| 01 | 다이슨 에어랩 코안다2x 멀티 스타일러 앤 드라이어 492466-01 (세라믹 핑크 + 로즈 골드) · 779,000원 · 로켓배송 | https://link.coupang.com/a/jWW3pA9GTc | 5.0 (623) |
| 02 | 드롱기 마그니피카 에보 전자동 커피머신 KRECAM290.81.TB (그라파이트) · 1,059,270원 · 1/1 −79,730원(7%↓) · 로켓배송 | https://link.coupang.com/a/jWW6iAv2g8 | 5.0 (345) |
| 03 | 로보락 S8 MaxV Ultra 로봇청소기 S82USV (화이트) · 1,390,970원 · 로켓배송 | https://link.coupang.com/a/jWW8Auq3We | 5.0 (1,483) |
| 04 | LG 프라엘 고주파 써마샷 디바이스 + 탄력 케어 젤크림 2종, 1세트 (화이트/블랙) · 521,130원 · 로켓배송 | https://link.coupang.com/a/jWXaXnWTgO | 5.0 (143) |

- 원문·캡션·QA: `downloads/yurin_looks/highticket_0101/ppl_cuts/products_ppl.json` · `CAPTIONS_PPL_4.md` · `QA_NOTES_PPL_4.md`
- 가격·평점·로켓 표기는 **2027-01-01 14:00~14:20 KST 로우차트 관측값**(쿠팡 실페이지 403 차단으로 직접 확인 불가)이며 각 카드 하단에 `가격·재고는 수시 변동됩니다. 쿠팡 파트너스 추적 관측가(2027-01-01) 기준.` 안내 + 평점·로켓 표기 출처 문구를 병기함. 발행 전 재확인 필요.
- 4종은 **2027-01-01 15:49 기준 Threads 발행 전**이며 룩북에는 "아직 내 것은 아니다" 화법 없이 상품 정보만 실었다(거짓 체험 0건).

### 05 겨울룩 · 한강 해돋이 화이트 롱패딩 산책룩 — 5종 합계 97,080원

| # | 상품명 (노출 색상 · 관측가) | 링크 |
|---|---|---|
| 01 | 루스리더 여성 오리털 롱패딩 허리끈 M489 (화이트/크림) · 45,000원 · 평점 미확인 | https://link.coupang.com/a/jVS2UgLJ3Q |
| 02 | ESTMOVE 남녀공용 비니 울 니트 털모자 (차콜) · 7,690원 | https://link.coupang.com/a/jVS07Pvgse |
| 03 | 수스다 베이직 파시미나 소프트 머플러 (그레이) · 5,900원 | https://link.coupang.com/a/jVSWL6vs3o |
| 04 | 라블 여성용 크리미 패딩 방한부츠 (크림/베이지) · 21,090원 | https://link.coupang.com/a/jVSYlVhkXI |
| 05 | 프롬헤븐 루샌 퀼팅 여성 미니 크로스백 (화이트) · 17,400원 | https://link.coupang.com/a/jVSZF1Jn4K |

### 06 카페룩 · 성수 카페 카멜 무스탕 데이트룩 — 5종 합계 104,700원

| # | 상품명 (노출 색상 · 관측가) | 링크 |
|---|---|---|
| 01 | ANYOU 여성용 무스탕 융과 도톰 모피 일체형 루즈핏 코트 기모 도톰 코트 (카멜) · 31,800원 · 평점 미확인 | https://link.coupang.com/a/jVS6mnqA20 |
| 02 | 베이뮤 여성 니트 터틀넥 하이넥 목폴라 (베이지/타우프) · 17,700원 · 평점 미확인 | https://link.coupang.com/a/jVTaVZfVFA |
| 03 | 여리진 여성용 기장선택! 숏기장/롱기장 밴딩 쫀쫀 스판 일자 핀턱 와이드 바지 (블랙) · 15,900원 · 평점 미확인 | https://link.coupang.com/a/jVTdCEV8O4 |
| 04 | 프롬헤븐 여성용 로메오 미니 토트 크로스백 C518 (다크그레이) · 18,400원 | https://link.coupang.com/a/jVTfaYrsse |
| 05 | 엘르악세사리 여성용 14K 웨이브 링 원터치 귀걸이 ELGPEE433 (로즈골드) · 20,900원 | https://link.coupang.com/a/jVTgQq6Tsa |

### 07 파티룩 · 호텔 라운지 아이보리 니트원피스 룩 — 5종 합계 124,880원

| # | 상품명 (노출 색상 · 관측가) | 링크 |
|---|---|---|
| 01 | 타니즈 에투 벨티드 플리츠 니트 롱원피스 (아이보리/크림) · 24,900원 | https://link.coupang.com/a/jVTipUJXlQ |
| 02 | 여성용 볼록하트 진주귀걸이 데이트 웨딩 하객 본식 (펄 화이트) · 9,400원 | https://link.coupang.com/a/jVTk0ODcCy |
| 03 | 순은 담수진주 은목걸이 white pearl necklace (실버 체인 + 화이트 진주) · 44,100원 | https://link.coupang.com/a/jVToShQ43U |
| 04 | Jerac 여성 큐빅 손가방 보석장식 골드 미니 토트백 plp2291 (샴페인 골드) · 26,770원 · 평점 미확인 | https://link.coupang.com/a/jVTqwENRuu |
| 05 | 타니즈 아로 꼬임 여성용 스틸레토 힐 하이힐 펌프스 (6cm) (블랙) · 19,710원 · 평점 미확인 | https://link.coupang.com/a/jVTsQm2iLA |

### 08 겨울룩 · 미쏘 7종 겨울 출근길 풀 코디 — 7종 합계 208,350원

| # | 상품명 (노출 색상 · 관측가) | 링크 |
|---|---|---|
| 01 | 미쏘 울블렌디드 테일러드 롱코트 (Dark Gray · 모 32% 블렌드) · 86,430원 | https://link.coupang.com/a/jVs8Skr6Jh |
| 02 | 캐럿 소프트 터치 립 터틀넥 티셔츠 (블랙) · 7,480원 | https://link.coupang.com/a/jVunXRR1xI |
| 03 | 가비진 와이드 밴딩 슬랙스 (블랙) · 17,880원 | https://link.coupang.com/a/jVuwSwX7rE |
| 04 | 단골언니 스판 모어댄 앵클부츠 5cm (스웨이드블랙) · 32,800원 | https://link.coupang.com/a/jVuy9iKLpk |
| 05 | 맥끌라니 916카밀 토트앤 숄더백 (블랙 · 인조가죽 100%) · 45,860원 | https://link.coupang.com/a/jVuBlCAEQm |
| 06 | 피어니스트 패션 W 목걸이 (실버 톤 메탈) · 9,000원 | https://link.coupang.com/a/jVuMMxETPE |
| 07 | 비아워게스트 와이어 써클 팔찌 손목시계 (실버 톤) · 8,900원 | https://link.coupang.com/a/jVuFP3xMXY |

### 09 카페룩 · 10 집순이 · 11 홈트 · 12 가구 (가격 미표기)

| 룩 | 코드 | 상품명 (노출 색상) | 링크 |
|---|---|---|---|
| 09 카페룩 | A06 | 피어니스트 크롭 뽀글이 후리스 (아이보리) | https://link.coupang.com/a/jQvlnkg2ay |
| 09 카페룩 | A01 | 유어오브제 여성 부츠컷 레깅스 (블랙) | https://link.coupang.com/a/jQs6RCq8xE |
| 10 집순이 | ITEM 1 | YOUPAN 도톰한 극세사 담요 (아이보리 체크) | https://link.coupang.com/a/jSxkCdRGP6 |
| 10 집순이 | ITEM 2 | IRENE 우드 테이블 스탠드 무드등 (린넨갓) | https://link.coupang.com/a/jTyQLpGiDk |
| 10 집순이 | ITEM 3 | 곰돌이 뭉툭 머그컵 세트 (1세트) | https://link.coupang.com/a/jTyUez7wmi |
| 11 홈트 | ITEM 1 | 데이로리 스판덱스 오버핏 긴팔 (그레이) | https://link.coupang.com/a/jTgDcu8bBs |
| 11 홈트 | ITEM 2 | 에이플심플 여성 기모 조거팬츠 (블랙) | https://link.coupang.com/a/jTgAsQlf3s |
| 12 가구 | ITEM 1 | 위드라이프 구글 32인치 무빙라이프 (삼탠바이미류) | https://link.coupang.com/a/jTE9d6bPS8 |
| 12 가구 | ITEM 2 | 퍼리든 몽듀 패브릭 2인 소파 + 쿠션 + 스툴 (아이보리) | https://link.coupang.com/a/jTFbKKOHa8 |
| 12 가구 | ITEM 3 | 우드레이 소노 원형 원목 테이블 (화이트+우드) | https://link.coupang.com/a/jTFd6qrBPU |
| 12 가구 | ITEM 4 | 저상형 접이식 원목 침대 깔판 프레임 (슈퍼싱글) | https://link.coupang.com/a/jTFgo7zfWK |

- 05~08 합계는 전부 **2026-12-31 쿠팡 판매가 추적(로우차트·최저가) 관측가 단순 합**이며 실페이지에서 변동. 05~07 원문: `downloads/yurin_looks/v4_winter_3sets_1231/QA_NOTES.md` (15/15 단축 링크 `302 · lptag=AF6582979 · ctag=<상품ID>` 검증, `links_verify.txt`). 08 원문: `downloads/yurin_products/mixxo_full_coordi_1231/FULL_COORDI_AF6582979.md` (7/7 검증).
- **평점 미확인 6종**: 05 루스리더 롱패딩 · 06 ANYOU 무스탕/베이뮤 터틀넥/여리진 슬랙스 · 07 Jerac 클러치/타니즈 힐 — 각 카드 하단 안내에 명시. 소재·혼용률 단정 표현은 상품명 인용 외 없음.
- 모든 상품 버튼 라벨은 `쿠팡 보기 →` 로 표기(제휴 추적은 링크의 `lptag AF6582979`로 처리 — 페이지 본문에 코드 노출 0건). `aria-label`에 상품명·"쿠팡에서 보기 (새 창)" 포함.

## 규칙 준수 체크

- 원화 가격: 09~12 섹션은 가격 숫자 없음 · **01~08만** 관측가 + (05~08은 합계) 표기, 각 카드 하단에 `"가격·재고는 수시 변동됩니다. 쿠팡 파트너스 추적 관측가(YYYY-MM-DD) 기준."` + 해당 카드 소재/평점 고지 병기 (01~04는 2027-01-01, 05~08은 2026-12-31)
- 가짜 체험기 **0건** — 사용 후기·체험 표현 없음(코디 설명·상품명만)
- 고양이 **0** — 이미지·문구 모두
- 외부 링크 37개 전부 `target="_blank" rel="noopener noreferrer nofollow"` (홈뷰티 4개 + 05~08 22개 + 09~12 11개)
- 대가성 고지: 헤더 + 푸터 + 카드 하단에 쿠팡 파트너스 문구
- `AI 가상인물` 배지(헤더) + 푸터 `AI 가상인물 고지` — `유린은 AI로 생성된 가상 인물입니다.`
- 푸터 `© 유린의 18평 & 데일리룩 (@hotsell2026)`
- 메타: `<title>유린의 18평 & 데일리룩</title>` + OpenGraph(`og:title`, `og:description`, `og:image` = `assets/set1_cover.jpg`) + Twitter Card

## GitHub Pages 배포 방법

1. 저장소 루트에 이 폴더 내용(`index.html`, `assets/`, `README.md`)을 올리거나, `main` push 후 `gh-pages`에 동일 트리 반영.
2. `Settings → Pages → Build and deployment → Deploy from a branch → gh-pages / (root)`
3. **절대 URL 반영 완료**: `og:url` → `https://ishild21.github.io/yurin-lookbook/`, `og:image` / `twitter:image` → `https://ishild21.github.io/yurin-lookbook/assets/set1_cover.jpg`

## 로컬 미리보기

```bash
cd downloads/yurin_lookbook_site
python3 -m http.server 8000
# http://localhost:8000/
```

## 검수 기록

- 스크립트: `tmp/yurin_site/check_site_v3.py` (정적) · `tmp/yurin_site/render_local_ppl.py` (로컬 390×844 Playwright) · `tmp/yurin_site/render_live_ppl.py` (라이브 390×844)
- **2027-01-01 홈뷰티 PPL 4종 추가 후**: 카드 12장, 탭 8개(390px 1줄 · overflow 0), 외부 링크 37개, 이미지 29장
  - 로컬 렌더: 깨진 이미지 0 · 4xx 0 · 콘솔 에러 0 · 가로 넘침 0(390=390) · 탭 8개 top=10 단일 행
  - **라이브(2027-01-01, `https://ishild21.github.io/yurin-lookbook/`) 390×844 모바일**: 이미지 29/29 정상(깨진 이미지 0 · 전부 720px 폭) · 4xx 0 · 요청 실패 0 · 콘솔 에러 0 · 가로 넘침 0(390=390) · 탭 8개 단일 행(top=10, 탭바 overflow 0) · 내부 코드(`AF6582979`·`lptag`·`ctag`) 노출 0 · `홈뷰티` 탭 → 카드 4장, `전체` → 12장 · 홈뷰티 4링크 `link.coupang.com` 일치(다이슨 `jWW3pA9GTc` · 드롱기 `jWW6iAv2g8` · 로보락 `jWW8Auq3We` · LG 프라엘 `jWXaXnWTgO`)
  - 라이브 검증 스크린샷: `downloads/yurin_looks/highticket_0101/ev_lookbook_ppl_live.png` (모바일 390 첫 화면) · `ev_lookbook_ppl_live_tab_beauty.png` · `ev_lookbook_ppl_live_card01~04.png` · `ev_lookbook_ppl_live_report.json` (검증 수치)
- 이전 이력: 2026-12-30 카드 4장 → 가구 추가 → 2026-12-31 01 출근룩(미쏘 7종) → 2026-12-31 01~03 겨울 3세트(15종) → 2027-01-01 01~04 홈뷰티 PPL 4종 추가(기존 8세트는 05~12)
