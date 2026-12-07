---
name: agent-silent-failure-triage
description: Diagnoses an agent you built when it misbehaves without throwing errors. Symptom-indexed catalog of silent runtime failures in agent loops, harnesses and tool-calling runtimes, each with a probe, a fix and a guard test. Use when your own agent hangs with a tool stuck on running, drops a user message sent mid-run, claims a command succeeded when it failed, gets plausible but wrong data from a tool, prompts for approval on every call, forgets constraints in a long session, fails on resume with a misleading provider error, or costs more than the trace shows. For developers debugging agent code, not for an agent debugging itself mid-run.
license: MIT
metadata:
  author: DeepSeeker-Code
  version: "1.0"
---

# Agent silent failure triage

An agent that fails loudly is easy to fix. The expensive failures look healthy: the model keeps
streaming, tools keep returning data, the agent politely says "done" — and something underneath
is already wrong. In six months of building one coding agent (359 commits, 129 of them bug fixes)
none of the worst bugs were "the model isn't smart enough". The model did exactly what the plumbing
told it to.

This skill triages the plumbing of **an agent you are building**: the loop, the event stream, tool
results, compaction, approval wiring and cost accounting.

## Step 0: decide which layer is broken

| Evidence points to… | When… | Action |
| --- | --- | --- |
| **Plumbing** (this skill) | A signal, flag, result or record is missing, stuck or wrong, and the model acted correctly on what it was given | Continue |
| **Model behavior** | The plumbing is correct and the model still loops, quits early, re-reads files or misuses a tool | Out of scope: fix prompts, tool descriptions or the model |

Cheap discriminator: replay the failing run with a scripted model, or read the raw trace. If what
the model *received* was wrong (no exit code, a fake directory, a missing message), it is plumbing.

## Step 1: collect evidence before reading code

1. **Reproduce without an API.** Drive the loop with a scripted model that returns fixed tool calls.
   A bug you can reproduce deterministically takes minutes; one you reproduce by chatting takes days.
2. **Read the event log, not the chat UI.** The UI shows what the renderer decided; the log shows
   what was actually emitted. Pair every `start` with an `end` by call id, and check how the last
   run ended (`stopReason`). A missing end event or a missing `round.end` is the finding.
3. **Compare what the model was sent** with what the tool produced. Most "the model is dumb" reports
   end here.
4. Write down the symptom in the user's words, then find it in the index below.

If the log cannot answer these questions, read [verify-and-instrument.md](references/verify-and-instrument.md)
first and add the missing events.

## Step 2: find the symptom

| What the user sees | Most likely class | Read |
| --- | --- | --- |
| One tool card spins on "running" forever; the model is already idle | L1 start without end | [lifecycle](references/lifecycle-and-signals.md) |
| After one failure the agent accepts no more input; a restart fixes it | L2 stuck busy flag, L3 uncaught throw | [lifecycle](references/lifecycle-and-signals.md) |
| A message sent during a run vanished; the input box cleared | L4 input dropped while busy | [lifecycle](references/lifecycle-and-signals.md) |
| Fails or shows nothing only after resuming a session | L5 orphan tool call, T5 split surrogate pair | [lifecycle](references/lifecycle-and-signals.md), [tool results](references/tool-results.md) |
| A tool-call turn hangs for the whole idle timeout, then gives up | L6 retry gate too strict | [lifecycle](references/lifecycle-and-signals.md) |
| A run that fails during startup leaves no trace of itself | L7 setup outside the guarded block | [lifecycle](references/lifecycle-and-signals.md) |
| A tool ran, but the model sees `{}` or an empty object | L8 generator wrapper not delegating | [lifecycle](references/lifecycle-and-signals.md) |
| Process hangs for minutes after the work is done | L8 leaked timer or listener | [lifecycle](references/lifecycle-and-signals.md) |
| Two or three final answers in a row, no user message between | L9 keyword-based completion guard | [lifecycle](references/lifecycle-and-signals.md) |
| A command failed, the model says it succeeded | T1 missing exit-code sentinel | [tool results](references/tool-results.md) |
| A timeout or abort is reported as success, or the reverse | T2 success decided by sniffing text | [tool results](references/tool-results.md) |
| A tool returns rich, plausible output for the wrong target | T3 silent fallback in the tool | [tool results](references/tool-results.md) |
| The model follows your hint and produces a wrong form | T4 hint lacks a copyable example | [tool results](references/tool-results.md) |
| Edited code is corrupted around `$&` or `$1` | T5 replacement-string patterns | [tool results](references/tool-results.md) |
| A long task drifts: re-asks settled questions, breaks earlier constraints | C1 compaction drops anchors | [compaction](references/context-compaction.md) |
| After one failed compaction the session forgets everything | C2 non-atomic summary commit | [compaction](references/context-compaction.md) |
| Context-overflow errors repeat although a fallback exists | C3 fallback that does nothing | [compaction](references/context-compaction.md) |
| Approval prompts on every call, or "always allow" never takes effect | A1, A2 approval wiring | [approval](references/approval-wiring.md) |
| The bill is higher than the usage report, or the cache hit rate collapsed | K1 untracked auxiliary calls, K3 prefix churn | [cost](references/cost-and-cache.md) |

Several symptoms often share one cause, and one defect often produces several symptoms (L3 leaves
the flag of L2 stuck). Fix the cause, then re-check the symptoms that pointed to it.

## Step 3: confirm, fix, pin

For the class you picked, follow its entry in the reference file. Every entry has the same shape:

- **Confirm**: a probe that distinguishes this cause from the ones that look alike. Do not skip it.
  The same symptom ("no output") had seven different root causes in the source project.
- **Fix**: the smallest structural change. Prefer one mechanism over patching each branch.
- **Guard test**: must fail on the old code and pass on the new code. Include a fixture that proves
  the defect is real, so the test cannot pass vacuously. See [verify-and-instrument.md](references/verify-and-instrument.md).

## Review mode: no symptom yet

When the task is a pre-release review rather than a bug report, there is no symptom to look up.
Run this sweep instead. Each probe targets one family:

1. Pair every `start` with an `end` by id, for every tool, on the success, error and abort paths (L1).
2. Register a tool that throws, run once, then submit again (L2, L3).
3. Submit while a run is in progress; read the next model request (L4).
4. Save during a run, reload, and rebuild the request body (L5).
5. Run a command that exits non-zero with calm output; read what the model was given (T1).
6. Call every tool with a missing argument and with an unknown argument (T3).
7. Round-trip a transcript that has an emoji at each truncation boundary (T5).
8. Force a compaction; compare the usage report with the provider's call count (K1), and check that
   the latest user message survived it (C1).

Report each defect in the format below.

## Rules that hold across every class

1. **Every start has an end.** Anything that is set (an event, a flag, a lock, a listener, a timer)
   is cleared in a `finally`, on success, error and abort alike.
2. **No silent return on a path where the UI already acted.** If the interface cleared the input or
   showed a spinner, the callee must deliver, queue, or tell the user it did not.
3. **Facts given to the model must be machine-decidable.** Exit codes, structured status fields and
   explicit errors — never "the output looked fine". When in doubt, fail: an explicit failure lets
   the model recover; a plausible substitute makes it reason confidently about nothing.
4. **Judge the model by measurable signals.** Length, round count, tool-call count. Keyword lists
   for "did it finish?" are never complete and produce their own failure modes (L9).
5. **Never truncate blindly.** Text cut by code-unit count can split a character (T5). Use
   surrogate-safe helpers for anything that reaches the model.
6. **Instrument before you need it.** A missing result fingerprint in the trace is why some
   postmortems are impossible (see verify-and-instrument.md).
7. **Check for deliberate designs.** Some oddities are intentional for a single-user local tool.
   Look for comments or tests that say so before "fixing" them.

## Report format

```text
Symptom (user's words):
Root cause: <class id> — <one sentence>, at <file:line>
Evidence: <probe> → <what it showed>
Fix: <change>
Guard test: <test name> — fails on old code, passes on new
Also affected: <other symptoms traced to the same cause>
Not this: <similar classes ruled out, and the probe that ruled them out>
```

State which probes you actually ran. "Read the code and it looks like" is not a confirmation.

## References

- [lifecycle-and-signals.md](references/lifecycle-and-signals.md) — L1–L9: end events, busy flags,
  dropped input, resume, retries, setup, async-generator and timer plumbing, guard loops
- [tool-results.md](references/tool-results.md) — T1–T7: exit codes, structured status, silent
  fallbacks, copyable hints, text mutation, long outputs, capability detection
- [context-compaction.md](references/context-compaction.md) — C1–C5: anchors, atomic commits,
  no-op fallbacks, bookkeeping, reasoning content
- [approval-wiring.md](references/approval-wiring.md) — A1–A2: name mismatches and rule scope (for
  bypass hunting use the companion skill `agent-approval-audit`)
- [cost-and-cache.md](references/cost-and-cache.md) — K1–K3: auxiliary calls, billing units, prefix churn
- [verify-and-instrument.md](references/verify-and-instrument.md) — scripted-model repro, the trace
  events to log, guard tests worth their line, diagnosis discipline
