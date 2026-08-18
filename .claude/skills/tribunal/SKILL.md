---
name: tribunal
description: Run a decision past a second model (GPT-5.6 Sol via Codex) and reconcile the two answers into one verdict. Fires on "/tribunal", "second opinion", "check this against GPT", "what does GPT think", "am I sure about this", "sanity check this decision" — and proactively before any expensive-to-reverse call: schema and architecture decisions, underwriting or financial logic, anything about to go through shipgate, or a bug that has survived a full debugging pass. Do NOT fire for syntax, formatting, anything a test settles, or a decision already made.
---

# Tribunal — two models, one verdict

Terry's manual loop is: ask Claude, ask GPT, paste GPT's answer back into Claude,
ask Claude to reconcile. This skill runs it properly, and fixes the defect in the
manual version.

**The defect: anchoring.** When GPT's answer is pasted into Claude, Claude reads it
before forming a position. From that point Claude is editing GPT's answer, not
producing an independent one — and two answers where one derived from the other are
one answer wearing a disguise. The reconciliation looks rigorous and isn't.

So the order below is not a suggestion. It is the entire point.

## Procedure

### 1. Commit to your own answer first — before firing GPT

Write your full position: the recommendation, the reasoning, the confidence, and what
would change your mind. Write it to `/tmp/claude-position.md` so it cannot be quietly
revised after seeing GPT's. Do not skim ahead.

If the question needs research or code reading, do that now. Independent means
independently informed, not uninformed.

### 2. Fire GPT on the same question

```bash
bin/gpt -e xhigh -s contracts/findings.schema.json "<the question, stated neutrally>"
```

Rules for the prompt you send:

- **State the question, not your answer.** Leaking your conclusion buys you an echo,
  and an echo is worth nothing.
- **Give it the same context you had** — the files, the constraints, the diff. A second
  opinion formed on less information is not a second opinion.
- For code review: `git diff | bin/gpt -s contracts/findings.schema.json "Review for correctness bugs. Empty findings is a valid answer."`
- For a design or architecture fork: drop `-s` and let it write prose.

Run it in the background if it will take a while; xhigh effort on a real question is
slow.

### 3. Reconcile

Read `/tmp/claude-position.md` and GPT's reply side by side. Sort every delta into one
of three bins — this classification does the work:

| Bin | Test | How it resolves |
|---|---|---|
| **Factual** | One of us is provably wrong | Go check. Run the code, read the file, fetch the doc. Never resolve by preferring a source. |
| **Judgment** | Both defensible, different priorities | Pick one, out loud, with the reason. Never average them. |
| **Scope** | We answered different questions | Usually the more useful answer is to the question neither of us was asked. Say what it is. |

Then look for what only one model found. **The unique finds are the highest-value
output of the run** — the overlap is mostly confirmation bias with extra steps.

### 4. Report

```
VERDICT: <the call, one line>

Agreed: <the overlap, compressed to one line — do not pad this>
Split:  <each judgment delta, with the pick and the reason>
Checked: <each factual delta, and what the check showed>
Only GPT saw: <...>
Only I saw:   <...>
Confidence:   <higher / unchanged / lower than before the second opinion, and why>
```

## Rules that hold regardless

- **Convergence is not correctness.** Two models trained on overlapping data are
  routinely confidently wrong together. If the agreement looks like an echo — both
  citing the same conventional wisdom, neither citing evidence — say so, and treat the
  question as still open.
- **Do not defer, do not defend.** GPT being a different vendor makes it neither more
  authoritative nor less. Judge on evidence.
- **Do not fold under a confident tone.** GPT writes fluently and with certainty. Fluency
  is not evidence. If it makes a claim with no source and you have a file that
  contradicts it, the file wins.
- **Report a null result honestly.** "GPT found nothing I hadn't; confidence unchanged"
  is a complete and useful outcome. Inventing a delta to justify the run is the failure
  mode this skill exists to avoid.
- **Confidence can go down.** If the two runs disagree and neither resolves, the correct
  output is lower confidence and a named open question — not a synthesized answer that
  papers over the split.

## When a third lens earns its slot

Only when the question is genuinely time-sensitive or sentiment-bound — what is
happening in a market right now, how something landed publicly. That is Grok's one real
edge (live X data) and it is irrelevant to most engineering questions. For everything
else a third model adds cost and a tie-break you should be making on evidence anyway.
