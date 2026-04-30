---
name: mod-hot-reload
description: 모드 코드 변경 → DLL 빌드 → 게임 모드 폴더 자동 복사 → 게임 재시작 루프. CopyToModsFolderOnBuild MSBuild target 템플릿, DLL 잠금 충돌 회피, Debug/Release 분리 가드 포함. 코드 변경 후 게임에서 바로 테스트하고 싶을 때 호출. Godot/Unity (BepInEx/MelonLoader) 모두 적용.
---

# mod-hot-reload

코드 변경을 게임에서 빠르게 확인하기 위한 build → copy → restart 루프를 표준화한다.

핵심은 **빌드 시 자동 복사** — 매번 손으로 copy 하지 않고 csproj 의 `CopyToModsFolderOnBuild` MSBuild target 으로 처리한다. 이 스킬은 그 target 의 파라미터화된 템플릿과 흔한 함정 (DLL 잠금, Release 빌드 누수, 경로 mismatch) 을 정리한다.

---

## 언제 호출하는가

- 모드 코드를 수정한 직후 게임에서 바로 테스트하려 할 때
- 새 모드 프로젝트를 셋업하면서 빌드 → 복사 자동화를 처음 구성할 때
- 빌드는 성공하는데 게임에 변경사항이 반영되지 않을 때 (보통 경로 mismatch / DLL 잠금)

---

## 사전 조건

### 1. 게임이 종료된 상태

게임 실행 중이면 DLL 이 잠겨 빌드가 복사 단계에서 실패. 빌드 전 검사:

#### Windows
```bash
tasklist | grep -i <game-process-name>
```
또는 PowerShell:
```powershell
Get-Process <game-process-name> -ErrorAction SilentlyContinue
```

#### macOS / Linux
```bash
pgrep -i <game-process-name>
```

검출되면 게임을 종료한 뒤 빌드 재시도.

### 2. csproj 에 `CopyToModsFolderOnBuild` target 등록

아래 §템플릿 의 target 을 csproj 또는 `Directory.Build.targets` 에 등록.

### 3. `<GameModFolder>` 경로 정의

환경별 모드 폴더 경로를 MSBuild property 로 정의. 보통 `Directory.Build.props`, csproj 안, 또는 환경 변수.

---

## 템플릿 — `CopyToModsFolderOnBuild` target

[`templates/CopyToModsFolder.targets`](../../templates/CopyToModsFolder.targets) 에 동봉. 핵심 부분:

```xml
<Project>
  <PropertyGroup>
    <GameModFolder Condition="'$(GameModFolder)' == ''">$(MOD_FOLDER)</GameModFolder>
  </PropertyGroup>

  <Target Name="CopyToModsFolderOnBuild"
          AfterTargets="Build"
          Condition="'$(Configuration)' == 'Debug' AND '$(GameModFolder)' != ''">
    <ItemGroup>
      <FilesToCopy Include="$(TargetPath)" />
      <FilesToCopy Include="$(MSBuildProjectDirectory)\$(MSBuildProjectName).json"
                   Condition="Exists('$(MSBuildProjectDirectory)\$(MSBuildProjectName).json')" />
    </ItemGroup>

    <Copy SourceFiles="@(FilesToCopy)"
          DestinationFolder="$(GameModFolder)"
          SkipUnchangedFiles="true"
          ContinueOnError="true" />

    <Message Importance="high" Text="Copied to $(GameModFolder)" />
  </Target>
</Project>
```

### 사용 방법

#### A. csproj 안에서 직접 정의

```xml
<PropertyGroup>
  <GameModFolder>C:\path\to\game\mods\YourMod\</GameModFolder>
</PropertyGroup>
<Import Project="path\to\CopyToModsFolder.targets" />
```

#### B. `Directory.Build.props` 로 분리 (팀 공유 친화)

```xml
<!-- Directory.Build.props -->
<Project>
  <PropertyGroup>
    <GameModFolder Condition="'$(OS)' == 'Windows_NT'">$(LOCALAPPDATA)\GameName\mods\$(MSBuildProjectName)\</GameModFolder>
    <GameModFolder Condition="'$(OS)' != 'Windows_NT'">$(HOME)/.local/share/GameName/mods/$(MSBuildProjectName)/</GameModFolder>
  </PropertyGroup>
</Project>
```

#### C. 환경 변수 (개인 환경)

```bash
export MOD_FOLDER=/path/to/game/mods/YourMod
dotnet build YourMod.csproj
```

---

## 모드 폴더 경로 — 엔진 / 로더별 patterns

| 환경 | 일반 경로 패턴 |
|---|---|
| Godot mod loader | 게임 user data 디렉터리 하위 `mods/<your-mod>/` (Windows: `%APPDATA%\<game>\mods\`) |
| Unity + BepInEx | `<game install>/BepInEx/plugins/<your-mod>/` |
| Unity + MelonLoader | `<game install>/Mods/` (DLL 단일) |
| Vintage Story | `%APPDATA%/VintagestoryData/Mods/` |
| Stardew (SMAPI) | `<game install>/Mods/<your-mod>/` |

위는 일반 패턴 — 게임 / 로더 문서에서 정확한 경로 재확인 권장.

---

## Debug / Release 분리

- 위 template 의 `Condition="'$(Configuration)' == 'Debug'"` 가 Release 빌드 시 자동 복사를 차단
- Release 빌드는 배포용 zip 패키징을 위한 산출물 — 모드 폴더를 직접 덮어쓰지 않음
- 디버깅 전용 코드 (덤프 routine, verbose log) 는 `[Conditional("DEBUG")]` 로 보호:

```csharp
[Conditional("DEBUG")]
public static void DumpDiagnostic() {
    // Release 빌드에서는 호출 자체가 IL 에서 사라짐
}
```

---

## 빌드 명령

```bash
dotnet build <your-mod>.csproj --configuration Debug --no-restore
```

성공 출력 예:
```
Build succeeded.
    0 Warning(s)
    0 Error(s)
Copied to <GameModFolder>
```

`Copied to ...` 라인이 보이지 않으면:
- `GameModFolder` 가 비어있음 → 사전 조건 §3 확인
- `Configuration != Debug` → 명령에 `--configuration Debug` 명시
- target 이 csproj 에 import 되지 않음 → §템플릿 §사용 방법 확인

---

## 흔한 실패와 처치

| 증상 | 원인 | 처치 |
|---|---|---|
| `The process cannot access the file` | 게임 실행 중, DLL 잠김 | 게임 종료 후 재빌드 |
| 빌드 성공했는데 게임에 반영 안 됨 | 모드 폴더 경로 mismatch | 게임의 모드 메뉴에서 모드 인식 여부 확인. 안 되면 `GameModFolder` 경로 재검토 |
| `CopyToModsFolderOnBuild` target 이 호출 안 됨 | `$(Configuration) != Debug` 또는 target import 누락 | `dotnet build -v:detailed` 로 target 실행 여부 확인 |
| Release 빌드 산출물이 모드 폴더로 들어감 | template 의 Condition 누락 | template 의 `Condition` 가 `'$(Configuration)' == 'Debug'` 인지 확인 |
| manifest json 이 복사 안 됨 | 파일 이름이 `<projectname>.json` 과 다름 | `FilesToCopy` 에 명시적으로 추가 또는 파일명 표준화 |

---

## 검증 명령

```bash
# csproj 에 target import 됐는지
grep -rn "CopyToModsFolder" <project root>

# Debug 가드가 제거되지 않았는지
grep -rn "CopyToModsFolderOnBuild" <project root> | grep -v "Debug"
# 출력이 비어있어야 함 (즉 모든 정의가 Debug 조건부)
```

---

## 배포 빌드와의 차이

이 스킬은 **개발 / 테스트 루프** 전용. 배포 (GitHub Release, Nexus, Workshop 업로드) 는 별도 단계:

| 항목 | mod-hot-reload | 배포 빌드 |
|---|---|---|
| 빌드 구성 | Debug | Release |
| 산출물 위치 | 게임 모드 폴더 | 빌드 출력 디렉터리 (`bin/Release/`) |
| 패키징 | 없음 | zip + manifest |
| 버전 태그 | 없음 | `vMAJOR.MINOR.PATCH` |

배포 워크플로우는 별도 스킬 (예: `mod-release-dual-changelog`, 후속 작성 예정) 로 분리.

---

## Origin

[STS2 Card Advisor](https://github.com/ing-gom/sts2-card-advisor) 의 `Sts2CardAdvisor.csproj` 가 사용하는 `CopyToModsFolderOnBuild` MSBuild target 을 game-agnostic 한 형태로 추출. 원본은 STS2 의 모드 폴더 경로가 하드코딩돼 있었으나, 이 일반화 버전은 `<GameModFolder>` 변수 + `MOD_FOLDER` 환경 변수로 환경별 분기를 지원한다.
