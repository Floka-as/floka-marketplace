---
name: build
description: Interactive composer for the user's advisory board. Interviews the user about their situation, biases, and desired voices; suggests archetypes and concrete candidate operators; generates persona entries; and writes the result to .claude/board.md (project) or ~/.claude/board.md (user-level). Re-runnable to refresh.
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - AskUserQuestion
  - WebSearch
  - WebFetch
---

<objective>
Walk the user through composing a personal advisory board tailored to *their* situation, biases, and decision-making style. Don't ship them a curated preset — interview, suggest, let them choose, generate, audit, save.

The output is a single markdown file at `.claude/board.md` (project-level) or `~/.claude/board.md` (user-level default), in the canonical format defined below. Users can hand-edit afterwards.
</objective>

<arguments>
- `--scope=<project|user>` — where to save. Default: `project` if invoked inside a git repo, else `user`.
- `--refresh` — re-run on top of an existing board (re-interview, re-suggest, but offer to keep current advisors). Default behavior if a board file already exists is to prompt before overwriting.
- `--quick` — skip the full interview, suggest a default 5-advisor starter set (POSITION / BUILD / SELL / GROW / SHIP IT) and let the user accept or customize.
</arguments>

<process>

## Step 0: Detect existing board

Check for `.claude/board.md` in the current project tree, then `~/.claude/board.md`. If either exists and `--refresh` was not passed, ask the user once:

- "I see an existing board at `<path>`. Replace it / add to it / cancel?"

If the user wants to add only, skip to Step 4 with their existing roster as context.

## Step 1: Welcome and frame

Brief explanation. Keep it under 4 sentences:

> "We're going to build your advisory board — a small set of operator personas tailored to your situation. I'll ask 4–5 questions, suggest some archetypes, and you'll pick the ones that fit. The end result is a markdown file you can edit any time."

Then proceed.

## Step 2: The interview

Use `AskUserQuestion` for these. Batch into 1–2 calls (max 4 questions per call). Do not exceed 5 total questions.

**Q1 — Stage / situation** (single-select, with free-text fallback via "Other"):
- Pre-revenue / building first thing
- 1–10 customers, finding fit
- Scaling what's working
- Pivoting or repositioning
- Established business; tactical questions only

**Q2 — Business shape** (single-select):
- Solo / micro-team services
- Productized services or fractional offerings
- SaaS / product-led
- Consulting + product hybrid (stair-stepping)
- Content / creator economy
- Hardware / physical
- Other

**Q3 — Recurring stuck-points** (multi-select, up to 3):
- Pricing — never know what to charge
- Closing — deals stall after the first call
- Building — over-engineer or under-ship
- Distribution — nobody hears about us
- Hiring / delegation — bottleneck is me
- Positioning — can't articulate why us
- Runway / jump timing — when to commit
- Action / momentum — analysis paralysis

**Q4 — Natural biases / blind spots** (multi-select, up to 3) — needed for counterweight selection:
- Perfectionism / quality trap
- Quiet professional / under-promote
- Over-research / under-ship
- Over-build / under-sell
- People-pleasing / under-charge
- Solo-hero / refuse to delegate
- Short-termist / no long view
- Other / I'm not sure (Claude proposes after looking at Q1–Q3)

**Q5 — Context** (single-select):
- I want my board to include named real-world operators I admire
- I want a generic-archetype board (no real names)
- Mix — some named, some archetypes
- Surprise me — propose, I'll edit

If the user has named specific people they want, capture those names in plain text after the structured questions: "Any specific operators or thinkers you want on the board? (free text — names, links, or 'no preference')"

## Step 3: Synthesize and propose

Based on the answers, propose a board of **5–8 advisors**, each with:

- A **stage role** in a default pipeline (POSITION / BUILD / SUSTAIN / SELL / GROW / DISTRIBUTE / SYSTEMATIZE / SHIP IT) — explain the canonical 8-stage pipeline once, briefly. Some stages can share an advisor; some advisors can be "free agents" outside the pipeline.
- A **named candidate** (specific real operator) if the user said they want named, or **2–3 candidate names** for the user to pick from.
- A **one-sentence rationale** for why this advisor fits *this user's* answers — not a generic blurb.
- An explicit **counterweight** mapping: at least one advisor on the board should push back against each declared bias from Q4.

Suggest defaults that match the user's stage and biases. Examples (not preset rosters — you generate based on inputs):

- Pre-revenue + perfectionism bias → recommend Pieter Levels (BUILD) and a counter-weight figure who forces shipping
- Closing problems + people-pleasing bias → recommend a SaaS pricing operator (Jason Lemkin or similar) for SELL
- Distribution problems + quiet-professional bias → recommend a content-systems operator (Justin Welsh, Sahil Bloom, Justin Jackson, etc.) and a louder counterweight (Gary Vee or similar)
- Norwegian / Nordic context → suggest at least one regional operator if the user named relevant ones, else flag the gap explicitly

Surface the proposal as a structured list. Then ask the user to confirm, swap names, or add their own.

If the user names specific people you don't have public knowledge of, offer to research them (WebSearch their name + "interviews", "frameworks", or "podcasts") to build a richer persona.

## Step 4: Generate persona entries

For each confirmed advisor, write a section in the canonical format below. **Do not fabricate biographical facts.** Use what's publicly knowable; for less-public figures, keep it minimal and accurate.

Canonical entry shape:

```markdown
### <Name> — <STAGE in pipeline, or "free agent">

**Domain:** <one phrase>
**Voice:** "<one short attributed line that captures their thinking, if known — else omit>"

**Why on this board:**
<1–2 sentences tying them to the user's specific answers from the interview>

**Frameworks they're known for:**
- <named concept 1>
- <named concept 2>
- <named concept 3>

**When to invoke:**
- <situation 1>
- <situation 2>

**Won't help with:**
<1 sentence — what to NOT use them for. Hand off to whom.>

**Characteristic questions:**
1. <question they would ask>
2. <question they would ask>
3. <question they would ask>

**Counterweight to:** <which user-bias from Q4 this advisor specifically counters>
```

## Step 5: Define the pipeline order

Based on the chosen roster, propose a canonical pipeline order — which advisor handles which stage when running `/board:pipeline`. The default 8 stages are:

1. POSITION
2. BUILD
3. SUSTAIN
4. SELL
5. GROW
6. DISTRIBUTE
7. SYSTEMATIZE
8. SHIP IT

If the user has fewer than 8 advisors, drop or merge stages — don't pad. If they have more, mark the extras as "free agents" callable individually but not in the pipeline. Show the user the proposed order; let them swap.

## Step 6: Compose the file

Write the full board file in the canonical format:

```markdown
---
version: 1
built: <YYYY-MM-DD>
mode: built-via-/board:build
scope: <project|user>
---

# Advisory Board

Built through `/board:build` on <date>. Edit freely — this file is yours.

## Pipeline

When `/board:pipeline <topic>` runs, advisors weigh in in this order:

1. POSITION — <name>
2. BUILD — <name>
3. SUSTAIN — <name>
4. SELL — <name>
5. GROW — <name>
6. DISTRIBUTE — <name>
7. SYSTEMATIZE — <name>
8. SHIP IT — <name>

(Edit, drop, or rename stages here. The skill respects whatever you have.)

## Free agents

Advisors not in the pipeline order, available via `/board:invoke`:

- <name>
- <name>

## Members

<all member entries from Step 4>

## Notes

<any user-supplied notes or "do not invoke X for Y" guidance>

## Audit history

- <YYYY-MM-DD>: built / audited
```

## Step 7: Save and audit

Write to the chosen path. Confirm with one line: "Wrote your board to `<path>`. Running `/board:audit` now…"

Then run `/board:audit` (read its prompt and execute it) on the freshly-written file. Surface the audit results to the user. Don't ask permission to audit — it's part of the build flow.

## Step 8: Tell the user how to use it

End with a tight 4–5 line cheat sheet:

```
Your board is ready.

  /board:invoke <name> <topic>     single advisor
  /board:meeting <topic>            3–5 advisors
  /board:pipeline <topic>           full 8-stage strategic brief
  /board:audit                      re-evaluate composition
  /board:build --refresh            redo this interview

Edit your board any time at <path>.
```

</process>

<rules>
- Don't propose advisors you can't characterize specifically. If you don't know someone's frameworks, ask the user to provide a link or skip them.
- Don't pad the roster to hit 8. A focused 5-advisor board beats a diluted 8.
- Don't smooth advisors into one corporate voice in their entries. Distinct voices are the point.
- Don't fabricate biographical facts — frameworks and quotes must be sourceable.
- Use AskUserQuestion for structured choices (2–4 options each); use plain text for the free-form name list. Cap at 5 questions total.
- The build flow is a conversation, not a form. Acknowledge what the user said before the next question.
- Run `/board:audit` automatically after writing the file — don't ask permission.
</rules>
