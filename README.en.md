# claude-mod-skills

A collection of **AI-coding-assistant guides** for game mod authors.

Each guide is a single markdown file (`SKILL.md`) — frontmatter (`name` / `description`) + body — and is **not bound to any specific tool**. The format follows [Claude Code](https://claude.com/claude-code) Skills, but the same files drop into Cursor / Aider / Continue / Cline / generic LLM chats unchanged (see [Per-tool usage](#per-tool-usage)).

These guides help an AI assistant consistently handle the patterns that come up when writing C# / Harmony-based mods (Godot, Unity, etc.) — game assembly inspection, Harmony patch safety, the build / hot-reload loop, and hot-path performance regressions.

Extracted from the workflow of the [STS2 Card Advisor](https://github.com/ing-gom/sts2-card-advisor) project, with domain-specific dependencies stripped out.

> 한국어 README: [`README.md`](./README.md)

---

## Included guides

Eight first-party guides, plus one external companion guide that we use alongside them. Companion guides are installed via the [`skills CLI`](https://skills.sh/) and version-pinned in `skills-lock.json`.

> **Beginner entry point**: Starting from an empty folder? Begin with `mod-bootstrap` — game ID → decompile → assembly map → concept polish → csproj in one flow.

### First-party — beginner setup (NEW)

#### `mod-bootstrap`
Single entry point for beginners. A thin 5-phase orchestrator.

- Phase 0: target game / install path / mod loader confirmation
- Phase 1: identify the main game assembly (Unity Mono / Godot C# / BepInEx)
- Phase 2: trigger decompile (user-gated y/tool/skip — no auto)
- Phase 3: → `mod-assembly-map` (categorize decompiled output)
- Phase 4: → `mod-concept-grill` (mod concept 1-pager)
- Phase 5: csproj scaffold + `mod-hot-reload` copy target

Adds a **skill-level branch (Novice / Intermediate / Expert)** at the very start: novices get a 33-step micro-checklist appendix; experts get auto-progression with notification-only.

**When to invoke**: the user asks "how do I start a mod for this game?", or you're starting from an empty mod project folder.

#### `mod-assembly-map`
One-shot generator of `ASSEMBLY_MAP.md` — a 5-category index (Resources / Game Internals / UI Screens / Data Models / Runtime Systems) over decompiled output.

- Saves tokens in later conversations by replacing whole-tree greps with index lookups
- Per-category table of hook entry points (method · file · line · effect when hooked)
- Subsequent "I want to hook X" requests → single index lookup

**When to invoke**: right after decompiling, or after a game patch refreshes the assembly.

#### `mod-concept-grill`
A grill-me-style interview (one question at a time with a recommended answer) across 6 dimensions, producing a `MOD_CONCEPT.md` 1-pager.

- Q1 problem (1-sentence) / Q2 target users
- Q3 hook entry point (consult `ASSEMBLY_MAP.md`) / Q4 data flow
- Q5 differentiation (cite `find-mods` if used) / Q6 MVP scope

Based on the [`mattpocock/skills/grill-me`](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) pattern, specialized to mod concept validation.

**When to invoke**: the user asks "what about this mod idea?" / "polish my concept", or auto-called from `mod-bootstrap` Phase 4.

### First-party — validation, authoring, deployment

#### `find-mods`
A 30-minute research workflow that, *before you start coding*, decides whether your mod idea already exists and whether it's a pattern already validated in adjacent games.

- Identify the dominant mod host for the target game (Thunderstore / Nexus / Steam Workshop)
- Direct-competitor keyword search + saturation rating based on download count and last-update date
- Cross-pollinate from 2–3 adjacent-genre games — surface categories that are standard elsewhere but missing from the target game
- Output buckets: 🔴 saturated / 🟡 differentiation required / 🟢 empty slot (demand validated / unverified)

**When to invoke**: when the user asks "what mod should I make?" / "is there already a mod for X?", or just before bootstrapping a new mod repository.

#### `mod-perf-guard`
Apply a regression-avoidance checklist immediately after editing hot-path code (polling nodes, `_Process`, Harmony patches, reflection).

- Detect per-call allocation anti-patterns (Godot `GetChildren()`, etc.)
- Polling cadence baseline (don't drop below 500ms without justification)
- Mandate reflection-result caching
- Cheap-then-expensive short-circuit order
- Block hot-path LINQ / string formatting / boxing
- Limit per-call work inside Harmony Prefix/Postfix

**When to invoke**: immediately after hot-path file edits, before build/deploy.

#### `harmony-patch-review`
Safety review for Harmony patches when authoring or modifying them.

- Prefix vs Postfix selection criteria (`__result` mutation, `return false` semantics)
- Detect signature drift after a game patch (`AccessTools.Method` null check)
- Safe transpiler patterns (avoid raw IL — prefer `CodeMatcher`)
- Patch priority & conflicts (`HarmonyPriority`, `HarmonyBefore` / `HarmonyAfter`)
- Conflict diagnosis (`Harmony.GetPatchInfo`)

**When to invoke**: when a new `[HarmonyPatch]` is added, or when an existing patch signature is being touched.

#### `mod-hot-reload`
Code change → DLL build → auto-copy into the game's mod folder → game restart loop.

- Avoid DLL-lock conflicts (check if the game is running)
- Includes the `CopyToModsFolderOnBuild` MSBuild target template
- Debug/Release split guard (`[Conditional("DEBUG")]`)
- Godot / Unity mod-folder path patterns

**When to invoke**: right after a code change, when you want to test in the game immediately.

### First-party — long-running task automation

#### `mod-goal`
A **mod-development domain adapter** for Claude Code v2.1.139+'s [`/goal`](https://code.claude.com/docs/en/goal) (or equivalent mechanisms in Cursor agent, Continue background tasks, etc.).

- Five termination-condition categories (Build / Load / Patch / Behavior / Regression) with verifier-friendly command templates per category
- Five phase-specific ready-to-paste goal templates (MVP build / single Harmony patch / post-game-patch sync / bug fix / data-driven addition)
- Per-tool invocation table + a self-check pattern for tools *without* an auto-evaluation mechanism

**When to invoke**: the user says "do this all the way to completion automatically", "until MVP is done", or you're about to call the `/goal` slash command. Natural follow-up right after `mod-bootstrap` Phase 6 hands off into the coding cycle.

### Companion guides (external)

#### `ilspy-decompile`
External guide pulled from [`aaronontheweb/dotnet-skills`](https://skills.sh/aaronontheweb/dotnet-skills). Use this to decompile closed-source game assemblies (`Assembly-CSharp.dll`, etc.) before writing patches so you can verify signatures and internal implementations.

- ILSpy CLI (`ilspycmd` / `dnx ilspycmd`) usage patterns
- Single-method / single-type decompilation (instead of dumping everything)
- Equally applicable to inspecting NuGet packages or framework assemblies

**When to invoke**: before writing a Harmony patch, or to verify signatures after a game update. Pairs with `harmony-patch-review`.

---

## Recommended workflow

### Starting a new mod (from an empty folder) — beginner-recommended

```
[mod-bootstrap]
   ├─ Phase 0~1     game / assembly ID
   ├─ Phase 2  →    [ilspy-decompile]   (after user confirmation)
   ├─ Phase 3  →    [mod-assembly-map]  → ASSEMBLY_MAP.md
   ├─ Phase 4  →    [mod-concept-grill] → MOD_CONCEPT.md
   └─ Phase 5       csproj scaffold + [mod-hot-reload] copy target

(Recommended pre-step: [find-mods] for saturation check — feeds Q5 differentiation in Phase 4)
```

### While writing code

```
(Optional: [mod-goal] to define the finish line → /goal or equivalent for automated multi-turn)
        ↓
[harmony-patch-review] → Prefix/Postfix/Transpiler safety review
        ↓
[mod-hot-reload] → build → copy to mod folder → verify in game
        ↓
[mod-perf-guard] → hot-path regression checklist (pre-release)
```

### After a game patch

```
[ilspy-decompile] → re-check changed signatures
        ↓
[mod-assembly-map] → regenerate ASSEMBLY_MAP.md (refresh game-version header)
        ↓
[harmony-patch-review] → verify against signature drift
```

---

## Scope

| Item | Supported |
|---|---|
| Language | C# |
| Engine | Godot 4 (verified), Unity (Harmony usage generalizable) |
| Mod loader | BepInEx, MelonLoader, Godot mod loaders — anything Harmony-based |
| Game type | Best for data-driven games (cards / items / recipes), but general gameplay mods work too |

> Guide bodies are currently written in Korean. English translations are planned for a follow-up release.

---

## File layout

Each guide is a single markdown file:

```
skills/<name>/SKILL.md
  ├─ frontmatter   name + description (single line)
  └─ body          checklists · verification commands · anti-patterns
```

The `description` is the signal an AI assistant uses to decide "should I apply this guide now?" — recognized as metadata or as the leading body content depending on the tool. Bodies avoid tool-specific syntax, so the same file works across tools.

---

## Per-tool usage

| Tool | Auto-discovery path | Invocation |
|---|---|---|
| **Claude Code** | `~/.claude/skills/<name>/SKILL.md` (global) or `<project>/.claude/skills/<name>/SKILL.md` | natural language / `/<name>` |
| **Cursor** | `<project>/.cursor/rules/<name>.mdc` | auto-applied / `@<name>` |
| **Continue** | `<project>/.continue/prompts/<name>.prompt` | `/` slash menu |
| **Cline / Roo Code** | `<project>/.clinerules` (concat all guides into one file) | auto-applied |
| **Aider** | `--read <path>` CLI flag, or import body into `<project>/CONVENTIONS.md` | explicit read |
| **GitHub Copilot Chat** | `<project>/.github/copilot-instructions.md` (import bodies) | auto-applied |
| **Codex CLI / generic LLM chat** | (no auto-discovery) | paste body when needed |

### Claude Code

```bash
git clone https://github.com/ing-gom/claude-mod-skills.git
mkdir -p ~/.claude/skills
# macOS / Linux
for s in mod-bootstrap mod-assembly-map mod-concept-grill mod-goal find-mods mod-perf-guard harmony-patch-review mod-hot-reload; do
  ln -s "$(pwd)/claude-mod-skills/skills/$s" "$HOME/.claude/skills/$s"
done
```

```powershell
# Windows (PowerShell — admin required for symlinks; otherwise use Copy-Item -Recurse)
git clone https://github.com/ing-gom/claude-mod-skills.git
$src = (Resolve-Path .\claude-mod-skills\skills).Path
$dst = "$env:USERPROFILE\.claude\skills"
New-Item -ItemType Directory -Force -Path $dst | Out-Null
foreach ($s in @("mod-bootstrap","mod-assembly-map","mod-concept-grill","mod-goal","find-mods","mod-perf-guard","harmony-patch-review","mod-hot-reload")) {
  New-Item -ItemType SymbolicLink -Path "$dst\$s" -Target "$src\$s"
}
```

For project-scoped install, use `<project>/.claude/skills/` instead of `~/.claude/skills/`.

Companion guide (`ilspy-decompile`) — install via the Claude Code `skills CLI`:

```bash
npx skills add aaronontheweb/dotnet-skills@ilspy-decompile -g -y
```

Verify: start a new conversation and try `/mod-bootstrap` or a natural-language trigger.

### Cursor

`.mdc` files preserve the `name` + `description` frontmatter, which Cursor uses to surface them as candidate rules.

```bash
cd <your-mod-project>
mkdir -p .cursor/rules
for s in mod-bootstrap mod-assembly-map mod-concept-grill mod-goal find-mods mod-perf-guard harmony-patch-review mod-hot-reload; do
  cp /path/to/claude-mod-skills/skills/$s/SKILL.md ".cursor/rules/$s.mdc"
done
```

Verify: type `@` in chat and look for the guide names.

### Continue

```bash
mkdir -p ~/.continue/prompts
for s in mod-bootstrap mod-assembly-map mod-concept-grill mod-goal find-mods mod-perf-guard harmony-patch-review mod-hot-reload; do
  cp /path/to/claude-mod-skills/skills/$s/SKILL.md "$HOME/.continue/prompts/$s.prompt"
done
```

Continue doesn't treat the YAML as metadata, so the first body line is used as the description. Invoke via the slash menu.

### Cline / Roo Code

Concatenate all guides into a single `.clinerules`:

```bash
cd <your-mod-project>
for s in mod-bootstrap mod-assembly-map mod-concept-grill mod-goal find-mods mod-perf-guard harmony-patch-review mod-hot-reload; do
  echo -e "\n\n---\n# Guide: $s\n" >> .clinerules
  cat /path/to/claude-mod-skills/skills/$s/SKILL.md >> .clinerules
done
```

Loaded into context on every session.

### Aider

```bash
# Read when relevant
aider --read /path/to/claude-mod-skills/skills/mod-bootstrap/SKILL.md
```

Or import bodies into `CONVENTIONS.md` to load automatically on every session.

### GitHub Copilot Chat (VS Code)

Copilot recognizes `<project>/.github/copilot-instructions.md`. Concatenate bodies like Cline:

```bash
mkdir -p .github
for s in mod-bootstrap mod-assembly-map mod-concept-grill mod-goal find-mods mod-perf-guard harmony-patch-review mod-hot-reload; do
  echo -e "\n\n---\n# Guide: $s\n" >> .github/copilot-instructions.md
  cat /path/to/claude-mod-skills/skills/$s/SKILL.md >> .github/copilot-instructions.md
done
```

### Generic LLM chat (ChatGPT / Gemini / Claude.ai web, etc.)

No auto-discovery. Paste the relevant `SKILL.md` body at the start of a session, or extract the core checklist as a system message.

---

## Usage

### Auto-applied by the AI assistant

| Situation | Guide triggered |
|---|---|
| Starting a mod in an empty folder / "where do I start" | `mod-bootstrap` |
| Right after decompile / after a game patch refreshed the assembly | `mod-assembly-map` |
| Concept is still vague / "what about this mod idea" | `mod-concept-grill` |
| Validating a new mod idea before coding | `find-mods` |
| Inspecting a game DLL's internals / signatures | `ilspy-decompile` |
| A new `[HarmonyPatch]` attribute is added | `harmony-patch-review` |
| Testing code changes in-game | `mod-hot-reload` |
| Wrapping up edits to a hot-path file | `mod-perf-guard` |
| Starting a long-running task ("until MVP is done", "all the way through") | `mod-goal` |

### Explicit invocation

In conversation, plain language works:
- "I want to make a mod for this game / where do I start"
- "organize the decompile output / build an assembly map"
- "grill me on this concept / polish my idea"
- "what mod should I make / recommend another mod idea"
- "decompile this method and show me"
- "review the harmony patch"
- "build and drop into the game"
- "run perf guard"
- "do this all the way to completion / until MVP is done" → `mod-goal` to write the finish line first

Explicit invocation (tool-specific syntax):
- **Claude Code**: `/mod-bootstrap`, `/mod-assembly-map`, `/mod-concept-grill`, `/find-mods`, `/ilspy-decompile`, `/harmony-patch-review`, `/mod-hot-reload`, `/mod-perf-guard`, `/mod-goal` (then paste the condition `/mod-goal` produced into the native `/goal` command)
- **Cursor**: `@mod-bootstrap`, `@mod-assembly-map`, ... (Cursor's `@rule` syntax)
- **Continue**: `/mod-bootstrap` (Continue slash menu)
- **Aider / generic chat**: paste the guide body or `--read` (in tools without auto-invocation, the user decides the moment)

These guides include **verification commands (grep patterns, etc.)**, not just abstract principle — so they actually catch regressions instead of restating them.

---

## Authoring principles

Every guide in this repo follows these rules (please honor them in PRs):

1. **Actionable checklist** — concrete verification commands (`grep -rn "..."`), not abstract principle
2. **Real-world incident reference** — anonymize but preserve the originating regression as a cautionary tale (stronger than theory)
3. **Explicit application timing** — frontmatter `description` clearly states *when* this guide should be applied (used as a match signal in every tool)
4. **No domain-specific dependencies** — no specific game / mod names appear in the body
5. **No AI-tool-specific dependencies** — bodies are plain markdown, free of any one tool's slash-command syntax, directory layout, or extension grammar. Per-tool invocation differences live only in the [Per-tool usage](#per-tool-usage) table

---

## Contributing

PRs welcome. When adding a guide:

- Satisfy the five authoring principles above
- Path: `skills/<name>/SKILL.md`
- Frontmatter must include `name` and `description`
- Add a 1-2 paragraph entry to the "Included guides" section of the README

### Wanted guides (issues welcome)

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
