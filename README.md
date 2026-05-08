<p align="center">
  <a href="https://floka.no"><img src="./assets/floka-logo.svg" alt="Floka" width="120"></a>
</p>

<h1 align="center">floka-marketplace</h1>

<p align="center">
  Claude Code plugins for people building <strong>real</strong> things in Norwegian and English.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/plugins-4-337297" alt="4 plugins">
  <img src="https://img.shields.io/badge/license-MIT-1C282D" alt="MIT">
  <img src="https://img.shields.io/badge/Claude%20Code-marketplace-EA9E49" alt="Claude Code marketplace">
  <a href="https://floka.no"><img src="https://img.shields.io/badge/by-Floka%20AS-7FA9BB" alt="Floka AS"></a>
</p>

---

## Install the marketplace

```
/plugin marketplace add Floka-as/floka-marketplace
```

Then install whichever plugins you want:

```
/plugin install humanizer@floka-marketplace
/plugin install board@floka-marketplace
/plugin install no-nb@floka-marketplace
/plugin install forge@floka-marketplace
```

## What's inside

### 🪶 [humanizer](./humanizer)

Strip AI-writing tells from text. Universal patterns from *Wikipedia: Signs of AI writing* — em-dash chains, the rule of three, sycophantic openers, knowledge-cutoff hedges, AI vocabulary, copula avoidance, signposting, fragmented headers — **plus a deep Norwegian (bokmål/nynorsk) section** covering anglicisms, særskriving, sin/sitt/sine reflexive possessives, capitalization, quotation marks, number/date formatting, V2 word-order violations, and form-consistency issues that LLMs leak through.

Activates when you ask Claude to humanize, edit, or review text. Optional voice calibration from a writing sample.

> **Try it.** Ask Claude to humanize: *"Our cutting-edge platform serves as a testament to the transformative potential of AI."* You'll get back something a human would actually say.

### 🎯 [board](./board)

Build, audit, and consult a *personal* advisory board of operator personas. **No advisors are bundled** — you compose your own roster through a 5-minute interactive interview. The skill suggests archetypes and concrete candidate operators based on your situation, declared biases, and decision-making style. You pick. The result is a markdown file you edit, version, and own.

Five commands: `/board:build` (compose), `/board:audit` (evaluate composition for gaps and bias-counterweight balance), `/board:invoke` (single advisor), `/board:meeting` (3–5 advisors), `/board:pipeline` (full canonical strategic sprint, all 8 stages, structured brief out).

> **Why this and not a chatbot persona?** Pre-curated advisor sets ship someone else's taste. The operator who's right for an indie SaaS founder isn't right for a Norwegian B2B services firm. Your board should reflect *your* situation. This plugin treats the board as a first-class artifact: built deliberately, audited regularly, versioned alongside the rest of your work.

### 🇳🇴 [no-nb](./no-nb)

Translate English content into idiomatic Norwegian (bokmål by default, nynorsk on request) — *by intent, not word-for-word*. Auto-activates on translation requests. Handles markdown, HTML, plain text, emails, marketing copy. Applies Norwegian conventions for numbers (`3,14`), dates (`8. mai 2026`), quote marks (`«...»`), capitalization (lowercase months, languages, job titles, headings), and pronouns (`du`, never `De`).

Pairs with `humanizer` — translate first, then run the Norwegian audit pass on high-stakes content.

> **Why no-nb?** Språkrådet tested ChatGPT in 2024 and found ~2.6 errors per page in bokmål and ~8 per page in nynorsk. The errors that remain after that report are mostly anglicisms and English sentence shapes wearing Norwegian costume. This plugin pushes back on those by default.

### 🔨 [forge](./forge)

Spec-driven autonomous development for Claude Code. Seven commands implementing the workflow: `/forge:contract` writes a thorough spec through code exploration, library research, and gray-area discussion. `/forge:auto` loops build→evaluate→fix until ACCEPT. `/forge:build`, `/forge:evaluate`, `/forge:parallel`, `/forge:pulse`, `/forge:status` complete the toolkit.

The pattern: scout the code → research the libraries (DeepWiki) → discuss gray areas → write a contract → build with evidence-before-checkbox discipline → evaluate skeptically with a fresh-context sub-agent.

> **Why this matters.** Most "let Claude build it" workflows fail the same way: a thin task description becomes a thick pile of code that mostly works but missed the intent. The fix isn't more babysitting — it's a richer artifact *before* the build. Forge treats the spec as the highest-leverage moment; the autonomous-build loop only works because the contract is rich enough to ground it.

---

## The thesis

Most "Norwegian" output from LLMs is English in translation. Most AI-persona plugins are toy chatbots. Most AI-writing tools chase generic edge cases. Most "let Claude build it" workflows produce code that mostly works but missed the intent.

This marketplace ships four opinionated tools instead — built by a Norwegian team building Norwegian AI tooling for a living, used in real customer work, hardened against the specific patterns that mark machine output as machine output.

If you're building in Norwegian, post-processing AI text, making strategic decisions you want stress-tested by more voices than your own, or shipping non-trivial code with autonomous Claude — these are for you.

---

## Layout

```
floka-marketplace/
├── .claude-plugin/marketplace.json
├── humanizer/
│   ├── .claude-plugin/plugin.json
│   ├── skills/humanizer/SKILL.md
│   ├── README.md, LICENSE
├── board/
│   ├── .claude-plugin/plugin.json
│   ├── commands/{build,audit,invoke,meeting,pipeline}.md
│   ├── skills/board/SKILL.md
│   ├── README.md, LICENSE
├── no-nb/
│   ├── .claude-plugin/plugin.json
│   ├── skills/no-nb/SKILL.md
│   ├── README.md, LICENSE
├── forge/
│   ├── .claude-plugin/plugin.json
│   ├── commands/{contract,auto,build,evaluate,parallel,pulse,status}.md
│   ├── skills/forge/SKILL.md
│   ├── README.md, LICENSE
├── assets/floka-logo.{svg,png}
├── README.md, LICENSE, .gitignore
```

## Adding a plugin

1. Create a sibling directory at the repo root (e.g. `./my-plugin/`).
2. Add `./my-plugin/.claude-plugin/plugin.json` with `name`, `version`, `description`, `author`, `license`.
3. Drop the actual artifacts at the plugin root: `skills/`, `commands/`, `agents/`, `hooks/`.
4. Append an entry to `.claude-plugin/marketplace.json` with `name`, `source: "./my-plugin"`, `description`, `version`, optional `tags`.
5. Add a `README.md` and `LICENSE` inside the plugin directory.

## Credits

- `humanizer` adapted from [blader/humanizer](https://github.com/blader/humanizer) (MIT), which distills [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) maintained by WikiProject AI Cleanup. Norwegian section synthesized from [Språkrådet's 2024 LLM language test](https://sprakradet.no/aktuelt/ki-sprakets-fallgruver/) and standard Norwegian style references.
- `board` original work, MIT.
- `no-nb` original work, MIT.
- `forge` original work, MIT. Skeptical-evaluator pattern inspired by Anthropic's harness-design research on agent self-evaluation.
- Logo and brand colors: [Floka AS](https://floka.no).

## License

Each plugin ships its own LICENSE. The marketplace metadata itself is MIT — see [LICENSE](./LICENSE).

---

<p align="center">
  Built by <a href="https://floka.no">Floka AS</a> in Gjerstad, Norway · <a href="https://github.com/Floka-as">github.com/Floka-as</a>
</p>
