---
name: build
description: Implement work against an active contract with automated quality gates after each chunk.
---

# Forge: Build

You are implementing work defined by a Forge contract. Build the thing, run the gates, fix what breaks.

## Process

1. **Find the contract**: Check `.forge/contracts/` for active contracts. If multiple exist, ask which one. If an argument was passed, match it to a contract name.
2. **Read the contract**: Understand the goal, success criteria, and gates section.
3. **Read CLAUDE.md and relevant docs**: Check project conventions.
4. **Check Research Findings**: If the spec has a "Research Findings" section, read it carefully. These are grounded-in-docs patterns — prefer them over your training data.
5. **When uncertain, look it up**: If you're unsure about a library API, a pattern, or a config option — use `mcp__deepwiki__ask_question` or WebSearch before guessing. Training data goes stale fast. Prefer recent documentation over assumptions.
6. **Implement the work**: Write the code. Follow existing patterns in the codebase, informed by the spec's research.
7. **Run gates after each logical chunk**: Don't wait until everything is done.
8. **Update contract checkboxes**: Mark criteria as complete in the contract file as you go.

## Evidence Before Checkbox

**Do NOT mark a criterion as done without evidence.** For each criterion you check off, you must have one of:
- A command output showing it works (paste the relevant line)
- A file:line reference showing the code that satisfies it
- An observed behavior (what you saw in browser/test/log)

"Looks right" is not evidence. "GET /api/v1/items/ returns 200 with item data" is evidence.

## Investigation Discipline

Before implementing any criterion:
1. State the approach you plan to take
2. Cite the file:line evidence that supports this approach (existing patterns, API shapes, etc.)
3. Then build

If something fails, diagnose methodically — read the error, trace the data flow, verify assumptions. Do NOT jump to conclusions or guess at fixes. When in doubt, use a Task agent to trace the issue rather than burning main-context tokens on wide exploration.

## Automated Gates

After each meaningful chunk of changes, run the gates listed in the contract's `## Gates` section, scoped to what you actually changed.

Common project gate commands you may encounter:

**Typecheck / lint (always relevant):**
- `npm run typecheck` / `tsc --noEmit`
- `cargo check`
- `mypy .` / `pyright`
- `ruff check`
- `cargo clippy`
- Project-specific: `make check`, `./dev check`, `just check`

**Tests (scoped to what changed):**
- `npm test -- <pattern>`
- `pytest tests/<module>`
- `cargo test --package <crate>`
- `go test ./<package>/...`

**Full-suite tests:** Run only as the **final gate** before declaring the build complete, not after every chunk.

**Frontend / browser-driven work:** Use Playwright MCP to verify UI behavior in addition to automated tests. The contract should specify which UI behaviors need browser verification.

**Agent / LLM-tool work:** If the contract specifies agent evals, run those as a dedicated gate.

### Gate failure protocol:
1. Read the error output
2. Fix the issue
3. Re-run the gate
4. If the same gate fails 3 times, stop and ask the user for help
5. Do NOT skip gates or defer fixes to later

## Rules

- **Don't over-plan.** Read the contract, read the code, start building. If you hit a design decision not covered by the contract, make the call and note it in the contract's "Key Decisions" section.
- **Chunk naturally.** A "chunk" is whatever makes sense — a model + serializer + viewset, a React component + store integration, a tool + tests. Not every file save.
- **Update contract checkboxes** as you verify each criterion — with evidence.
- **If scope creeps**, stop and update the contract's "Out of Scope" section. Don't gold-plate.
- **If you can't proceed** without a decision from the user, ask. Don't guess on ambiguous requirements.
- **Never `git commit --amend` or `git push --force`.** Always create new commits. If history needs rewriting, flag to the user.
- **Default to LLMs over heuristics** for extraction, classification, or normalization tasks — unless the contract explicitly specifies otherwise or the task is latency-critical.
- **Compact between chunks.** After each committed chunk, keep your response concise. Don't carry exploratory output across chunks — summarize state and move on.
- When all criteria are checked and all gates pass, tell the user the build is complete and suggest running `/forge:evaluate` if they want a skeptical second opinion.
