# 아키텍처 — 현재 코드 기준

지금 코드가 어떻게 짜여 있는지 정리한 문서. 왜 그렇게 정했는지와 앞으로 옮겨 올 시뮬 모델은 [`DESIGN.md`](DESIGN.md) 에 있다.
객체별 필드·단위·현재 값은 [`objects/`](objects/README.md), 수치 계산 식과 난수는 [`calc/`](calc/README.md).
코드가 바뀌면 이 문서도 같이 고친다.

## 패키지와 의존 방향

```
content/  (지도·시나리오 JSON)
   ▲ 읽기               ▲ 읽기 (메뉴·지도)          ▲ 쓰기 (fetch-map)
   │                    │                            │
 dotnet/ (C# 서버) ◀──WebSocket(JSON)──▶ @tctp/client  @tctp/tools
   Tctp.Sim · Drills · Tools               │ (브라우저)    (Node)
                                           ▼
                          @tctp/model (타입·표시용 값) ◀── @tctp/render3d
```

| 모듈 | 실행 환경 | 하는 일 |
|---|---|---|
| `dotnet/Tctp.Sim` | netstandard2.1 / C# 9 (Unity 에서도 쓸 수 있게) | 상태 타입, 1틱 진행, 명령 적용, 고정 틱 세션, 화면용 스냅샷, 저장·리플레이·해시, 시드 RNG, 지형. 파일·JSON 을 다루지 않는다 |
| `dotnet/Tctp.Tools` | .NET 10 | 콘텐츠 읽기, 로컬 WebSocket 서버(`serve`, localhost 전용), 헤드리스·벤치·수치 그래프 |
| `dotnet/Tctp.Drills` · `Tctp.Tests` | .NET 10 | 행동 드릴, 단위·드릴·골든 회귀 시험 |
| `@tctp/model` | 타입 + 작은 함수 | 서버가 주는 JSON 의 TS 타입과 화면이 표시에 쓰는 상수·계산 (시뮬 규칙 없음) |
| `@tctp/client` | 브라우저 (Vite, Canvas 2D) | 입력을 `Command` 로 바꿔 서버에 보내고, `Snapshot` 을 `Renderer` 로 그린다 |
| `@tctp/render3d` | 브라우저 (Three.js WebGL) | 3D 렌더러 POC: 고도 메시 지면(지물을 칠한 텍스처), 박공지붕 건물, 숲·산울타리·담장, 관절 인형 병사(자세·걸음 애니메이션), 해·그림자·안개. 클라이언트 `Renderer` 를 구조적으로 맞추고 `Snapshot`·`MapData` 만 읽는다 |
| `@tctp/tools` | Node (`tsx`) | OSM·고도로 지도 생성 |

- 시뮬 규칙은 C# 에만 있다. 화면은 계산하지 않고 서버가 준 값을 그린다. 시뮬의 타입이나 표시용 상수를 바꾸면 `packages/model` 도 고친다.
- `Tctp.Sim` 은 `content/` 를 모른다. 지도·편제는 호출하는 쪽이 읽어서 `CreateWorld` 에 넘긴다.
- 브라우저만으로 도는 모드는 없다. 게임·행동 확인장 모두 서버가 떠 있어야 한다 (`npm run dev` 가 함께 띄움).
- 클라이언트는 Vite 별칭 `@content` 로 `content/` 의 JSON 을 번들에 넣는다. 서버와 tools 는 파일 경로로 직접 읽는다.

## 시뮬 코어 (`dotnet/Tctp.Sim`)

도메인별 폴더로 나눈다. 시험은 `dotnet/Tctp.Tests`. 아래 표의 함수·타입 이름은 옮기기 전 표기(camelCase)가 섞여 있으며, C# 에서는 PascalCase 다
(`step` 은 `Sim.Tick`, 전역 함수는 `Sim` 클래스의 정적 메서드, `detMath` 는 `MathJs`).
1틱은 [`Core/World.cs`](../dotnet/Tctp.Sim/Core/World.cs) 의 `Tick` 이 `command` → `body` → `perception` 순으로 부른다 (아래 "1틱의 흐름").

### [`Core/`](../dotnet/Tctp.Sim/Core) — 시뮬 뼈대: 상태 타입, 1틱 진행, 시간, 난수, 리플레이

| 파일 | 내용 |
|---|---|
| [`Types.cs`](../dotnet/Tctp.Sim/Core/Types.cs) | `World` (지도, 지형 격자, RNG, 정수 `tick`, `soldiers`, 진영별 `contacts`, `log`), `Soldier` (이름·직책·몸 크기·휴대 장비·하중·자세·상태·부상·혈액·스트레스·지구력·위치), `Wound`, `Contact`, `Side` |
| [`Time.cs`](../dotnet/Tctp.Sim/Core/Time.cs) | 시간 상수 `DT = 0.25`, `TICKS_PER_SEC = 4`, `secToTicks`, 초당 확률 → 틱 확률 `perSecChance`. 튜닝 수치는 초 단위로 적고 틱으로 바꾼다 (DT 를 바꿔도 다른 상수는 그대로) |
| [`World.cs`](../dotnet/Tctp.Sim/Core/World.cs) | `createWorld`, `step` (시간 상수 재노출) |
| [`Rng.cs`](../dotnet/Tctp.Sim/Core/Rng.cs) | mulberry32 RNG. 상태가 숫자 하나라 해시·세이브에 그대로 담긴다 |
| [`Vary.cs`](../dotnet/Tctp.Sim/Core/Vary.cs) | 사건별 흔들림 `VARY` (반응 시간·걸음·서는 자리·조준 시간·겨눔·재장전·스트레스), `vary`·`gauss`·`inDisk`. 능력치가 아닌 사건 잡음 |
| [`World.cs`](../dotnet/Tctp.Sim/Core/World.cs) | `runReplay`(명령 기록 재생), `stateHash`(FNV-1a 상태 지문) |

### [`Command/`](../dotnet/Tctp.Sim/Command) — 입력 → 병사 행동

| 파일 | 내용 |
|---|---|
| [`Order.cs`](../dotnet/Tctp.Sim/Command/Order.cs) | 리더 로직: 분대·조 임무 `OrderSpec` 을 조원 개인 명령으로 나눔, 교전 규칙 `Roe`(hold·return·free)로 사격 고름 `updateLeaders`, 지휘 권한(`World.control`) |
| [`Order.cs`](../dotnet/Tctp.Sim/Command/Order.cs) | `Command` 유니온(개인 명령 `Individual` + 부대 명령 `order`·`roe`·`watch`), `applyIndividual`, `TimedCommand`, `applyCommand`, 혼란 중 미룬 명령 `applyDueOrders` |
| [`Path.cs`](../dotnet/Tctp.Sim/Command/Path.cs) | 경로 탐색 `planRoute`: 이동 명령 때 거친 격자 A* → 줄 당겨 펴기 → 시드 난수로 휘기, 튜닝 상수 `PATH`. 식은 [calc/movement.md](calc/movement.md) "경로 탐색" |
| [`Shelter.cs`](../dotnet/Tctp.Sim/Command/Shelter.cs) | 병사 사이 최소 간격: 겹친 짝 떼기 `separate`(step 이 행동 뒤에 부름), 목표 둘레 먼저 선 병사 곁에서 멈추기 `blockedNear`, 여럿을 한 점으로 보낼 때의 자리 `slotOffset`, 튜닝 상수 `SPACING`. 식은 [calc/movement.md](calc/movement.md) |
| [`Watch.cs`](../dotnet/Tctp.Sim/Command/Watch.cs) | 경계 구역 명령 `watch` (#102): 조원 칸 나누기 `WatchSlice`, 구역 안 판정 `InWatch`, 튜닝 상수 `WATCH`. 식은 [calc/vision.md](calc/vision.md) |
| [`Formation.cs`](../dotnet/Tctp.Sim/Command/Formation.cs) | 대형 이동(#16): 대형 `FormationKind`·무리 `FormationGroup`·자리 계산 `slotPoint`·튜닝 `FORMATION`, 무리 열기 `openGroup`·안내점 진행 `updateGroups`(step 이 `updateActions` 앞에 부름). 식은 [calc/movement.md](calc/movement.md) "대형 이동" |
| [`Supply.cs`](../dotnet/Tctp.Sim/Command/Supply.cs) | 장비 옮기기: 줍기 `collectStep`(쓰러진 전우·보급소에서, `planTake`·`transfer`·호환 탄 `canUseAmmo`, 튜닝 `COLLECT`), 건네기·받기 `giveStep`·`receiveStep`(전우끼리 양쪽 묶임·끊기면 거기까지, 튜닝 `GIVE`). 규칙은 [objects/action.md](objects/action.md) |
| [`Action.cs`](../dotnet/Tctp.Sim/Command/Action.cs) | 병사 행동 `Action`(`move`·`fire`·`reload`·`rest`), 종류별 처리 함수 표 `ACTIONS`, 매 틱 `updateActions`, `destOf`, 튜닝 상수 `MOVE`. 구조는 [objects/action.md](objects/action.md) |

### [`Body/`](../dotnet/Tctp.Sim/Body) — 몸 상태: 자세·속도·심리, 부상, 늘고 주는 수치

| 파일 | 내용 |
|---|---|
| [`Soldier.cs`](../dotnet/Tctp.Sim/Body/Soldier.cs) | 기본 몸 `BODY`, 휴대 무게 한도 `checkCarry`, 몸 상태: 자세별 높이·기본 속도·약진 속도, 심리 단계 `stressLevelOf`, 하중 `loadOf`, 속도 `speedOf(s, gait)`, 매 틱 `updateBody` (출혈·지구력·상태·자세·스트레스). 기본 상태 전환 `updateBaseState` (감시 ↔ 휴식, #25). 튜닝 상수 `BASE_STATE`·`POSTURE_HEIGHT`·`BASE_SPEED`·`RUSH_SPEED`·`LOAD`·`STAMINA`·`STRESS` |
| [`Wound.cs`](../dotnet/Tctp.Sim/Body/Wound.cs) | 부상: `rollWound`(부위·탄 위력·총탄/파편 → 정도·출혈), 부위 기능 `partLevel`·`armUse`·`legUse`, `isDead`·`isIncapacitated`·`isWeak`. 튜닝 상수 `WOUND` |
| [`Rates.cs`](../dotnet/Tctp.Sim/Body/Rates.cs) | 늘고 주는 몸 수치: 스트레스(`threat`·`addStress`·`shock`·`buddyDown`·`updateStress`), 지구력 `updateStamina`, 출혈 `updateBlood`. 튜닝 상수 `RATES` ([calc/rates.md](calc/rates.md)) |

### [`Combat/`](../dotnet/Tctp.Sim/Combat) — 사격 판정

| 파일 | 내용 |
|---|---|
| [`Volume.cs`](../dotnet/Tctp.Sim/Combat/Volume.cs) | 사격량: 명령의 `FireVolume`(단계·발 수)과 거리·표적 뚜렷함·심리·남은 탄·방아쇠 조절·템포로 한 번 당길 발 수와 쉼을 정하는 `planPull`. 튜닝 상수 `FIRE_VOLUME` |
| [`Fire.cs`](../dotnet/Tctp.Sim/Combat/Fire.cs) | 화기 트리거 `pullTrigger` → 탄도선 판정(사람·지물·땅), 근탄 제압, 폭발, 부위 피해. 튜닝 상수 `FIRE`, 조준점 `AimPoint` |

### [`Perception/`](../dotnet/Tctp.Sim/Perception) — 보는 것: 경계 시선, 시야·탐지

| 파일 | 내용 |
|---|---|
| [`Hearing.cs`](../dotnet/Tctp.Sim/Perception/Hearing.cs) | 듣기 (#35): 이번 틱 탄의 총성·폭발음 크기 `loudness`·`soundOf`, 모든 병사가 듣고 스트레스가 오르는 `updateHearing`, 가장 큰 적 소리 `loudestFoe` (돌아보기는 scan.ts) |
| [`Scan.cs`](../dotnet/Tctp.Sim/Perception/Scan.cs) | 경계(시선): 분대 안 자리별 경계 구역 `sectorOf`, 눈 방향 `look` 을 정하는 `updateScan`. 튜닝 상수 `SCAN` |
| [`Comms.cs`](../dotnet/Tctp.Sim/Perception/Comms.cs) | 접촉 보고 (#45): 목소리 인식률 `recognition`·소음·`voiceReaches`, 본 병사가 알리면(`SendReport`) 자기 분대에는 지연(`VOICE.BaseDelay`, 스트레스로 늘어남)만 두고 공유하고, 다른 분대로는 통신선(육성: 100 m 안의 분대가 한 선, 무전: 그물 하나가 한 선)마다 대기열에 넣는다. 선 하나는 한 번에 보고 하나만 나르고, 같은 적의 새 정보는 대기 중 보고를 바꾸며 20 m 안의 적은 묶는다(직접 본 것·가까운 적 먼저, 30초 넘으면 버림). 위치 오차와 함께 도착(`DeliverReports`)하고 받은 분대가 다시 알려 퍼짐. 병사별 앎 `knownOf`, 무전기(워키토키·배낭, `Radio`) 선 `radioLink`, 통신 선 `commsEdges`(수단별 voice·walkie·radio, 디버그, `SnapshotOptions.comms`). 튜닝 상수 `VOICE` |
| [`Vision.cs`](../dotnet/Tctp.Sim/Perception/Vision.cs) | `UpdateVision` 은 관측자별 판정(`Observe`)을 여러 코어로 돌리고, 탐색 난수 뽑기(`Roll`)와 보고 보내기는 관측자·표적 순서대로 순차 처리한다(결과는 스레드 수와 무관, `World.Threads`). 시선 `lineOfSight` (능선 차단·지물 감쇠, 끊긴 곳 `SightBlock` out), 시야각 `fovFactor`(눈 방향 `look` 기준), 발견 조건 `detectFactors`(x → 끝내 찾을 확률 P∞·평균 탐색 시간 τ, 계수 분해)와 탐색 계획 `searchStep`(조건이 바뀔 때만 굴림, `World.search`·`cue`, 전용 `searchRng`), 매 틱 `updateVision` 으로 병사별 `known` 갱신(직접 본 것을 `comms.ts` 가 외쳐 퍼뜨림)·진영 합친 `contacts` 만듦 (두 병사가 지난 틱과 같은 자리·몸 높이면 시선 검사 결과를 `SightCache` 에서 재사용 — 계산 캐시라 `stateHash` 와 무관). 튜닝 상수 `VISION` |

### [`Terrain/`](../dotnet/Tctp.Sim/Terrain) — 지도 형식과 지형 격자

| 파일 | 내용 |
|---|---|
| [`Map.cs`](../dotnet/Tctp.Sim/Terrain/Map.cs) | `MapData` 형식 (면·선 지물, 지명, 고도 격자) |
| [`Terrain.cs`](../dotnet/Tctp.Sim/Terrain/Terrain.cs) | 지형 격자: 지도의 면·선 지물을 1m 칸으로 굽고(`terrainOf`, 지도마다 한 번), 종류별 성질 표 `TERRAIN` (지물 높이·시야 감쇠·은폐·엄폐·이동 배율). 고도 base64 디코드와 쌍선형 `elevAt` |

### [`Content/`](../dotnet/Tctp.Sim/Content) — 콘텐츠 형식: 장비·편제·시나리오

| 파일 | 내용 |
|---|---|
| [`Equipment.cs`](../dotnet/Tctp.Sim/Content/Equipment.cs) | 화기(`Weapon`: 직사/곡사·탄약·유효사거리)·탄약(`Ammo`: 관통력·폭발·폭발 반경·제압 반경)·장구(`Gear`: 무게) 형식, `LoadoutItem`, 화기 칸 `WEAPON_SLOTS`(주 1·보조 1), 검사 `checkLoadout` (칸 초과 포함) |
| [`Scenario.cs`](../dotnet/Tctp.Sim/Content/Scenario.cs) | 편제 `OrgTemplate` (공통 장구 `kit`, 조 → 직책 → 휴대 장비, 출처·추정 메모), `strengthOf`, `checkOrg` |
| [`Scenario.cs`](../dotnet/Tctp.Sim/Content/Scenario.cs) | 시나리오 형식, `ContentDb`, `buildSoldiers` (편제·대형·이름으로 병사 생성) |

### [`View/`](../dotnet/Tctp.Sim/View) — 프런트엔드와 맞닿는 곳: 고정 틱 세션, 화면용 스냅샷

| 파일 | 내용 |
|---|---|
| [`Save.cs`](../dotnet/Tctp.Sim/View/Save.cs) | 저장·불러오기 형식 `SaveData`(`SAVE_VERSION`, 시나리오 id·시드·틱·`stateHash`·명령 기록): `makeSave`, `parseSave`(옛·새 버전·빠진 항목은 `SaveError` 로 거부, 옮기기는 `migrate`), `restoreSession`(새 세계에 리플레이 → 해시가 다르면 거부, 정지 상태로) |
| [`Aar.cs`](../dotnet/Tctp.Sim/View/Aar.cs) | 사후검토: `analyzeBattle`(처음 상태의 세계에 명령 기록을 재생하며 사건 `AarEvent` — 처음 발견 `contact`·무력화/사망 `casualty`·제압 `suppressed` — 와 병사별 노출 틱을 모음, 끝 `stateHash` 포함), `AarReplay`(시간축 `seek`: 앞으로는 이어 돌리고 뒤로는 처음부터 다시) |
| [`Session.cs`](../dotnet/Tctp.Sim/View/Session.cs) | `Session`: 명령 접수(`issue`), 실제 시간 → 고정 틱 진행(`advance`, 상한 `LOOP.maxFrame`), `commandLog`, 일시정지 |
| [`Snapshot.cs`](../dotnet/Tctp.Sim/View/Snapshot.cs) | `snapshot(world, viewer, {truth})`: 렌더러용 순수 데이터 (JSON 직렬화 가능, `World` 와 참조 공유 없음). 정보 안개: 모르는 적은 빠지고, 아는 적은 `contact` = seen(실제 위치)·last(마지막 위치), 적의 이름·직책은 비운다. `truth` 는 디버그용 |

### [`Tctp.Drills/`](../dotnet/Tctp.Drills) — 행동 확인장 드릴(e2e)과 테스트 도우미

| 파일 | 내용 |
|---|---|
| [`Drills.cs`](../dotnet/Tctp.Drills/Drills.cs) | 행동 확인장 드릴 `DRILLS` (작은 평지·고도 + 배치 + 명령 기록 + 확인 항목 `ever`/`always`/`end`/초, 묶음 `DRILL_GROUPS`: 이동·사격·제압·지형 시야·자세·상태 시야·도랑·참호·매복·경계), 진행기 `DrillRun` (확인 항목별 결과·판정 틱). `npm test` 와 브라우저 `?debug=drills`(서버의 `DrillService`)가 같이 쓴다 |
| [`TestUtil.cs`](../dotnet/Tctp.Drills/TestUtil.cs) | 테스트·드릴용 평지 `flatMap`·고도 `withElev`, 병사 `soldier`·장비 지급 `arm`, 시험용 장비 `testCatalog` |

### 프런트엔드 경계

```
프런트엔드 ──Command──▶ Session.issue
          ◀─Snapshot── Session.snapshot(viewer)      지도(MapData)는 판 시작 때 한 번
          Session.advance(실제 경과 초)
```

- 프런트엔드는 시뮬 상태를 직접 읽지 않는다. 오가는 것은 `Command`·`Snapshot`·`MapData` 뿐이고 셋 다 JSON 이며, `ws://localhost:5180` 으로 주고받는다
  (서버 [`Server.cs`](../dotnet/Tctp.Tools/Server.cs), 화면 쪽 [`server.ts`](../packages/client/src/server.ts)·[`host.ts`](../packages/client/src/host.ts)). 세션은 서버가 돌린다.
- 그리는 방식만 바꿀 때: 클라이언트의 `Renderer` 구현을 새로 만들어 [`game.ts`](../packages/client/src/game.ts) 에서 바꿔 끼운다.
- `Snapshot` 의 이동 목표(`dest`, 이동 행동의 목표)와 남은 경유점(`via`)은 보는 진영 병사만 담긴다.

### 1틱의 흐름

```
step(world, commands)
  1. commands 를 순서대로 applyCommand  ← 상태를 바꾸는 입구는 여기뿐
     applyDueOrders: 혼란·위축으로 미뤄 둔 명령 중 때가 된 것 적용
     updateLeaders: 교전 규칙(hold·return·free)에 따라 할 일 없는 병사에게 사격 행동 부여
  2. world.tick++
  3. updateActions: 행동할 수 있는 병사(무력화·제압·패닉 아님)만 id 순서로 행동 처리 함수를 한 걸음 진행, 끝나면 행동 비움
       move: 목표 쪽으로 speedOf(자세·하중·지구력·다리) × 선 칸의 move 배율 × DT 만큼 직선 이동. 다음 칸이 통행 불가면 그 자리, MOVE.arrive 안이면 끝
     → separate: 겹친 병사를 SPACING.min 으로 떼어 놓음 (걷는 병사가 비킴)
  3b. updateHearing: 이번 틱 탄의 총성·폭발음을 병사마다 듣고 스트레스 (적 소리면 적어도 위협 인지 + heardTick, 상한 heardCap, #35)
  4. updateBody: 평온이 깨지면 휴식 그침, 지구력 소모·회복(휴식 중에만 제대로), status 결정 (제압·패닉·무력화면 엎드림, 위협 인지면 앉음), 스트레스 감소 → 심리 단계 갱신 → 기본 상태 전환 (감시 ↔ 휴식, `updateBaseState`, world.stateRng, #25)
  5. updateScan: 병사마다 볼 곳(lookAim)을 정하고 눈(look)을 그쪽으로 돌린다 — 사격 중이면 겨누는 쪽, 직사 탄이 스치면 반응 시간 뒤 어림한 쏜 쪽(곡사는 무시), 적 소리를 들었으면 소리 크기만큼의 확률로 그쪽(총구·폭발점), 아니면 보는 시간이 다 될 때 경계 구역 안 / 아는 적 쪽 (world.lookRng)
  6. updateVision: 매 틱 진영별로 적을 본다 (무력화·패닉 병사는 관측자에서 빠지고, 발견 조건에 심리 단계 계수)
       이미 보던 적 → 아무 관측자나 시선 투과율 ≥ VISION.track 이면 계속 봄
       아니면 관측자 id 순서로 탐색 계획(P∞ 로 끝내 찾는가 한 번, 찾으면 지수 분포 시각)을 굴려 시야 안에서 시간이 닿으면 발견 (world.searchRng, 결정적)
       못 보면 마지막 위치를 VISION.memory 틱 동안 기억, 처음 발견하면 log 에 남김
```

- 명령은 상태를 직접 바꾸지 않고, 틱 시작 때 `step` 안에서만 적용된다. 그래서 `(지도, 시드, 초기 편성, TimedCommand[])` 만 있으면 같은 판을 다시 만들 수 있다.
- `stateHash` 는 tick, RNG 상태, 병사 id·위치(mm 반올림)·자세·상태·스트레스·심리 단계·미뤄 둔 명령 틱·지구력·하중·혈액·부상·마지막 위협 틱, 병사별 `known`(id·틱·보임·위치)과 전해지는 중인 `reports` 를 섞는다. 상태에 새 필드를 넣으면 해시에도 넣어야 결정성 테스트가 그 필드를 검사한다.
- `Soldier` 는 위치·방향·이동 목표·소속(분대/조)과 이름·직책·몸 크기·휴대 장비, 몸 상태(하중·자세·상태·부상·혈액·스트레스·지구력)를 가진다 ([objects/soldier.md](objects/soldier.md)). 장비는 id 로만 들고, 성능은 `ContentDb.equipment` 에서 찾는다 (하중은 편성 때 계산해 둔다).
- 지형 격자는 지도에서만 만들어지고 바뀌지 않아 해시에 넣지 않는다. 1199 × 1001 칸 기준 굽기에 약 60ms.

## 클라이언트 (`packages/client/src`)

| 파일 | 내용 |
|---|---|
| [`main.ts`](../packages/client/src/main.ts) | 진입점. `?scenario=<id>` 가 있으면 게임, `?load=1` 이면 저장한 판, 없으면 메뉴 |
| [`content.ts`](../packages/client/src/content.ts) | `content/` 를 번들에 넣어 `ContentDb`·시나리오·캠페인으로 묶음. 지도는 시나리오를 고를 때 따로 불러옴 |
| [`menu.ts`](../packages/client/src/menu.ts) | 메뉴 화면: 과정 고르기(TACTICAL·COMMAND·STAFF) → 제대 과정·훈련 목록·브리핑/편제/장비 탭 → 훈련 시작 |
| [`drills.ts`](../packages/client/src/drills.ts) | 행동 확인장 화면 (`?debug=drills[&drill=<id>][&seed=<n>]`, 시드를 주면 재생·전체 실행 모두 그 시드): 드릴 목록(묶음별 접기·묶음 실행)·전체 실행(e2e, 통과 수·실패 항목), 재생·속도·한 틱 앞/뒤, 탄 자취·조준선·스트레스 고리·행동 이름표·고른 병사 시야(선 사람을 계속 볼 수 있는 거리, 광선별 `lineOfSight`)·적마다 시선선(투과율·끊긴 곳·발견 %/초)·등고선 덧그리기, 지도 호버 시 지형 값, 확인 항목(판정 시각·지금 값·참/거짓), 병사 카드(자세·상태·행동·스트레스/지구력/혈액/탄창 막대, 고르면 행동 진행·몸·위치·장비·아는 적·적마다 시선과 발견 배율·원본 값, 방금 바뀐 값 강조)·명령 기록·기록. 디버그라 정보 안개 없이 서버가 드릴의 실제 상태(병사·시선·시야·확인 결과)를 프레임으로 준다 |
| [`drill-format.ts`](../packages/client/src/drill-format.ts) | 확인장용 한국어 이름표·행동 설명(`actionView`: 목표·남은 거리·조준/점사 진행)·명령 한 줄 |
| [`drill-profile.ts`](../packages/client/src/drill-profile.ts) | 확인장 시선 단면도: 고른 병사 눈 → 적 겨냥 높이까지 1m 마다 지면(파인 칸은 바닥)·지물 높이(칸 종류 색)·시선·끊긴 곳과 까닭. 세로를 늘려(배율 표시) 수십 cm 차이를 보인다. 적은 지도의 시선선·시선 표 줄·단면도 위 고르기 막대(◀ #id ▶, 적이 둘 이상일 때)로 고르고, 안 고르면 가장 가까운 적 |
| [`drill-timeline.ts`](../packages/client/src/drill-timeline.ts) | 확인장 시간축: 병사별 행동 줄, 고른 병사의 스트레스·지구력·혈액 그래프, 명령·판정 표시. 누르거나 끌면 그 틱으로 간다 (뒤로는 처음부터 다시 돌림) |
| [`game.ts`](../packages/client/src/game.ts) | 게임 화면: 입력 → `Command`, 서버가 보낸 스냅샷 그리기, HUD. 렌더러는 인터페이스로만 쓴다 |
| [`aar.ts`](../packages/client/src/aar.ts) | 사후검토 패널 (게임 중 R): 지금까지의 명령 기록을 `analyzeBattle` 로 다시 돌려 사건 목록(클릭하면 그 시각으로)·노출 시간·지문 일치 여부를 보이고, 슬라이더로 시간축을 오가며 "실제 위치 / 그 시각 아군이 알던 것" 을 전환. 열려 있는 동안 판은 멈추고 명령은 받지 않는다 |
| [`saveload.ts`](../packages/client/src/saveload.ts) | 저장 칸 하나(localStorage `tctp.save`). 게임 중 Ctrl+S = 저장, Ctrl+O = `?load=1` 로 다시 열어 `startSavedGame` 이 리플레이로 복원. 실패하면 이유를 알리고 메뉴로 |
| [`renderer.ts`](../packages/client/src/renderer.ts) | `Renderer` 인터페이스: `setMap`·`resize`·`draw(RenderView)`, 화면 ↔ 지도(`screenToMap`·`pickSoldier`), 시점(`lookAt`·`pan`·`zoomAt`). 카메라·투영은 구현이 가진다 |
| [`canvas2d.ts`](../packages/client/src/canvas2d.ts) | `Canvas2DRenderer`: 지금 쓰는 2D 탑뷰 구현. `Snapshot` 만 읽는다. 마지막 위치만 아는 적은 흐리게 (`contactAlpha`). `showContours` 로 고도 격자 등고선 (기본 끔, 확인장만 켬) |
| [`iso25d.ts`](../packages/client/src/iso25d.ts) | `Iso25DRenderer`: 2.5D 등각 투영 POC. 지도의 고도(`@tctp/model` 의 `elevAt`)로 지형·지물·병사를 들고 건물은 고정 높이로 세운다. 가림 처리는 묶음별 먼 것부터 그리기뿐이다 |
| [`camera.ts`](../packages/client/src/camera.ts) | 2D 탑뷰용 지도 미터 ↔ 화면 픽셀 변환, 커서 기준 확대 |

```
마우스·키 ─▶ host.issue(cmd) ──WebSocket──▶ 서버 Session.Issue
서버: 실제 시간 → 고정 틱 (정지 중 0, 상한 LOOP.maxFrame), 명령은 {tick, cmd} 로 commandLog 에 남기고 틱 처음에 적용 ──▶ snapshot
requestAnimationFrame: host.snapshot(scenario.player) → renderer.draw({snapshot, selected}) → HUD
```

- 조작: 좌클릭 = 분대 선택 (한 명을 누르면 같은 분대 전원), 우클릭 = 이동, Ctrl+우클릭 = 지금 이동 경로 끝에 경유점 이어 붙이기 (`via`, 선택 병사의 경로는 경유점을 지나는 꺾은선으로 그림), 휠 = 확대, 가운데 드래그 = 지도 이동, Space = 일시정지, Ctrl+S = 저장, Ctrl+O = 불러오기, Esc = 메뉴.
- 저장은 시나리오 id + 시드 + `commandLog` 만 적는다 (스냅샷 없음). 불러오기는 처음부터 리플레이하므로 긴 판일수록 느려진다 — 느려지면 스냅샷을 더하고 `SAVE_VERSION` 을 올린다.
- 시드는 URL `?seed=` 로 받는다 (기본 = 시나리오의 seed). `?truth=1` 이면 정보 안개를 끄고 모르는 적도 흐리게 그린다 (디버그).
- 사격 조작: 아는 적 위 우클릭 = 조준사격 (`fire`), Shift+우클릭 = 그 지점 제압사격 (`suppress`, 다시 하면 지점 전환), X = 고른 분대의 사격 그침 (사격·재장전 중인 병사에게 `stop`, 이동사격은 건드리지 않음). 고른 병사의 사격 목표(`fireAt`)는 점선으로, 탄은 `Snapshot.shots` 로 `drawShots`(`renderer.ts`, 2D·2.5D 공용)가 그린다 (탄 자취 `SHOT_FX.tracerSec`, 탄착, 폭발 원). 3D 렌더러는 아직 탄을 그리지 않는다.
- 렌더러는 URL `?view=` 로 고른다: `2d` (기본), `iso` (2.5D POC), `3d` (`@tctp/render3d` POC, Q/E 회전·R/F 기울기), `split` (둘을 나란히, 같은 세션·선택을 공유).

## 도구 (`packages/tools/src` · `dotnet/Tctp.Tools`)

| 파일 | 명령 | 내용 |
|---|---|---|
| [`fetch-osm.ts`](../packages/tools/src/fetch-osm.ts) | `npm run fetch-map` | Overpass 에서 bbox 의 지물을 받아 미터 좌표 `MapData` 로 변환해 `content/maps/<id>.json` 에 저장. 원본은 `content/maps/raw/` 에 캐시 (`--from-cache` 로 재변환만) |
| [`elevation.ts`](../packages/tools/src/elevation.ts) | (fetch-osm 이 호출) | AWS Terrain Tiles (terrarium PNG) 를 받아 고도 격자로 재표본화. PNG 디코더는 직접 구현 |
| [`Charts.cs`](../dotnet/Tctp.Tools/Charts.cs) | `npm run charts` | 튜닝 상수로 수치 계산 그래프를 그려 `docs/calc/img/*.svg` 로 쓴다 (식은 시뮬과 같게 옮김) |
| [`Headless.cs`](../dotnet/Tctp.Tools/Headless.cs) | `npm run headless` | 시나리오(`--scenario`, 기본 배틀 드릴 1)를 시드마다 돌려 `stateHash`, 진영별 첫 발견 시각, 아는 적 수, 소요 시간을 출력. 명령은 임시로 "플레이어 부대 전원이 적 부대 위치로 이동" |
| [`Bench.cs`](../dotnet/Tctp.Tools/Bench.cs) | `npm run bench:vision -- [--sec 초] [--n 20,100,700] [--move] [--threads 1]` | 실제 지도에 병사 N명(양 진영 격자)을 깔고 틱당 시뮬 시간·시야 비용·실시간 배수·`stateHash` 를 출력. 기본은 제자리(감시), `--move` 는 파랑 전원 이동(시선 캐시가 안 듣는 최악). 시야 비용 줄이기 전후 해시 비교에 쓴다 |

## 데이터

- [`content/maps/rasdorf.json`](../content/maps/rasdorf.json) 이 유일한 지도. 시나리오가 `map` 으로 가리킨다.
- [`content/campaign.json`](../content/campaign.json): 과정(TACTICAL·COMMAND·STAFF) → 제대 과정 → 훈련(시나리오 id) 목록, 잠김 표시.
- [`content/scenarios/*.json`](../content/scenarios): 지도·시드·플레이어 진영·시작 화면·브리핑·부대(편제 id, 위치, 방위각, 대형 column/line, 간격). 지금은 `bd1-react-to-contact` 하나.
- [`content/orgs/*.json`](../content/orgs): 편제 (`rok-rifle-squad` 8명, `kpa-infantry-squad` 12명). [`content/equipment.json`](../content/equipment.json): 화기·탄약 목록. [`content/names.json`](../content/names.json): 이름 생성용 성·이름.
- 지도 좌표: 원점 = 북서쪽 모서리, x 동쪽, y 남쪽 (화면 방향과 같음). 고도는 base64 Int16LE, 0.1m 단위.

## 테스트

- `npm test` = `dotnet/Tctp.Tests` (이름으로 고르기: `npm test -- golden`). 골든 회귀 `GoldenTest` 는 16판의 매 틱 해시·스냅샷·기록을 지킨다. [`dotnet/Tctp.Tests/WorldTest.cs`](../dotnet/Tctp.Tests/WorldTest.cs) (이동·도착 정지, 같은 시드 + 같은 명령 기록 → 같은 해시), [`dotnet/Tctp.Tests/SessionTest.cs`](../dotnet/Tctp.Tests/SessionTest.cs) (고정 틱 분할·상한, 정지 중 명령 보류, 세션 기록 리플레이 = 같은 해시, 스냅샷 JSON 왕복·참조 분리·타 진영 `dest` 제외, 정보 안개), [`dotnet/Tctp.Tests/SaveTest.cs`](../dotnet/Tctp.Tests/SaveTest.cs) (저장 → 불러오기 = 같은 틱·해시·이어서 진행해도 같음, 옛·새·없는 버전 거부, 다른 판 거부), [`dotnet/Tctp.Tests/SoldierTest.cs`](../dotnet/Tctp.Tests/SoldierTest.cs) (하중 합·하중 속도 감소, 자세 속도·높이, 지구력 소모·멈춤 소량 회복·지친 속도, 휴식 회복·휴식 그침·평온 아니면 휴식 거부, 포복 소모, 심리 단계 문턱·패닉 회복 문턱, 위협 인지 앉기, 혼란 명령 지연, 제압 고착과 해제, 패닉 명령 거부·관측 불가, 심리 단계 발견 조건 계수, 다리 부상 포복, 무력화·사망), [`dotnet/Tctp.Tests/VisionTest.cs`](../dotnet/Tctp.Tests/VisionTest.cs) (지형 굽기·고도 디코드, 시선 차단·감쇠·능선, 발견·등 뒤·건물 너머·기억과 망각, 통행 불가 칸), [`ContentTest`](../dotnet/Tctp.Tests/ContentTest.cs) (편제 인원 8·12, 전원 하중 ≤ 몸무게 × 0.45, 시나리오의 편제·장비 참조, 시작 위치 통행 가능, 이름 중복 없음). [`dotnet/Tctp.Tests/FireTest.cs`](../dotnet/Tctp.Tests/FireTest.cs) (조준사격·모르는 적·건물 차단·재장전·탄 소진·기관총 제압·엄폐·유탄·결정성), [`dotnet/Tctp.Tests/VolumeTest.cs`](../dotnet/Tctp.Tests/VolumeTest.cs) (사격량: 기준 발 수·6발 명령 둘레 퍼짐·탄 부족·거리/뚜렷함/심리·조준사격 한 발·같은 시드 같은 해시), [`Program.cs`](../dotnet/Tctp.Tests/Program.cs) (모든 드릴을 실제 장비로 끝까지 돌려 확인 항목 검사 — 새 행동은 드릴을 더해 확인). 공용 도우미는 [`dotnet/Tctp.Drills/TestUtil.cs`](../dotnet/Tctp.Drills/TestUtil.cs).
- CI ([`.github/workflows/ci.yml`](../.github/workflows/ci.yml)): push·PR 마다 `npm run check` (typecheck + Biome + C# 시험) 와 `npm run build`.
