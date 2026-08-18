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

The flow, in four stages:

1. **Claude answers** in its own session, without seeing GPT.
2. **GPT answers** the same question, without seeing Claude.
3. **Both reconcile** — a fresh Claude session and GPT each compare the two answers.
4. **The two reconciliations get compared.**

Stages 1–3 work. Stage 4 is where the leverage is, and it's the stage that usually
doesn't get run.

**Withholding the repo from GPT is deliberate.** A model that reads the code inherits the
code's framing and optimizes inside it. A model that hears only the problem can ask
whether the thing should be shaped that way at all — which is the question that catches
architectural mistakes, and the reason to run a second model at all. Grounding is not
free; it costs the outside view.

Route by question type:

| Question | Footing | Why |
|---|---|---|
| Architecture, schema, "should we even do it this way" | **Un-faded** — ChatGPT app, no repo | Framing independence is the product. Repo access buys agreement with the status quo. |
| Strategy, positioning, investor-facing framing | **Un-faded** | Same, and closer to how the reader meets it. |
| Bugs, diff review, "does this code do X" | **Grounded** — `bin/gpt`, reads the tree | Un-faded here is confident speculation about a file it never read. |

Footing inverts how a disagreement reads. Un-faded GPT disagreeing about **architecture**
is signal — it isn't captured by the implementation. Un-faded GPT disagreeing about a
**code fact** is speculation. The test is one command:

```bash
bin/gpt -f src/underwrite.ts "You previously argued X without seeing this file. Does it still hold? Quote the lines that decide it."
```

Folds once grounded → it was speculation, disagreement dissolves. **Holds after reading
the code → real finding.** An outside-view objection that survived contact with the
implementation is the most valuable thing this process produces, and neither lane finds
it alone.

**Stage 4 exploits the fact that the two reconcilers have opposite biases.** Agreement is
real evidence — two judges with different thumbs on the scale landing in the same place.
A split is the highest-signal event in the run: the disagreement survived two independent
adjudications, so it isn't one judge's artifact. That's the moment to stop reading and
start checking, which is why stage 4 is the one stage that needs repo and tool access.

`/tribunal` runs stage 4: locate the split, classify it factual / judgment / scope,
resolve factual splits by running the code rather than by which reconciliation reads
better, and flag evidence-free agreement as echo rather than confirmation.

```bash
bin/gpt -e xhigh "Is this schema going to bite me at 10M rows?"
git diff | bin/gpt -s contracts/findings.schema.json "Review for correctness bugs only."
```

### Which GPT surface

Not interchangeable — Codex has no Deep Research, and the app can't read the tree.

- **ChatGPT app (Sol, Ultra / Deep Research)** — the un-faded lane, plus anything needing
  the live web. Default for architecture and strategy. Pair with the handoff preamble.
- **`bin/gpt` (Codex)** — the grounded lane, and the instrument for the fold-or-hold test.

## Deliberate omissions

Skipped because they cost attention and return little here — not because they don't work:

- **Codex as a writer.** It is capable of it. Two agents committing to one tree is a merge
  problem you did not have before, and Claude is the primary. Read-only is the whole point.
- **Sora, Operator, Pulse, Atlas.** Nothing in multifamily, investor materials, or the
  Basis/Covenant surfaces is bottlenecked on video or browser automation.
- **Grok.** Its one real edge is live X data. That is a genuine edge, and it is orthogonal
  to this work. See `AGENTS.md` for the narrow case where a third lens earns its slot.
