# Verify and instrument

Most classes in this skill cannot be confirmed by reading code. They are confirmed by reproducing
them cheaply, by reading a log that recorded the right things, and by a test that fails when the
fix is removed.

---

## Reproduce without an API

- **Scripted model.** A provider stub that replays fixed tool calls and fixed text. Every failure in
  the lifecycle family can be reproduced this way in seconds, and the test costs nothing to rerun.
- **Fixed classifier.** A stub whose risk verdict is always "risky" makes the approval chain
  deterministic.
- **Deterministic triggers.** Prefer a trigger that needs no mock and no network: replace the session
  state file with a directory so the read throws `EISDIR`; register a tool that throws; truncate a
  transcript after an assistant message.
- **Prove the stub is active.** A stub that was silently not injected produces a green test against
  the real, paid API. Assert the stub's identity before the first call. In one project, two module
  instances of the same file (imported once by alias and once by relative path) made the injection
  ineffective and tests called the real API.

---

## The trace events worth logging

| Event | Fields that matter | What it lets you diagnose |
| --- | --- | --- |
| `run.start`, `run.end` | `stopReason` (normal, aborted, error, breaker), rounds, usage, run id, agent id | Whether a run existed and how it ended |
| `round.end` | — | Its absence means the round never finished |
| `llm.request` | Hash of each prefix segment (tools, system template, injections, summary) | Which segment broke the cache (K3) |
| `llm.response` | Usage from the provider | The only real meter (K1, K2) |
| `tool.start`, `tool.end` | Call id, status, exit code, a fingerprint (hash) of the result | Unpaired starts (L1); success hallucination (T1); loops |
| Guard injections | Guard name, injected or only counted, disposition | Whether a guard fires, and whether it is ever useful (L9) |
| Approval decisions | Which gate decided, which identifier it saw | Wiring (A1) |
| Compaction | Trigger, segments before and after | C1–C3 |

Three lessons about the log itself:

- **Fingerprint every tool result.** Without a hash of the result, a post-mortem cannot tell "same
  call, same result" (a loop) from "same call, new result" (progress). Adding the fingerprint was
  the precondition for every later replay analysis.
- **Child runs need their own ids.** A wrapper that stamps the parent's run and agent ids onto every
  event overwrote the children's: 14 agent ids in the transcript, 5 in the trace. Wrap so that an
  existing id wins.
- **Compute isolation keys after the workspace is known.** A per-project key computed once at module
  load was pinned before the working directory changed, and 78 of 98 runs were filed under the wrong
  bucket. Nothing failed; the data simply went to the wrong place.

---

## Guard tests worth their line

- **The fixture proves the defect.** The test first demonstrates the failure with the old behavior
  (a bare `slice` really does split the pair), so it cannot pass against a code path where the
  defect never occurs.
- **No always-true assertions.** `assert(!text.includes(x) || other)` passes when the first clause is
  false. Check the property directly, code unit by code unit.
- **Reverse verification.** Remove the fix; the test must go red. A test that stays green without
  the fix is decoration.
- **Run real modules in a clean room.** A temporary data directory, a dummy endpoint, no API key,
  and a working directory *outside* the repository so that project hooks and settings are not
  loaded. Import with the same specifier the production code uses.
- **Checkers are code too.** An evaluation grader matched "can use" as a substring of "cannot use"
  and failed a correct answer. Review the grader with the same care as the feature.
- **Label deliberate designs.** Where an oddity is intentional, write "intentional — do not fix" in
  the test, so the next reviewer does not re-fix it.

---

## Diagnosis discipline

1. **Ground truth, not proxies.** Measure with trace usage, provider price tables and real
   fingerprints. Differences between two measurements survive noise better than absolute values.
2. **Error text is hearsay.** A provider's message ("unexpected end of hex escape") describes a
   symptom in its own parser, not your bug. Reproduce the bad bytes locally first (T5).
3. **"My change didn't take effect": check the artifact.** Confirm the running build contains the
   new code before suspecting your logic — search the bundle for a string literal the new code
   contains. If the artifact is new, look for a condition that is never true.
4. **Flaky suite triage.** "Green when run alone, random failures in the full run, a different file
   each time" points to shared-file races or test infrastructure, not to a regression in the
   feature under test. Run it alone first, then investigate the shared file.
5. **Parallel pairing is unreliable.** Under a burst, pairing requests to responses by nearest
   timestamp can assign one response to several requests. Trust aggregates over per-round labels.
6. **Truncated stderr hides the crash.** "Child process produced no output" was a 400-character tail
   that cut the real error. Widen the window before concluding anything.

---

## Environment traps

| Trap | Symptom | Fix |
| --- | --- | --- |
| Short (8.3) file names on Windows CI | The same file compares unequal to itself | Resolve both sides with a native realpath before comparing |
| Antivirus locks a freshly written temp file | `rename` fails with `EPERM`, intermittently, only under load | Retry on `EPERM`/`EACCES`/`EBUSY` with backoff sized for saturated load, not for an idle machine |
| A pipe swallows the exit code | `npm test \| tail` reports success | Write output to a file; read the exit code separately |
| Non-ASCII stdout breaks a test runner | Random hangs in one file, a lower total test count | Escape non-ASCII on stdout in the runner's preload, until the runner is fixed |
| Bundlers escape non-ASCII text | Searching the bundle for a literal finds nothing | Search for an ASCII anchor, or decode first |
| A killed wrapper leaves its child alive | Port stays in use after "stopping" the server | Find the real process id and stop that |
