<p align="center">
  <a href="https://floka.no"><img src="../assets/floka-logo.svg" alt="Floka" width="80"></a>
</p>

<h1 align="center">humanizer</h1>

<p align="center">
  Strip AI-writing tells from text. Universal patterns + a deep Norwegian section.
</p>

<p align="center">
  <a href="../"><img src="https://img.shields.io/badge/marketplace-floka-337297" alt="Floka marketplace"></a>
  <img src="https://img.shields.io/badge/license-MIT-1C282D" alt="MIT">
  <img src="https://img.shields.io/badge/upstream-blader%2Fhumanizer-7FA9BB" alt="Upstream blader/humanizer">
</p>

---

A Claude Code skill that strips signs of AI-generated writing from text — universal patterns from Wikipedia's *Signs of AI writing*, plus a Norwegian (bokmål / nynorsk) section.

## What it does

When you ask Claude to humanize, edit, or review text, this skill activates and:

1. Scans for 33 universal AI-writing patterns (em-dash cut, rule of three, sycophantic openers, knowledge-cutoff and gap-filling hedges, AI vocabulary, copula avoidance, signposting, manufactured punchlines, aphorism formulas, conversational openers, etc.)
2. Rewrites them in a more natural voice
3. Runs an explicit anti-AI audit pass ("what makes this still sound AI-generated?")
4. Applies false-positive guardrails (what *not* to flag, signs of genuine human writing) so it preserves real voice instead of flattening it
5. Optionally calibrates to a writing sample you provide

For Norwegian text it additionally handles:

- Anglicisms and direct calques (`ta et øyeblikk`, `i forhold til`, `Beste hilsener`)
- Reflexive possessive errors (`hans kone` vs `sin kone`)
- Særskriving (incorrectly split compounds)
- Capitalization that follows English habits (months, weekdays, languages, titles, headings)
- Norwegian quotation marks (`«…»`)
- Number, date, time, and currency formatting (`3,14`, `8. mai 2026`, `kl. 14.30`, `20 %`)
- Dead formal `De / Dem / Deres` resurrection
- `Vennligst` / "please" overuse
- Bokmål form-consistency (frem/fram, boken/boka, kastet/kasta)
- Nynorsk-specific bokmål leakage
- Norwegian AI vocabulary (banebrytende, skreddersydd, sømløs, …)
- V2 word-order violations and over-eager commas after fronted adverbials
- Email/letter conventions (`Hei …`, `Mvh`, no calque-style openers)

## Install

```
/plugin marketplace add floka-as/floka-marketplace
/plugin install humanizer@floka-marketplace
```

## Usage

After install, just ask Claude to humanize / edit / review text. The skill auto-activates from its description. For voice matching, pass a writing sample inline or by file path.

## Credits

Universal patterns adapted from [blader/humanizer](https://github.com/blader/humanizer) (MIT), which in turn distills [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) maintained by WikiProject AI Cleanup.

Norwegian section synthesized from Språkrådet's 2024 LLM language test ([sprakradet.no](https://sprakradet.no/aktuelt/ki-sprakets-fallgruver/)) and standard Norwegian style references.

## License

MIT — see [LICENSE](./LICENSE).
