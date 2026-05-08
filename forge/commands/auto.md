---
name: auto
description: Autonomous mode. Takes a contract (or creates one) and loops build→evaluate until ACCEPT. The "make it and come back when done" flow.
---

# Forge: Auto

Autonomous execution loop. The user defines the work, then comes back to a finished product. You handle the build → evaluate → fix cycle without intervention.

## Process

### 1. Ensure a Contract Exists

- If an argument matches an existing contract in `.forge/contracts/`, use it.
- If no contract exists, run the `/forge:contract` flow first (discuss gray areas, write contract). **This is the only interactive part** — the discussion matters, don't skip it.
- If `--skip-discuss` is passed AND a contract already exists, skip straight to building.

### 2. Build Loop

Execute this loop autonomously:

```
WHILE contract has unchecked criteria:
  1. Implement the next logical chunk of work
  2. Run automated gates (from contract's Gates section, scoped to what changed)
  3. If gates FAIL → fix and re-run (max 3 attempts per gate, then flag to user)
  4. Update contract checkboxes for completed criteria — WITH EVIDENCE
  5. Commit progress with descriptive message
  6. Summarize state in ≤5 bullets, keep response concise, continue
```

**Commit after each chunk**, not at the end. This gives rollback points and shows progress.

**Context management**: After each committed chunk, keep your working state lean. Don't carry full file contents or exploratory output across chunks. When you need to investigate something across many files, delegate to a Task agent and get back a focused answer.

### 3. Self-Evaluate (Quick Pass)

Before spawning the formal evaluator, do a quick self-check:
- Re-read the contract
- Verify each criterion yourself by reading the code / running commands
- For each criterion, record the evidence (command output, file:line, behavior)
- Fix any obvious gaps

This catches easy misses without the cost of a sub-agent.

### 4. Formal Evaluate

Spawn the skeptical evaluator (same as `/forge:evaluate`):
- Fresh context sub-agent
- Reads contract + code changes
- Runs all gates from the contract
- Uses Playwright MCP for UI criteria (mandatory if frontend files touched)
- Writes verdict to `.forge/evaluations/<name>.md`

### 5. Fix Loop (if NEEDS WORK)

```
IF verdict == NEEDS WORK:
  FOR each issue in evaluation:
    1. Fix the specific issue
    2. Re-run relevant gate
  Re-evaluate (spawn fresh evaluator)
  Max 2 fix→evaluate cycles, then flag to user
```

### 6. Done

When verdict is ACCEPT:
- Show the user a summary: what was built, which criteria passed, final gate results
- Show the evaluation report
- Suggest next steps (PR, more work, etc.)

## Rules

- **Discussion is NOT skippable** (unless contract already exists). The gray-area discussion is where quality comes from — it's the only interactive part, make it count.
- **Max 2 evaluate→fix cycles.** If the evaluator rejects twice, something is fundamentally wrong — flag to user rather than looping forever.
- **Max 3 gate fix attempts.** If the same gate fails 3 times on the same issue, stop and ask for help.
- **Commit after each chunk.** Atomic progress, not a giant blob at the end.
- **Evidence before checkbox.** Don't mark a criterion done without a command output, file:line reference, or observed behavior.
- **Don't gold-plate.** When criteria are met, stop. The evaluator checks contract criteria only — don't add features because you have momentum.
- **Flag, don't guess.** If you hit ambiguity not covered by the contract, ask the user rather than making assumptions. If your first approach fails a gate, step back and consider whether the *approach itself* is wrong before retrying with the same strategy.
- **Never `git commit --amend` or `git push --force`.** Always create new commits. Flag to user if history needs rewriting.
- **Default to LLMs over heuristics** for extraction, classification, or normalization — unless the contract explicitly specifies otherwise.
- **Delegate exploration to Task agents.** When tracing a bug or investigating across many files, spawn a sub-agent with a focused question. This keeps the main context lean and avoids token-limit session deaths.

## Example Flow

```
User: /forge:auto add date range filters to the data browser

1. [Discussion] "I see the data browser at src/views/DataBrowser/...
   Existing: DatePicker component in ui/, useInfiniteQuery for data loading.
   Gray areas: Filter UI placement? Reset behavior? URL persistence?"
   → User answers 2-3 questions

2. [Contract] Writes .forge/contracts/data-browser-date-filters.md
   - 5 success criteria, 3 gates from project's package.json scripts

3. [Build] Implements backend filter → frontend UI → wiring
   - Runs `npm run typecheck` after each chunk
   - Commits: "feat: add date range filter to entity API"
   - Commits: "feat: add DateRangePicker to data browser toolbar"
   - Updates checkboxes with evidence: 4/5 done

4. [Build] Final criterion: URL persistence
   - Commits: "feat: persist date filters in URL search params"
   - 5/5 criteria checked

5. [Self-check] Quick review — looks complete

6. [Evaluate] Spawns skeptical evaluator
   → Evaluator uses Playwright to verify filter UI
   → Evaluator: NEEDS WORK — "Reset button clears filters but doesn't update URL"

7. [Fix] Fixes URL reset behavior
   - Commits: "fix: clear URL params on filter reset"

8. [Re-evaluate] Fresh evaluator
   → ACCEPT

9. [Done] "All 5 criteria pass, all gates green. Ready for PR."
```
