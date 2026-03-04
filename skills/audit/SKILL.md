---
description: Quality review — any system (code, config, business, organization)
argument-hint: "[path|last-commit|topic description]"
---

<audit-command>

## Phase 1 — Detect Scope & Domain

**Scope** (priority): `$ARGUMENTS` → active plan → `git diff HEAD~3 --name-only` → error if none.

**Domain auto-detect:**

| Domain       | Signals                                                |
|--------------|--------------------------------------------------------|
| Code         | .py .ts .rb .go extensions, imports, functions        |
| Config       | .json .yaml .toml .md in .claude/, rules/, hooks      |
| Business     | plan, strategy, budget, OKR in description            |
| Organization | directories, naming, structure in description          |

## Phase 2 — Gather Context (parallel)

- **Track A** (Local): Read files, Grep dependencies, detect patterns
- **Track B** (Web): 2-3 WebSearch `"{domain} {pattern} best practices 2026"` — skip if fail

## Phase 3 — Analyze (9 dimensions)

```
Structure    → Complementarity · Coherence · Simplicity
Interaction  → Discoverability · Feedback · Integrity
Adaptation   → Completeness · Resilience · Evolvability
```

Finding format: `[severity] [dimension] location — description → suggestion`

## Phase 4 — Rank & Deduplicate

🔴 Critical → 🟠 Major → 🟡 Minor → 💡 Suggest

Deduplicate root causes. Cap at 15 findings total.

## Phase 5 — Output Report

```
╔══════════════════════════════════════════════════════════╗
║  AUDIT  {scope}  │  🔴 {n}  🟠 {n}  🟡 {n}  💡 {n}    ║
╠══════════════════════════════════════════════════════════╣
║  Domain: {detected}  │  Scope: {source}                 ║
╚══════════════════════════════════════════════════════════╝

🔴 Critical
────────────────────────────────────────────────────────────
1. [Dimension] location — description → suggestion

🟠 Major
────────────────────────────────────────────────────────────
2. [Dimension] location — description → suggestion

📊 Dimensions       🌐 Web applied
Structure            ├── "query" → #N
├── Coherence  ██░   └── "query" → #N
```

0 findings → `"✓ No findings — system looks sound."`

## Phase 6 — Interactive Follow-Up

`AskUserQuestion`: Fix selected → EnterPlanMode | Export to plan | Done

## Rules

- Read-only analysis — no modifications
- Run all analysis before output
- WebSearch max 3 queries
- Max 15 findings (deduplicated)
- Silent execution: no intermediate commentary

</audit-command>
