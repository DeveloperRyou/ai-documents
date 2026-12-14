# #72 건물 객체 (층·벽·개구부·실내 사격)

조사일 2026-12-14. 같이 볼 것: [73-74-indirect-buildings.md](73-74-indirect-buildings.md) (층고 13 ft·벽 구멍), [41-penetration.md](41-penetration.md) (벽 관통).

교범 원문: FM 3-06.11 *Combined Arms Operations in Urban Terrain* (2002) [archive.org 사본](https://ia802603.us.archive.org/33/items/milmanual-fm-3-06.11-combined-arms-operations-in-urban-terrain/fm_3-06.11_combined_arms_operations_in_urban_terrain.pdf) (쪽수는 PDF).

## 확인

### 구조별 층수·벽 두께 — FM 3-06.11 표 2-1 (69쪽)

| 구조 | 재료 | 층수 | 평균 벽 두께 |
|---|---|---|---|
| 조적(mass) | 돌 | 1~10 | 30 in (76 cm) |
| 조적 | 벽돌 | 1~3 | 8~12 in (20~30 cm) |
| 조적 | 벽돌 | 3~6 | 12~24 in (30~61 cm) |
| 조적 | 콘크리트 블록 | 1~5 | 8 in (20 cm) |
| 조적 | 콘크리트 벽·슬래브 | 1~10 | 8~15 in (20~38 cm) |
| 조적 | 틸트업 콘크리트 | 1~3 | 7 in (18 cm) |
| 골조(framed) | 목조 | 1~5 | 6~8 in (15~20 cm) |
| 골조 | 강골조, 무거운 외장 | 3~50 | 12 in (30 cm) |
| 골조 | 콘크리트/강, 가벼운 외장 | 3~100 | 1~3 in (3~8 cm) |

조적식이 도시 건물의 약 2/3, 벽돌이 (특히 유럽에서) 약 60% (70쪽). 도시 주택은 보통 조적 벽돌, 유럽 대륙 농촌은 콘크리트 블록 (2-12절). 유럽 벽돌 건물은 흔히 회벽을 발라 벽돌이 안 보인다 (56~57쪽).

### 개구부·사격 자세

| 항목 | 값 | 쪽 |
|---|---|---|
| 창 크기 기준 | "표준 1 m × 1 m 창" (수류탄 던지기 설명) | 313 |
| 창에서 쏘기 | 서서 쏘지 않는다(몸 노출·밝은 실내를 배경으로 윤곽). **방 안쪽 깊이 물러나 무릎쏴**, 섬광이 안 보이게 | 129 |
| 총안(loophole)에서 쏘기 | 총구가 벽 밖으로 안 나가게 물러남 | 130 |
| 총안 | 지름 8 in (20 cm) 이상 | 290 |
| 벽 통로 구멍(mousehole) | 높이 24 in × 폭 30 in (61×76 cm) 이상 | 290 |
| 돌입 구멍(breach hole) | 높이 50 in × 폭 30 in (127×76 cm) | 290 |

### 높이·실내 규격

| 항목 | 값 | 출처 |
|---|---|---|
| 군 어림 층고 | 약 13 ft (4 m) | ATTP 3-06.11 A-27 (기존 73-74 파일) |
| 헤센(지도 Rasdorf 가 있는 주) 거실 순높이 | 2.40 m 이상 (지하·지붕층 2.20 m) | [HBO](https://wirtschaft.hessen.de/sites/wirtschaft.hessen.de/files/2025-11/hbo_broschuere_stand_oktober_2025-baupaket_i_2.pdf) §50(1), PDF 50쪽 |
| 헤센 거실 창 최소 면적 | 창 개구(거친 치수)가 방 바닥 순면적의 1/8 이상 | 같은 곳 §50(2) |
| OSM 층당 기본 높이 | 3 m (`height` 가 없을 때 3D 렌더 기본값) | [OSM Wiki Key:building:levels](https://wiki.openstreetmap.org/wiki/Key:building:levels) |

현행 건축법은 새 건물 기준이라 옛 농가에는 맞지 않을 수 있다.

### 지금 지도에 있는 정보 (`content/maps/raw/rasdorf.json`, 직접 셈)

- 건물 710채. `building:levels` 156채(22%), `height` 19, `roof:levels` 137, `roof:shape` 120, `building:material` 1.
- 문·창·출입구 태그 **0** → 개구부는 전부 만들어야 한다.
- 종류: yes 295, detached 138, garage 79, house 64, farm_auxiliary 32, industrial 13, apartments 11 …
- 층수 태그 분포: detached 1층 39 / 2층 29 / 3층 1, house 12 / 28 / 1, farm_auxiliary 1층 7 / 2층 1, garage·shed 태그 없음.

## 2차

없음.

## 추정 (원문 없음, 결정적 생성에 쓸 제안값)

| 항목 | 제안 | 이유 |
|---|---|---|
| 층수 (태그 없음) | 태그 → 없으면 detached·house 는 1:2층 반반, garage·shed·farm_auxiliary 1, apartments 2, yes 는 바닥 면적 50 m² 미만 1, 그 이상 2 | 위 태그 분포. 면적 문턱은 임의 |
| 층고 | 3.0 m | OSM 기본, 순높이 2.4 m + 바닥판 |
| 벽 | 벽돌 0.3 m (외벽), garage·shed·농업 부속 0.2 m 블록 | 표 2-1 벽돌 1~3층 20~30 cm. 독일 주택에 그대로 적용하는 것은 가정 |
| 창 | 1×1 m, 창턱 0.9 m, 외벽 3 m 마다 하나 | 1 m 창은 확인, 창턱·간격은 임의. 바닥 80 m² 면 1/8 = 10 m² ≈ 창 10개로 3 m 간격(둘레 36 m ≈ 12개)과 맞음 |
| 문 | 1.0 × 2.0 m, 도로 쪽 면에 1개 + 뒷면 1개 | DIN 18101 이 문짝 치수 표준이나 원문(유료) 못 봄 |
| 방 | 한 층을 4~5 m 격자로 나눔 | 근거 없음 |
| 창 노출 | 창가: 창틀 위 상반신만 노출. 창에서 2 m 이상 물러난 사람: 그 창 정면 좁은 각도에서만 보이고 발견 계수 크게 낮춤 | "물러나 무릎쏴"는 확인, 거리·계수는 임의 |

## 판단

- 내부 구조는 원문으로 정할 수 있는 것이 거의 없다(게임 설계 영역). 교범이 주는 것은 벽 두께·층수·구멍 치수·창에서 쏘는 법까지다.
- 지붕 위 눈높이: `roof:levels` 가 있는 137채는 다락층을 하나 더 볼 수 있다.

## 못 찾음

- 독일 농가·주택의 창·문 실측 분포, 방 크기. TABULA 주거 유형 자료(webtool.building-typology.eu)에 유형별 창 면적이 있을 가능성.
- 실내 이동 속도(문 통과·계단 오르기) 수치: 이번에 안 봤다.
- 국내(감악산 지도) 건물 기준.

## 반영

없음.
