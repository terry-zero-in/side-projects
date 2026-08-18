---
name: tribunal
description: Reconcile an independently-produced Claude answer and GPT answer into one verdict, resolving factual splits by checking rather than by comparing prose. Fires on "/tribunal", "reconcile these", "here's what GPT said", "second opinion", "check this against GPT", "sanity check this decision" — and proactively before any expensive-to-reverse call: schema and architecture decisions, underwriting or financial logic, anything about to go through shipgate, or a bug that has survived a full debugging pass. Do NOT fire for syntax, formatting, anything a test settles, or a decision already made.
---

# Tribunal — two independent answers, one verdict

Terry's flow, which this skill serves:

1. Claude answers the question in its own session, without seeing GPT.
2. GPT answers the same question, without seeing Claude.
3. A **fresh** session reconciles the two.

That structure is correct and this skill does not change it. Independence is real, and
using a third session that authored neither answer means the reconciler has no stake in
defending its own work. A model grading its own answer against a rival's is a worse
judge than one that wrote neither.

The failure mode is not ordering. It is **what the reconciler can do once it has both
answers.**

## The defect this skill exists to fix

A fresh session starts with no repo, no files, no run history — only two documents. So
when the two answers contradict each other on a matter of fact, it has nothing to
resolve the contradiction with except the writing itself. It picks the more convincing
prose.

That failure has a direction. GPT writes more fluently and asserts more confidently than
a session that was hedging against files it could actually read. So a context-free
reconciler systematically rules for GPT on exactly the questions where the Claude answer
was grounded and the GPT answer was inferred.

**Therefore: the reconciling session is the one that must have tools and repo access.**
It is not a reader. It is an investigator holding two witness statements.

If you are reconciling and you do not have the repo, say so before you start and treat
every factual delta as unresolved rather than deciding it on tone.

## Procedure

### 1. Take both answers in, and check the footing

Before comparing anything, establish what each side could see. Ask, and record:

- Did the Claude session have the repo, run tests, read the actual files?
- Did GPT get the same files pasted in, or was it reasoning from a description?

Deltas explained purely by asymmetric access are not disagreements. Label them and set
them aside — they tell you to re-run the weaker-informed side with the missing context,
not that anyone was wrong.

### 2. Sort every delta into one of three bins

| Bin | Test | How it resolves |
|---|---|---|
| **Factual** | One of them is provably wrong | **Go check.** Run the code, read the file, fetch the doc. Never by which explanation reads better. |
| **Judgment** | Both defensible, different priorities | Pick one, out loud, with the single reason that decides it. Never average them. |
| **Scope** | They answered different questions | Often the useful answer is to the question neither was asked. Name it. |

The classification is most of the work. A factual delta resolved as a judgment call is
the failure this skill is built to prevent.

### 3. Resolve the factual bin by doing, not reading

For each factual delta, name the check *before* running it, then run it:

```bash
# examples of what "checking" means
rg -n 'symbol' src/ && sed -n '40,80p' src/file.ts   # read the actual code
npm test -- --run path/to/spec                        # run the thing
bin/gpt -f src/file.ts "Does X hold here? Quote the lines."   # re-ask WITH the file
```

If a claim cannot be checked from here, it stays unresolved. Write it down as unresolved.
Do not promote a guess to a finding because the run needs an answer.

### 4. Counter the fluency bias explicitly

Before writing the verdict, run this pass:

- For every point where you sided with GPT — **was there evidence, or was it just better
  written?** Confidence is not evidence. Specificity is not evidence. A cited file is.
- For every point where you sided with Claude — same question, no discount for it being
  the same vendor.
- Where both agree with no evidence on either side, mark it **echo, not confirmation.**
  Two models trained on overlapping data are routinely confidently wrong together, and
  agreement between them raises confidence far less than it feels like it should.

### 5. Report

```
VERDICT: <the call, one line>

Footing:    <what each side could see; any delta that is just access asymmetry>
Checked:    <each factual delta, the check run, and what it showed>
Split:      <each judgment delta, the pick, and the one reason>
Unresolved: <factual deltas that could not be checked from here, and what would settle them>
Only GPT saw:  <...>
Only Claude saw: <...>
Echoes:     <agreements with no evidence behind either side>
Confidence: <higher / unchanged / lower than before, and why>
```

## Rules that hold regardless

- **Unique finds are the payload.** What exactly one model saw is worth more than the
  overlap. The overlap is mostly the two of them agreeing with the internet.
- **Confidence is allowed to go down.** If the two split and the check is inconclusive,
  the honest output is lower confidence and a named open question — not a synthesized
  middle position that papers over the split.
- **Null results are complete answers.** "GPT found nothing Claude hadn't, confidence
  unchanged" is a real and useful outcome. Manufacturing a delta to justify the run is
  the failure this whole exercise is meant to avoid.
- **No vendor loyalty in either direction.** Judge on evidence.

## Which GPT surface to use for step 2

They are not interchangeable, and picking wrong wastes the run:

- **ChatGPT app (Sol, Ultra / Deep Research)** — open questions, market and vendor
  research, anything needing the live web or long deliberation. Use
  `contracts/deep-research-preamble.md` so the output comes back structured.
- **`bin/gpt` (Codex)** — anything grounded in this repo: architecture, schema, a diff, a
  bug. It runs read-only *inside the working tree*, so GPT argues from the same files
  Claude had. That is how you close the footing gap from step 1.

Use both when the question has a research half and a code half. They feed the same
reconciler.
