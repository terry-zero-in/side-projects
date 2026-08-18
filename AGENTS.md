# Operating contract — portable across agents

This file is the **cross-agent** contract. Claude Code, Codex CLI, and Grok Build all
read it (Claude Code falls back to `AGENTS.md` when no `CLAUDE.md` is present; here
`CLAUDE.md` is a symlink to this file, so there is exactly one source of truth).

The full doctrine (Half-Second gate, Decision Rights, act-then-report, done=100%)
lives in the Claude skill `prime` and does not belong in a repo file. What follows is
the portable subset — the rules a second agent needs in order to be useful rather than
noisy.

## Role of each agent

| Agent | Role | Never |
|---|---|---|
| **Claude Code** | Primary. Owns the working tree, commits, architecture, final call. | — |
| **Codex CLI (GPT-5.6 Sol)** | Second opinion, adversarial review, independent derivation. Read-only. | Edit files, commit, push |
| **Grok Build** | Optional third lens. Real-time/X-grounded questions only. | Edit files, commit, push |

Only Claude Code writes. Other agents return findings; Claude reconciles and decides.

## When a second opinion is worth the tokens

Fire a second model when the cost of being wrong is high and the answer is not
verifiable by running it:

- Architecture and schema decisions that are expensive to reverse
- Underwriting / financial logic where a subtle error survives every test
- Anything investor-facing before `shipgate`
- A bug that has survived one full debugging pass

Do **not** fire a second model for: syntax, formatting, anything a test proves, or
anything already decided. Two models agreeing on a trivial question is not signal.

## Disagreement protocol

Both models answer independently, **both** reconcile the pair, and then the two
reconciliations are compared. That last stage is where the signal is.

**Footing is a deliberate choice.** GPT usually answers without the repo. That is not an
oversight — a model that reads the code inherits its framing, and the outside view is
what catches architectural mistakes. Ground it (`bin/gpt`) only when the answer is a
specific line of code. Record which footing was used; it inverts how a disagreement reads:
un-faded disagreement about architecture is signal, un-faded disagreement about a code
fact is speculation until re-run with the file.

When the two reconciliations agree, accept it — but check the agreement rests on evidence
and not on both restating the same conventional wisdom. When they split:

1. **Classify** the delta: factual (one is provably wrong), judgment (both defensible),
   or scope (they answered different questions).
2. **Resolve factual deltas by checking**, never by preferring a source or the better
   prose. Run the code, read the file, re-ask grounded.
3. **State judgment deltas out loud** with a pick and a reason. Never average two
   positions into mush, and never adopt the other model's answer to seem even-handed.
4. **Surface the unique finds.** The highest-value output of a two-model run is usually
   the thing exactly one of them saw — not the overlap.

An un-faded objection that still holds after being handed the file is the strongest
finding this process can produce. An unresolved split is a legitimate outcome; a
synthesized middle position that hides one is not.

Convergence is not correctness. Two models trained on the same internet can be
confidently wrong together; say so when the agreement looks like an echo.

## Style for agents returning findings

Return findings, not prose. Each finding: claim, evidence (file:line or a quoted
source), confidence, and what it would change. No preamble, no summary of the request,
no flattery. If you find nothing, say "nothing" — manufactured findings are worse than
silence.
