# Lifecycle and signals (L1–L9)

These failures share one shape: something is **set but not reliably cleared or emitted** — an event,
a flag, a lock, a listener. The user sees "no output" or "stuck". Seven root causes produced the
same symptom in the source project; the probe is what tells them apart.

| Quick discriminator | Cause |
| --- | --- |
| One specific tool stays "running" forever | L1 |
| Fine after a restart, dies for good after one failure mid-session | L2, L3 |
| Fails only after resuming a saved session | L5 |
| Hangs for the full timeout, then "continue" works | L6 |
| Several final answers in a row | L9 |

---

## L1 — Start without an end

**Symptom.** One tool card stays on "running…" forever. The model finished long ago.

**Why it looks normal.** Every other tool starts and ends properly. Only tools handled outside the
normal execution path are affected.

**Root cause.** A tool that bypasses the standard executor — control tools intercepted by name
(enter/exit plan mode, hand-off, stop) — emits `tool.start`, then jumps straight to the final
answer or an early `return`, skipping `tool.end`. The same applies to any early exit written between
the start and end of a block.

**Confirm.** Dump the event stream for one run and pair `start` with `end` by call id. An unpaired
`start` is the finding.

**Fix.** Emit the end event in a `finally`, or route control tools through the same executor as
every other tool so they cannot have a separate code path.

```ts
yield { type: "tool.start", id };
try {
  return await run();
} finally {
  yield { type: "tool.end", id };   // also on throw and on abort
}
```

**Guard test.** For every tool in the registry, drive the loop with a scripted model that calls
only that tool. Assert one `end` per `start` on the success path, the error path and the abort path.

**Evidence.** DeepSeeker-Code, 2026-08: plan-mode enter/exit were intercepted by name and never
emitted an end event. The UI looked frozen.

---

## L2 — Stuck busy flag

**Symptom.** After one failure the agent accepts no more input. A restart fixes it.

**Root cause.** The running/busy flag is cleared on the last line of the happy path. Any throw, or an
`await` that ignores the abort signal, leaves it set, and every later `submit` returns as a no-op.

**Confirm.** Register a tool that throws, run once, then call `submit` again. It returns without
starting a run.

**Fix.**

```ts
running = true;
const me = ++generation;
try {
  await runOnce();
} finally {
  if (generation === me) running = false;   // an old run cannot clear a newer run's flag
}
```

Add a safety net: force-clear the flag a few seconds after an abort, so a path you missed cannot
wedge the session.

**Guard test.** Throw-injecting tool, then a second `submit` → the second run executes.

**Evidence.** CLI `submit` had `if (!text || busy) return` at the top and the reset on the last line.
Fixed with try/finally, a generation guard and an 8-second abort safety net.

---

## L3 — Uncaught throw in the execution segment

**Symptom.** The agent "stops" right after a tool call. The UI stays busy. No error is shown.

**Root cause.** The outer `try { … } finally { … }` has no `catch`, and the inner `catch` covers only
model streaming. A throw while persisting the assistant message, running `Promise.all(toolCalls)`,
or appending a tool result escapes the generator. The consumer's `for await` loop ends without ever
receiving a final event.

**Confirm.** Make persistence fail deterministically (for example, replace the session state file
with a directory so the read throws `EISDIR`). No network or mock needed. Observe that no final
event is emitted.

**Fix.** Two layers, either of which is enough: an outer `catch` that yields a final/error event, and
a consumer that wraps `for await` in try/catch and always emits the final event itself.

**Guard test.** The EISDIR trigger above → exactly one final event, and `run.end` with
`stopReason: "error"`.

**Evidence.** 2026-08-07: the tool-execution segment had `try/finally` without `catch`; any
unprotected throw froze the front end permanently.

---

## L4 — Input dropped while busy

**Symptom.** The user sends a follow-up mid-run. The input box clears, so it looks sent. The model
never sees it.

**Root cause.** The UI clears the input first, then calls the host; the host does `if (busy) return`.
The message is deleted at one end and refused at the other.

**Confirm.** Submit while a run is in progress, then inspect the next model request. The message is
absent and the user was not told.

**Fix.** Replace the refusal with a queue: store the message and deliver it at the next turn
boundary. If queueing fails, tell the user "still generating — not sent".

**Guard test.** Submit during a run → the message appears in the model request of the next turn.

**Evidence.** VS Code webview, 2026-08-17. Rule: under a "clear the UI, then call" pattern, **any
silent return in the callee loses data**.

---

## L5 — Orphan tool call and swallowed error on resume

**Symptom.** Resuming an interrupted session fails every time with a provider 400 (a tool call
without a result), or shows nothing at all.

**Root cause.** Two defects, often together:

1. The process died after the assistant message with tool calls was persisted but before the tool
   results were. A save taken while a run is in progress leaves the same shape. On load, the
   history violates the call/result pairing the API requires.
2. The error text carried by the final event is blanked by a "text was already streamed" dedup that
   never checks whether any text was streamed.

**Confirm.** Truncate a transcript right after an assistant message that contains tool calls.
Rebuild the request body with the **real loader** and inspect the messages.

**Fix.**

- On load, synthesize a placeholder tool result for every orphan call.
- Forward the final text whenever nothing was streamed yet.
- Persist run events in the transcript: `run.end` with a `stopReason` (normal, aborted, error, cut
  by a breaker). The tail of the file then says how the last run ended, and a missing `round.end`
  is itself evidence that the round did not finish.

**Guard test.** The truncated transcript loads, and the rebuilt body has a result for every call.

**Evidence.** 2026-08-06 (orphan repair and final-text forwarding); 2026-08-17 (event lines in the
transcript).

---

## L6 — Retry gate too strict

**Symptom.** A turn that should issue a tool call hangs for the whole idle timeout (two minutes in
the source project), then gives up. Sending "continue" works, which proves it is not a permanent wedge.

**Root cause.** The stall retry required "all output buffers empty" before retrying, to avoid
duplicating text. A tool-call turn almost always has leading prose ("Let me read…"), so the content
buffer is never empty and the retry never fires.

**Confirm.** Log the retry decision. It shows "not retried: buffer non-empty" for the whole window.

**Fix.** Retry whenever no complete, executable tool call has been assembled, regardless of prose.
Before retrying, emit a `text.reset` event so the UI drops the partial text.

**Guard test.** A scripted model that stalls after emitting prose, then succeeds on retry → one
coherent answer, no duplicated prose.

**Evidence.** 2026-08-07.

---

## L7 — Setup outside the guarded block

**Symptom.** A run that fails during initialization shows nothing, and the trace has no record that
the run existed.

**Root cause.** Setup awaits (tool preparation, calibration) sit *before* the main `try`. An
exception there escapes the generator: no final event, no `run.end`.

**Fix.** Persist `run.start` first. Move setup inside the main `try`. `catch` → final event with an
"initialization failed" message. `finally` → `run.end` with `stopReason: "error"`.

**Guard test.** The EISDIR trigger from L3, applied at startup → final event present, `run.start` and
`run.end` both present.

**Evidence.** 2026-11-19.

---

## L8 — Async plumbing (JavaScript and TypeScript)

**Generator wrapper not delegating.** Wrapping an async-generator tool with a plain `async function`
that *returns* the generator: the executor serializes the function's return value, and the model
sees `{}`. The command ran; the model sees an empty object and a fake failure. A wrapper must be
`async function*` and delegate with `yield*`. This was hit three separate times.

```ts
// wrong: returns the generator object, which stringifies to {}
const wrap = async (args) => inner(args);
// right
const wrap = async function* (args) { yield* inner(args); };
```

**First-yield suspension.** An async generator that yields a task id and registers its exit listener
*after* the yield never gets there if the consumer takes only the first value. Status stays
"running" forever. In tests, drive it with one more `next()` to simulate the framework.

**Leaked timer or listener after `Promise.race`.** Cleanup written after `await Promise.race(...)`
is skipped when a contender rejects. The leaked timeout keeps the process alive — measured 122
seconds versus 1.9. Put the cleanup in `finally`. Diagnostic: the process does not exit after the
work finishes → look for pending timers and listeners, not for infinite loops.

```ts
let timer: NodeJS.Timeout | undefined;
try {
  return await Promise.race([work, new Promise((_, rej) => { timer = setTimeout(() => rej(new Error("timeout")), ms); })]);
} finally {
  clearTimeout(timer);   // runs on resolve, reject and abort
}
```

**Swallowed return values.** A helper that catches internally and returns `boolean` makes the
caller's `try/catch` dead code, and a comment claiming "errors are swallowed here" can be false.
Check the return type of every "safe" helper.

**Fire-and-forget writes outliving their scope.** Background work started during a run keeps writing
after cleanup has removed the directory it expected, so files land in a fallback location such as
the current working directory. Tie such work to the run lifecycle, or validate the scope before
each write.

**Cross-`await` read-modify-write.** A watermark or index updated as read → `await` → write loses
updates when two appends overlap (measured: seven lines written, six on disk). Serialize per path.

**Unconsumed pipes.** A child-process stderr pipe that nobody reads deadlocks once its buffer fills.

---

## L9 — Keyword-based completion guard

**Symptom.** Two or three final answers in a row with no user message between them.

**Root cause.** A guard meant to catch "quit early" decided whether the model had finished by matching
completion keywords. The list was too narrow, so a legitimate summary that said "simplified and
done" in unlisted words was intercepted as incomplete. The model was told to continue, answered
again, and was intercepted again.

**Confirm.** Log every interception with the text that triggered it. A series of interceptions on
long, correct answers is the finding.

**Fix.** Use a measurable signal: after a round that issued tool calls, treat only a final answer
shorter than a threshold (30 characters in the source project) as "finished without a response".
Never intercept a long summary. Give each guard a budget — it may fire at most N times per run.

**Guard test.** A short answer after a tool round → one nudge. A long summary with unlisted
completion wording → zero nudges.

**Evidence.** 2026-08-11. Rule: to judge whether a model finished, do not guess semantics. Use
length, round count and tool-call count.

---

## Also worth knowing

- **Repeat breaker bypass.** A loop breaker keyed on the exact call signature is defeated by a
  polling tool whose arguments change slightly each time. Add a tool-name sequence as a fallback
  signal.
- **Silent resident processes.** A foreground command that never exits blocks the loop. Add an
  idle watchdog (no output for N seconds) that moves it to the background or stops it.
- **A limit is not a normal end.** When a round limit stops a run, the end event must say so
  (`stopReason: "limit"`). A log that says "normal" for every ending cannot tell a breaker trip from
  a finished task.
- **Deliberate designs.** Some "races" are intentional in single-user local tools (an approval with
  no timeout; a background lock that checks then acts). They should be labelled as intentional in
  a test comment. Do not "fix" them.
