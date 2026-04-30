---
name: mod-perf-guard
description: 게임 모드 핫패스 (폴링 노드, _Process/Update, Harmony patch, reflection) 코드 변경 직후 호출. 매 호출 할당, 폴링 cadence, reflection 캐시, 가지치기 순서, LINQ/박싱 등 성능 회귀 안티패턴을 체크리스트와 검증 명령으로 잡아낸다. Godot/Unity C# 모드 기준.
---

# mod-perf-guard

게임 플레이 중 마이크로 stutter / 프레임 드롭이 다시 생기지 않도록, 핫패스 수정에 회귀가 없는지 검토한다.

체크리스트의 각 항목은 **실제로 출시된 모드에서 한 번 터졌던** 회귀 패턴이다. 추상 원칙이 아니라 "다시 들어오면 막아야 하는 안티패턴" 으로 다룬다.

---

## 언제 호출하는가

다음 중 하나라도 해당되면 **수정 직후, 빌드/배포 전에** 이 스킬을 돌린다:

1. 추가 개선 / 리팩터 작업을 시작하기 전 (사용자가 "다음 작업" 언급 시)
2. 핫패스에 해당하는 파일이 변경됐을 때
3. 새 폴링 노드 / 새 `_Process` · `Update` 콜백 / 새 reflection 호출을 추가했을 때

### 핫패스 분류

코드를 다음 분류 중 하나에 두면 핫패스다:

| 분류 | 트리거 빈도 | Godot | Unity |
|---|---|---|---|
| 매 프레임 / 매 틱 | 60 Hz+ | `_Process(double delta)`, `_PhysicsProcess` | `Update`, `LateUpdate`, `FixedUpdate` |
| 매 프레임 렌더 / GUI | 60 Hz+ | `_Draw`, custom Control 렌더 | `OnGUI`, `OnRenderObject` |
| 폴링 노드 | 0.2 ~ 5 Hz | `Timer` + signal, custom `_Process` 폴링 | `Coroutine` 기반 polling, `InvokeRepeating` |
| Harmony patch | 게임 호출마다 | Prefix/Postfix on hot game methods | (동일) |
| Reflection 호출 | 객체마다 다회 | `Type.GetField`, `GetMethod`, `Activator.CreateInstance` | (동일) |

핫패스 디렉터리(`<hot-path dirs>`) 는 보통 다음에 해당:
- 폴링 / 패치: `<your project>/Patches/`, `<your project>/Hooks/`
- 렌더링 / UI: `<your project>/UI/`, `<your project>/Render/`
- Adapter / 진입점: `<your project>/Adapters/`, `<your project>/Selection/`
- Reflection 캐시 클래스: 직접 위치 지정

---

## 체크리스트 — 안티패턴

### 1. 노드 / 컬렉션 순회: 매 호출 할당 금지

**대표 회귀 사례.** 일부 엔진 API 는 호출마다 새 컬렉션을 할당해 GC 스파이크를 일으킨다. 핫패스에서 사용 금지.

#### Godot

`GetChildren()` 은 매 호출마다 새 `Godot.Collections.Array` 를 할당한다.

```csharp
// ❌ NEVER (매 프레임 / 매 폴 / 매 틱 코드에서)
foreach (var child in root.GetChildren())
{
    if (child is Node n) Walk(n);
}

// ✅ ALWAYS
int count = root.GetChildCount();
for (int i = 0; i < count; i++)
{
    var child = root.GetChild(i);
    if (child != null) Walk(child);
}
```

#### Unity

`FindObjectsOfType<T>()`, `GetComponentsInChildren<T>()`, `GameObject.FindGameObjectsWithTag` 는 매 호출마다 새 배열 할당.

```csharp
// ❌ NEVER (Update / OnGUI / 매 폴)
var enemies = GameObject.FindObjectsOfType<Enemy>();

// ✅ 캐시 + 변경 시 invalidate
private Enemy[] _enemyCache;
private void OnSceneLoaded() => _enemyCache = GameObject.FindObjectsOfType<Enemy>();

// ✅ 또는 non-alloc 변형 (List 재사용)
private static readonly List<Enemy> _scratch = new();
root.GetComponentsInChildren(_scratch); // 같은 List 재사용, 새 배열 할당 없음
```

#### 검증

핫패스 디렉터리에서 다음 grep 결과가 0 건이어야 함:

```bash
# Godot
grep -rn "GetChildren()" <hot-path dirs>

# Unity
grep -rn "FindObjectsOfType\|FindGameObjectsWithTag\|GetComponentsInChildren<" <hot-path dirs>
```

---

### 2. 가지치기 순서: cheap → expensive

서브트리 DFS / 재귀 검색 / 컴포넌트 탐색 같은 **무거운 검사는 후보 노드일 때만** 호출.
그 전에 typeName 매치 / 가시성 / 태그 같은 O(1) 검사로 거른다.

```csharp
// ❌ 모든 visible 노드에서 DFS 가 도는 형태 — O(N²) 가능
if (IsVisibleInTree(root) && HasMatchingChildren(root) && (HasSignal(root) || IsTargetType(typeName)))

// ✅ O(1) 검사로 후보 거른 뒤 DFS
if (IsVisibleInTree(root)
    && (IsTargetType(typeName) || HasSignal(root))   // O(1) 후보 검사
    && HasMatchingChildren(root))                    // 이때만 DFS
```

원칙: **AND 체인은 비싼 조건이 가장 마지막**. 짧은 단락 평가가 평균 비용을 좌우한다.

---

### 3. 폴링 주기 baseline

**500ms (2 Hz) 가 baseline.** UI 응답성을 위해 100ms / 200ms 같은 짧은 값으로 무분별하게 내리지 말 것.

대부분의 모드 폴링 (보상 화면 감지, 인벤토리 변화 감지, 상점 진입 등) 은 첫 노출 지연 +0.3 초 정도를 수용하는 게 stutter 회피보다 항상 이득. 새 폴링 노드도 500ms 이상에서 시작.

빠른 반응이 필요하면 **폴링 대신 게임 시그널 / 이벤트에 hook** 하는 방향으로 재설계 — 폴링은 시그널이 없을 때의 폴백 수단.

---

### 4. Reflection 결과는 반드시 캐싱

`Type.GetField` / `GetMethod` / `GetProperty` 는 내부적으로 메타데이터 조회 — 빠르지 않다. 핫패스에서 매번 호출 금지.

```csharp
// ❌ NEVER (객체마다 호출되는 메서드 안에서)
var field = obj.GetType().GetField("damage", BindingFlags.NonPublic | BindingFlags.Instance);
return field?.GetValue(obj);

// ✅ static dictionary 캐시
private static readonly Dictionary<Type, FieldInfo?> _damageFieldCache = new();

private static FieldInfo? GetDamageField(Type t)
{
    if (!_damageFieldCache.TryGetValue(t, out var field))
    {
        field = t.GetField("damage", BindingFlags.NonPublic | BindingFlags.Instance);
        _damageFieldCache[t] = field;
    }
    return field;
}
```

GC 친화적인 대안: `ConditionalWeakTable<Type, FieldInfo>` (Type 이 unload 될 때 자동 제거).

---

### 5. 매 프레임 / 매 폴: LINQ · 문자열 · 박싱 금지

핫패스 안에서 다음을 피한다:

- `Where().ToList()`, `Select().ToArray()`, `OrderBy()` → `for` 루프 + 미리 할당된 `List<T>`
- `string.Format`, `$"..."` interpolation in tight loop → `StringBuilder` + 사전 포맷, 또는 cached string
- `object` 박싱이 일어나는 generic dictionary key (`Dictionary<int, ...>` 에 `enum` 키 등) → 구조체 키 + `EqualityComparer<T>.Default`
- `Enumerable.Sum()`, `Count()` (특히 `IEnumerable<T>` 위에서) → 직접 카운터 변수
- `params object[]` 인자 (예: `string.Format(fmt, a, b)` 의 a/b 박싱) → 명시적 오버로드 또는 `Span<T>` 기반 API

---

### 6. Harmony Prefix / Postfix 는 짧게

게임이 빈번히 호출하는 메서드에 patch 하는 경우, Prefix / Postfix 본문은 다음 원칙을 따른다:

- 무거운 분석 작업을 직접 하지 말 것 — **결과를 캐시 + 다음 폴/이벤트에서 lazy 수집**
- patch 안에서 reflection 직접 호출 금지 — 위 §4 캐시 패턴 적용
- 새 컬렉션 할당, LINQ, 문자열 포맷 모두 §5 와 동일하게 금지
- patch 본문이 30 줄 넘어가면 별도 메서드로 빼고 patch 본문은 dispatch 만

```csharp
// ❌ patch 안에서 무거운 분석
[HarmonyPatch(typeof(Card), "OnPlay")]
static void Postfix(Card __instance) {
    var allEnemies = Object.FindObjectsOfType<Enemy>();         // 매 호출 할당
    var weak = allEnemies.Where(e => e.HasDebuff("weak"));     // LINQ
    foreach (var e in weak) ScoreCard(__instance, e);          // 무거움
}

// ✅ patch 는 dispatch, 분석은 lazy
[HarmonyPatch(typeof(Card), "OnPlay")]
static void Postfix(Card __instance) {
    PendingScoreQueue.Enqueue(__instance);   // 짧은 등록만
}
// → 별도 polling / signal 콜백에서 큐 비우며 분석
```

---

## 검증 절차

수정 직후 다음을 순서대로 실행:

### Step 1 — 매 호출 할당 회귀 스캔

```bash
# Godot
grep -rn "GetChildren()" <hot-path dirs>

# Unity
grep -rn "FindObjectsOfType\|FindGameObjectsWithTag\|GetComponentsInChildren<" <hot-path dirs>
```

출력이 비어있어야 한다. 1 건이라도 나오면 즉시 위 §1 패턴으로 변환.

### Step 2 — 신규 핫패스 진입점 식별

변경된 파일에서 다음 시그니처가 새로 추가됐는지 확인:

- Godot: `_Process(double delta)`, `_PhysicsProcess`, `_Draw`
- Unity: `Update`, `LateUpdate`, `FixedUpdate`, `OnGUI`
- Harmony: 새 `[HarmonyPatch(...)]` Prefix / Postfix
- 폴링: `Timer`, `Tween`, `await ToSignal`, `Coroutine`, `InvokeRepeating`

해당된다면 위 체크리스트 1~6 을 모두 통과하는지 코드 리뷰.

### Step 3 — 폴링 주기 확인

```bash
grep -rn "PollInterval\|InvokeRepeating\|StartCoroutine\|new WaitForSeconds" <hot-path dirs>
```

폴링 주기 값이 모두 500ms (`0.5f`) 이상이어야 한다. 그보다 짧다면 정당화 코멘트가 필요하거나, 시그널 hook 으로 재설계.

### Step 4 — Diff 요약

사용자에게 다음 형식으로 보고:

```
mod-perf-guard 검토 결과
- 매 호출 할당 회귀: 0건 / N건
- 신규 핫패스: <파일:라인> 또는 없음
- 폴링 주기: 모두 500ms 이상 / 위반 <파일:값>
- 리스크: <한 줄, 없으면 "없음">
```

---

## 의도적으로 검토하지 않는 것

- 정적 데이터 (json, csv, asset) 변경 — 런타임 비용 영향 없음
- 한 번만 호출되는 초기화 / 빌드 / 점수 계산 로직 — 호출 빈도가 낮으므로 stutter 의 원인이 될 수 없음
- 빌드 산출물 / 외부 도구 / 대시보드 코드 — 게임 런타임과 무관

---

## Origin

이 스킬은 [STS2 Card Advisor](https://github.com/ing-gom/sts2-card-advisor) v1.2.1 의 사후 정리에서 출발했다. 폴링 노드의 매 폴 DFS 안에서 `GetChildren()` 호출이 매번 새 `Godot.Collections.Array` 를 할당해 GC 스파이크 → normal play 중 마이크로 stutter 로 이어졌다. 수정은 `GetChildCount()` + `GetChild(i)` 로의 단순 치환이지만, 동일 패턴이 어떤 Godot / Unity C# 모드에서도 동일한 회귀를 만들 수 있어 일반 체크리스트로 추출.

자세한 사후 분석: [`CHANGELOG.md` v1.2.1 섹션](https://github.com/ing-gom/sts2-card-advisor/blob/master/CHANGELOG.md).
