<p align="center">
  <a href="https://floka.no"><img src="../assets/floka-logo.svg" alt="Floka" width="80"></a>
</p>

<h1 align="center">board</h1>

<p align="center">
  Build, audit, and consult a personal advisory board of operator personas.
</p>

<p align="center">
  <a href="../"><img src="https://img.shields.io/badge/marketplace-floka-337297" alt="Floka marketplace"></a>
  <img src="https://img.shields.io/badge/license-MIT-1C282D" alt="MIT">
  <img src="https://img.shields.io/badge/commands-5-EA9E49" alt="5 commands">
</p>

---

A Claude Code plugin that helps you compose, audit, and consult a personal advisory board of operator/founder personas.

**No advisors are bundled.** You build your own board through a 5-minute interactive interview. The skill suggests archetypes and concrete candidates based on your situation, biases, and decision-making style — you pick. The result is a single markdown file you edit, version, and own.

Then you can:

- Channel a single advisor on a question (`/board:invoke`)
- Convene a 3–5 advisor meeting on a cross-cutting decision (`/board:meeting`)
- Run the full board through a canonical strategic pipeline (`/board:pipeline`)
- Re-evaluate the composition any time (`/board:audit`)
- Refresh the whole roster as your situation changes (`/board:build --refresh`)

## Why build your own board

Pre-curated advisor sets ship someone else's taste. The operator who's right for an indie SaaS founder isn't right for a Norwegian B2B services firm; the counterweight a perfectionist needs isn't the one a rushing-to-ship founder needs. The composition itself is part of the strategic value — and it should reflect *your* situation.

This plugin treats the board as a first-class artifact: built deliberately, audited regularly, versioned alongside the rest of your work.

## Install

```
/plugin marketplace add floka-as/floka-marketplace
/plugin install board@floka-marketplace
```

## First run

```
/board:build
```

The skill walks you through 5 questions:

1. What stage are you at?
2. What kind of business?
3. What decisions do you most often get stuck on?
4. What are your natural biases / blind spots?
5. Any specific operators you want included?

Based on your answers it proposes 5–8 advisors, each with a stage role in a default pipeline (POSITION → BUILD → SUSTAIN → SELL → GROW → DISTRIBUTE → SYSTEMATIZE → SHIP IT) and an explicit counterweight to your declared biases. You confirm, swap, or hand-name alternatives. The skill writes your board to `.claude/board.md` (project) or `~/.claude/board.md` (user-level), then runs `/board:audit` automatically to surface any gaps before you start using it.

## Daily use

```
/board:invoke naval should we raise prices on the audit package
/board:invoke walling --ask                  # Walling asks his characteristic questions
/board:meeting we have 100k cash, 1 customer, 6 months
/board:pipeline pivot the consulting business to SaaS by Q4 --save brief.md
/board:audit                                  # check composition any time
/board:build --refresh                        # redo interview after a major change
```

## The board file

Lives at `.claude/board.md` (project) or `~/.claude/board.md` (user-level). Project-level wins when present — useful if you have different ventures with different boards.

Format: human-readable markdown with a fixed structure. Hand-edit freely. Version-control it. Share it. The skill respects whatever's in there as long as the structure stays consistent.

## How it differs from "AI persona" plugins

- The board is yours, not ours. We don't ship roster picks.
- Each advisor's entry includes characteristic questions — the skill can flip the consultation Socratic via `--ask` mode.
- Counterweights are explicit. Each declared bias has at least one advisor whose job is to push back.
- The pipeline mode produces a structured strategic brief, not a chat — it's a document you save and revisit.
- The audit is honest. It will tell you when two advisors are saying the same thing in different words.

## What the board can't do

- Real-time market data
- Knowledge of your actual numbers (unless you tell it)
- Legal, financial, or medical advice
- A substitute for talking to the actual humans

It's a structured way to stress-test thinking. Use accordingly.

## License

MIT — see [LICENSE](./LICENSE).
