# #99 전술기동: traveling · traveling overwatch · bounding overwatch

조사일 2026-12-14. 코드는 바꾸지 않았다. 원문 PDF 를 `pdf-text` 로 받아 grep 했다 (쪽은 PDF 쪽).

## 출처

- **A24**: ATP 3-21.8 *Infantry Rifle Platoon and Squad*, 11 January 2024 (C1) — [Wayback](https://web.archive.org/web/20250807233618/https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN44065-ATP_3-21.8-001-WEB-3.pdf)
- **A16**: ATP 3-21.8, 12 April 2016 (C1) — [Wayback](https://web.archive.org/web/20221207183949/https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN13842-ATP_3-21.8-001-WEB-4.pdf)
- **FM07**: FM 3-21.8, 28 March 2007 — [usu.edu 사본](https://usu.edu/military-science/files/tools-for-cadets/the-infantry-rifle-platoon-and-squad.pdf)
- **RH**: TC 3-21.76 *Ranger Handbook*, 19 September 2025 — [Wayback](https://web.archive.org/web/20251001202048/https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN45113-TC_3-21.76-000-WEB-2.pdf)
- **SH**: FM 3-21.75 *The Warrior Ethos and Soldier Combat Skills* — [irp.fas.org](https://irp.fas.org/doddir/army/fm3-21-75.pdf)

## 확인

### 고르는 기준 (A24 표 3-5, 3-76 / A16 표 2-6, PDF 134쪽)

| 기법 | 쓰는 때 | 통제 | 분산 | 속도 | 경계 |
|---|---|---|---|---|---|
| traveling | 접촉 가능성 낮음 | 큼 | 작음 | 가장 빠름 | 가장 낮음 |
| traveling overwatch | 접촉 가능 | 작음 | 큼 | 느림 | 높음 |
| bounding overwatch | 접촉 예상 | 가장 큼 | 가장 큼 | 가장 느림 | 가장 높음 |

- 누가 정하나: 분대 이동 기법은 소대장이 정해 지시한다 (A24 3-77).
- FM07 (PDF 151쪽)은 전환점을 "traveling overwatch = 접촉 가능성 크나 임박 아님, bounding = 임박"으로 적고, 전환할 선(PLD)을 정해 둔다.

### 분대 절차

| 내용 | 출처 |
|---|---|
| traveling overwatch: 부착 화기는 분대장 곁. 소총분대는 보통 종대 또는 쐐기. **선두 조는 나머지보다 적어도 50 m 앞** | A24 3-79 (PDF 110쪽), A16 2-114, FM07 3-72 |
| "접촉 가능 시 조 사이 약 50 m, 병사 사이 보통 10 m" | SH 7장 (PDF 126쪽) |
| bounding overwatch: 접촉 예상, 적이 가깝다고 느낄 때(움직임·소리·반사·새 자취·직감), 넓은 위험지역을 건널 때 | A24 3-80 (PDF 111쪽) |
| **선두 조가 먼저 엄호**하고 **뒤 조가 전진**한다. 엄호 조는 적 위치를 탐색한다. 분대장은 보통 엄호 조에 있다. 전진 조는 자리를 잡고 엄호 준비가 되면 분대장에게 신호한다 | A24 3-80 |
| 전진 조장은 목적지·경로·적 예상 위치·도착 뒤 할 일·엄호 조 위치·지시 받는 법을 안다. 엄폐·은폐가 병사의 이동 방법을 정한다 | A24 3-81 |
| successive(한 조가 먼저, 다른 조가 나란히까지) / alternate(번갈아 앞지름). successive 는 통제가 쉽고 alternate 는 빠를 수 있다 | A24 3-82, A16 2-117, FM07 3-68~3-69·3-75 |
| 엄호 조는 좋은 관측·사계를 가진 엄폐·은폐 자리에서 전진 조를 덮고, 접촉 시 바로 사격한다. **약진 길이는 지형과 엄호 화기 사거리가 정한다** | A24 3-82 |
| 전진은 엄호 화기가 제압할 수 있는 거리를 넘지 않는다. **일반 관행: 엄호 화기 유효 사거리의 2/3 이내** | A24 3-103 (PDF 121쪽, 소대 maneuver 절), A16 2-135·2-140 |
| 전진 조는 traveling overwatch, bounding, 개인 이동(낮은·높은 포복, **3~5초 약진**) 중 골라 쓴다 | A24 3-92 |
| 병사는 조장을, 분대장은 조장들을 볼 수 있어야 한다 | A16 2-119, FM07 3-77 |

### 거리 (RH 6-7, PDF 120쪽, 레인저 기준값)

| 기법 | 병사 사이 | 조·분대 사이 |
|---|---|---|
| traveling | 10 m | 분대 사이 20 m |
| traveling overwatch | 20 m | 조 사이 50 m (소대에서 선두 분대는 50~100 m 앞) |
| bounding overwatch | 약 20 m | 상황에 따라 다름. 전진 조는 **항상 엄호 조의 사격 범위 안** |

bound 길이는 "지형·시계·통제에 따라"이며 숫자가 없다 (RH 6-7c(3)).

## 2차 / 추정 (게임 값 제안, 사용자 승인 필요)

| 항목 | 제안 | 등급 | 이유 |
|---|---|---|---|
| 기준 bound 길이 | 50 m | 추정 | 교범에 수치 없음. 선두 조 50 m(확인)와 같은 크기. 상한은 2/3 사거리 (K2 600 m → 400 m, 확인된 비율) |
| 시야 제한 | bound 끝을 엄호 조가 볼 수 있는 거리로 자름 | 추정 | "시계에 따라"(A24 3-93)의 구현 |
| 병사 간격 | 현재 대형 간격 유지 (쐐기 10 m) | 추정 | RH 20 m 는 레인저 값. ATP·SH 의 보통 10 m 와 다름 |
| TOW 조 간격 | 50 m, 숲·마을은 지형 계수로 줄임 | 50 m 확인, 계수 추정 | |
| 뒤 조 동작(TOW) | 선두가 50 m 넘게 벌어지면 걷고, 가까워지면 멈춰 엄호 | 추정 | "뒤 요소는 속도를 바꿔 가며 때때로 멈춰 덮는다"(FM07 3-79)의 구현 |
| 교대 방식 | 기본 successive, 선택 alternate | 추정(기본값 선택) | 통제가 쉬움(확인) |
| 전진 조 걸음 | 걷기, 위협 있으면 약진(3~5초) | 방식 확인, 전환 조건 추정 | |

## 게임 규칙 뼈대 (교범 → Order)

- 명령 파라미터: 경로, 기법(3), (bounding) successive/alternate, 위협 방향.
- traveling: 두 조 모두 계속 이동.
- traveling overwatch: 선두 조 계속 이동, 뒤 조 50 m 뒤에서 따라가며 필요 시 멈춤.
- bounding: 선두 조 엄호(제자리, 위협 방향 감시) → 뒤 조 전진 → 도착·자세 잡음(READY) → 역할 교대. 한 번에 한 조만 움직인다.
- 중단: 접촉 시 움직이던 조는 BD1(즉시 응사·가장 가까운 엄폐), 엄호 조는 바로 제압 — [103-squad-actions.md](103-squad-actions.md).
- 종료: 경로 끝에 두 조 모두 도착, 또는 새 명령.

## 못 찾음 · 다음에 볼 곳

- bound 길이의 미터 값(분대), 교대 시 대기 시간, READY 신호에 걸리는 시간.
- TC 3-21.75(2025 판) 원문: Wayback 에서 PDF 를 못 받았다. 한국군 분대 전술 이동 교범은 조사하지 않았다.

## 반영

없음.
