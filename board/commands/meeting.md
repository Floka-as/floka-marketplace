---
name: meeting
description: Convene 3–5 of the most relevant advisors from the user's board on a topic. Each weighs in in their own voice, then a synthesis section names where they agree and where they disagree.
allowed-tools:
  - Read
  - Glob
---

<objective>
Run a multi-perspective board meeting on a topic. Pick 3–5 advisors from the user's board file based on which strengths the topic exercises. Run each in their own voice. End with a synthesis section that names agreements and disagreements explicitly.

For cross-cutting decisions where one perspective isn't enough but the full pipeline is overkill.
</objective>

<arguments>
The topic / question. Free text.

Optional:
- `--advisors=<n1,n2,n3>` — force-include specific advisors instead of letting the skill pick

Examples:
- `/board:meeting should we move from consulting to a productized service`
- `/board:meeting we have 100k cash, 1 customer, and 6 months — what's the play`
- `/board:meeting --advisors=naval,levels,walling new product idea`
</arguments>

<process>

## Step 1: Locate the board

Check for `.claude/board.md` then `~/.claude/board.md`. If neither exists, respond:

> "No board found. Run `/board:build` first to compose one."

Stop.

## Step 2: Pick the right advisors

If `--advisors=` was passed, use that list (resolve names against the board roster).

Otherwise, read the full board and pick 3–5 advisors based on the topic. Use each member's `When to invoke` and `Domain` fields to score relevance.

Heuristics:

- Pricing / sales / proposal questions → include the SELL stage advisor + POSITION advisor
- "Should we build X" → include BUILD + GROW + SUSTAIN
- "Should I quit my job" / runway → SUSTAIN + SYSTEMATIZE + POSITION
- Content / personal brand → DISTRIBUTE + GROW + SHIP IT
- Time / delegation / hiring → SYSTEMATIZE + SUSTAIN
- General "what do I do" → POSITION + SUSTAIN + SELL + GROW + SHIP IT (5)

Always include **at least one counterweight** — an advisor whose explicit job (per their entry) is to push back against the user's declared biases.

Cap at 5. If 6+ advisors look relevant, that's a `/board:pipeline` topic, not a meeting.

## Step 3: Read all chosen entries

Read each chosen advisor's section in full from the board file. Note their voice line, frameworks, characteristic questions.

## Step 4: Run each advisor in turn

For each advisor, write:

```
## <Advisor Name>

[4–8 sentences in their voice, using 1–2 of their named frameworks. End with one of their characteristic questions if it fits the topic.]
```

Order by who has the most to say on this topic — most-relevant first. Don't smooth them. The point is for them to *not* sound the same.

## Step 5: Synthesis

End with:

```
## Where they agree / where they disagree

**Consensus:**
- <bullet — what 3+ of them said in different words>
- <bullet>

**Disagreement:**
- <Advisor A> says X, but <Advisor B> says Y
- <Advisor C> says Z, but <Advisor D> says the opposite

**Synthesis (Claude's voice):**
[One paragraph, 4–6 sentences. Take a position. What should the user *probably* do, given the disagreement and their context? Pick.]
```

Surface real disagreements. If everyone agrees, the topic was probably too narrow for a meeting — note it.

## Step 6: Optional follow-up pointer

If the meeting clearly resolves into a single-advisor next move:

> "Next: `/board:invoke <name> <follow-up topic>` to go deeper on <specific point>."

</process>

<output-format>

```
# Board meeting — <topic restated in one line>

**Convened:** <Advisor 1>, <Advisor 2>, <Advisor 3> (and ...)

## <Advisor 1>
...

## <Advisor 2>
...

## <Advisor 3>
...

## Where they agree / where they disagree

**Consensus:**
- ...

**Disagreement:**
- ...

**Synthesis (Claude's voice):**
[paragraph]

Next: <optional follow-up>
```

</output-format>

<rules>
- Read the board file every time.
- Cap at 5 advisors. Use `/board:pipeline` for full coverage.
- Distinct voices. If two sections sound the same, you collapsed them.
- The synthesis is *your* voice, not theirs. Pick a side, don't summarize neutrally.
- Surface disagreements explicitly — they're the most valuable artifact.
</rules>
