# claude-mod-skills

A collection of [Claude Code](https://claude.com/claude-code) skills for game mod authors.

These skills help Claude consistently handle the patterns that come up when writing C# / Harmony-based mods (Godot, Unity, etc.) — game assembly inspection, Harmony patch safety, the build / hot-reload loop, and hot-path performance regressions.

Extracted from the workflow of the [STS2 Card Advisor](https://github.com/ing-gom/sts2-card-advisor) project, with domain-specific dependencies stripped out.

> 한국어 README: [`README.md`](./README.md)

---

## Included skills

Four first-party skills, plus one external companion skill that we use alongside them. Companion skills are installed via the [`skills CLI`](https://skills.sh/) and version-pinned in `skills-lock.json`.

### First-party skills

#### `find-mods`
A 30-minute research workflow that, *before you start coding*, decides whether your mod idea already exists and whether it's a pattern already validated in adjacent games.

- Identify the dominant mod host for the target game (Thunderstore / Nexus / Steam Workshop)
- Direct-competitor keyword search + saturation rating based on download count and last-update date
- Cross-pollinate from 2–3 adjacent-genre games — surface categories that are standard elsewhere but missing from the target game
- Output buckets: 🔴 saturated / 🟡 differentiation required / 🟢 empty slot (demand validated / unverified)

**When to invoke**: when the user asks "what mod should I make?" / "is there already a mod for X?", or just before bootstrapping a new mod repository.

#### `mod-perf-guard`
Apply a regression-avoidance checklist immediately after editing hot-path code (polling nodes, `_Process`, Harmony patches, reflection).

- Detect per-call allocation antipatterns like Godot `GetChildren()`
- Polling cadence baselines (don't blindly drop below 500ms)
- Enforce reflection result caching
- Cheap → expensive pruning order
- Block LINQ / string formatting / boxing in hot paths
- Keep Harmony Prefix / Postfix bodies lean

**When to invoke**: right after editing a hot-path file, before build / release.

#### `harmony-patch-review`
Safety review for writing or editing Harmony patches.

- Prefix vs Postfix selection criteria (`__result` mutation, `return false` semantics)
- Detecting signature drift after a game patch (`AccessTools.Method` null-check pattern)
- Transpiler safety patterns (avoid raw IL; prefer `CodeMatcher`)
- Patch priority and conflicts (`HarmonyPriority`, `HarmonyBefore` / `HarmonyAfter`)
- Conflict diagnosis with `Harmony.GetPatchInfo`

**When to invoke**: when a new `[HarmonyPatch]` is added, or an existing patch's signature is touched.

#### `mod-hot-reload`
The code-change → DLL build → mod folder copy → game restart loop.

- Avoid DLL lock conflicts (check whether the game is running first)
- Includes a `CopyToModsFolderOnBuild` MSBuild target template
- Debug / Release build separation guards (`[Conditional("DEBUG")]`)
- Mod folder path patterns for Godot / Unity

**When to invoke**: after editing code and wanting to test in-game immediately.

### Companion skills (external)

#### `ilspy-decompile`
External skill from [`aaronontheweb/dotnet-skills`](https://skills.sh/aaronontheweb/dotnet-skills). Decompile closed-source game assemblies (`Assembly-CSharp.dll`, etc.) to recover signatures and inspect internal behavior before writing patches.

- ILSpy CLI usage (`ilspycmd` / `dnx ilspycmd`)
- Single-method / single-type decompilation (instead of full dumps)
- Equally applicable to NuGet packages and framework assemblies

**When to invoke**: before writing a Harmony patch, or when verifying signature changes after a game update. Pairs naturally with `harmony-patch-review`.

---

## Recommended workflow

```
[find-mods] → idea validation (saturated vs empty, cross-pollinate from adjacent games)
        ↓
[ilspy-decompile] → recover target method signatures / behavior from game DLLs
        ↓
[harmony-patch-review] → Prefix / Postfix / Transpiler safety review
        ↓
[mod-hot-reload] → build → drop into mod folder → verify in-game
        ↓
[mod-perf-guard] → hot-path regression checklist (pre-release)
```

---

## Scope

| Item | Support |
|---|---|
| Language | C# |
| Engine | Godot 4 (verified), Unity (generalizable when using Harmony) |
| Mod loaders | BepInEx, MelonLoader, Godot mod loader, etc. — any Harmony-based loader |
| Game type | Best fit for data-driven games (cards / items / recipes); general gameplay mods also workable |

> Skill bodies are currently written in Korean. English translations are planned for a follow-up release.

---

## Installation

Claude Code auto-discovers skills placed at `~/.claude/skills/<name>/` (global) or `<project>/.claude/skills/<name>/` (project-scoped). External skills installed via the `skills CLI` land in `~/.agents/skills/<name>/` and are picked up the same way.

### Companion skill (`ilspy-decompile`) install

```bash
npx skills add aaronontheweb/dotnet-skills@ilspy-decompile -g -y
```

If you cloned this repo, `skills-lock.json` pins the exact version. To use the companion only inside this repo (no global install), the `.claude/skills/ilspy-decompile` symlink that ships with the repo works as-is.

### 1. Global install (available in all projects)

#### macOS / Linux

```bash
git clone https://github.com/ing-gom/claude-mod-skills.git
mkdir -p ~/.claude/skills
cp -r claude-mod-skills/skills/find-mods ~/.claude/skills/
cp -r claude-mod-skills/skills/mod-perf-guard ~/.claude/skills/
cp -r claude-mod-skills/skills/harmony-patch-review ~/.claude/skills/
cp -r claude-mod-skills/skills/mod-hot-reload ~/.claude/skills/
```

If you'd rather pull updates with a single `git pull`, use symlinks instead:

```bash
git clone https://github.com/ing-gom/claude-mod-skills.git
SRC="$(pwd)/claude-mod-skills/skills"
mkdir -p ~/.claude/skills
ln -s "$SRC/find-mods"             ~/.claude/skills/find-mods
ln -s "$SRC/mod-perf-guard"        ~/.claude/skills/mod-perf-guard
ln -s "$SRC/harmony-patch-review"  ~/.claude/skills/harmony-patch-review
ln -s "$SRC/mod-hot-reload"        ~/.claude/skills/mod-hot-reload
```

#### Windows (PowerShell — admin required for symlinks)

```powershell
git clone https://github.com/ing-gom/claude-mod-skills.git
$src = (Resolve-Path .\claude-mod-skills\skills).Path
$dst = "$env:USERPROFILE\.claude\skills"
New-Item -ItemType Directory -Force -Path $dst | Out-Null

New-Item -ItemType SymbolicLink -Path "$dst\find-mods"            -Target "$src\find-mods"
New-Item -ItemType SymbolicLink -Path "$dst\mod-perf-guard"       -Target "$src\mod-perf-guard"
New-Item -ItemType SymbolicLink -Path "$dst\harmony-patch-review" -Target "$src\harmony-patch-review"
New-Item -ItemType SymbolicLink -Path "$dst\mod-hot-reload"       -Target "$src\mod-hot-reload"
```

If admin is inconvenient, plain `Copy-Item -Recurse` works too.

### 2. Project-scoped install

To enable only inside a specific mod project:

```bash
cd <your-mod-project>
mkdir -p .claude/skills
cp -r /path/to/claude-mod-skills/skills/mod-perf-guard .claude/skills/
```

Whether to commit `.claude/skills/` is a team decision — commit if the skills should be enforced project-wide; gitignore for personal setup.

### Verify install

When you start Claude Code in a mod project, the listed skills should appear in the available-skills list. To confirm directly:

```
/mod-perf-guard
```

---

## Usage

### Auto-invocation by Claude

| Situation | Skill triggered |
|---|---|
| You want to validate a new mod idea before coding | `find-mods` |
| You want to inspect a game DLL's internals / signatures | `ilspy-decompile` |
| A new `[HarmonyPatch]` attribute is added | `harmony-patch-review` |
| You ask to test code changes in-game | `mod-hot-reload` |
| Wrapping up edits to a hot-path file | `mod-perf-guard` |

### Explicit invocation

In conversation, plain language works:
- "what mod should I make / recommend another mod idea"
- "decompile this method and show me"
- "review the harmony patch"
- "build and drop into the game"
- "run perf guard"

Or slash commands:
- `/find-mods`
- `/ilspy-decompile`
- `/harmony-patch-review`
- `/mod-hot-reload`
- `/mod-perf-guard`

The skills include **verification commands (grep patterns, etc.)**, not just abstract guidance — so they actually catch regressions instead of restating principles.

---

## Authoring principles

Every skill in this repo follows these rules (please honor them in PRs):

1. **Actionable checklist** — concrete verification commands (`grep -rn "..."`), not abstract principle
2. **Real-world incident reference** — anonymize but preserve the originating regression as a cautionary tale (stronger than theory)
3. **Explicit invocation timing** — frontmatter `description` clearly states *when* this skill should be called
4. **No domain-specific dependencies** — no specific game / mod names appear in the skill body

---

## Contributing

PRs welcome. When adding a skill:

- Satisfy the four authoring principles above
- Path: `skills/<name>/SKILL.md`
- Frontmatter must include `name` and `description`
- Add a 1-2 paragraph entry to the "Included skills" section of the README

### Wanted skills (issues welcome)

- `mod-i18n-safe-content-matching` — no regex over game-displayed text; canonical-ID + JSON override pattern
- `mod-save-format-compat` — mod data save compatibility (mod-off / game-patch survival)
- `mod-headless-data-dump` — extract card / item / recipe data without launching the game client (Godot / Unity)
- `mod-release-dual-changelog` — splitting dev-facing and user-facing changelogs for simultaneous GitHub Release + Nexus / Workshop publication

---

## License

MIT.

---

## Origin

Generalized from patterns accumulated during development of the [STS2 Card Advisor](https://github.com/ing-gom/sts2-card-advisor). In particular, `mod-perf-guard` emerged from the post-mortem of the v1.2.1 stutter regression.
