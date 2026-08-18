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

Today: ask Claude, ask GPT, paste GPT's answer into Claude, ask Claude to reconcile.
**That has an anchoring bug.** Claude reads GPT's answer before forming its own, so it is
editing GPT's position rather than producing an independent one. Two answers where one
derived from the other are one answer wearing a disguise — and the reconciliation looks
rigorous while being worth roughly nothing.

`/tribunal` enforces the order: Claude commits its position to disk *first*, then fires
GPT, then reconciles. Same two models, actually independent.

```bash
bin/gpt -e xhigh "Is this schema going to bite me at 10M rows?"
git diff | bin/gpt -s contracts/findings.schema.json "Review for correctness bugs only."
bin/gpt -f src/underwrite.ts "Find the arithmetic error. There is one."
```

## Deliberate omissions

Skipped because they cost attention and return little here — not because they don't work:

- **Codex as a writer.** It is capable of it. Two agents committing to one tree is a merge
  problem you did not have before, and Claude is the primary. Read-only is the whole point.
- **Sora, Operator, Pulse, Atlas.** Nothing in multifamily, investor materials, or the
  Basis/Covenant surfaces is bottlenecked on video or browser automation.
- **Grok.** Its one real edge is live X data. That is a genuine edge, and it is orthogonal
  to this work. See `AGENTS.md` for the narrow case where a third lens earns its slot.
