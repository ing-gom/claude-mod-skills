---
name: mod-assembly-map
description: 게임 어셈블리 디컴파일 산출물을 5개 카테고리 (Resources / Game Internals / UI Screens / Data Models / Runtime Systems) 로 분류한 검색 인덱스 ASSEMBLY_MAP.md 를 생성. 이후 AI 가 매번 디컴파일 트리 전체를 grep 하지 않도록 토큰을 절약하는 1회성 작업. 디컴파일이 끝난 직후, 또는 게임 패치로 어셈블리가 갱신된 후 호출. mod-bootstrap 의 Phase 3 에서 자동 호출됨.
---

# mod-assembly-map

디컴파일된 게임 어셈블리는 보통 **수천 ~ 수만 개 type** 를 포함한다. AI 가 매 conversation 마다 전체 트리를 탐색하면 토큰이 폭발하므로, **한 번만** 카테고리화 인덱스를 만들어 이후 lookup 으로 사용한다.

핵심 산출물은 `ASSEMBLY_MAP.md` — 검색용 단일 파일.

---

## 언제 호출하는가

1. `ilspy-decompile` (또는 dnSpy / ILSpy GUI) 로 막 디컴파일이 끝났을 때
2. 게임 패치로 어셈블리가 갱신되어 기존 `ASSEMBLY_MAP.md` 가 stale 일 때
3. 처음 보는 게임의 모딩 entry point 를 빠르게 잡고 싶을 때
4. `mod-bootstrap` 의 Phase 3 에서 자동

**호출하지 않는 경우**: 기존 `ASSEMBLY_MAP.md` 가 있고 게임 버전이 동일할 때 — 그냥 그 파일을 읽으면 됨.

---

## 5개 카테고리 정의

분류 모호 시 **무엇에 hook 하려면 여길 본다** 기준으로 결정.

### 1. Resources
**정의**: 코드가 아닌 자산 — 텍스처, 사운드, 폰트, JSON / XML / YAML 데이터.

**hook 시점**: 텍스트·이미지 교체, 데이터 driven 콘텐츠 추가.

**일반 마커**:
- 폴더: `Resources/`, `StreamingAssets/`, `Data/`, `Assets/`
- 파일: `*.json`, `*.yaml`, `*.png`, `*.ogg`, `*.fnt`
- 코드 type: `ResourceLoader`, `*Database`, `*Catalog` (코드지만 데이터 access 진입점)

### 2. Game Internals
**정의**: 런타임 시스템 매니저, 싱글톤, 의존성 주입 컨테이너. 게임 lifecycle 의 backbone.

**hook 시점**: 게임 시작 / 종료 / 씬 전환 시 init·teardown 가로채기.

**일반 마커**:
- 이름 패턴: `*Manager`, `*Service`, `*System`, `*Controller`, `Game`, `App`, `Bootstrap`
- 단일 instance: `Instance`, `Singleton<T>`, `[CreateAssetMenu]`
- `MonoBehaviour` 중 `Awake` / `Start` 에서 static 등록하는 type

### 3. UI Screens
**정의**: 메뉴, HUD, 모달, 오버레이. **눈에 보이는** UI.

**hook 시점**: 새 버튼 추가, 패널 교체, 텍스트 오버라이드.

**일반 마커**:
- 이름 패턴: `*Screen`, `*Panel`, `*Window`, `*Hud`, `*Overlay`, `*Modal`, `*Menu`
- Godot: `Control` 상속 노드
- Unity: `Canvas` / `RectTransform` / UGUI / UI Toolkit 사용
- 보통 `*View` 와 `*Presenter` 짝으로 나옴

### 4. Data Models
**정의**: 도메인 객체 — Card, Item, Recipe, Character, Enemy, Quest 등. **데이터를 들고 다니는** 클래스.

**hook 시점**: 새 카드 / 아이템 / 캐릭터 추가, 기존 값 modify.

**일반 마커**:
- 보통 `[Serializable]` / `[DataContract]` / `record` / POCO
- 게임 도메인 명사: `Card`, `Item`, `Power`, `Relic`, `Skill`, `Buff`, `Recipe`, `Quest`
- 짝: `*Data`, `*Definition`, `*Config`, `*Template` (디스크 직렬화 wrapper)
- 보통 `Resources` 카테고리에서 로드되어 `Game Internals` 의 매니저에 등록

### 5. Runtime Systems
**정의**: 게임플레이 loop 의 actual 동작 — combat tick, save/load, audio mixer, input handling, scoring.

**hook 시점**: 게임플레이 메커니즘 변경, 새 액션 / 효과 / 버프 추가.

**일반 마커**:
- combat / battle / encounter 관련 type 전부 (`CombatLoop`, `TurnController`, `EncounterRunner`)
- save / load: `SaveSystem`, `ProfileManager`, `SaveData`
- audio: `AudioMixer`, `SoundBank`, `SfxPlayer`
- input: `InputAction`, `InputMap`, `*Binding`

### 분류 충돌 시

**규칙**: 한 type 가 여러 카테고리에 걸치면 **hook 빈도가 높을 카테고리** 로 분류. 예:
- `CardDatabase` — 데이터(2) / 매니저(2) 양쪽. → 보통 hook 은 "카드 등록" 이므로 Data Models 로.
- `CombatHUD` — UI(3) / 런타임(5). → 보통 hook 은 UI 변경이므로 UI Screens 로.

분류가 정말 모호하면 양쪽에 entry 두되 한쪽에 `(또한: <카테고리>)` 명시.

---

## 작업 절차

### Step 1 — 디컴파일 경로 확인

```powershell
# mod-bootstrap Phase 2 의 출력 경로
$DECOMPILE_ROOT = ".\decompiled\<assembly-name>"
Test-Path $DECOMPILE_ROOT
```

없으면 사용자에게 디컴파일 경로 요청. ilspycmd 가 type 별 파일 분할 출력했다면 다음과 같은 구조:

```
decompiled/Assembly-CSharp/
  ├─ Game.cs
  ├─ CardManager.cs
  ├─ Combat/
  │    ├─ CombatLoop.cs
  │    └─ TurnController.cs
  ├─ Data/
  │    ├─ Card.cs
  │    └─ Item.cs
  ├─ UI/
  │    ├─ MainMenuScreen.cs
  │    └─ ShopPanel.cs
  └─ ...
```

### Step 2 — 네임스페이스·폴더 단위 1차 분류

전체 grep 대신 **폴더 / namespace 레벨** 에서 결정. 보통 게임 코드는 폴더 구조가 카테고리와 정합.

```powershell
Get-ChildItem -Recurse -Directory $DECOMPILE_ROOT |
  Select-Object FullName,
                @{N='FileCount';E={(Get-ChildItem $_.FullName -File -Filter *.cs).Count}} |
  Where-Object FileCount -gt 0 |
  Sort-Object FileCount -Descending
```

각 폴더를 5개 카테고리 중 하나에 할당. 1차 추정은 폴더 이름 (Combat/UI/Data 등) 기반.

### Step 3 — 마커 grep 으로 카테고리 검증

폴더 이름이 모호한 경우 (예: `Core/`, `Common/`), 다음 grep 으로 검증:

```bash
# Game Internals 마커
grep -l "Manager\|Singleton\|Service" -r --include='*.cs' <folder>

# UI Screens 마커
grep -l "Canvas\|RectTransform\|Control\b\|Hud\|Screen\|Panel" -r --include='*.cs' <folder>

# Data Models 마커
grep -l "\[Serializable\]\|record\s\+\w\+\|public class \w*Data\b" -r --include='*.cs' <folder>

# Runtime Systems 마커
grep -l "Tick\|Update\b.*delta\|Encounter\|Combat\|TurnController" -r --include='*.cs' <folder>
```

마커 hit 수가 가장 많은 카테고리로 결정.

### Step 4 — Hook entry point 표 추출

각 카테고리에서 **모드가 hook 할 가능성이 높은 메서드** 를 5 ~ 15개씩 추출. 추출 기준:

- public method (private 은 patch 가능하지만 fragile)
- 이름이 도메인 동사: `OnPlay`, `Use`, `Apply`, `Trigger`, `Spawn`, `Open`, `Show`
- 반환 / 매개변수에 데이터 모델 등장 (Card, Item 등)

표 형식:

```markdown
| 메서드 | 파일:라인 | 시그니처 요약 | hook 시 영향 |
|---|---|---|---|
| Card.OnPlay | Data/Card.cs:142 | (Combat ctx) → void | 카드 사용 효과 변경 |
| CardManager.Register | CardManager.cs:78 | (Card c) → void | 신규 카드 등록 |
```

### Step 5 — ASSEMBLY_MAP.md 생성

다음 템플릿으로 단일 파일 작성:

```markdown
# ASSEMBLY_MAP — <게임명> v<게임 버전>

**디컴파일 경로**: `<DECOMPILE_ROOT>`
**대상 어셈블리**: `<MainAssembly>.dll` (<크기>)
**type 총 수**: <N>
**생성 일자**: <YYYY-MM-DD>

> AI 에게: 이 파일은 게임 어셈블리의 카테고리 인덱스다. "X 를 hook 하고 싶다" 요청을 받으면 먼저 아래 카테고리 표에서 X 가 속할 카테고리를 식별한 뒤, 해당 카테고리 섹션의 hook entry point 표를 본다. 디컴파일 트리 전체 grep 은 인덱스로 답이 안 나올 때만.

---

## 카테고리 개요

| 카테고리 | type 수 | 대표 폴더 / namespace | 핵심 hook 시점 |
|---|---|---|---|
| Resources | <N> | <폴더 리스트> | 데이터·자산 교체 |
| Game Internals | <N> | <폴더 리스트> | lifecycle / 매니저 |
| UI Screens | <N> | <폴더 리스트> | UI 변경 |
| Data Models | <N> | <폴더 리스트> | 콘텐츠 추가·수정 |
| Runtime Systems | <N> | <폴더 리스트> | 게임플레이 메커니즘 |

---

## Resources

**폴더**: <리스트>
**로더 entry**: <파일:라인>

### 데이터 포맷
- <포맷>: <위치> (예: `Card` JSON → `Resources/cards/*.json`)

### Hook entry points
| 메서드 | 파일:라인 | 시그니처 | hook 시 영향 |
|...|...|...|...|

---

## Game Internals
(동일 구조)

## UI Screens
(동일 구조 — 추가 컬럼: "씬 전환 시점")

## Data Models
(동일 구조 — 추가 컬럼: "디스크 wrapper 파일")

## Runtime Systems
(동일 구조 — 추가 컬럼: "tick 빈도")

---

## Grep cheatsheet

이후 conversation 에서 빠르게 lookup 하기 위한 명령 모음:

```bash
# 특정 도메인 객체 정의 찾기
grep -rn "public class Card\b" <DECOMPILE_ROOT>

# 특정 메서드를 호출하는 곳 찾기
grep -rn "\.OnPlay(" <DECOMPILE_ROOT>

# UI 텍스트 리터럴 위치
grep -rn "\"<특정 게임 텍스트>\"" <DECOMPILE_ROOT>
```

---

## 변경 이력
- <YYYY-MM-DD> v<게임 버전>: 초기 생성
```

### Step 6 — 검증

```powershell
# 생성된 인덱스가 합리적 범위인가
(Get-Content .\ASSEMBLY_MAP.md | Measure-Object -Line).Lines  # 200 ~ 1500 line 권장

# 카테고리당 hook entry point 표가 1개 이상 있는가
Select-String -Path .\ASSEMBLY_MAP.md -Pattern "^### Hook entry points" | Measure-Object | Select-Object -ExpandProperty Count  # 5 (카테고리 수) 이상
```

5개 카테고리 모두에 hook entry point 표가 1개 이상 있어야 함. 0개인 카테고리는 분류 누락 (대부분 Resources 가 빠짐).

---

## 토큰 효율 비교

| 접근 | conversation 당 토큰 |
|---|---|
| 매번 디컴파일 트리 grep | 수만 토큰 (파일 수만큼 누적) |
| ASSEMBLY_MAP.md 1회 생성 + lookup | 첫 생성 시 1만 토큰, 이후 conversation 당 약 1천 토큰 |
| ASSEMBLY_MAP.md + 카테고리 섹션만 부분 로드 | conversation 당 약 200 ~ 500 토큰 |

본 스킬의 ROI 는 conversation 2 ~ 3개부터 양수.

---

## 안티패턴

### 1. 카테고리 5개를 무조건 다 채우기

❌ Resources 가 없는 게임 (모든 데이터를 코드 const 로 하드코딩) 에 억지로 Resources 섹션 채우기.
✅ "해당 카테고리 없음 (이유: ...)" 한 줄로 충분.

### 2. ASSEMBLY_MAP 에 전체 메서드 리스트 넣기

❌ Card 클래스의 100개 메서드를 다 표에 넣음 → 토큰 부피만 큼.
✅ **hook 가능성이 높은** 5 ~ 15개만. 사용자 / AI 가 부족하다 느끼면 그때 grep.

### 3. 게임 버전 명시 누락

❌ 어셈블리가 갱신됐는데 stale 한 ASSEMBLY_MAP 으로 잘못된 시그니처 인용.
✅ 헤더에 게임 버전 + 생성 일자 명시. 게임 패치 후 항상 regenerate.

### 4. 분류 기준 일관성 없음

❌ A 게임은 폴더 기반, B 게임은 namespace 기반, C 게임은 type 이름 기반 — 한 프로젝트 안에서 섞임.
✅ 5개 카테고리 정의 (위) 의 마커를 일관 적용. 폴더 / namespace 명시는 보조.

---

## Origin note

여러 게임의 디컴파일된 어셈블리를 한 conversation 에서 반복 탐색하면서 같은 grep 을 매번 다시 돌리던 비효율을 막기 위해 작성. 디컴파일은 1회, 인덱스는 1회 — 이후 N 개 conversation 에서 lookup 만.

5개 카테고리는 카드 게임 / 액션 / 시뮬레이션 등 다양한 장르를 거치면서 수렴된 분류. 특수 장르 (MMO, RTS) 에서는 카테고리 추가 가능하지만 5개로 시작해 부족하면 늘리는 방향 권장.
