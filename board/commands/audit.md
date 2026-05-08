---
name: audit
description: Evaluate the composition of the current advisory board for coverage gaps, voice overlap, bias-counterweight balance, and contextual fit. Run automatically at the end of /board:build, and any time the user wants a fresh check.
allowed-tools:
  - Read
  - Glob
  - Edit
---

<objective>
Read the user's board file and stress-test its composition. Surface coverage gaps (which strategic stages have no one), voice overlap (which advisors are saying the same thing in different words), counterweight gaps (declared biases without a pushback voice), and contextual fit (industry, region, stage).

Output is a structured report with ✅ / ⚠️ / ❌ verdicts and concrete suggestions. The audit is *advisory* — it doesn't modify the file unless the user explicitly asks for fixes.
</objective>

<arguments>
- `--fix` — after the audit, prompt the user for each ⚠️ / ❌ and offer to add or swap advisors. Without this flag, audit is read-only.
- `--brief` — short version (just the verdicts, no rationale)
</arguments>

<process>

## Step 1: Locate and read the board

Check for `.claude/board.md` then `~/.claude/board.md`. If neither exists, stop and tell the user to run `/board:build` first.

Parse the board:
- Pipeline stage assignments
- Free agents
- Each member's entry: domain, frameworks, when to invoke, won't help with, characteristic questions, counterweight-to mapping

## Step 2: Run five audit checks

### Check A — Pipeline coverage

Of the 8 canonical stages (POSITION, BUILD, SUSTAIN, SELL, GROW, DISTRIBUTE, SYSTEMATIZE, SHIP IT), which are filled?

- ✅ All 8 stages have an advisor (or the user has explicitly removed/merged stages and the remainder are filled)
- ⚠️ 1–2 unfilled stages (often acceptable for solo / early-stage)
- ❌ 3+ unfilled stages — the board can't carry a `/board:pipeline` run

For each unfilled stage, suggest 2–3 archetypes that would fit (operators, founder-types, or "any [domain] expert").

### Check B — Voice distinctness

Compare each pair of advisors. Are their entries genuinely different, or do their `Frameworks` and `When to invoke` sections substantially overlap?

- ✅ Each advisor has a clearly distinct voice and domain
- ⚠️ 2 advisors with significant overlap — risk of redundancy in `/board:meeting`
- ❌ 3+ pairs overlap — the board is collapsing into a single chorus

For each overlap, name the pair and suggest: drop one, or differentiate by giving each a sharper sub-domain.

### Check C — Counterweight balance

Read the `Counterweight to:` mapping in each member's entry. Compare against the biases the user declared (or that are visible in the board's structure).

For each declared bias, is there at least one advisor whose explicit job is to push back?

- ✅ Every declared bias has a counterweight
- ⚠️ One bias unprotected
- ❌ Multiple biases unprotected — the board will reinforce the user's defaults instead of challenging them

For unprotected biases, suggest archetypes that would counter them (e.g. for "perfectionism," propose a ship-fast operator; for "quiet professional," propose a content/distribution operator).

### Check D — Contextual fit

Look at the user's likely context (inferable from the board file's notes section, the user's interview answers if logged, or the project directory you're in).

- Is there an advisor with relevant **industry** experience? (B2B SaaS vs creator economy vs hardware vs services — they require different operators)
- Is there an advisor with relevant **regional / cultural** context if the user is non-US? (A board entirely composed of Silicon Valley operators advising a Norwegian SMB founder will mis-calibrate on culture, sales norms, regulatory environment.)
- Is there an advisor with relevant **stage** familiarity? (A board of Series-B GTM operators advising a pre-revenue founder will give bad advice.)

Flag gaps as ⚠️ with specific suggestions.

### Check E — Hand-off paths

For each advisor, check that their "Won't help with → hand off to" pointer references *another advisor on this board*. If it points to someone not on the roster, that's a dangling reference.

- ✅ All hand-offs resolve
- ⚠️ 1–2 dangling
- ❌ 3+ dangling — the board's internal navigation is broken

Suggest fixes for each dangling pointer.

## Step 3: Output the report

```
# Board audit — <YYYY-MM-DD>

**Board file:** <path>
**Members:** <N>
**Pipeline filled:** <X>/8 stages

## Verdicts

| Check | Verdict | Notes |
|---|---|---|
| Pipeline coverage | ✅ / ⚠️ / ❌ | <one line> |
| Voice distinctness | ✅ / ⚠️ / ❌ | <one line> |
| Counterweight balance | ✅ / ⚠️ / ❌ | <one line> |
| Contextual fit | ✅ / ⚠️ / ❌ | <one line> |
| Hand-off paths | ✅ / ⚠️ / ❌ | <one line> |

## Findings

### Pipeline coverage
<details, with per-stage gap suggestions>

### Voice distinctness
<details, naming overlapping pairs>

### Counterweight balance
<details, listing unprotected biases>

### Contextual fit
<details, naming the gap>

### Hand-off paths
<details, listing dangling references>

## Suggested actions

1. <highest-impact action — what would you fix first>
2. <next>
3. <next>

To make changes, run `/board:audit --fix` or edit `<path>` directly.
```

If `--brief` is set, output only the verdicts table and the suggested-actions list.

## Step 4: Optional fix mode

If `--fix` was passed:

For each ⚠️ or ❌ finding, ask the user (`AskUserQuestion`) one of:

- "Add an advisor for <gap>?" with 2–3 candidate suggestions
- "Drop <advisor> due to overlap with <other>?" — yes / merge / keep both
- "Swap <advisor>'s persona to lean more toward <counterweight angle>?"

Apply confirmed changes by Editing the board file directly. Append a line to the `Audit history` section: `- <YYYY-MM-DD>: audited (fix mode) — <summary of changes>`.

If `--fix` was not passed, end the report with a one-liner: "Run `/board:audit --fix` to interactively resolve these."

## Step 5: Update audit history

Append `- <YYYY-MM-DD>: audited` to the `Audit history` section of the board file (Edit the file). This makes the audit traceable over time.

</process>

<rules>
- Read-only by default. Only modify the file with `--fix` and explicit per-change confirmation.
- Don't recommend swapping out an advisor the user explicitly named in their interview without asking.
- Suggest specific candidate names where you can; if you can't, suggest archetypes.
- Don't audit a board you didn't read. If parsing fails, stop and ask the user to fix the file format.
- The audit is honest, not encouraging. ⚠️ and ❌ verdicts should be specific and actionable, not softened.
</rules>
