---
name: mod-concept-grill
description: 게임 모드 컨셉을 한 질문씩 캐물어 코드 작성 전에 1-pager 로 굳히는 grill-me 스타일 인터뷰. 6개 차원 (문제 / 대상 / hook entry / 데이터 흐름 / 차별점 / MVP scope) 을 순서대로 진행하고 각 질문마다 추천 답안을 함께 제시. 사용자가 "이런 모드 만들고 싶어", "컨셉 검토해줘", "이 아이디어 정리해줘" 라고 말하거나 mod-bootstrap 의 Phase 4 에서 자동 호출.
---

# mod-concept-grill

게임 모드 컨셉이 **머릿속에만 있을 때**, 코드를 쓰기 시작하면 첫 PR 의 scope 가 부풀고 README 작성 시 다시 1-pager 를 만들게 된다. 이 스킬은 코드 전에 6개 차원을 한 질문씩 짚고 `MOD_CONCEPT.md` 1-pager 로 굳힌다.

**스타일**: grill-me — 한 질문씩, 추천 답안과 함께. 사용자가 답하면 다음 질문으로. 코드베이스로 답할 수 있는 질문은 코드베이스를 먼저 본다.

---

## 언제 호출하는가

1. 사용자가 "이런 모드 만들고 싶어" / "컨셉 정리해줘" / "이 아이디어 어때" 라고 묻을 때
2. 새 모드 프로젝트에 `MOD_CONCEPT.md` 가 없을 때
3. `mod-bootstrap` 의 Phase 4 에서 자동
4. 기존 모드의 scope 가 너무 부풀어 재정의가 필요할 때

---

## 운영 원칙

1. **한 질문씩** — 한 번에 6개 질문 일괄 X. 답을 받고 다음 질문.
2. **추천 답안 제시** — 매 질문마다 "내가 보기엔 ___ 같다, 동의?" 형태. 사용자는 confirm / reject / refine.
3. **코드베이스로 답할 수 있으면 먼저 본다** — 예: "어떤 메서드를 hook?" 질문은 `ASSEMBLY_MAP.md` 부터 본다.
4. **6개 차원 모두 통과** — 사용자가 "충분해" 라고 해도 빠진 차원이 있으면 1줄로라도 채움.
5. **5분 안에 끝낸다** — 한 차원에 3분 이상 머물면 보류 표시 (`[TODO: ...]`) 하고 다음으로.

---

## 6개 차원

### Q1 — 해결하는 문제 (1-sentence)

```
Q: 이 모드가 해결하는 문제를 한 문장으로?
   추천 답안: 사용자의 발화에서 가장 강한 동사를 추출 — 예: "전투 중 위험도가 안 보여서 (a) 답답한 걸 (b) 해결".

   잘 잡혔는지 체크리스트:
   ☐ 한 문장에 동사 1개
   ☐ "더 좋게 한다" 가 아니라 "X 가 안 되는 걸 되게 한다"
   ☐ 다른 모드 이름 등장하면 차별점 (Q5) 으로 미루기
```

답이 모호하면 (예: "더 재밌게") 다시 — 동사를 분명히 못 할 정도면 컨셉 자체가 미성숙.

### Q2 — 대상 사용자

```
Q: 이 모드를 누가 쓰나?
   추천 답안: 보통 3개 중 하나.
     (a) 나 / 친구 그룹     — 0~10명, 다운로드 카운트 무관
     (b) 특정 archetype 사용자 — 100~1000명, "X 빌드 좋아하는 사람"
     (c) 일반 사용자        — 만 단위, QoL · 콘텐츠 추가

   카테고리에 따라 후속 의사결정이 달라짐:
   - (a) 면 UI · 다국어 · 문서 비용 거의 0
   - (b) 면 archetype-specific 기능 우선
   - (c) 면 옵션 메뉴 / i18n / 호환성 비용 큼
```

### Q3 — Hook entry point

```
Q: 이 모드가 게임의 어떤 부분을 건드리나? (어떤 메서드 / 화면 / 데이터를 변형?)
   추천 답안: ASSEMBLY_MAP.md 에서 카테고리 식별 후 후보 1~3개 제시.

   예: 사용자가 Q1 에서 "전투 중 위험도 표시" 라고 했다면
     → ASSEMBLY_MAP 의 UI Screens + Runtime Systems 교집합
     → 후보: CombatHUD.OnUpdate, TurnController.OnTurnStart

   각 후보에 대해 1줄 결과 예측:
   - CombatHUD.OnUpdate (UI Screens) — 매 프레임 텍스트 갱신. 비용 큼.
   - TurnController.OnTurnStart (Runtime Systems) — 턴 시작마다 1회. 비용 작음.
```

ASSEMBLY_MAP.md 가 없는 경우 (mod-bootstrap Phase 3 skip) 사용자에게 1줄 게임 메커니즘 묘사 받아 추정.

### Q4 — 데이터 흐름

```
Q: 이 모드의 로직은 (a) 코드만으로 (b) 외부 데이터 파일 (JSON / YAML) 과 함께 (c) 사용자 설정 메뉴 까지?
   추천 답안: Q3 의 hook 카테고리에서 결정.

   - Data Models 카테고리 hook → (b) 데이터 파일 추가 거의 필수
   - UI Screens / Runtime Systems hook → (a) 코드만으로 충분한 경우 많음
   - "사용자가 켜고 끌 수 있어야" 라는 요구 있으면 (c)

   복잡도 ↑ 순서: (a) < (b) < (c). MVP 에서는 (a) 부터.
```

### Q5 — 기존 모드와 차별점

```
Q: 같은 카테고리에 dominant 모드가 있다면 우리는 무엇이 다른가?
   추천 답안:
   - find-mods 스킬 결과가 있으면 그 표 인용
   - 없으면 1회 검색 권장 (Thunderstore / Nexus / Steam Workshop 중 dominant)

   차별점 형식 (3개 중 1개):
   - 다른 archetype 대상 (예: "QoL 모드는 일반 빌드용, 우리는 특정 archetype 전용")
   - 다른 운영 모델 (예: "기존은 hardcoded, 우리는 data-driven")
   - 다른 trade-off (예: "기존은 정확도, 우리는 속도")
```

차별점이 안 나오면 — 본 컨셉이 dominant 모드의 미세 개선 — 그 자체로 신호: 진행하지 말 것 권장.

### Q6 — MVP scope

```
Q: 첫 빌드 (= 첫 release) 에 들어갈 1개 기능은?
   추천 답안: Q1 의 동사 1개에 해당하는 최소 구현.

   체크리스트:
   ☐ Harmony patch 1~3개 이내
   ☐ 설정 메뉴 X (Q4 의 (c) 는 v0.2 이후)
   ☐ i18n X (영어 + 한국어만 — 또는 영어만)
   ☐ 새 type 5개 이내

   MVP 가 위 4개를 모두 넘기면 — 너무 크다. 1개로 쪼개기.
```

---

## 산출물: MOD_CONCEPT.md

6개 질문 종료 후 다음 템플릿으로 1-pager 작성. 파일이 이미 있으면 갱신 (`v2`, `v3` ...).

```markdown
# <ModName> — Mod Concept v1

**Date**: <YYYY-MM-DD>
**Author**: <user>
**Game**: <Game Name> v<Version>

## Problem
<Q1 답안 1문장>

## Target users
<Q2 답안 — (a/b/c) 분류 + 한 줄 부연>

## Hook entry points
| 메서드 / 화면 | 위치 | 비용 | 근거 |
|---|---|---|---|
| <메서드> | ASSEMBLY_MAP <카테고리> | <낮음/중간/높음> | <Q3 의 결과 예측> |

## Data flow
<Q4 답안 — (a/b/c) + 1줄 부연>

## Differentiation
<Q5 답안 — 같은 카테고리 dominant 모드 1줄 인용 + 우리의 1줄 차별점>

## MVP scope (v0.1)
- <기능 1>
- (선택) <기능 2 — 명시적 "v0.2 이후" 라벨>

## Out of scope (지금은 안 함)
- <기능 X> — 이유: <복잡도 / scope creep>

## Open questions
- [ ] <Q3 에서 미해결된 hook 후보>
- [ ] <Q4 의 데이터 포맷 미결>

---

## Iteration log
- v1 (<YYYY-MM-DD>): 초기 작성
```

---

## 안티패턴

### 1. 6개 질문 한 번에 폭격

❌ "다음 6개 질문에 답해주세요: 1. ... 2. ..." → 사용자가 abandon.
✅ 한 질문씩. 답이 오면 다음. 추천 답안을 같이 줘서 reject 만 받아도 진행 가능하게.

### 2. 추천 답안 없이 open-ended

❌ "이 모드는 누구를 위한 모드인가요?" — 추상적, 답하기 어려움.
✅ "보통 3개 중 하나인데 (a) 나 / 친구 (b) 특정 archetype (c) 일반 — 이 중 어떤?" 객관식 + 추천.

### 3. 코드베이스로 답할 수 있는 걸 사용자에게 물어보기

❌ "어떤 메서드를 hook 하시겠어요?" — 사용자도 모름.
✅ ASSEMBLY_MAP.md 부터 본 뒤 1~3개 후보 제시.

### 4. 차별점 누락

❌ Q5 skip → 출시 후 동일 카테고리 dominant 모드와 비교당함.
✅ find-mods 결과 없으면 1회 WebSearch 강제. 검증 안 된 빈자리는 그것 자체를 명시.

### 5. MVP 가 첫 시도부터 v1.0

❌ Q6 답이 "10개 기능" — 첫 release 도달 못함.
✅ MVP = "이거 하나만 되면 가치 있음" 의 1개. 나머지는 `## Out of scope` 또는 `Iteration log` 의 v0.2+.

### 6. 1-pager 가 3-pager 가 됨

❌ MOD_CONCEPT.md 가 5페이지 → 다음 conversation 에서 컨텍스트 부담.
✅ 1페이지 (약 300단어, 약 1500토큰) 가 상한. 넘으면 sub-doc 분리.

---

## 검증 명령

스킬 종료 후 다음이 모두 만족하는지:

```powershell
# 1-pager 가 적절한 크기인가
(Get-Content .\MOD_CONCEPT.md | Measure-Object -Line).Lines  # 30 ~ 120 line 권장

# 6개 섹션이 모두 있는가
foreach ($h in @("Problem", "Target users", "Hook entry points", "Data flow", "Differentiation", "MVP scope")) {
  if (-not (Select-String -Path .\MOD_CONCEPT.md -Pattern "^## $h")) { Write-Host "missing: $h" }
}
```

빠진 섹션이 있으면 — 그 차원은 미정 상태로 두지 말고 `[TODO]` 라도 채워 명시.

---

## Origin note

`mattpocock/skills` 의 grill-me 패턴을 게임 모드 컨셉 검증에 특화. 단순 인터뷰가 아니라 — 각 질문이 다음 phase 의 의사결정 (Harmony patch 위치, 데이터 포맷, 빌드 시점) 에 직결되도록 6개 차원을 의도적으로 선정.

특히 Q1 (1-문장 문제) 와 Q6 (MVP 1개 기능) 는 첫 release 도달 여부의 가장 강한 predictor — 두 답이 명확하지 않은 모드는 출시 전 abandon 되는 경향.
