<p align="center">
  <a href="https://floka.no"><img src="../assets/floka-logo.svg" alt="Floka" width="80"></a>
</p>

<h1 align="center">forge</h1>

<p align="center">
  Spec-driven autonomous development for Claude Code.
</p>

<p align="center">
  <a href="../"><img src="https://img.shields.io/badge/marketplace-floka-337297" alt="Floka marketplace"></a>
  <img src="https://img.shields.io/badge/license-MIT-1C282D" alt="MIT">
  <img src="https://img.shields.io/badge/commands-7-EA9E49" alt="7 commands">
</p>

---

A Claude Code plugin for the workflow pattern: **scout the code → research the libraries → discuss gray areas → write a contract → build with evidence → evaluate skeptically.** The spec is the artifact; the build is downstream.

## Why this exists

Most "let Claude build it" workflows fail in the same way: a thin task description ("add date filters to the data browser") becomes a thick pile of code that mostly does the right thing but missed the actual intent. The fix isn't more babysitting during the build — it's a richer artifact *before* the build.

Forge treats the spec as the highest-leverage moment in the cycle. Time spent there is recouped 3–5× during build. The autonomous-build loop only works because the contract is rich enough to ground it.

The other half is honest evaluation. Agents can't reliably evaluate their own work — confirmation bias is real even for LLMs. Forge's evaluator is a fresh-context sub-agent reading the contract for the first time. It catches what the builder convinced itself was fine.

## The commands

| Command | Use when |
|---|---|
| `/forge:contract <task>` | Most-used. You have an idea and want a thorough spec before any code. |
| `/forge:auto <task>` | Define the work, come back to a finished result. Discusses → contract → build → evaluate → fix, autonomously. |
| `/forge:build <contract>` | A contract exists; implement against it with gates after each chunk. |
| `/forge:evaluate <contract>` | Fresh-context sub-agent verifies completed work against its contract. ACCEPT / NEEDS WORK. |
| `/forge:parallel <feature>` | Work too big for one context — decompose into independent streams across git worktrees. |
| `/forge:pulse` | Repo health snapshot — velocity, branches, contracts, recent evaluations. |
| `/forge:status` | Quick list of active contracts and progress. |

## The pattern

```
            ┌─────────────────────────────────────┐
            │  /forge:contract                    │
            │  scout code → research libs (DeepWiki)
            │  → discuss gray areas → spec        │
            └─────────────────────────────────────┘
                          │
                          ▼
            ┌─────────────────────────────────────┐
            │  /forge:build  (or /forge:auto)     │
            │  implement chunk → run gates →      │
            │  evidence → checkbox → commit       │
            └─────────────────────────────────────┘
                          │
                          ▼
            ┌─────────────────────────────────────┐
            │  /forge:evaluate                    │
            │  fresh-context sub-agent verifies   │
            │  ACCEPT / NEEDS WORK                │
            └─────────────────────────────────────┘
```

## Install

```
/plugin marketplace add Floka-as/floka-marketplace
/plugin install forge@floka-marketplace
```

## Project setup

Forge stores its artifacts in `.forge/` at your project root:

```
.forge/
├── contracts/          ← active and completed specs
│   ├── data-browser-filters.md
│   └── agent-tool-retry.md
├── evaluations/        ← skeptical reviews of completed contracts
│   └── data-browser-filters.md
└── config.{yaml,json}  ← optional; per-project gate commands
```

The directory is created on first use. Add `.forge/` to your repo and check it in — contracts and evaluations are valuable artifacts to version-control.

## Gates

Forge runs the project's *own* quality gates after each chunk. The contract specifies which commands to run for which kind of work. Common patterns the contract author picks from:

- **Node/TS:** `npm run typecheck`, `npm test`, `bun test`
- **Python:** `uv run pytest`, `ruff check`, `mypy`
- **Rust:** `cargo check`, `cargo test`, `cargo clippy`
- **Go:** `go vet ./...`, `go test ./...`
- **Project runners:** `make check`, `./dev check`, `just test`

If the project has a single "run all checks" command, prefer that as the headline gate; add scoped gates (backend-only, frontend-only) for chunked work. For UI-heavy changes, the evaluator additionally runs Playwright via the [Playwright MCP](https://github.com/microsoft/playwright-mcp).

## Core principles

- **The spec is the artifact.** The build is downstream. Invest in the spec.
- **Scout before asking.** Read code first, then ask grounded questions. Don't ask abstract design questions.
- **Research before building.** DeepWiki / WebSearch the libraries you'll touch. Training data goes stale.
- **Evidence before checkbox.** Mark a criterion done only with command output, file:line reference, or observed behavior.
- **Skeptical evaluation is a sub-agent.** Self-evaluation is unreliable; fresh-context evaluation catches what the builder missed.
- **Atomic commits.** Commit after each meaningful chunk for rollback points and progress visibility.
- **Default to LLMs over heuristics** for ambiguous extraction/classification — unless latency-critical or strictly formatted input.
- **Discussion is the only interactive part.** Once the spec is written, autonomy follows.

## Pairs with the rest of the marketplace

- [`humanizer`](../humanizer) — when the contract or evaluation produces written content, run it through humanizer to strip AI tells.
- [`board`](../board) — when the work is "should we even build this?", the board's `/board:meeting` or `/board:pipeline` is the right tool, not forge.
- [`no-nb`](../no-nb) — when the contract or its outputs need to be in Norwegian.

## Hard rules

- Never `git commit --amend` or `git push --force` from a forge run. Always create new commits.
- Never skip the discussion phase to "save time" — that's where quality comes from.
- Never mark a criterion done without specific evidence.
- Never let `/forge:evaluate` run in the current context — always spawn a sub-agent.
- For frontend UI work, Playwright verification in the evaluator is mandatory, not optional.

## License

MIT — see [LICENSE](./LICENSE).
