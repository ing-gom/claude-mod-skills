# Contributing

Thanks for considering a contribution. This repo is a curated collection — quality bar over breadth.

> 한국어 가이드: 본 문서 하단 [Korean section](#기여-가이드-한국어) 참고.

---

## Authoring principles

Every skill in this repo must satisfy all four:

1. **Actionable checklist**
   Concrete verification commands (`grep -rn "..."`, file existence checks, build-time guards), not just abstract principle. A skill should be able to *catch* a regression, not merely describe one.

2. **Real-world incident reference**
   Where possible, ground the rules in an anonymized post-mortem. "We had a stutter regression because X" is stronger than "X is bad practice." If the originating incident is in another public repo, link it.

3. **Explicit invocation timing**
   The frontmatter `description` must clearly state *when* Claude should call this skill (e.g., "right after editing a hot-path file"). Vague descriptions cause non-invocation.

4. **No domain-specific dependencies**
   No specific game / mod names appear in the skill body. Use placeholders (`<your-mod>`, `<game-mod-folder>`) and pattern descriptions ("your polling files in `Patches/` or equivalent").

---

## File layout

```
skills/<skill-name>/
├── SKILL.md            # required, with valid frontmatter
└── (optional assets)   # templates, example files referenced from SKILL.md
```

### Required frontmatter

```yaml
---
name: <skill-name>
description: <one-line, includes WHEN to invoke>
---
```

### Recommended sections inside SKILL.md

1. Brief overview (1-2 sentences)
2. **When to invoke** (explicit triggers)
3. Checklist / antipatterns
4. **Verification commands** (grep / file checks)
5. Common failure modes + remedies
6. (optional) Origin note — what real incident motivated this

---

## PR checklist

- [ ] Skill folder is `skills/<name>/`
- [ ] `SKILL.md` has valid frontmatter (`name`, `description`)
- [ ] All four authoring principles satisfied
- [ ] At least one concrete verification command included
- [ ] No specific game / mod names in the skill body
- [ ] README "Included skills" section updated with a 1-2 paragraph entry
- [ ] (if introducing new wanted-skill area) README "Wanted skills" list updated

---

## Wanted skills (open for contribution)

Active issue ideas:

- `mod-i18n-safe-content-matching` — no regex over game-displayed text; canonical-ID + JSON override pattern
- `mod-save-format-compat` — mod data save compatibility (mod-off / game-patch survival)
- `mod-headless-data-dump` — extract card / item / recipe data without launching the game client (Godot / Unity)
- `mod-release-dual-changelog` — splitting dev-facing and user-facing changelogs for simultaneous GitHub Release + Nexus / Workshop publication

If you have a different skill candidate that fits the four principles, open an issue first to discuss scope.

---

## 기여 가이드 (한국어)

### 작성 원칙 (4개 모두 충족)

1. **Actionable 체크리스트** — `grep -rn "..."` 같은 검증 명령 포함. 회귀를 *잡아내야* 함
2. **재발 방지 사례** — 익명화된 사후 분석으로 정당성 부여. 추상 원칙보다 강함
3. **호출 시점 명시** — frontmatter `description` 에 *언제* 호출해야 하는지 명확히
4. **도메인 의존성 제거** — 특정 게임 / 모드 이름이 본문에 없을 것

### 파일 구조

```
skills/<skill-name>/
├── SKILL.md
└── (선택) 템플릿 / 예시 파일
```

### PR 체크리스트

- [ ] `skills/<name>/SKILL.md` 경로
- [ ] frontmatter `name`, `description` 존재
- [ ] 작성 원칙 4개 충족
- [ ] 검증 명령 1개 이상 포함
- [ ] 본문에 특정 게임 / 모드 이름 없음
- [ ] README "포함된 스킬" 섹션에 1-2 단락 추가
