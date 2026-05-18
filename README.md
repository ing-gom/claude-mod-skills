# claude-mod-skills

게임 모드 개발자를 위한 [Claude Code](https://claude.com/claude-code) 스킬 모음.

C#/Harmony 기반 모드(Godot, Unity 등)를 작성할 때 자주 부딪히는 패턴 — 게임 어셈블리 분석, Harmony 패치 안전성, 빌드/핫리로드 루프, 핫패스 성능 회귀 — 을 Claude 가 일관되게 처리하도록 돕는 스킬들이다.

[STS2 카드 어드바이저](https://github.com/ing-gom/sts2-card-advisor) 개발 과정에서 검증된 워크플로우를 도메인 의존성 없이 추출한 것.

> English README: [`README.en.md`](./README.en.md)

---

## 포함된 스킬

자체 제작 스킬 7개와, 워크플로우상 함께 쓰는 외부 companion 스킬 1개로 구성된다. Companion 스킬은 [`skills CLI`](https://skills.sh/) 로 설치되며 `skills-lock.json` 으로 버전이 고정된다.

> **입문자 진입점**: 빈 폴더에서 시작한다면 `mod-bootstrap` 부터. 게임 식별 → 디컴파일 → assembly map → 컨셉 정리 → csproj 까지 한 흐름으로 진행한다.

### 자체 스킬 — 입문자 셋업 (NEW)

#### `mod-bootstrap`
입문자용 단일 진입점. 5-phase 오케스트레이터.

- Phase 0: 대상 게임 / 설치 경로 / 모드 로더 확인
- Phase 1: 게임 메인 어셈블리 식별 (Unity Mono / Godot C# / BepInEx)
- Phase 2: 디컴파일 트리거 (사용자에게 y/tool/skip 확인 — 자동 진행 금지)
- Phase 3: → `mod-assembly-map` 호출 (디컴파일 결과 카테고리화)
- Phase 4: → `mod-concept-grill` 호출 (모드 컨셉 1-pager)
- Phase 5: csproj 스캐폴드 + `mod-hot-reload` 의 copy target 통합

각 phase 의 무거운 작업은 sub-skill 로 위임 — 본 스킬 본문은 얇게 유지.

**호출 시점**: 사용자가 "모드 어떻게 시작" / "처음인데 뭐부터" 를 묻거나 빈 모드 프로젝트 폴더에서 시작할 때.

#### `mod-assembly-map`
디컴파일된 게임 어셈블리를 **5개 카테고리** (Resources / Game Internals / UI Screens / Data Models / Runtime Systems) 로 분류한 검색 인덱스 `ASSEMBLY_MAP.md` 를 1회 생성.

- 매 conversation 마다 디컴파일 트리 전체를 grep 하지 않도록 토큰 절감
- 카테고리당 hook entry point 표 (메서드·파일·라인·hook 시 영향)
- 후속 conversation 에서 "X 를 hook 하고 싶다" → 인덱스 1회 lookup

**호출 시점**: 디컴파일 직후, 또는 게임 패치로 어셈블리가 갱신된 후.

#### `mod-concept-grill`
[`mattpocock/skills/grill-me`](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) 패턴을 모드 컨셉 검증에 특화. 6개 차원을 한 질문씩 인터뷰하고 각 질문마다 추천 답안 제시 — 결과는 `MOD_CONCEPT.md` 1-pager.

- Q1 해결하는 문제 (1-sentence) / Q2 대상 사용자
- Q3 hook entry point (ASSEMBLY_MAP 참조) / Q4 데이터 흐름
- Q5 차별점 (find-mods 결과 인용) / Q6 MVP scope

**호출 시점**: 사용자가 "이런 모드 어때 / 컨셉 정리해줘" 또는 `mod-bootstrap` Phase 4 에서 자동.

### 자체 스킬 — 검증·작성·배포 (기존)

#### `find-mods`
새 모드 아이디어를 코딩하기 전에 *이미 존재하는가* 와 *인접 게임에서 검증된 패턴인가* 를 30분 안에 판정하는 리서치 워크플로우.

- 대상 게임의 dominant 모드 호스트 식별 (Thunderstore / Nexus / Steam Workshop)
- 직접 경쟁작 키워드 검색 + 다운로드/업데이트 기준 포화도 판정
- 인접 장르 게임 2~3개 cross-pollination — "다른 게임엔 standard 인데 대상 게임엔 없는" 카테고리 식별
- 🔴 포화 / 🟡 차별화 필요 / 🟢 빈자리 (수요 검증됨/미검증) 4분류 출력

**호출 시점**: 사용자가 "이런 모드 어떨까" / "다른 모드 추천" 을 묻거나 새 모드 리포지토리를 만들기 직전.

#### `mod-perf-guard`
핫패스(폴링 노드, `_Process`, Harmony patch, reflection) 코드를 수정한 직후 회귀 회피 체크리스트를 적용한다.

- Godot `GetChildren()` 등 매 호출 할당 안티패턴 검출
- 폴링 cadence baseline (예: 500ms 이하로 무분별하게 내리지 말 것)
- Reflection 결과 캐싱 강제
- cheap → expensive 가지치기 순서
- 핫패스 LINQ / 문자열 포맷 / 박싱 차단
- Harmony Prefix/Postfix 무게 제한

**호출 시점**: 핫패스 파일 변경 직후, 빌드/배포 전.

#### `harmony-patch-review`
Harmony 패치 작성·수정 시 안전성 검토.

- Prefix vs Postfix 선택 기준 (`__result` 수정, `return false` 의미)
- 게임 패치 후 시그니처 드리프트 감지 (`AccessTools.Method` null 체크)
- Transpiler 안전 패턴 (raw IL 회피, `CodeMatcher` 권장)
- Patch 우선순위·충돌 (`HarmonyPriority`, `HarmonyBefore` / `HarmonyAfter`)
- 충돌 진단 (`Harmony.GetPatchInfo`)

**호출 시점**: `[HarmonyPatch]` 가 새로 추가됐거나 기존 패치 시그니처를 손댈 때.

#### `mod-hot-reload`
코드 변경 → DLL 빌드 → 게임 모드 폴더 자동 복사 → 게임 재시작 루프.

- DLL 잠금 충돌 회피 (게임 실행 중 검사)
- `CopyToModsFolderOnBuild` MSBuild target 템플릿 포함
- Debug / Release 빌드 분리 가드 (`[Conditional("DEBUG")]`)
- Godot / Unity 모드 폴더 경로 패턴

**호출 시점**: 코드 변경 후 게임에서 바로 테스트하고 싶을 때.

### Companion 스킬 (외부)

#### `ilspy-decompile`
[`aaronontheweb/dotnet-skills`](https://skills.sh/aaronontheweb/dotnet-skills) 에서 가져온 외부 스킬. 비공개 게임 어셈블리(`Assembly-CSharp.dll` 등)를 디컴파일해 패치 작성 전에 시그니처와 내부 구현을 확인할 때 쓴다.

- ILSpy CLI (`ilspycmd` / `dnx ilspycmd`) 사용 패턴
- 단일 메서드 / 단일 타입 디컴파일 (전체 덤프 대신)
- NuGet 패키지 / 프레임워크 어셈블리 분석에도 동일 적용

**호출 시점**: Harmony 패치 작성 전, 게임 패치 후 시그니처 변화 확인 시. `harmony-patch-review` 와 짝지어 쓴다.

---

## 권장 워크플로우

### 신규 모드 시작 (빈 폴더에서) — 입문자 권장

```
[mod-bootstrap]
   ├─ Phase 0~1     게임 / 어셈블리 식별
   ├─ Phase 2  →    [ilspy-decompile]   (사용자 확인 후)
   ├─ Phase 3  →    [mod-assembly-map]  → ASSEMBLY_MAP.md 생성
   ├─ Phase 4  →    [mod-concept-grill] → MOD_CONCEPT.md 생성
   └─ Phase 5       csproj 스캐폴드 + [mod-hot-reload] copy target

(권장 사전: [find-mods] 로 카테고리 포화도 확인 — Phase 4 의 Q5 차별점 입력으로 사용)
```

### 코드 작성 중

```
[harmony-patch-review] → Prefix/Postfix/Transpiler 안전성 검토
        ↓
[mod-hot-reload] → 빌드 → 모드 폴더 복사 → 게임에서 검증
        ↓
[mod-perf-guard] → 핫패스 회귀 체크리스트 (배포 전)
```

### 게임 패치 후

```
[ilspy-decompile] → 변경된 시그니처 재확인
        ↓
[mod-assembly-map] → ASSEMBLY_MAP.md regenerate (게임 버전 헤더 갱신)
        ↓
[harmony-patch-review] → 시그니처 드리프트 검증
```

---

## 적용 범위

| 항목 | 지원 |
|---|---|
| 언어 | C# |
| 엔진 | Godot 4 (검증), Unity (Harmony 사용 시 일반화 가능) |
| 모드 로더 | BepInEx, MelonLoader, Godot mod loader 등 Harmony 기반 |
| 게임 종류 | 데이터 구동 게임(카드 / 아이템 / 레시피)에 최적, 일반 게임플레이 모드도 가능 |

> 현재 스킬 본문은 한국어로 작성돼 있다. 영문 번역은 후속 릴리스 예정.

---

## 설치

스킬은 `~/.claude/skills/<name>/` (전역) 또는 프로젝트의 `.claude/skills/<name>/` (프로젝트 한정) 에 위치하면 Claude Code 가 자동 인식한다. `skills CLI` 로 설치하는 외부 스킬은 `~/.agents/skills/<name>/` 에 들어간다 (역시 자동 인식).

### Companion 스킬 (`ilspy-decompile`) 설치

```bash
npx skills add aaronontheweb/dotnet-skills@ilspy-decompile -g -y
```

본 레포를 클론한 상태라면 `skills-lock.json` 에 명시된 버전이 함께 따라온다. 별도 글로벌 설치 없이 이 레포 안에서만 쓰려면 위 명령 대신 레포의 `.claude/skills/ilspy-decompile` 심볼릭 링크가 그대로 동작한다.

### 1. 전역 설치 (모든 프로젝트에서 사용)

#### macOS / Linux

```bash
git clone https://github.com/ing-gom/claude-mod-skills.git
mkdir -p ~/.claude/skills
cp -r claude-mod-skills/skills/mod-bootstrap ~/.claude/skills/
cp -r claude-mod-skills/skills/mod-assembly-map ~/.claude/skills/
cp -r claude-mod-skills/skills/mod-concept-grill ~/.claude/skills/
cp -r claude-mod-skills/skills/find-mods ~/.claude/skills/
cp -r claude-mod-skills/skills/mod-perf-guard ~/.claude/skills/
cp -r claude-mod-skills/skills/harmony-patch-review ~/.claude/skills/
cp -r claude-mod-skills/skills/mod-hot-reload ~/.claude/skills/
```

업데이트 시 `git pull` 만 반영하고 싶다면 심볼릭 링크:

```bash
git clone https://github.com/ing-gom/claude-mod-skills.git
SRC="$(pwd)/claude-mod-skills/skills"
mkdir -p ~/.claude/skills
ln -s "$SRC/mod-bootstrap"         ~/.claude/skills/mod-bootstrap
ln -s "$SRC/mod-assembly-map"      ~/.claude/skills/mod-assembly-map
ln -s "$SRC/mod-concept-grill"     ~/.claude/skills/mod-concept-grill
ln -s "$SRC/find-mods"             ~/.claude/skills/find-mods
ln -s "$SRC/mod-perf-guard"        ~/.claude/skills/mod-perf-guard
ln -s "$SRC/harmony-patch-review"  ~/.claude/skills/harmony-patch-review
ln -s "$SRC/mod-hot-reload"        ~/.claude/skills/mod-hot-reload
```

#### Windows (PowerShell, 관리자 권한 필요 — 심볼릭 링크 생성용)

```powershell
git clone https://github.com/ing-gom/claude-mod-skills.git
$src = (Resolve-Path .\claude-mod-skills\skills).Path
$dst = "$env:USERPROFILE\.claude\skills"
New-Item -ItemType Directory -Force -Path $dst | Out-Null

New-Item -ItemType SymbolicLink -Path "$dst\mod-bootstrap"        -Target "$src\mod-bootstrap"
New-Item -ItemType SymbolicLink -Path "$dst\mod-assembly-map"     -Target "$src\mod-assembly-map"
New-Item -ItemType SymbolicLink -Path "$dst\mod-concept-grill"    -Target "$src\mod-concept-grill"
New-Item -ItemType SymbolicLink -Path "$dst\find-mods"            -Target "$src\find-mods"
New-Item -ItemType SymbolicLink -Path "$dst\mod-perf-guard"       -Target "$src\mod-perf-guard"
New-Item -ItemType SymbolicLink -Path "$dst\harmony-patch-review" -Target "$src\harmony-patch-review"
New-Item -ItemType SymbolicLink -Path "$dst\mod-hot-reload"       -Target "$src\mod-hot-reload"
```

관리자 권한이 부담스러우면 `Copy-Item -Recurse` 로 단순 복사해도 동작한다.

### 2. 프로젝트 한정 설치

특정 모드 프로젝트에서만 활성화하고 싶을 때:

```bash
cd <your-mod-project>
mkdir -p .claude/skills
cp -r /path/to/claude-mod-skills/skills/mod-perf-guard .claude/skills/
```

`.claude/skills/` 는 git 추적 여부를 팀 정책에 맞춰 결정 (팀 전체에 동일 스킬 강제하려면 commit, 개인 환경이면 `.gitignore`).

### 설치 확인

모드 프로젝트에서 Claude Code 를 실행하면 시작 시 사용 가능한 스킬 목록에 위 스킬 이름이 노출된다. 명시적으로 호출해 동작 확인:

```
/mod-perf-guard
```

---

## 사용법

### Claude 가 자동 호출하는 경우

| 상황 | 호출 스킬 |
|---|---|
| 빈 폴더에서 모드 시작 / "어디서부터 시작" | `mod-bootstrap` |
| 디컴파일 직후 / 게임 패치로 어셈블리 갱신 후 | `mod-assembly-map` |
| 컨셉이 머릿속에만 있을 때 / "이런 모드 어때" | `mod-concept-grill` |
| 새 모드 아이디어를 코딩 전에 검증할 때 | `find-mods` |
| 게임 DLL의 내부 구현/시그니처를 확인하고 싶을 때 | `ilspy-decompile` |
| `[HarmonyPatch]` 어트리뷰트가 새로 추가됐을 때 | `harmony-patch-review` |
| 코드 변경 후 게임 테스트를 요청할 때 | `mod-hot-reload` |
| 핫패스 파일을 수정하고 작업을 마무리하려 할 때 | `mod-perf-guard` |

### 명시적 호출

대화 중 자연어로:
- "이 게임 모드 만들고 싶어 / 어디서부터 시작"
- "디컴파일 결과 정리해줘 / assembly map 만들어줘"
- "이 컨셉 정리해줘 / 그릴해줘"
- "이런 모드 어떨까 / 다른 모드 추천해줘"
- "이 메서드 디컴파일해서 보여줘"
- "Harmony 패치 점검해줘"
- "빌드해서 게임에 넣어줘"
- "perf guard 돌려줘"

또는 슬래시 명령:
- `/mod-bootstrap`
- `/mod-assembly-map`
- `/mod-concept-grill`
- `/find-mods`
- `/ilspy-decompile`
- `/harmony-patch-review`
- `/mod-hot-reload`
- `/mod-perf-guard`

스킬은 추상 가이드가 아니라 **검증 명령(grep 패턴 등)을 포함**하므로 실제로 회귀를 잡아낸다.

---

## 스킬 작성 원칙

이 레포의 모든 스킬은 다음 원칙을 따른다 (PR 시 참고):

1. **Actionable 체크리스트** — 추상 원칙이 아니라 검증 명령(`grep -rn "..."`) 까지 포함
2. **재발 방지 사례** — 실제 발생한 회귀를 익명화해 사례로 남김 (이론보다 강함)
3. **호출 시점 명시** — 언제 이 스킬을 *불러야* 하는지 frontmatter `description` 에 명확히
4. **도메인 의존성 제거** — 특정 게임/모드 이름이 본문에 등장하지 않음

---

## 기여

PR 환영. 스킬 추가 시:
- 위 작성 원칙 4개 충족
- `skills/<name>/SKILL.md` 경로
- frontmatter 에 `name`, `description` 필수
- README 의 "포함된 스킬" 섹션에 1-2 단락 설명 추가

### 기여 후보 (issue 환영)

- `mod-i18n-safe-content-matching` — 게임 표시 텍스트 regex 금지, 캐노니컬 ID + JSON override 패턴
- `mod-save-format-compat` — 모드 데이터 세이브 호환성 (mod off / 게임 패치 생존)
- `mod-headless-data-dump` — 게임 클라이언트 없이 카드 / 아이템 / 레시피 데이터 덤프 (Godot / Unity)
- `mod-release-dual-changelog` — GitHub Release + Nexus / Workshop 동시 배포용 dev-facing / user-facing changelog 분리

---

## 라이선스

MIT.

---

## 출처

[STS2 카드 어드바이저](https://github.com/ing-gom/sts2-card-advisor) 개발 과정에서 누적된 패턴을 일반화. 특히 `mod-perf-guard` 는 v1.2.1 stutter 회귀 사건의 사후 정리에서 비롯되었다.
