---
name: mod-goal
description: 게임 모드 개발 작업의 종료 조건 (finish line) 을 검증 가능한 형태로 작성하는 가이드. Claude Code 내장 /goal 의 도메인 어댑터 — 모드 빌드 / 로드 / Harmony patch 적용 / 동작 / 회귀 부재 5개 카테고리의 termination condition 템플릿을 제공한다. 사용자가 "이 작업 끝까지 자동으로 해줘", "이거 완성되면 멈춰", "MVP 끝낼 때까지" 라고 말하거나 /goal 을 호출하기 직전에 적용. mod-bootstrap Phase 6 종료 직후 코드 작성 페이즈 진입 시 자연 후속 가이드.
---

# mod-goal

장기 작업을 "사용자가 매 턴 입력하지 않아도 finish line 까지 자동 진행" 시키는 패턴은 Claude Code v2.1.139+ 의 [`/goal`](https://code.claude.com/docs/en/goal), Continue 의 background tasks, Cursor 의 agent 모드 등 도구마다 형태가 다르다. 공통적으로 **"무엇이 완료인가" 를 평가 모델이 판정 가능한 형태로 적어야** 한다.

이 가이드는 모드 개발 도메인에서 그 종료 조건을 어떻게 적을지 — 어떤 grep / 명령 / 로그 라인이 *Claude 의 출력에 등장하면* "끝" 으로 판정될 수 있는지를 카테고리별 템플릿으로 정리한다.

---

## 언제 적용하는가

다음 중 하나라도 해당되면 작업 시작 **전** 에 termination condition 부터 적는다:

1. 사용자가 "이거 자동으로 끝까지 해줘" / "MVP 끝낼 때까지" / "버그 사라질 때까지" 라고 말할 때
2. Claude Code 의 `/goal` 슬래시 명령을 호출하려 할 때 — 호출 직전에 조건 문구를 정제
3. `mod-bootstrap` Phase 6 (핸드오프) 가 끝난 직후 — 첫 코드 작성 사이클을 끊김 없이 가져가고 싶을 때
4. 여러 Harmony patch 를 연속 작성해야 하는데 매 단계마다 사용자 컨펌이 부담스러울 때

**적용하지 않는 경우**:
- 단일 턴으로 끝날 작업 (검증 비용이 더 큼)
- 게임 클라이언트 실행이 사람 개입 없이는 불가능한 검증 (예: "이 카드가 화면에 잘 그려진다" — Claude 출력으로 검증 불가)

---

## 평가 모델이 보는 것 = Claude 의 출력

Claude Code `/goal` 의 평가 모델 (Haiku 등) 은 **conversation 본문** 만 본다. 별도 명령을 실행하거나 파일을 읽지 않는다. 따라서 조건은 항상 Claude 가 *답변에 paste 할* 출력 형태로 작성해야 한다.

```
✅ "rg 'legacy_id' returns no matches under src/Patches; dotnet build exits 0"
   → Claude 가 rg 출력과 dotnet build 결과를 paste 하면 판정 가능

❌ "이 카드의 효과가 잘 적용된다"
   → Claude 가 어떻게 paste 해야 판정될지 불명. 외부 게임 실행 필요.

❌ "테스트 통과"
   → 어떤 테스트? 통과의 정의는? 평가 모델이 자의적으로 해석.
```

---

## 모드 개발의 5가지 종료 조건 카테고리

작업 성격에 따라 다음 카테고리 중 하나 이상을 조합. 한 goal 에 2~4개 clause 를 AND 로 연결하는 게 표준.

### 1. Build — 컴파일이 통과한다

가장 기본. 모든 코드 변경의 minimum bar.

```
dotnet build --verbosity quiet exits 0; no warnings under CS####
```

verifier-friendly 변형:

```
dotnet build 2>&1 | tail -5 의 마지막 줄에 "Build succeeded" 가 포함된다
```

### 2. Load — 모드 DLL 이 게임에 로드된다

게임 실행 시 모드 로더 로그 (BepInEx / MelonLoader / Godot mod manager) 에 모드 ID 가 등장하는지로 검증.

```
ModLoader.log 의 마지막 100줄에 "[<ModId>] Loaded" 라인이 존재
```

게임을 사람이 실행해야 하면 검증 불가 — 그 경우 `mod-hot-reload` 의 headless 부팅 옵션 또는 `mod-headless-data-dump` 패턴으로 자동화.

### 3. Patch — Harmony patch 가 실제로 적용된다

`Harmony.GetPatchInfo` 로 시그니처 매칭과 actual patch 등록을 확인.

```
Harmony.GetPatchInfo(typeof(Card).GetMethod("OnPlay")) 의 Prefixes count >= 1
```

또는 디버그 로그 한 줄로:

```
첫 OnPlay 호출 시 "[<ModId>] prefix invoked" 가 ModLoader.log 에 출력된다
```

### 4. Behavior — 의도된 동작이 일어난다

가장 어려운 카테고리. **반드시 로그 / 파일 / grep 출력 형태로 검증 가능** 해야 한다.

```
"공격 카드 사용 시 +1 공격력 적용" 의 검증:
→ 테스트 시나리오를 헤드리스로 실행 → 출력 로그에 "Attack value: 6 (base 5 + 1)" 등장
```

게임 내 시각 효과·사운드는 이 카테고리로 검증 불가 — 별도 사람 QA 단계로 분리.

### 5. Regression — 회귀가 없다

기존 동작이 깨지지 않았는지. 보통 다른 4개 조건과 짝지어 사용.

```
mod-perf-guard 체크리스트의 모든 grep 명령이 0 match 반환
mod-perf-guard 체크리스트의 모든 grep 명령이 0 match 반환; 기존 통합 테스트 N개 모두 통과
```

---

## Phase별 ready-to-paste 템플릿

상황별 정제된 goal 문구. `/goal` 또는 동등 메커니즘 호출 시 그대로 paste.

### A. 첫 MVP 빌드 (mod-bootstrap 직후 / "v0.1 끝낼 때까지")

```
v0.1 MVP completion:
  1. dotnet build --verbosity quiet exits 0
  2. <ModName>.dll exists at $(GameInstallPath)/mods/<ModName>/
  3. MOD_CONCEPT.md 의 "MVP scope (v0.1)" 의 모든 bullet 이 코드에 구현됨
     (Claude 는 각 bullet 에 대응하는 코드 위치를 paste 로 인용해야 함)
  4. mod-perf-guard 체크리스트 grep 명령이 모두 0 match
```

### B. 단일 Harmony patch 작성 ("이 메서드 hook 끝까지 해줘")

```
Harmony patch for <FQN method signature> complete:
  1. [HarmonyPatch] attribute 가 추가된 새 파일 1개
  2. dotnet build 통과
  3. harmony-patch-review 의 7개 체크 (Prefix/Postfix 선택, AccessTools null check,
     충돌 priority 등) 가 본 conversation 에 paste 됨 — 모두 ✅
  4. 패치 메서드의 시그니처가 ASSEMBLY_MAP.md 의 hook entry point 표와 일치
```

### C. 게임 패치 대응 ("EA 업데이트 따라잡기")

```
Post-game-patch sync complete:
  1. ilspy-decompile 재실행 결과 새 ASSEMBLY_MAP.md 가 헤더에 새 게임 버전 표시
  2. 기존 모든 Harmony patch 파일에 대해 AccessTools.Method(...) != null
     체크 코드가 들어 있음 (grep "AccessTools.Method.*!=.*null" 매치 == patch 수)
  3. dotnet build 통과
  4. 변경된 시그니처가 있다면 changelog 의 ## Game patch <version> 섹션에 기록
```

### D. 버그 수정 ("이 stack trace 사라질 때까지")

```
Fix <bug summary>:
  1. 재현 명령 <repro-command> 의 출력에 <error-pattern> grep 0 match
  2. dotnet build 통과
  3. fix 가 적용된 파일이 1~3개 (큰 refactor 가 동반되지 않음을 보증)
     — git diff --stat 의 file count 가 3 이하
  4. 기존 통합 테스트 N개 모두 통과 (있을 경우)
```

### E. 단일 카드 / 아이템 / 능력 추가 (data-driven 모드)

```
Add <feature name>:
  1. <data-file>.json 에 새 entry 추가, JSON 파싱 통과 (json.tool exit 0)
  2. 새 entry id 가 <DataLoader>.GetAll() 호출 결과에 포함됨
     (Claude 가 reflection 또는 헤드리스 실행 결과 paste)
  3. dotnet build 통과
  4. 새 entry 가 ASSEMBLY_MAP.md 의 Data Models 카테고리 type 정의와 schema 일치
```

---

## 도구별 호출 방법

| 도구 | 호출 방식 |
|---|---|
| **Claude Code 2.1.139+** | `/goal <위 템플릿 paste>` — 평가는 Haiku 가 자동. 충족 전까지 추가 턴 자동 실행 |
| **Cursor** | Agent 모드 + "Done when: ..." 형태로 task prompt 에 포함. agent 가 매 step 후 평가 |
| **Continue** | Background task 시작 시 prompt 에 "Stop when: ..." 명시 |
| **Cline / Roo Code** | Task 진입 시 system prompt 에 termination condition 포함 |
| **Aider** | `aider --message "Work until: ..."` — Aider 는 multi-turn auto 없으므로 사용자가 매 턴 컨펌 |
| **자동 평가 없는 도구** | conversation 시작에 조건 명시 + 매 응답 끝에 "조건 충족 여부 self-check" 1줄 요청 |

자동 평가가 없는 도구에서도 조건을 명시하는 것 자체로 가치 있음 — Claude 가 *자체적으로* 작업 종료 시점을 판단할 수 있게 된다.

---

## 안티패턴

### 1. 주관적 조건

❌ `"코드가 깔끔하다"`, `"동작이 잘 된다"`, `"버그가 없다"`
✅ 출력 / 파일 상태에 대한 객관적 술어. "rg ... 0 match", "exit 0", "json.tool exit 0" 등.

### 2. 외부 상태 의존

❌ `"게임을 실행해서 카드를 사용했을 때 효과가 보인다"` — Claude 가 직접 게임 GUI 를 확인할 수 없음
✅ 헤드리스 실행 출력 / 로그 grep 으로 표현. 시각 확인은 사람 QA 로 분리하고 그건 goal 밖.

### 3. 너무 많은 clause

❌ 10개 조건을 AND 로 — 평가 모델이 길어진 conversation 끝에서 정확히 보기 힘듦
✅ 2~4개 clause. 5개 넘으면 goal 을 phase 로 분할 (`v0.1 build` → `v0.1 load` → `v0.1 patch`).

### 4. 검증이 불가능한 종류로 표현된 회귀 부재

❌ `"기존 기능이 안 깨졌다"` — 어떻게 검증?
✅ 구체적 grep / 테스트 list. "기존 X 테스트 N개 통과" / "perf-guard grep 명령 6개 모두 0 match".

### 5. 작업 시작 후 goal 변경

❌ 도중에 "사실 이것도 해야 한다" 추가 — termination 이 흔들려 자동 진행 안정성 깨짐
✅ 도중 발견된 추가 사항은 별도 goal 또는 다음 phase 로 분리. 현재 goal 은 그대로 유지.

### 6. clause 사이 의존성 누락

❌ `dotnet build 통과 AND Harmony 적용 확인 로그 출력` — build 안 됐는데 후자 검증 시도 시 헛수고
✅ 순서 명시: clause 1 (build) 가 안 되면 clause 2 (load) 는 평가하지 않음. "in order: 1 → 2 → 3" 표기.

---

## 검증 명령

이 가이드를 적용한 직후 다음을 확인:

```bash
# 1. goal 본문이 외부 상태 (게임 실행 등) 에 의존하지 않는가
# (검증할 게 게임 GUI 면 다시 작성)

# 2. 각 clause 가 grep / exit code / 파일 존재 중 하나로 표현되는가
# (주관 술어 "잘", "깨끗" 등이 없는지)

# 3. clause 개수 2 ~ 4 인가
```

세 조건 모두 통과해야 자동 평가 메커니즘에서 안정적으로 종료된다.

---

## Origin note

`/goal` 같은 자동-turn 메커니즘은 모드 개발처럼 **여러 작은 단계 (decompile → patch 작성 → 빌드 → 로드 확인) 가 정형화된** 도메인에서 특히 유용하다. 단, 일반 코딩 작업의 `"테스트 통과"` 같은 기본 조건은 모드 개발에서 부족하다 — 모드는 (a) 외부 게임 어셈블리 의존 (b) 게임 패치마다 시그니처 드리프트 (c) 사람 QA 비중이 높음 — 이 세 특수성을 반영한 5개 카테고리 + 5개 phase 템플릿으로 도메인 어댑터 역할.

이 가이드의 ROI 는 자동 평가 도구 (`/goal`, Cursor agent, Continue background) 에서 가장 크지만, 그런 도구가 없어도 conversation 시작에 명시적 finish line 을 적는 것만으로도 작업 scope creep 을 막을 수 있다.
