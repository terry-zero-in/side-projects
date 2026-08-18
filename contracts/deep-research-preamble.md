# Deep-research preamble

Paste this above your question in ChatGPT (Sol, Ultra / Max reasoning, Deep Research).
It converts a good prose report into a machine-consumable handoff that Claude Code can
execute from without a human re-reading and re-typing it.

Save the reply as `research/<slug>.json`, then in Claude Code:

```
Execute contracts/research-handoff.schema.json handoff at research/<slug>.json.
Verify every finding marked "likely" or "uncertain" before you build on it.
```

---

## The preamble

> Return your answer as a single JSON object conforming to the schema below. No prose
> outside the JSON, no markdown fence commentary. If a required field would be empty,
> emit an empty array rather than omitting it.
>
> This output is consumed by an autonomous coding agent, not read by a human first.
> Optimize accordingly:
>
> - **Every claim gets a confidence and a source.** Mark a claim `verified` only if you
>   have a primary source — vendor documentation, source code, a filing. Your own
>   reasoning is `inference`, and it is fine to say so; it is not fine to dress it as
>   fact.
> - **The plan must be executable.** Each task needs an acceptance condition that can be
>   checked — a command exiting 0, a test passing, a rendered output. "Improve X" is not
>   a task.
> - **Record what you rejected.** You will explore approaches and discard them. Those
>   discards are the most expensive thing you produce and they normally evaporate. Put
>   them in `rejected` with the reason, so the executing agent does not re-propose a dead
>   end I already paid to rule out.
> - **Be honest in `open_questions`.** A confident handoff with hidden gaps is worse than
>   one that admits what it could not settle. If the research did not answer the actual
>   question, say so in `meta.question`.
> - **Recommend, do not survey.** `verdict` is a recommendation under 600 characters. A
>   list of considerations is a failure of the assignment.
>
> Schema:
>
> ```json
> <paste contracts/research-handoff.schema.json here>
> ```

---

## Why the JSON and not the prose

The prose reports are good — that is not the issue. The issue is that a prose report
gets re-read, re-summarized, and partially re-typed by a human before it reaches the
agent that acts on it, and each of those steps drops information. In particular it
drops the two things that are hardest to reconstruct:

1. **Which claims were actually sourced** versus asserted fluently. Prose flattens
   confidence — a cited fact and a confident guess read identically.
2. **What was considered and rejected.** This never survives summarization, so the
   coding agent cheerfully proposes the option research already killed.

The schema forces both to survive the handoff.
