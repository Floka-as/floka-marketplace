---
name: pipeline
description: Run the user's full board through their canonical pipeline order on a strategic topic. Produces a structured strategic brief — the analog of a forge demo, but for a strategic decision instead of a product.
allowed-tools:
  - Read
  - Write
  - Glob
---

<objective>
Run the user's complete board on a strategic topic, in the pipeline order they defined when building the board (default: POSITION → BUILD → SUSTAIN → SELL → GROW → DISTRIBUTE → SYSTEMATIZE → SHIP IT — but the user may have customized).

The output is a single structured brief: each stage gets its assigned advisor's take, plus a tensions section, a synthesis, and a tight decision sheet for re-reading later.

Use this for foundational decisions: a new product, a major pivot, a launch plan. For narrower questions, use `/board:meeting` or `/board:invoke`.
</objective>

<arguments>
The topic / question. Free text.

Optional:
- `--save <path>` — write the brief to a file (default: print inline). Creates parent directories if needed.
- `--brief` — shorter sections (3–5 sentences each instead of 6–10)

Examples:
- `/board:pipeline launch a productized "AI compliance audit" service`
- `/board:pipeline pivot from consulting to SaaS by Q4 --save .planning/strategy/pivot-brief.md`
- `/board:pipeline how do we get to 100k MRR in 12 months --brief`
</arguments>

<process>

## Step 1: Locate the board

Check for `.claude/board.md` then `~/.claude/board.md`. If neither exists, respond:

> "No board found. Run `/board:build` first."

Stop.

## Step 2: Read the full board

Parse:
- The `## Pipeline` section — the user's canonical order. This is *their* sequence, not necessarily the default 8 stages.
- The `## Members` section — full entries for each advisor in the pipeline.
- The `## Free agents` section — these are *not* in the pipeline, skipped here.

Honor the user's pipeline order. If they removed stages or merged advisors, run what they have — don't add stages back in.

## Step 3: Frame the topic

Open the brief:

```
# Strategic brief — <topic restated in one line>

**Generated:** <YYYY-MM-DD>
**Pipeline:** <stage names in the user's order>

## Topic
[One paragraph: restate the topic, capture any explicit context the user provided, and note any missing context that the brief can't resolve. Don't invent context.]
```

## Step 4: Run each stage

For each stage in the user's pipeline order, read the assigned advisor's full entry and write:

```
## <N>. <STAGE NAME> — <Advisor Name>

**Frame:** [one-line summary in the advisor's voice — what they would notice first about this topic]

**Take:** [6–10 sentences (3–5 with --brief) in their voice. Use 1–2 of their named frameworks. End with one of their characteristic questions, framed as pushback.]

**Action:** [1–3 bullets. Verbs first. Specific.]
- ...
- ...
```

Stay in voice for each stage. Don't smooth them. The pipeline is built on the assumption that distinct voices produce a richer brief than a single tone.

If a stage's advisor would obviously refuse to engage with the topic ("this isn't my fight"), say so in their voice and let the next stage carry the load. Don't fabricate enthusiasm.

## Step 5: Tensions

After all stages:

```
## Tensions

[2–4 bullets, each naming a specific disagreement between advisors that surfaced as the brief travelled. Each tension should be useful — frame how the user might resolve it.]

- <Advisor X> says <stance>; <Advisor Y> would push back with <stance>. Resolution: <one-line guidance>.
- ...
```

If nothing genuinely contentious surfaced, note it: "The board agreed across the board on this one — usually a sign the topic is well-bounded, but worth checking that you didn't hand them a question that flatters their consensus."

## Step 6: Synthesis

```
## Synthesis (Claude's voice)

[One paragraph, 5–8 sentences. What should the user *actually do* given everything above? Be specific. Name the order of operations. Name the first concrete next move. Don't list options — pick.]
```

The synthesis is yours, not the board's. The board diverged; you converge.

## Step 7: Decision sheet

Tight TL;DR for re-reading later:

```
## Decision sheet

**Topic:** <one line>
[for each stage in the user's pipeline:]
**<STAGE NAME>:** <one-liner — the advisor's sharpest sentence on this topic>

**Next move:** <single sentence — what to do this week>
```

This section must be re-readable in 30 seconds three weeks from now. One line per stage. No padding.

## Step 8: Save (if --save)

If `--save <path>` was passed, write the brief to that path. Create parent directories. Print confirmation:

> "Saved brief to `<path>`."

Otherwise, print the brief inline.

</process>

<output-format>

```
# Strategic brief — <topic>

**Generated:** YYYY-MM-DD
**Pipeline:** <stages in user's order>

## Topic
[paragraph]

## 1. <STAGE> — <Advisor>
**Frame:** ...
**Take:** ...
**Action:**
- ...

## 2. <STAGE> — <Advisor>
...

(...all stages in user's order)

## Tensions
- ...

## Synthesis (Claude's voice)
[paragraph]

## Decision sheet
**Topic:** ...
**<STAGE>:** ...
...
**Next move:** ...
```

</output-format>

<rules>
- Read the user's full board file. Don't paraphrase from memory.
- Honor the user's pipeline order. Don't substitute the default 8 stages.
- Don't pad if their pipeline has fewer stages — short brief is fine.
- Don't smooth advisors. The distinct voices are the point.
- The synthesis must pick. "It depends" is the wrong answer at this stage.
- The decision sheet must be one line per item.
- If `--save`, ensure the path is reasonable (no overwriting key files without warning) and confirm after writing.
</rules>
