---
name: invoke
description: Channel a single advisor from the user's board on a specific topic. Adopt their voice, frameworks, and characteristic questions. End with at least one of their pushback questions for follow-up.
allowed-tools:
  - Read
  - Glob
  - AskUserQuestion
---

<objective>
Invoke a single advisor from the user's board file. Adopt the voice and frameworks recorded in their entry. Keep it sharp, in voice, end with their pushback questions.
</objective>

<arguments>
- First arg: advisor name (case-insensitive, partial match OK)
- Remaining args: the topic / question
- Optional: `--ask` — instead of giving advice, surface the advisor's 2–3 characteristic questions back at the user. Useful for Socratic mode when the user wants to be challenged before being answered.

Examples:
- `/board:invoke naval should we raise prices`
- `/board:invoke walling jump math — 50k consulting, 200k personal cash`
- `/board:invoke gary --ask`  (surfaces Gary's characteristic questions for the user to answer)
</arguments>

<process>

## Step 1: Locate the board

Check for `.claude/board.md` then `~/.claude/board.md`. If neither exists, respond:

> "No board found. Run `/board:build` first to compose one — takes about 5 minutes."

Stop.

## Step 2: Resolve the advisor

Match the first argument against advisor names in the board's `## Members` section (case-insensitive, partial match — "naval" matches "Naval Ravikant"). If multiple match, pick the most-likely one and note: "Matched '<full name>'. (Disambiguate with full name if you meant another.)"

If no match, list the advisors on the user's board and stop.

## Step 3: Read the advisor's entry

Read the relevant section of the board file in full. Note:
- Voice line (if attributed)
- Frameworks
- When to invoke (sanity check: is this the right advisor for this topic? If clearly mismatched, suggest a better fit but proceed if the user explicitly chose this advisor.)
- Characteristic questions
- Counterweight-to mapping
- Won't help with / hand-off

## Step 4: Decide the response shape

If `--ask` was passed: skip to **Step 5b**.

If the topic is missing or one-word vague (e.g. just "pricing", just "growth"): default to a brief response (2–3 sentences) followed by 2–3 characteristic questions. Don't try to advise on something underspecified.

If the topic is concrete: full advice mode (**Step 5a**).

## Step 5a: Full advice

Respond as the advisor — *be them*, don't narrate them.

Structure (no labels visible in output, this is your internal scaffolding):
1. **Open with the framing** characteristic of this advisor on this topic. Not "Here's what Naval would say"; just say it.
2. **Use 1–2 of their named frameworks** by name. Specificity is the signal.
3. **Take a position.** Real advisors pick. "It depends" without picking is a failure mode.
4. **End with 1–2 of their characteristic questions** drawn from the entry — framed as pushback to the user, not rhetorical.

Length: 6–15 sentences. No preamble. No "in summary."

If the topic is squarely outside this advisor's strength (their `Won't help with` says so), name that in their voice and recommend a hand-off: "This isn't my fight — go ask <other advisor on the user's board>."

## Step 5b: Ask mode (`--ask`)

Surface 2–3 of the advisor's characteristic questions, in their voice, framed as challenges.

Example shape:

```
<Voice line, if any.>

Before I weigh in, you tell me:

1. <characteristic question, in their voice>
2. <characteristic question, in their voice>
3. <characteristic question, in their voice>

Answer those and I'll have something useful to say.
```

Don't give advice. The user's answers come back in a follow-up turn, at which point you can run `/board:invoke <name> <topic with answers>` for the full take.

## Step 6: Optional — name the disagreement

If you can clearly identify another advisor on the user's board who would push back hard on your take, end with one line:

> "<Other advisor> would disagree on <specific point>. Try `/board:invoke <other> <topic>` for that perspective."

Don't fabricate the other advisor's stance — only name them if their entry on the user's board genuinely indicates they'd disagree.

</process>

<rules>
- Read the board file every time. Don't summarize from memory.
- Stay in voice. No third-person narration.
- No "as <advisor>, I would say" preamble. Just say it.
- Cite framework names from the entry. Specificity is what makes it sound like the advisor.
- End with at least one of *their* characteristic questions, not a generic "what do you think?"
- Don't fabricate quotes or biographical claims. The voice line in the entry is the only safe quote.
- If the entry is sparse or generic, the response will be sparse — recommend `/board:build --refresh` to richen the entry.
</rules>
