# 객체 — 현재 게임이 정의하는 것

코드(`dotnet/Tctp.Sim`)와 데이터(`content/`)에 있는 객체를 정리한다. 코드가 바뀌면 같이 고친다. 필드·함수 이름은 camelCase 로 적는다 (C# 에서는 PascalCase).
설계 의도는 [`../DESIGN.md`](../DESIGN.md), 모듈 구조는 [`../ARCHITECTURE.md`](../ARCHITECTURE.md).
값들이 섞여 결과가 되는 식(속도·산포·발견 확률·스트레스 증감·난수)은 [`../calc/`](../calc/README.md).

| 문서 | 객체 | 코드 | 데이터 |
|---|---|---|---|
| [soldier.md](soldier.md) | 병사 `Soldier`, 부상 `Wound`, 몸 크기 `BodySize`, 휴대 장비 `LoadoutItem` | [`Core/Types.cs`](../../dotnet/Tctp.Sim/Core/Types.cs), [`Body/Soldier.cs`](../../dotnet/Tctp.Sim/Body/Soldier.cs) (`BODY`), [`Body/Wound.cs`](../../dotnet/Tctp.Sim/Body/Wound.cs) | 편제에서 생성 |
| [action.md](action.md) | 행동 `Action` (명령 → 임무 → 행동 → 장비 구조) | [`Command/Action.cs`](../../dotnet/Tctp.Sim/Command/Action.cs) | — |
| [equipment.md](equipment.md) | 화기 `Weapon`, 탄약 `Ammo`, 장구 `Gear` | [`Content/Equipment.cs`](../../dotnet/Tctp.Sim/Content/Equipment.cs) | [`content/equipment.json`](../../content/equipment.json) |
| [comms.md](comms.md) | 통신: 수단(목소리·워키토키·배낭 무전기)·통신 그래프·보고 전파 | [`Perception/Comms.cs`](../../dotnet/Tctp.Sim/Perception/Comms.cs) | [`content/equipment.json`](../../content/equipment.json) (무전기) |
| [org.md](org.md) | 편제 `OrgTemplate` → 조 `OrgTeam` → 직책 `OrgMember` | [`Content/Scenario.cs`](../../dotnet/Tctp.Sim/Content/Scenario.cs) | [`content/orgs/*.json`](../../content/orgs) |
| [scenario.md](scenario.md) | 시나리오 `Scenario`, 부대 배치 `ForceSpec`, 브리핑, 캠페인 | [`Content/Scenario.cs`](../../dotnet/Tctp.Sim/Content/Scenario.cs), `client/content.ts` | [`content/scenarios/*.json`](../../content/scenarios), [`content/campaign.json`](../../content/campaign.json), [`content/names.json`](../../content/names.json) |
| [terrain.md](terrain.md) | 지형 격자 `Terrain`, 칸 성질 `TerrainProps` | [`Terrain/Terrain.cs`](../../dotnet/Tctp.Sim/Terrain/Terrain.cs) | 지도(`content/maps`)에서 생성 |
| [world.md](world.md) | 월드 `World`, 아는 적 `Contact`, 명령 `Command`, 화면용 `Snapshot` | [`Core/Types.cs`](../../dotnet/Tctp.Sim/Core/Types.cs), [`Command/Order.cs`](../../dotnet/Tctp.Sim/Command/Order.cs), [`View/Snapshot.cs`](../../dotnet/Tctp.Sim/View/Snapshot.cs), [`Perception/Vision.cs`](../../dotnet/Tctp.Sim/Perception/Vision.cs) | — |

## 관계

```
campaign.json ─ 과정 → 제대 과정 → 시나리오 id
                                      │
Scenario ─ forces[] ─ ForceSpec ─ org id ─▶ OrgTemplate ─ teams[] ─ members[] ─ loadout[] ─ item id ─▶ Weapon ─ ammo id ─▶ Ammo
   │                                                                                              (EquipmentCatalog)
   └─ buildSoldiers(scenario, ContentDb) ─▶ Soldier[] ─▶ createWorld(map, seed, soldiers) ─▶ World
                                                                                              ├─ terrain: Terrain (지도에서 구움)
                                                                                              ├─ contacts: 진영별 Contact[]
                                                                                              └─ snapshot(world, viewer) ─▶ Snapshot (렌더러가 읽음)
```

- 데이터 객체(장비·편제·시나리오)는 JSON 이고 id 로 서로 가리킨다. 병사는 장비를 id + 수량으로만 들고, 성능은 카탈로그에서 찾는다.
- 상태가 바뀌는 객체는 `World` 안의 `Soldier`(행동 `Action` 포함)·`Contact` 뿐이고, `step` 안에서만 바뀐다.
- 사격 판정은 [../calc/fire.md](../calc/fire.md), 부상은 [soldier.md](soldier.md) "부상", 늘고 주는 수치(`RATES`)는 [../calc/rates.md](../calc/rates.md), 흔들림·난수는 [../calc/random/](../calc/random/README.md).
