---
name: tribunal
description: Adjudicate a four-stage two-model run — Claude and GPT answer independently, both reconcile, and the two reconciliations get compared. Fires on "/tribunal", "reconcile these", "here's what GPT said", "here are both reconciliations", "second opinion", "sanity check this decision" — and proactively before any expensive-to-reverse call: schema and architecture decisions, underwriting or financial logic, anything about to go through shipgate, or a bug that has survived a full debugging pass. Do NOT fire for syntax, formatting, anything a test settles, or a decision already made.
---

# Tribunal

Terry's flow:

1. **Claude answers** in its own session, without seeing GPT.
2. **GPT answers** the same question, without seeing Claude.
3. **Both reconcile** — a fresh Claude session and GPT each compare the two answers.
4. **The two reconciliations get compared.** ← this skill's main job

Stages 1–3 are already right and this skill does not redesign them. The value it adds is
stage 4, plus a reading rule that stops stage 4 from going wrong in the specific way it
tends to.

## Footing is a choice, not a defect

**Withholding the repo from GPT is deliberate.** A model that reads the code inherits the
code's framing and starts optimizing inside it. A model that hears only the problem can
ask whether the thing should be shaped that way at all — which is the question that
catches architectural mistakes, and the reason to run a second model in the first place.
Grounding is not free; it costs the outside view.

It is also not universally right. Route by what is being asked:

| Question | Footing | Why |
|---|---|---|
| Architecture, schema shape, "should we even do it this way" | **Un-faded** (ChatGPT app, no repo) | Framing independence is the whole product. Repo access buys agreement with the status quo. |
| Strategy, positioning, investor-facing framing | **Un-faded** | Same. Also closer to how the reader will encounter it. |
| "Is there a bug in this function", diff review, "does this actually do X" | **Grounded** (`bin/gpt`, reads the tree) | Un-faded here produces confident speculation about a file it never read. |
| Anything where the answer is a specific line of code | **Grounded** | Same. |

Record which footing was used. Stage 4 cannot be read correctly without it.

## The reading rule for stage 4

Footing inverts what a disagreement means:

- Un-faded GPT disagreeing about **architecture or approach** → **signal.** It is not
  captured by the existing implementation. Take it seriously in proportion to how
  expensive the decision is to reverse.
- Un-faded GPT disagreeing about **a specific code fact** → **speculation.** It is
  guessing. Do not weigh it until it has been re-run with the file.

The test for which one you have is one command:

```bash
bin/gpt -f path/to/file.ts "You previously argued <X> without seeing this file. Does that still hold? Quote the lines that decide it."
```

If it folds once grounded, it was speculation and the disagreement dissolves. **If it
holds after reading the code, you have a real finding** — an outside-view objection that
survived contact with the implementation. That is the most valuable output this whole
process can produce, and it is the one thing neither un-faded nor grounded review finds
on its own.

## Stage 4: comparing the two reconciliations

The two reconcilers carry opposite biases. Read the comparison accordingly:

**They agree on the verdict.** Two judges with different thumbs on the scale landing in
the same place. Accept it and move — but check first that the agreement rests on evidence
rather than on both restating the same conventional wisdom. Evidence-free agreement is an
**echo**, and it raises confidence far less than it feels like it should.

**They split.** This is the highest-signal event in the run: the disagreement survived two
independent adjudications, so it is not an artifact of one judge's bias. Do not average
them. Work it:

1. **Locate the split** — is it the same underlying delta both times, or did each
   reconciler seize on a different one? Different deltas usually means the question was
   underspecified.
2. **Classify it** — factual (one is provably wrong), judgment (both defensible, different
   priorities), or scope (they answered different questions).
3. **Resolve factual splits by checking.** This is why this stage has repo access. Run the
   code, read the file, re-ask grounded. Never resolve a factual split by which
   reconciliation reads better.
4. **Resolve judgment splits by picking**, out loud, with the single reason that decides
   it. State what would change the pick.
5. **If it cannot be resolved here, it stays open.** Lower the confidence and name the
   check that would settle it. A synthesized middle position that papers over a live split
   is the worst possible output.

**Watch the fluency thumb.** GPT writes more confidently than a Claude session hedging
against files it could actually read. When you side with a reconciliation, ask whether
there was evidence or whether it was simply better written. Confidence is not evidence;
specificity is not evidence; a cited file is.

## Report

```
VERDICT: <the call, one line>

Footing:      <what each side could see, and whether that was the right call for this question>
Reconcilers:  <agree | split>
  If split:   <the delta, its class, how it resolved, what settled it>
Checked:      <factual claims verified, the command run, what it showed>
Held up:      <un-faded objections that survived being re-run WITH the file — the payload>
Dissolved:    <un-faded objections that folded once grounded>
Only GPT saw: <...>
Only Claude saw: <...>
Echoes:       <agreements with no evidence behind either side>
Open:         <what stays unresolved, and the check that would settle it>
Confidence:   <higher / unchanged / lower than before, and why>
```

## Rules that hold regardless

- **Unique finds are the payload.** What exactly one model saw beats the overlap. The
  overlap is largely the two of them agreeing with the internet.
- **Confidence is allowed to go down.** A run that ends less certain but with a named open
  question did its job.
- **Null results are complete.** "Both reconciliations agreed, nothing new, confidence
  unchanged" is a real outcome. Manufacturing a delta to justify the tokens is the failure
  this process exists to prevent.
- **No vendor loyalty in either direction.** Judge on evidence.

## Which GPT surface for stage 2

- **ChatGPT app (Sol, Ultra / Deep Research)** — the un-faded lane, and anything needing
  the live web or long deliberation. Default for architecture and strategy. Pair with
  `contracts/deep-research-preamble.md` to get structured output back.
- **`bin/gpt` (Codex)** — the grounded lane: bugs, diffs, "does this code do X." Also the
  instrument for the fold-or-hold test above. Codex has no Deep Research; it is not a
  substitute for the app.
