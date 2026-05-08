---
name: parallel
description: Decompose work into parallel streams across git worktrees, each running /forge:auto autonomously.
---

# Forge: Parallel

For work too big for a single context. Decomposes into independent streams, each in its own git worktree running `/forge:auto` autonomously. You get parallel builders with skeptical evaluators, isolated by git worktree.

## Process

### 1. Discuss & Decompose

Start the same as `/forge:contract` — discuss gray areas with the user. But instead of one contract, you're scoping the whole feature and breaking it into independent work streams.

**Decomposition rules:**
- Each stream must be **independently mergeable** (no circular dependencies)
- **No two streams touch the same file** — this is critical for parallel worktrees. If two streams need the same file, either combine them or sequence them.
- Each stream should be a coherent unit: "backend API for X", "frontend views for X", "agent tools for X"
- Prefer 2–4 streams. More than 5 is usually over-decomposed.

**Think in layers:**
- Backend models + API → Stream 1
- Frontend components + views → Stream 2 (depends on Stream 1's API contract)
- Agent / LLM tools → Stream 3 (independent if API exists)
- Tests / evals → Can be part of each stream, or a final stream

### 2. Write Contracts

Write a contract for EACH stream in `.forge/contracts/<feature>-<stream>.md`. Same format as `/forge:contract` but with an added section:

```markdown
## Dependencies
- Depends on: <other stream name, or "none">
- API contract: <if this stream consumes another stream's API, document the expected shape>

## File Boundaries
- This stream ONLY touches:
  - <path/to/files>
- Do NOT modify:
  - <paths owned by other streams>
```

### 3. Write the Master Contract

Create `.forge/contracts/<feature>.md` as an umbrella:

```markdown
# Contract: <feature name>

## Goal
<overall feature goal>

## Streams
| Stream | Contract | Dependencies | Status |
|--------|----------|--------------|--------|
| <name> | <contract file> | none | pending |
| <name> | <contract file> | stream-1 | pending |

## Merge Order
1. <stream with no dependencies>
2. <stream depending on 1>
3. ...

## Integration Criteria
- [ ] <criterion that only passes when all streams are merged>
- [ ] Project gates pass on the integration branch after all merges
```

### 4. Show the Plan to the User

Present the decomposition: streams, file boundaries, dependencies, merge order. Ask for approval before creating worktrees.

### 5. Create Git Worktrees

For each stream (respecting dependency order — independent streams first), create a worktree:

```bash
# From the project root, for each stream:
git worktree add ../<repo>-<feature>-<stream> -b feature/<feature>-<stream>
```

This creates a sibling directory containing a checkout of a new branch. The worktree inherits `.forge/contracts/` and `.claude/` config from the parent repo.

### 6. Open Claude Code in Each Worktree

Tell the user to open a fresh Claude Code session in each worktree (one terminal per worktree, or use a multiplexer like tmux, screen, or zellij). In each session, start with:

```
/forge:auto <feature>-<stream>
```

The skill will find the matching contract in `.forge/contracts/` and run autonomously.

### 7. Coordinate Merges

After spawning, the user manages the work cycle:

1. When a stream's `/forge:auto` reports ACCEPT, open a PR for that branch.
2. Merge to base.
3. For each remaining worktree that depended on the merged stream:
   - Pull the merged change into the worktree's branch (`git pull --rebase origin <base>` from inside the worktree)
   - Resume `/forge:auto` if anything broke
4. After all streams have been merged: run gates on the base branch and update the master contract status.

### 8. Cleanup

After all streams are merged:
```bash
git worktree remove ../<repo>-<feature>-<stream>
git branch -d feature/<feature>-<stream>
```

## Wave-Based Spawning

If streams have dependencies, spawn in waves:

```
Wave 1: [backend-api, agent-tools]     ← independent, spawn together
  ↓ merge both
Wave 2: [frontend-views]               ← depends on backend API
  ↓ merge
Wave 3: [integration-tests]            ← depends on everything
```

Don't create Wave 2 worktrees until Wave 1 is merged. This is a manual process: as each stream completes (`/forge:auto` reports ACCEPT, PR merged), proceed to the next wave.

## Rules

- **File isolation is non-negotiable.** Two streams touching the same file = merge conflicts = wasted work. If you can't isolate files, sequence the streams.
- **Contracts must exist before creating worktrees.** Each worktree's Claude session needs to find its contract in `.forge/contracts/`.
- **Keep streams coarse.** 2–4 streams is ideal. Each stream should be meaningful work (hours, not minutes). Don't decompose a 1-hour feature into 4 parallel streams.
- **Integration is its own step.** Don't assume parallel streams integrate cleanly. Always verify after merging.
- **Dependent streams wait.** Don't create a frontend worktree that needs an API that hasn't been built yet. Sequence with waves.
- **One Claude session per worktree.** Don't try to drive multiple worktrees from a single session — they'd compete for context. Each worktree is a separate session.
