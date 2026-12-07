# Context compaction (C1–C5)

Compaction is the one component whose failures change the model's *behavior*, so they are always
misread as "the model got worse". Check the compaction record before blaming the model.

---

## C1 — Compaction drops anchors

**Symptom.** A long task drifts halfway through: the agent re-asks questions that were settled, or
breaks a constraint agreed earlier ("don't touch that file" — it touched it).

**Root cause.** A summary written by a model loses whatever existed only in the conversation:
constraints, decisions, and deliverables that live in no file on disk.

**What the experiments showed.** Removing the *narrative* from the summary degraded task quality.
Removing the *entity index* barely mattered. What is lost is not text — it is anchors.

**Fix.** Split the summary slot into segments with different trust levels:

| Segment | Who writes it | Invariant |
| --- | --- | --- |
| Entity index | Code, extracted deterministically from the source | Never sent through the model; lossless |
| Narrative | Model, may re-converge each time | Free to change |
| Constraints | Discovered at checkpoints, merged by code | Union, add-only, capped; never deleted |

If a compaction output shrinks the constraints segment, splice the old lines back in. Pair the slot
with a recall tool that fetches archived originals; for file hits, check the file on disk and flag it
when it has changed.

**Confirm.** Diff the constraints segment before and after a compaction. A constraint present in the
conversation and absent from the slot is the finding.

**Guard test (reverse validation).** Remove one segment at a time and run a long task:
index removed → 3 of 3 passed (the recall tool does not depend on it); narrative removed → 1 of 3
passed, with rounds and tokens inflated at least three times; both removed → 0 of 3.

**Designing a test for this.** A task that can be re-derived from files on disk is immune to a
damaged summary. To make the test bite, add a *dialogue-only deliverable*: a fact that exists only in
the prompt, is written to no file, and is required at the end. Use a small context window to force
real compaction, but not one below the incompressible floor (system prompt plus tool schemas, about
11K tokens in the source project) or the test cannot run.

**Evidence.** 2026-08-24 (recall and the two-segment slot); 2026-11-19 (constraints segment).

---

## C2 — Non-atomic summary commit

**Symptom.** After one failed compaction the session "forgets everything", and the requests that
follow miss the prompt cache from the summary onward.

**Root cause.** The merged index was written into the slot *before* the model call that synthesizes
the narrative. When that call failed, the slot already held a half-made summary, and the catch block
persisted it to disk. A second defect in the same block: `rolling = x || ""` wipes an existing
summary when `x` is undefined.

**Confirm.** Make synthesis throw. The slot content differs from its value before the attempt.

**Fix.** Compute everything in local variables and assign to the slot once, only after every step
succeeded. On failure the slot stays byte-identical and the retry sees the full text. Where an empty
string is a valid value, use `??` instead of `||`.

**Guard test.** Synthesis throws → slot byte-identical, previous rolling summary kept, failure
counter incremented, message array not rebuilt.

**Evidence.** 2026-11-23.

---

## C3 — Fallback that does nothing

**Symptom.** Context-overflow errors repeat, although the code has a "compact and retry" fallback.

**Root cause.** The fallback calls the same window check as the normal path, with a condition built
from local estimates. For a model whose real window is smaller than the estimate assumes, the check
says "it fits" and compacts nothing. The retry sends the same body and gets the same 400.

**Confirm.** Look for the compaction event in the trace after the first 400. Its absence means the
fallback ran as a no-op.

**Fix.** Give the fallback path an explicit `force` flag that means "compact, unconditionally".
Do not feed the fallback corrected estimates: measured, that still resulted in a no-op.

**Guard test.** A fixture with two states: before the fix, not even a context-check event is emitted;
after it, a compaction event and a real summary request appear and the history shrinks.

**Evidence.** 2026-11-23.

---

## C4 — Compaction bookkeeping

- **Post-compaction hooks on every path.** Three code paths skipped the hook. Wrap with `try/finally`.
- **Aggregate degraded errors.** Eight steps each swallowing their own error produced one silent,
  non-functional combination. Collect failures into one list and report them.
- **Judge self-convergence on the narrative only.** Judging the whole slot means that once the
  entity index is full, every round pays an auxiliary model call for nothing.
- **Preserve code shape.** A micro-compaction pass that stripped indentation and comments from code
  broke the model's ability to work with it. Keep both, and add a fidelity test.
- **Never compact the current turn.** The user's latest message must reach the model verbatim. In
  one small agent, compaction ran at the top of the round and replaced the history with a summary
  plus the *first* user message, so a second request was folded away before the model ever saw it.
  Keep the most recent turns as they are.

**Evidence.** 2026-11-03; 2026-09-11.

---

## C5 — Reasoning content

If the provider returns reasoning tokens on assistant messages and you resend history, that content
can become a large share of every request (29% of the active-window prompt in the source project).
Strip it from historical assistant messages at the egress, on a shallow copy, leaving the stored
transcript intact.

Provider validation can have tiers: when the last non-system message is an assistant message (a
draft continuation), a missing reasoning field may be rejected. If a guard injects a nudge right
after a draft, emit it as a **user** message so the request does not end in the strict tier.

**Confirm.** Measure the share of reasoning tokens in the request body from the response usage, not
from a local estimate.
