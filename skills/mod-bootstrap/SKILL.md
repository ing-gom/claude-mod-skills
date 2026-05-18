---
name: mod-bootstrap
description: 게임 모드 개발 입문자의 단일 진입점. "이 게임 모드 만들고 싶어"에서 출발해 게임 어셈블리 식별 → 디컴파일 (사용자 확인) → 카테고리화 인덱스 생성 → 모드 컨셉 그릴링 → csproj 스캐폴드까지 5-phase 로 진행한다. 각 phase 는 기존 companion 스킬 (ilspy-decompile / mod-assembly-map / mod-concept-grill / mod-hot-reload) 로 위임. 사용자가 "모드 만들고 싶어", "새 모드 시작", "어디서부터 시작", "이 게임 모딩 어떻게" 라고 묻거나 빈 폴더에서 모드 프로젝트를 시작하려 할 때 호출.
---

# mod-bootstrap

게임 모드 개발 **입문자가 코드를 한 줄 쓰기 전까지** 의 셋업을 하나의 진입점으로 표준화한다.

이 스킬은 **얇은 오케스트레이터** — 자체 로직은 최소화하고 각 phase 마다 적절한 companion 스킬을 호출한다. 토큰을 아끼기 위해 무거운 작업(디컴파일·코드 탐색)은 **결과를 파일에 굳혀** 이후 conversation 에서 다시 안 읽어도 되게 한다.

---

## 언제 호출하는가

다음 중 하나라도 해당되면 코드 / 폴더 생성 **전에** 호출:

1. 사용자가 "이 게임 모드 만들고 싶어" / "모드 어떻게 시작" / "처음인데 뭐부터" 라고 묻을 때
2. 모드 프로젝트 폴더가 비어 있고 csproj 도 없을 때
3. 기존 모드를 새 게임으로 포팅하려 할 때 (게임 어셈블리가 바뀌었으므로 처음부터 다시)
4. 사용자가 명시적으로 `/mod-bootstrap` 호출했을 때

**호출하지 않는 경우**: 이미 빌드 가능한 csproj + Harmony patch 가 있는 프로젝트 — 그 경우는 `harmony-patch-review` / `mod-hot-reload` 로 바로.

---

## 산출물

이 스킬이 끝나면 프로젝트 루트에 다음 파일이 존재한다:

| 파일 | 내용 | 생성 phase |
|---|---|---|
| `MOD_PROJECT.md` | 게임 ID, 어셈블리 경로, 모드 컨셉 요약, 의존 entry point 표 | Phase 5 |
| `ASSEMBLY_MAP.md` | 디컴파일된 게임 어셈블리의 5-카테고리 인덱스 | Phase 3 (mod-assembly-map) |
| `MOD_CONCEPT.md` | 그릴링 결과 1-pager (문제·hook·차별점·MVP scope) | Phase 4 (mod-concept-grill) |
| `<ModName>.csproj` | Harmony + 게임 어셈블리 참조가 들어간 baseline csproj | Phase 5 |

이후 conversation 에서 AI 는 이 4개 파일만 컨텍스트에 올리면 되며, 디컴파일 트리 전체를 매번 스캔할 필요가 없다.

---

## Phase 0 — 사전 확인 (10초)

스킬 진입 직후 다음 3개를 사용자에게 한 번에 확인. 모두 추정 가능하면 그대로 제시하고 사용자 컨펌만 받음.

```
1. 대상 게임: <게임 정식명> (e.g. Slay the Spire 2, Hades II)
2. 게임 설치 경로: <auto-detect 또는 사용자 입력>
3. 모드 로더: <BepInEx / MelonLoader / Godot mod loader / 자체 / 아직 모름>
```

게임 설치 경로 자동 탐지 (Windows 기준 우선순위):
1. `%PROGRAMFILES(X86)%\Steam\steamapps\common\<게임명>\`
2. `%PROGRAMFILES%\Epic Games\<게임명>\`
3. `C:\Program Files\GOG Galaxy\Games\<게임명>\`
4. 사용자에게 직접 입력 요청

모드 로더를 모를 때: Phase 1 의 어셈블리 탐색으로 추정 (BepInEx 폴더 / `winhttp.dll` / `Cpp2IL` 등 마커).

---

## Phase 1 — 게임 어셈블리 식별

게임 폴더에서 모딩 대상이 될 메인 어셈블리를 식별한다. 후보 우선순위:

| 엔진 | 메인 어셈블리 후보 |
|---|---|
| Unity (Mono) | `<game>_Data/Managed/Assembly-CSharp.dll` |
| Unity (IL2CPP) | `<game>_Data/il2cpp_data/Metadata/global-metadata.dat` (별도 도구 필요) |
| Godot 4 C# | 게임 루트의 `<game>.dll` 또는 `GameAssembly.dll` |
| BepInEx 기반 | `BepInEx/core/0Harmony.dll` 가 존재 → 메인 게임 dll 은 위와 동일 |

### 검증 명령

```powershell
# Windows
Get-ChildItem -Recurse -Filter "*.dll" "<game-install-path>" |
  Where-Object { $_.Length -gt 100KB } |
  Select-Object Name, Length, DirectoryName |
  Sort-Object Length -Descending |
  Select-Object -First 20
```

후보 dll 이 여러 개면 사용자에게 1줄 요약 (`<이름>: <크기>, <위치>`) 제시하고 선택받음.

산출물: `MOD_PROJECT.md` 의 `## 게임 어셈블리` 섹션 채움.

---

## Phase 2 — 디컴파일 (사용자 확인 후)

**중요: 사용자에게 명시적으로 확인** — 어셈블리 디컴파일은 수십 MB 텍스트를 생성하므로 disk / 시간 비용이 있다.

```
다음을 진행해도 될까요?

  대상: <메인 어셈블리 경로>
  도구: ilspycmd (ILSpy CLI)
  출력 경로: ./decompiled/<assembly-name>/
  예상 크기: 50 ~ 500 MB (소스 트리)
  예상 시간: 1 ~ 5 분

  진행하려면 "y", 다른 도구 (dnSpy, ILSpy GUI) 를 쓰려면 "tool", 건너뛰려면 "skip"
```

### 진행 결정 트리

| 사용자 응답 | 다음 동작 |
|---|---|
| `y` | `ilspy-decompile` 스킬 호출. 옵션: 전체 트리 출력 (단일 파일 dump 가 아니라 type 별 파일 분할 — Phase 3 의 카테고리화에 유리) |
| `tool` | dnSpy / ILSpy GUI 사용법 안내 후 사용자에게 수동 디컴파일 위임. 산출물 경로만 받아 Phase 3 으로 |
| `skip` | Phase 3 도 건너뜀. Phase 4 (컨셉 그릴) 로 직행. **단** "어셈블리 미참조 모드는 Harmony patch 작성에 한계가 있음" 경고 |

### ilspycmd 호출 명령 템플릿

```bash
# 전체 트리 출력 (권장)
dnx ilspycmd "<assembly-path>" -p -o "./decompiled/<assembly-name>"

# 사용자가 ilspycmd 미설치 시
dotnet tool install -g ilspycmd
```

자세한 옵션·트러블슈팅은 `ilspy-decompile` companion 스킬로 위임.

---

## Phase 3 — Assembly Map 생성

디컴파일 결과를 **그대로** 컨텍스트에 올리면 토큰이 폭발하므로, 카테고리별 인덱스 파일 (`ASSEMBLY_MAP.md`) 을 1회 생성한다.

이 phase 는 전적으로 `mod-assembly-map` 스킬에 위임. 호출 후 산출된 `ASSEMBLY_MAP.md` 의 카테고리 표만 본 conversation 에 표시 (전체 파일 X — 사용자 확인용 요약만).

`mod-assembly-map` 의 산출물: 5개 카테고리

1. **Resources** (텍스처, 사운드, 폰트, JSON 데이터)
2. **Game Internals** (런타임 시스템, 매니저, 싱글톤)
3. **UI Screens** (메뉴, HUD, 모달, 오버레이)
4. **Data Models** (Card, Item, Recipe 등 도메인 객체)
5. **Runtime Systems** (combat loop, save/load, audio, input)

이 인덱스를 통해 이후 AI 는 "Card 클래스 OnPlay 메서드 hook 하고 싶다" → `ASSEMBLY_MAP.md` 에서 Data Models 섹션 1회 검색 → 정확한 파일 경로 확보.

---

## Phase 4 — 모드 컨셉 그릴링

코드 작성 전 **모드가 무엇을 하는가** 를 한 줄로 못 적으면 첫 commit 부터 scope creep. `mod-concept-grill` 스킬에 위임.

그릴링은 6개 차원을 한 질문씩:
1. 해결하는 문제 (1-sentence)
2. 대상 사용자 (자기 자신 / 카테고리 / 일반)
3. 진입 entry point (어떤 게임 메서드를 hook?)
4. 데이터 흐름 (data-driven JSON / 코드 hook / 둘 다)
5. 기존 모드와의 차별점 (`find-mods` 결과 있으면 참조)
6. MVP scope (첫 빌드에 들어갈 1개 기능)

산출: `MOD_CONCEPT.md` — 4 ~ 6 단락. 이후 PR 설명 / README 의 ground truth.

`find-mods` 스킬을 먼저 돌리고 들어왔다면 Q5 의 차별점 답변에 그 결과를 인용.

---

## Phase 5 — csproj 스캐폴드

마지막으로 빌드 가능한 빈 프로젝트 생성. 사용 entry:

- Phase 1 의 게임 어셈블리 경로
- Phase 0 의 모드 로더
- Phase 4 의 모드 이름

### 표준 csproj 템플릿

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <AssemblyName><ModName></AssemblyName>
    <RootNamespace><ModName></RootNamespace>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
  </PropertyGroup>

  <PropertyGroup>
    <GameInstallPath>$(GAMEINSTALLPATH)</GameInstallPath>
    <ModsFolder>$(GameInstallPath)\mods</ModsFolder>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Lib.Harmony" Version="2.3.3" />
    <Reference Include="<MainAssembly>">
      <HintPath>$(GameInstallPath)\<MainAssembly>.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>

  <!-- 빌드 시 자동 복사: mod-hot-reload 참조 -->
  <Import Project="$(SolutionDir)\templates\CopyToModsFolder.targets" Condition="Exists('$(SolutionDir)\templates\CopyToModsFolder.targets')" />
</Project>
```

`<ModName>` / `<MainAssembly>` 는 Phase 0, 1, 4 결과에서 자동 치환.

### 환경 변수 셋업

사용자 PowerShell 프로필 / `.env` 에 `GAMEINSTALLPATH` 등록 명령 1회 안내:

```powershell
[Environment]::SetEnvironmentVariable("GAMEINSTALLPATH", "<game-install-path>", "User")
```

자동 복사 target 의 자세한 패턴은 `mod-hot-reload` 스킬로 위임.

---

## Phase 6 — 다음 단계 핸드오프

스킬 종료 시 사용자에게 다음 4개를 명시적으로 안내:

```
✅ 부트스트랩 완료. 산출물:
   - MOD_PROJECT.md         (이 모드의 메타데이터)
   - ASSEMBLY_MAP.md        (게임 어셈블리 검색 인덱스)
   - MOD_CONCEPT.md         (모드 1-pager)
   - <ModName>.csproj       (baseline 프로젝트)

📝 다음 단계 권장 순서:
   1. dotnet build           — csproj 가 빌드되는지 sanity check
   2. ASSEMBLY_MAP.md 의 "Data Models" 섹션에서 hook 대상 클래스 확정
   3. Harmony patch 첫 작성  → 이때 harmony-patch-review 자동 호출됨
   4. mod-hot-reload 로 빌드 → 게임 폴더 자동 복사 → 게임에서 검증
```

---

## 안티패턴

### 1. 사용자 확인 없이 디컴파일 자동 진행

❌ "그냥 디컴파일 시작합니다" → 수십 GB disk · 모바일 환경에서 실패.
✅ Phase 2 의 확인 프롬프트를 **반드시** 띄우고 응답 받기. y / tool / skip 분기.

### 2. ASSEMBLY_MAP 생성 없이 매번 grep

❌ 같은 conversation 에서 `Card.cs` 위치를 매번 grep — 토큰 낭비.
✅ Phase 3 의 인덱스 1회 생성 후, 이후 "X 를 hook 하고 싶다" 요청은 인덱스 1회 lookup.

### 3. 모드 컨셉을 1줄로 못 적은 채로 csproj 생성

❌ Phase 4 skip 후 코드부터 — 첫 PR 의 scope 가 부풀고 README 작성 시 다시 1-pager 작성.
✅ Phase 4 는 짧아도(5분) 반드시 — 1-pager 가 안 나오면 그것 자체가 신호 (아이디어 모호).

### 4. 환경 변수 / 절대경로 hardcoding

❌ csproj 에 `C:\Steam\...\Game.dll` hardcode → 팀원 / 다른 머신에서 빌드 실패.
✅ `$(GameInstallPath)` 환경 변수로 추상화 (Phase 5).

### 5. find-mods 단계 건너뛰기

❌ 컨셉 그릴링만 하고 동일 카테고리 dominant 모드 존재 여부 확인 안함.
✅ Phase 4 진입 전 `find-mods` 를 1회 권장 (필수 아님 — 사용자 시간 비용 작으면 skip 허용).

---

## 검증 명령

스킬 종료 후 다음이 모두 존재하는지 확인:

```powershell
Test-Path .\MOD_PROJECT.md
Test-Path .\MOD_CONCEPT.md
Test-Path .\ASSEMBLY_MAP.md  # Phase 2 에서 skip 했다면 없을 수 있음
Test-Path .\*.csproj

# 빌드 sanity check
dotnet build --verbosity quiet
```

빌드가 첫 시도에 실패하면 보통: (a) `GAMEINSTALLPATH` 환경 변수 미등록 (b) Lib.Harmony NuGet 복원 실패 (c) 게임 dll 경로 mismatch. 이 3개 순서로 진단.

---

## Origin note

게임 모드 개발 입문자의 **첫 1시간** 에서 가장 많이 막히는 지점을 표준화:

1. "내 게임 dll 이 어디 있는지 모르겠다" → Phase 1
2. "디컴파일이 뭔지 모르겠다 / 어떻게 하는지 모르겠다" → Phase 2 + ilspy-decompile
3. "디컴파일하고 봤는데 폴더가 너무 커서 어디부터 봐야 할지" → Phase 3 + mod-assembly-map
4. "Harmony patch 를 어디에 걸어야 할지 / 뭘 만들지 명확하지 않다" → Phase 4 + mod-concept-grill
5. "csproj 처음 만드는데 reference 가 안 잡힌다" → Phase 5

각 단계는 기존 검증된 워크플로우의 entry point 일 뿐 — 본 스킬 본문이 두꺼워지면 *오케스트레이터* 가 아닌 *튜토리얼* 이 됨. 두꺼워지는 내용은 모두 sub-skill 로 이관한다.
