# 태안군 생활정보 — `taean`

충남 태안군(2읍 6면) 생활정보를 한 장에 모은 정적 사이트입니다.
`seosan-info` 지역 생활정보 사이트 공통 구조(9개 탭 · 2026-12-12 슬림화 UI)를 그대로 따릅니다.

- 주소(개통 후): `https://seosan-info.github.io/taean/`
- 상단 허브: `/?me=1` (충남·세종 통합생활정보)
- 맨 위 띠배너: `https://seosan-info.github.io/hotdeal/` (`data-hotdeal-topbar="1"`, 모바일 41px · PC 40px)

## 탭과 수록량 (2026-12-12 기준)

| 탭 | 수량 | 출처 |
|---|---|---|
| 🏥 병의원·약국 | 110곳 (약국 30 · 보건기관 23 · 내과·가정의학과 16 · 치과 16 · 한의원·한방 12 · 정형외과·외과 9 · 이비인후과 1 · 피부과·비뇨기과·신경과 1 · 안과·기타 1 · 병원·요양병원 1) | 카카오맵 태안군 전수(군 전체 + 8개 읍·면 교차) + 건강보험심사평가원·E-Gen 진료과목·진료시간 교차(카카오 panel3) · 일·공휴일 진료 20곳(야간진료 표기 0곳이라 칩 없음) |
| 🛒 마트·편의 | 247곳 (편의점 119 · 동네마트·식자재 103 · 대형마트·슈퍼 16 · 전통시장 6 · 생활·편의 3) | 카카오맵 + 태안 오일장(3·8일)·안면장(5·10일) 안내 |
| 💪 운동·체육 | 69곳 (골프 26 · 헬스·PT 14 · 공공체육·수영 12 · 태권도·무예 10 · 요가·필라테스 7) | 카카오맵 |
| 🛝 놀이터·키즈 | 22곳 (근린공원·놀이터 21 · 키즈카페 1) | 카카오맵 |
| 🚗 나들이 | 750곳 (1시간 161 · 1~2시간 318 · 2~3시간 271) | 카카오맵 여행 카테고리 + OSRM 실제 도로 소요시간(태안군청 출발, ×1.03 보정) · 꽃지해수욕장·안면도 자연휴양림·천리포수목원·만리포해수욕장·신두리해안사구·청산수목원·몽산포 포함 |
| 🎉 축제·공연 | 5건 (축제·행사 4 · 전시 1) | 태안군청 오감관광(태안 빛축제·꽃지 저녁노을 축제·해맞이 축제)·태안문화원 공지(성과공유회·문화예술인포럼)·유류피해극복기념관 순회전 — 2026-12-12 ~ 2027-02-28 창 |
| 🎁 내주변할인 | 36개 브랜드 · 64개 지점 | 브랜드 공식 2026년 12월 이벤트 + 카카오맵 태안 매장 실측 |
| 🚌 버스노선표 | 283개 노선 | 국토교통부 TAGO(태안군 `34380`) 노선·첫차·막차. 경유 정류소 순서는 노선도 창에서 열 때마다 TAGO에서 조회 |
| 🔥 실시간핫딜 | 12카드 | `hotdeal/deals.json` 실시간 연동, 인피드 `litt.ly/coupanghalin` 유지 |

## 파일

- `index.html` — 빌드 산출물(데이터 내장, 약 1.0MB)
- `data-clinic.js` — 병의원·약국 분리 데이터(`window.TAEAN_CLINIC`, 110곳)
- `routes.json` — 노선별 경유 정류소(없으면 빈 목록 → 노선도 창이 TAGO 실시간 조회로 넘어간다)
- `guide/` — 주제별·읍·면 정적 SEO 페이지 17개(읍·면 8곳), `sitemap.xml`, `robots.txt`

## 데이터 갱신 방법

`/workspace/ta/build/` 의 수집·조립 스크립트를 씁니다.

```
python3 build/clinic_harvest.py         # 카카오맵 병의원·약국 (군 전체 + 읍·면별)
python3 build/panel_fetch.py            # 진료과목·진료시간(심평원·E-Gen)
python3 build/cat_harvest.py mart big,small,market,cvs,life
python3 build/cat_harvest.py fit public,gym,yoga,golf,martial
python3 build/cat_harvest.py park play,kids
python3 build/tago_fetch.py             # TAGO 노선·정류장 목록(34380)
python3 build/tour_harvest.py           # 나들이 후보(3시간 권역)
python3 build/kids_build.py             # OSRM 실제 소요시간 → kids_selected.json
python3 build/bus_build.py              # 노선·정류장 → routes.json (raw/ta_routestops/{routeid}.json 필요)
python3 build/events_build.py           # 축제·공연·전시 → events_final.json
python3 build/clinic_build.py           # → data-clinic.js
python3 build/data_build.py             # → index.html
python3 tools/gen_guide.py              # → guide/, sitemap.xml
```

## 확인 사항

- 개인 휴대전화(`010`) 번호는 수집 단계에서 지웁니다(화면·검색·가이드 0건).
- 위치 스샷 팝업 3탭(삼성 인터넷·갤럭시 크롬·아이폰 사파리)은 카드의 `📍 가까운순` 칩을 눌러 뜨게 했고, 푸터 제보 폼은 `태안군` 프리필입니다.
- `무료주차` 필터·태그·문구는 쓰지 않습니다(0건).
- 2026 태안 송년음악회는 12월 3일 취소(해광호 침몰사고)되어 넣지 않았습니다.
- 상단 할인정보 링크는 쿠팡 파트너스 활동의 일환으로 수수료를 받을 수 있다는 문구를 1회 표시합니다.
