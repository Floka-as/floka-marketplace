<p align="center">
  <a href="https://floka.no"><img src="../assets/floka-logo.svg" alt="Floka" width="80"></a>
</p>

<h1 align="center">no-nb</h1>

<p align="center">
  Translate English content into idiomatic Norwegian — by intent, not word-for-word.
</p>

<p align="center">
  <a href="../"><img src="https://img.shields.io/badge/marketplace-floka-337297" alt="Floka marketplace"></a>
  <img src="https://img.shields.io/badge/license-MIT-1C282D" alt="MIT">
  <img src="https://img.shields.io/badge/lang-bokm%C3%A5l%20%2B%20nynorsk-EA9E49" alt="Bokmål + Nynorsk">
</p>

---

LLMs translate Norwegian by mapping English words and structures one-to-one. The result is grammatically correct text that reads like a translation. This skill flips the priority: tone, idiom, and rhythm come first; literal fidelity comes last.

The plugin name `no-nb` follows BCP-47 (`no` Norwegian, `nb` Bokmål). Nynorsk is supported on request and auto-detected from filename, project config, regional context cues, and the explicit "nynorsk" keyword.

## Why this exists

ChatGPT and other LLMs produce Norwegian where English is showing through every paragraph:

- "Beste hilsener" instead of "Mvh"
- "Vi håper denne mailen finner deg vel" — Norwegians don't write that
- Em-dash chains
- "Vennligst" sprinkled the way English uses "please"
- V2 word order quietly broken
- Title-case headings, capitalised months, capitalised "Norsk"
- `3.14` instead of `3,14`, `May 8, 2026` instead of `8. mai 2026`

Språkrådet (the Norwegian Language Council) tested ChatGPT in 2024 and found roughly 2.6 errors per page in bokmål and 8 per page in nynorsk. Most of what's left reads like English in costume.

## What it handles

- Markdown documents, HTML pages, plain text, emails, marketing copy, READMEs
- **Bokmål** (default) and **nynorsk** (auto-detected or requested)
- Audience-aware adaptation: executive / technical / consumer / sales registers
- Optional voice-matching from a sample of your existing Norwegian writing
- Preserves: code blocks, file paths, URLs, product names, markdown/HTML structure, ISO dates

## What it gets right that LLMs usually don't

- **Em-dashes minimised**, not chained. Prefer commas, periods, parentheses.
- **Quote marks: «...»** (or straight `"..."`), never English curly `“...”`.
- **Numbers and dates the Norwegian way:** `3,14`, `10 000`, `8. mai 2026`, `kl. 14.30`, `20 %`.
- **Pronouns: `du`, never `De`.** Modern Norwegian is informal even in formal business writing.
- **`Vennligst` sparingly.** Norwegian doesn't sprinkle "please" — the bare imperative is the polite default.
- **Capitalisation sparingly.** Days, months, languages, job titles, headings: lowercase.
- **V2 word order.** Finite verb in second position; no English subject-fronting.
- **Anglicism filter.** No `ta et øyeblikk`, no `Beste hilsener`, no `i person` for "in person", no `Jeg håper denne mailen finner deg vel`.

## Pairs with `humanizer`

The companion plugin in this marketplace, [`humanizer`](../humanizer), has the deep catalog of Norwegian-specific patterns — særskriving (split compounds), sin/sitt/sine reflexive possessives, bokmål/nynorsk form-consistency, Norwegian AI-vocabulary overuse — and a final anti-AI audit pass.

The recommended flow for high-stakes content:

1. `no-nb` — produce the Norwegian version
2. `humanizer` — pass the result through the Norwegian audit to catch remaining tells

## Install

```
/plugin marketplace add Floka-as/floka-marketplace
/plugin install no-nb@floka-marketplace
/plugin install humanizer@floka-marketplace        # recommended companion
```

## Usage

```
"Translate the README to Norwegian for a technical audience."
"Oversett denne mailen til norsk — kortere, eksekutivnivå."
"Make a Norwegian version of marketing.md, match my voice from .voice/voice-sample.md"
```

The skill auto-activates from its description — no slash commands needed.

For voice-matching, point at a sample of your existing Norwegian writing inline or by file path. The skill notes your sentence-length pattern, formality, dialect markers, and bokmål form choices, then matches them.

## Hard rules

- Minimise em-dashes; chains are the AI tell, not single uses
- Never invent product features — the English source is a brief, not a license to embellish
- When the English is bad, the translation can fix it
- Don't translate code, paths, URLs, or product names — only the prose around them
- Don't mix bokmål and nynorsk in the same document

## License

MIT — see [LICENSE](./LICENSE).
