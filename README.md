# Multi-platform AI workflow

Claude is primary. GPT is additive. This repo makes that relationship mechanical instead
of manual — GPT becomes a tool Claude Code can call, and deep-research output becomes a
contract Claude Code can execute.

## Setup

```bash
npm i -g @openai/codex
codex login            # choose "Sign in with ChatGPT" — bills your Pro plan, not the API
bin/ai-doctor          # verifies flags, auth mode, and contracts on your machine
```

`codex login` matters. Signing in with ChatGPT draws on the $200/mo Pro allowance you are
already paying for. Supplying an `OPENAI_API_KEY` instead silently switches you to metered
per-token billing for the same work — `ai-doctor` flags it if you are on the wrong one.

## What's here

| Path | What it does |
|---|---|
| `bin/gpt` | One-shot GPT-5.6 Sol second opinion from inside Claude Code. Read-only — GPT never touches the tree. |
| `bin/ai-doctor` | Verifies the setup against the installed `codex` binary rather than the docs. |
| `.claude/skills/tribunal/` | Runs the two-model reconcile properly, without the anchoring bug. |
| `contracts/research-handoff.schema.json` | The shape deep research must emit so Claude Code can execute from it. |
| `contracts/deep-research-preamble.md` | Paste-above-your-question preamble that produces that shape. |
| `contracts/findings.schema.json` | Structured output for second-opinion code review. |
| `AGENTS.md` | Cross-agent operating contract. `CLAUDE.md` is a symlink to it — one source of truth. |

## The two workflows, mechanized

### Deep research → Claude Code

Today: run deep research, read the report, re-type the useful parts into Claude Code.
That handoff drops the two things hardest to reconstruct — **which claims were actually
sourced** (prose renders a citation and a confident guess identically) and **what was
considered and rejected** (never survives summarization, so Claude re-proposes the dead
end you already paid to rule out).

With the contract: paste `contracts/deep-research-preamble.md` above your question, save
the JSON reply to `research/<slug>.json`, then:

```
Execute the handoff at research/<slug>.json.
Verify every finding marked "likely" or "uncertain" before building on it.
```

### Two models, reconciled

The flow: Claude answers in its own session, GPT answers independently, and a **fresh
session reconciles the two**. That structure is right — independence is real, and a
reconciler that authored neither answer has no stake in defending one. A model grading
its own answer against a rival's is the worse judge.

The defect is not ordering, it's **what the reconciler can do once it has both answers.**
A fresh session holds two documents and nothing else — no repo, no files, no run history.
So when the answers contradict each other on a *fact*, it has only the writing to go on,
and it picks the more convincing prose.

That bias has a direction. GPT writes more fluently and asserts more confidently than a
session that was hedging against files it could actually read — so a context-free
reconciler systematically rules for GPT on exactly the questions where Claude was
grounded and GPT was inferring.

**So the reconciling session is the one that needs tools and repo access.** It is not a
reader comparing two essays; it is an investigator holding two witness statements, and
factual splits get resolved by running the code, not by judging the argument.

`/tribunal` runs that: establish what each side could see, sort every delta into
factual / judgment / scope, resolve the factual bin by *checking*, then run an explicit
pass against fluency bias before the verdict.

```bash
bin/gpt -e xhigh "Is this schema going to bite me at 10M rows?"
git diff | bin/gpt -s contracts/findings.schema.json "Review for correctness bugs only."
bin/gpt -f src/underwrite.ts "Find the arithmetic error. There is one."
```

### Which GPT surface for which question

Not interchangeable — picking wrong wastes the run.

| Surface | Use for | Why |
|---|---|---|
| **ChatGPT app** (Sol, Ultra / Deep Research) | Open questions, vendor and market research, anything needing the live web | Codex has no Deep Research. Pair with `contracts/deep-research-preamble.md`. |
| **`bin/gpt`** (Codex) | Architecture, schema, a diff, a bug — anything grounded in this repo | Runs read-only *inside the tree*, so GPT argues from the same files Claude had. Closes the footing gap. |

Both feed the same reconciler.

## Deliberate omissions

Skipped because they cost attention and return little here — not because they don't work:

- **Codex as a writer.** It is capable of it. Two agents committing to one tree is a merge
  problem you did not have before, and Claude is the primary. Read-only is the whole point.
- **Sora, Operator, Pulse, Atlas.** Nothing in multifamily, investor materials, or the
  Basis/Covenant surfaces is bottlenecked on video or browser automation.
- **Grok.** Its one real edge is live X data. That is a genuine edge, and it is orthogonal
  to this work. See `AGENTS.md` for the narrow case where a third lens earns its slot.
