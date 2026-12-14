# 월드 `World` · 아는 적 `Contact` · 명령 `Command` · 화면용 `Snapshot`

## 월드 `World` ([`Core/Types.cs`](../../dotnet/Tctp.Sim/Core/Types.cs), `createWorld` in [`Core/World.cs`](../../dotnet/Tctp.Sim/Core/World.cs))
| 필드 | 뜻 |
|---|---|
| `map` | 지도 `MapData` |
| `terrain` | 지형 격자 ([terrain.md](terrain.md)) |
| `rng` | 시드 RNG (mulberry32). 시뮬 안 난수는 이것만 (시선만 아래 `lookRng`) |
| `stateRng` | 기본 상태 전환 전용 시드 RNG (감시 → 휴식 지연, 쉬다 일어나는 반응 시간. [`Body/Soldier.cs`](../../dotnet/Tctp.Sim/Body/Soldier.cs) `updateBaseState`). 사격·시선 흐름을 흔들지 않게 따로 둔다 |
| `lookRng` | 시선 고르기 전용 시드 RNG ([`Perception/Scan.cs`](../../dotnet/Tctp.Sim/Perception/Scan.cs)). 시선이 사격·피해 난수 흐름을 흔들지 않게 따로 둔다 |
| `catalog` | 장비 카탈로그 (`createWorld` 넷째 인자, 화기·탄약 제원) |
| `tick` | 경과 틱 (정수, 1틱 = 0.25초) |
| `soldiers` | `Soldier[]` ([soldier.md](soldier.md)), `soldiers[id]` |
| `contacts` | 진영별로 아는 적 `Record<Side, Contact[]>` (id 오름차순). 진영 병사 모두가 아는 것을 합친 그림이라 표시·요약용이다. 판단은 `known` 을 쓴다 |
| `known` | 병사(id)별로 아는 적 `Contact[][]` (id 오름차순). 직접 본 것(`visible`)과 남이 외쳐 준 것(`told`, 위치 오차 있음). `knownOf(w, s)` |
| `search` | 관측자×표적(키 = 관측자 id × 65536 + 표적 id)별 탐색 계획 `{lx: 굴린 때 log2(발견 조건), left: 시야 안에서 남은 초 \| null(끝내 못 찾음)}`. 시선이 끊기거나 발견하면 버린다 |
| `cue` | 표적(id)별 쏜 뒤 눈에 띄는 창이 끝나는 틱 (일시 단서) |
| `reports` | 아직 닿지 않은 접촉 보고 `Report[]` (보낼 때 정한 순서). 받는 병사 `to`·적 `id`·오차 낀 위치·처음 본 틱·닿는 틱 `at`·전해진 단계 `hops` |
| `log` | `LogEntry { tick, side \| "system", text }` — 시작, 적 발견, 피격·전사 등 |
| `grenades` | 던져서 터지기를 기다리는 수류탄 `LiveGrenade { by, item, x0, y0, x, y, z, explodeTick }` (던진 순서, 터지면 빠짐. 해시에 들어감 — 비어 있으면 지문에 영향 없음) |
| `groups` | 대형 이동 무리 `FormationGroup` (열린 순서, #16): 안내점 위치·방향, 남은 경로, 안 지난 경유점 `via`, 자동 대형 여부 `auto`, 자리 번호 `rank`, 도착 틱. 비어 있으면 지문에 영향 없음 |
| `caches` | 보급소 `Cache { id, side, x, y, loadout }` (id = 순번, 시나리오 `caches`, #38). 내용물이 해시에 들어간다 — 비어 있으면 지문에 영향 없음 |
| `shots` | 이번 틱에 쏜 탄 `Shot { by, x0, y0, x1, y1, hit, explosive, indirect, sound, blastSound }` (indirect = 곡사, 맞는 쪽은 쏜 곳을 모름. sound·blastSound = 총성·폭발음이 들리는 거리 m, 듣기 #35) (화면 효과용, 매 틱 비움, 해시 제외) |

상태는 `step(world, commands)` 안에서만 바뀐다: 명령 적용 → 미뤄 둔 명령(`applyDueOrders`) → `tick++`·`shots` 비움 → 행동(`updateActions`) → 신관이 다 탄 수류탄 폭발(`updateGrenades`) → 듣기 → 몸 상태(`updateBody`: 출혈·지구력·상태·자세·스트레스) → 경계 시선(`updateScan`) → 탐지(`updateVision`). 순서와 각 단계의 난수는 [../calc/README.md](../calc/README.md) "한 틱 순서".
`stateHash` 는 tick·네 RNG 상태(`rng`·`lookRng`·`stateRng`·`searchRng`)·병사 위치·몸 방향·시선(`look`·`lookAim`·`lookTick`·돌아볼 틱·`bodyAim`)·자세·상태·행동(종류·필드, 이동의 걸음·이동사격 포함)·스트레스·마지막 위협 틱·근탄 틱들·심리 단계·미뤄 둔 명령 틱·휴식 틱(`restTick`)·지구력·하중·장전 탄·휴대 수량·혈액·부상(부위·정도·출혈·틱)·`known`(병사별 접촉 id·틱·보임·위치)·`search`(키·굴린 조건·남은 시간)·`reports` 를 섞는다. 새 상태 필드를 넣으면 해시에도 넣는다.

## 아는 적 `Contact` ([`Core/Types.cs`](../../dotnet/Tctp.Sim/Core/Types.cs), 갱신은 [`Perception/Vision.cs`](../../dotnet/Tctp.Sim/Perception/Vision.cs))
| 필드 | 뜻 |
|---|---|
| `id` | 적 병사 id |
| `x`, `y` | 마지막으로 본 위치 |
| `tick` | 마지막으로 본 틱 |
| `visible` | 지금 보이는지 |

갱신 (`updateVision`, 매 틱):
- 관측자 = 무력화·사망·패닉이 아닌 아군. 진영 안에서는 바로 공유.
- 이미 보던 적: 진영 안 누군가 시선 투과율 ≥ `track`(0.15) 이면 계속 봄.
- 처음 보는 적: 거리·크기·시선 투과율·은폐·움직임·사격·걷는 관측자·관측자 심리 단계의 곱 = 발견 조건 x → 끝내 찾을 확률 P∞(임계 아래면 0 = 영영 못 찾음)와 평균 탐색 시간 τ. 조건이 바뀔 때만 한 번 굴려 `search` 계획을 세우고 관측자 시야 안에서 시간이 흐른다 (시야각 `look` 기준 계수만큼 빠르게). 식은 `docs/calc/vision.md` 3절.
- 못 보게 되면 마지막 위치를 `memory`(30초 = 120틱) 동안 기억 후 잊음.
- 식·상수·계산 예(거리별 발견 확률, 매복)는 [../calc/vision.md](../calc/vision.md). 확인장은 계수마다 값을 보여 준다 (`detectFactors`: 숨음 ×, 걷는 눈 ×).

## 명령 `Command` ([`Command/Order.cs`](../../dotnet/Tctp.Sim/Command/Order.cs))
| 종류 | 필드 | 뜻 |
|---|---|---|
| `move` | `ids`, `x`, `y`, `gait?`, `fire?`, `slot?` | 병사들에게 이동 행동을 준다 (진행 중 행동을 덮음). `gait`: `walk`(기본) 걷기 / `rush` 약진. `fire`: `{ target }` 또는 `{ x, y }` 이면 걸으며 쏜다 (이동사격, 조준사격·제압사격과 같은 `FIRE_ORDER`, 약진이면 무시) |
| `stop` | `ids` | 행동을 비운다 |
| `posture` | `ids`, `posture` | 자세 바꾸기 (`stand`·`crouch`·`prone`) |
| `fire` | `ids`, `target`, `slot?` | 아는 적 한 명을 조준사격 (`FIRE_ORDER.aimed`: 화기 조준 시간을 다 쓰고 한 발씩) |
| `suppress` | `ids`, `x`, `y`, `slot?`, `volume?` | 지점을 제압사격 (`FIRE_ORDER.suppress`: 조준 1/4, 사격량 `volume`(slow·normal·rapid 또는 한 번에 당길 발 수, 빼면 normal)에 따라 병사가 발 수·쉼을 정함 — fire.md §2c, 둘레 쓸어 쏨). 곡사 화기는 다 조준해 한 점에 |
| `reload` | `ids`, `slot?` | 재장전 (더 채울 탄이 없으면 무시) |
| `rest` | `ids` | 제자리 휴식 (평온하지 않으면 무시) |

`slot` 을 빼면 주화기. 칸에 화기가 없으면 사격 명령은 무시된다.

무력화·사망·패닉인 병사는 명령을 받지 않는다. 명령은 반응 시간(0 ~ `VARY.reaction` 0.5초) 뒤에 따르고, 혼란·위축된 병사는 `STRESS.orderDelay`(2초)를 더 기다린다 (`Soldier.order`, 나중 명령이 덮음). 제압된 병사는 받아 두지만 풀릴 때까지 움직이지 않는다.

`TimedCommand { tick, cmd }` — 명령 기록 한 줄. 같은 지도·시나리오·시드 + 같은 기록 → 같은 판 (`runReplay`).

## 화면용 `Snapshot` ([`View/Snapshot.cs`](../../dotnet/Tctp.Sim/View/Snapshot.cs))
렌더러는 `World` 대신 이것만 읽는다. 순수 데이터 (JSON 직렬화 가능, `World` 와 참조 공유 없음).

`Snapshot { tick, time(초), viewer, soldiers: SoldierView[], caches: CacheView[], shots: ShotView[] }`, 세션에서 꺼내면 `paused`, `commands`(명령 수) 추가.

`ShotView { tick(쏜 틱), from(총구 {x, y} 또는 null), x, y(탄착), hit, explosive, own }` — `shotViews` 가 보는 진영이 알 수 있는 만큼 거른다:
- 아군 탄: 총구까지. 적 탄: 쏜 적이 지금 보이고(`contact.visible`) 곡사가 아니면 총구까지.
- 그 밖의 적 탄은 폭발이거나, 아군을 맞혔거나, 탄도선이 아군 `SHOT_VIEW.nearMiss`(10m) 안을 지났을 때만 탄착만 (`from = null`). 나머지는 빠진다. truth 디버그는 전부 총구까지.
- `snapshot(world, viewer)` 는 이번 틱 `World.shots` 만 담는다. `Session.snapshot` 은 `advance` 동안 모은 최근 `LOOP.shotSec`(1초) 탄을 넘겨 화면이 흐려 가며 그릴 수 있게 한다.

`SoldierView`: `id, side, name, role, squad, team, x, y, facing, look, dest(이동 행동의 목표), fireAt?(사격 목표: 제압 지점 {x, y} 또는 조준 표적 {target}; 재장전 뒤 이어 쏠 것·이동사격 포함, 보는 진영만), posture, body?, contact?`
- `body`: `{ action(행동 종류), status, wounds([{ part, severity }]), blood(남은 혈액 비율 0~1), stress, stressLevel, stamina, load, speed }` — `speed` 는 지금 낼 수 있는 걷기 속도 (m/s, 지형 계수 전).
- 보는 진영 병사: 전부 담김, `dest`·`body` 포함.
- 적: `contacts` 에 있는 적만. 이름·직책·소속은 빈 문자열, `dest`·`body` 없음.
  `contact = "seen"` 이면 실제 위치·방향·자세, `"last"` 이면 마지막으로 본 위치 (`posture = null`).
- `caches`: `CacheView { id, x, y, loadout }` — 보는 진영이 아는(`Cache.side`) 보급소 중 남은 게 있는 것만 (truth 면 전부).
- `snapshot(world, viewer, { truth: true })` (디버그 `?truth=1`): 모든 적을 실제 상태로, 모르는 적은 `contact = "hidden"`.
