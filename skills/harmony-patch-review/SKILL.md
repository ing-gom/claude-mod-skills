---
name: harmony-patch-review
description: Harmony 패치 작성/수정 시 안전성 검토. Prefix vs Postfix 선택 기준, 시그니처 드리프트 (AccessTools.Method null 체크), Transpiler 안전 (CodeMatcher 권장), patch 우선순위 충돌, ref/out·async·generic patching 함정 등을 체크리스트와 검증 명령으로 점검. [HarmonyPatch] 어트리뷰트가 새로 추가됐거나 기존 패치 시그니처를 손댈 때 호출.
---

# harmony-patch-review

Harmony patch 는 게임 메서드를 hook 하는 강력한 도구이지만, **게임 패치 한 번에 모드 전체가 깨질 수 있는 fragility** 도 같이 가져온다. 이 스킬은 patch 작성 / 수정 시 흔한 함정을 잡아낸다.

---

## 언제 호출하는가

1. 새 `[HarmonyPatch]` 어트리뷰트가 추가됐을 때
2. 기존 patch 의 대상 메서드 / 필드 시그니처를 손댈 때
3. 게임 버전 업데이트 후 patch 동작 검증이 필요할 때
4. patch 충돌이 의심될 때 (다른 모드와 같은 메서드를 hook)

---

## 1. Prefix vs Postfix 선택

### Prefix
**원본 메서드 실행 전에** 호출. 사용 목적:
- 원본 메서드 실행 자체를 막거나 (`return false`) 인자를 변형
- 원본 결과에 영향을 미칠 사전 상태 설정

```csharp
[HarmonyPrefix]
[HarmonyPatch(typeof(Card), nameof(Card.OnPlay))]
static bool Prefix(Card __instance) {
    if (ShouldSkip(__instance)) return false;  // 원본 메서드 실행 차단
    return true;
}
```

**`return false` 의 의미**: 원본 메서드 실행 skip + 같은 메서드를 patch 한 다른 Prefix 들도 skip. 동일 메서드를 patch 한 다른 모드와 충돌 가능성 ↑.

### Postfix
**원본 메서드 실행 후에** 호출. 사용 목적:
- `__result` 수정으로 반환값 변형
- 원본 실행 결과를 보고 추가 처리

```csharp
[HarmonyPostfix]
[HarmonyPatch(typeof(Card), nameof(Card.GetDamage))]
static void Postfix(Card __instance, ref int __result) {
    __result = ApplyMyMultiplier(__instance, __result);
}
```

### 선택 기준

| 목적 | 선택 |
|---|---|
| 반환값 / out 매개변수 수정 | **Postfix** + `ref __result` |
| 원본 실행 차단 | Prefix + `return false` (충돌 위험 인지 후) |
| 원본 인자 변형 | Prefix + `ref` 매개변수 |
| 원본 실행 결과 관찰만 | Postfix (mutation 없이) |
| 원본 실행 전후 모두 필요 | Prefix + Postfix 분리 (state 는 static field 로 전달) |

**원칙**: 가능하면 **Postfix 선호**. 충돌 가능성 낮고 의도 명확.

---

## 2. 시그니처 드리프트 방어

게임이 패치되면 hook 대상 메서드 / 필드의 시그니처가 바뀔 수 있다. 자동 감지 + 명확한 fail-fast 로깅이 필수.

### `AccessTools.Method` null 체크

```csharp
// ❌ NEVER — null 이면 silent fail (게임에서 모드가 동작 안 함, 원인 불명)
var method = AccessTools.Method(typeof(Card), "OnPlay");
harmony.Patch(method, prefix: ...);
```

```csharp
// ✅ null 체크 + 명확한 로그
var method = AccessTools.Method(typeof(Card), "OnPlay");
if (method == null) {
    Debug.LogError("[YourMod] Card.OnPlay not found — game version may have changed signature");
    return;
}
harmony.Patch(method, prefix: ...);
```

### `[HarmonyPatch(...)]` 어트리뷰트는 이름 mismatch 시 런타임 예외

```csharp
[HarmonyPatch(typeof(Card), nameof(Card.OnPlay))]   // ✅ nameof — 메서드 rename 시 컴파일 에러로 즉시 감지
[HarmonyPatch(typeof(Card), "OnPlay")]              // ⚠ 문자열 — rename 감지 못함, 런타임에야 발견
```

`nameof` 가 항상 우선. 단 `internal` / `private` 메서드는 컴파일러가 접근 막아 `nameof` 사용 불가 → 문자열 + 위 null 체크 패턴 병행.

### `TargetMethod` 패턴 (메서드를 코드로 결정)

```csharp
[HarmonyPatch]
static class MyPatch {
    static MethodBase TargetMethod() {
        var m = AccessTools.Method(typeof(Card), "OnPlay");
        if (m == null) throw new Exception("Card.OnPlay not found");
        return m;
    }
    static void Postfix() { ... }
}
```

`TargetMethod` 가 throw 하면 patch 등록이 실패하고 모드는 계속 실행 — game crash 회피.

### 검증

```bash
# 모든 AccessTools.Method 호출 주변에 null 체크가 있는지
grep -A3 "AccessTools\.\(Method\|Field\|Property\)" <patch dirs>
```

null 체크 없는 호출이 있다면 위 패턴으로 보강.

---

## 3. ref / out / __result 함정

### `ref __result` 와 값 타입

```csharp
// ❌ 값 타입 __result 를 그냥 받으면 복사 — 수정 무효
static void Postfix(int __result) { __result = 100; }  // 효과 없음

// ✅ ref 로 받아야 수정 반영
static void Postfix(ref int __result) { __result = 100; }
```

### 참조 타입 `__result`

```csharp
// 참조 타입은 ref 없어도 멤버 수정은 반영. 객체 자체 교체는 ref 필요.
static void Postfix(List<int> __result) { __result.Add(99); }    // ✅ 멤버 수정
static void Postfix(ref List<int> __result) { __result = new(); } // 객체 교체
```

### 원본 메서드의 `ref` / `out` 매개변수

원본의 `ref` / `out` 매개변수는 patch 에서도 동일 modifier 로 받아야 함:

```csharp
// 원본: bool TryParse(string s, out int result)
static void Postfix(string s, ref int result) { ... }            // ❌ out 인데 ref
static void Postfix(string s, out int result) { result = 0; ... } // ✅
```

---

## 4. Transpiler 안전 가이드

Transpiler 는 가장 강력하고 가장 깨지기 쉬운 patch 형태. 가능하면 회피, 불가피하면 다음 원칙:

### Raw IL 인덱스 회피, `CodeMatcher` 사용

```csharp
// ❌ raw IL 인덱스 의존 — 게임 패치 한 번에 깨짐
codes[5].opcode = OpCodes.Ldc_I4_1;
```

```csharp
// ✅ CodeMatcher — 패턴 기반, IL 변경에 견고
var matcher = new CodeMatcher(instructions);
matcher.MatchForward(false,
    new CodeMatch(OpCodes.Ldfld, AccessTools.Field(typeof(Card), "damage")),
    new CodeMatch(OpCodes.Ldc_I4));
if (matcher.IsValid) {
    matcher.SetOperandAndAdvance(...);
} else {
    Debug.LogError("[YourMod] Transpiler match failed in target method");
    return instructions;
}
```

### 매치 실패는 fail-loud

매치가 실패했는데 silent 로 원본 instructions 만 반환하면 모드가 동작 안 하는 이유를 찾기 어렵다. 항상 log + 원본 반환:

```csharp
if (!matcher.IsValid) {
    Debug.LogError($"[YourMod] Transpiler failed in {original.Name} — game version may have changed");
    return instructions;
}
```

### Transpiler 대신 Prefix / Postfix 가능한지 먼저 검토

대부분의 "원본 동작 변경" 은 Prefix (`return false` 후 재구현) 또는 Postfix (`__result` 수정) 로 가능. Transpiler 는 이 둘로 못하는 경우 (메서드 중간 분기 변경, 루프 내부 hook 등) 만 사용.

---

## 5. Patch 우선순위 / 순서

여러 모드가 같은 메서드를 patch 하면 실행 순서가 충돌 원인. Harmony 의 우선순위 메커니즘:

```csharp
[HarmonyPriority(Priority.High)]   // 다른 patch 보다 먼저
[HarmonyBefore("com.othermod.id")] // 특정 모드보다 먼저
[HarmonyAfter("com.othermod.id")]  // 특정 모드 다음에
```

### 권장
- 일반 모드: 우선순위 명시하지 않음 (`Priority.Normal` 자동)
- 다른 모드의 결과를 read 만 하면 `[HarmonyAfter(...)]`
- 원본 동작을 차단하는 Prefix (`return false`) 는 우선순위 충돌 가능 → 가능하면 Postfix 변환 또는 다른 모드 작성자와 협의

### 충돌 진단 코드

```csharp
var info = Harmony.GetPatchInfo(targetMethod);
foreach (var p in info.Prefixes)
    Debug.Log($"Prefix from {p.owner} priority {p.priority}");
foreach (var p in info.Postfixes)
    Debug.Log($"Postfix from {p.owner} priority {p.priority}");
```

이 출력을 모드 부팅 시 한 번 찍으면 다른 모드와 같은 메서드를 hook 했는지 즉시 파악 가능.

---

## 6. 특수 케이스 — async / generic / property / 생성자

### async 메서드
컴파일러가 생성한 state machine 의 `MoveNext` 를 patch 해야 함. `AccessTools.Method` 로는 안 잡힘. 일반적인 우회: async 메서드 직접 patch 대신, 그 메서드를 호출하는 동기 메서드를 patch.

### generic 메서드
```csharp
var m = AccessTools.Method(typeof(Container), "Get").MakeGenericMethod(typeof(Item));
```

### Property getter / setter
```csharp
[HarmonyPatch(typeof(Card), "Damage", MethodType.Getter)]
[HarmonyPatch(typeof(Card), "Damage", MethodType.Setter)]
```

### 생성자
```csharp
[HarmonyPatch(typeof(Card), MethodType.Constructor)]
[HarmonyPatch(typeof(Card), MethodType.Constructor, new[] { typeof(int) })]  // 오버로드 명시
```

---

## 검증 절차

수정 직후:

### Step 1 — 모든 patch 등록 지점에 null 체크

```bash
grep -B1 -A3 "AccessTools\.\(Method\|Field\|Property\)" <patch dirs>
```
각 호출 직후 null 체크 + log 가 있는지 확인. 없으면 §2 패턴으로 보강.

### Step 2 — Prefix `return false` 사용 위치 검토

```bash
grep -rn "return false" <patch dirs>
```

각 사용 사례에 대해:
- 정말 원본 차단이 필요한가? (Postfix 로 대체 가능?)
- 다른 모드와의 충돌 위험 검토했는가?

### Step 3 — Transpiler 매치 실패 처리 확인

```bash
grep -B2 -A5 "CodeMatcher\|MatchForward\|MatchBackward" <patch dirs>
```

`IsValid` 체크 + fail-loud 로그 + 원본 instructions 반환 패턴이 있는지 확인.

### Step 4 — 문자열 메서드명 검출

```bash
grep -rn "HarmonyPatch.*\".*\"" <patch dirs>
```

`nameof()` 로 대체 가능한 문자열은 모두 변환 (단, `internal` / `private` 은 예외).

### Step 5 — Diff 요약

```
harmony-patch-review 결과
- 신규/수정 patch: <개수> (<파일 목록>)
- AccessTools null 체크 누락: 0건 / N건
- Prefix return false: <개수> (충돌 위험 검토 완료 여부)
- Transpiler fail-loud 누락: 0건 / N건
- nameof() 미사용 문자열 메서드명: 0건 / N건 (private/internal 제외)
- 권장 변경: <한 줄, 없으면 "없음">
```

---

## 부팅 시 self-check (권장 패턴)

모드 초기화 시 patch 등록 결과를 한 번 출력하면 사용자 환경 진단이 쉬워진다:

```csharp
public static void OnModLoaded() {
    var harmony = new Harmony("com.yourmod.id");
    harmony.PatchAll();

    int patched = harmony.GetPatchedMethods().Count();
    Debug.Log($"[YourMod] Harmony patched {patched} methods");

    // 충돌 감지
    foreach (var m in harmony.GetPatchedMethods()) {
        var info = Harmony.GetPatchInfo(m);
        var owners = info.Owners.Where(o => o != "com.yourmod.id").ToList();
        if (owners.Any())
            Debug.Log($"[YourMod] {m.DeclaringType?.Name}.{m.Name} also patched by: {string.Join(", ", owners)}");
    }
}
```

게임 부팅 시 충돌 가능 patch 가 즉시 로그에 노출되어 사용자가 모드 호환성 이슈를 빠르게 보고할 수 있다.

---

## 참고 자료

- Harmony 공식: https://harmony.pardeike.net/
- HarmonyX (BepInEx fork): https://github.com/BepInEx/HarmonyX
- Transpiler / CodeMatcher 문서: https://harmony.pardeike.net/articles/patching-transpiler-codes.html

---

## Origin

이 스킬은 [STS2 Card Advisor](https://github.com/ing-gom/sts2-card-advisor) 가 다루는 런타임 성능 영역과는 다른 — Harmony patch 의 **game-version-survival 안전성** — 영역을 위해 신규 작성됐다. 단일 모드 프로젝트의 Harmony 사용 경험과 Harmony 공식 문서의 함정 사례를 종합. `mod-perf-guard` (런타임 비용) 와 `harmony-patch-review` (구조 안전성) 는 자매 스킬로, 같은 patch 코드를 두 관점에서 검토한다.
