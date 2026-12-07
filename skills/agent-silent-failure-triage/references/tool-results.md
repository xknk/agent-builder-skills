# Tool results (T1–T7)

A tool result is the model's only sense organ. If it is ambiguous, the model guesses. If it is
plausible but wrong, the model reasons confidently to a wrong conclusion and reports it as fact.

---

## T1 — Missing exit-code sentinel

**Symptom.** A command failed. The model says it succeeded and proceeds to the next step — commits,
packages, deploys.

**Root cause.** The command tool returns stdout and stderr only. "The output looks like success" and
"the process exited 0" are different facts, and only the model saw the first.

**Fix.** Append a machine-readable sentinel with the exit code to every command result, and treat a
missing sentinel as **failure**. Normalize a user abort to one exit value everywhere, so "aborted"
cannot be read as "ok". Give a timeout kill its own marker too: a process killed after fifteen
seconds with empty output must not look like a command that failed instantly. Three outcomes —
exited, aborted, timed out — three distinguishable shapes.

```text
<stdout/stderr>
⟦EXIT:1⟧
```

**Confirm.** Find the failing command in the trace. Its result contains no exit code, or contains a
code the harness ignored. Run the same command by hand.

**Guard test.** A command that exits 1 while printing calm output → the harness marks the result
failed. A result with the sentinel stripped → failed.

**Evidence.** 2026-09-11. Before the fix, a failed script was reported as a pass.

---

## T2 — Success decided by sniffing text

**Symptom.** A timeout or an abort is reported as success. Or the reverse.

**Root cause.** The harness inferred success from the text: a result that does not *start with* the
failure marker is a success. Free-text timeout and abort messages did not match the marker.

**Fix.** Make a structured status the single source of truth. Every tool returns
`{ content, status: "ok" | "failed", errorCategory }`, produced by one failure factory. The
scheduler reads `status` and nothing else.

```ts
const toolFailure = (msg: string, errorCategory = "runtime"): ToolExecuteResult =>
  ({ content: `❌ ${msg}`, status: "failed", errorCategory });
```

**Guard test.** A source-scan test over the tool directory: no prefix-sniffing identifiers, no
hand-written failure literals at return/yield positions. An allowlist keyed by file and line, each
entry with a reason, so the list cannot grow by accident.

**Evidence.** 2026-09-15 and 2026-09-16.

---

## T3 — Silent fallback in the tool

**Symptom.** The agent lists "a lot of files" for an external directory, searches, hits a wall, and
then reports "there is no such repository here". The output looked rich and well-formed the whole
time.

**Root cause.** `list_dir` ignored its real path argument and returned the workspace tree instead.
Three layers, each "working": the tool substituted data to be helpful → the model reasoned about a
fake map → the user received a fake conclusion.

**Fix.** A missing or unsupported argument is an **explicit error** naming what was received. Never
substitute data. Validate arguments against the tool schema at run time, with a message that names
the field so the model can correct itself; coerce compatible types ("3" → 3) so calls that used to
work are not rejected. If the validator itself cannot compile, fail open rather than blocking every
tool.

**Confirm.** Call the tool with a missing required argument and with an unknown argument. It should
error. A default value or an ignored argument is the finding.

**Guard test.** For every registered tool: missing required argument → error result, not a default.

**Evidence.** 2026-11-10.

---

## T4 — Hint lacks a copyable example

**Symptom.** The model follows a hint in a failure message and still gets nothing, then draws the
wrong conclusion ("it is not indexed").

**Root cause.** The hint named a syntax ("try `site:`") without an example. The model pasted the
whole failed URL after `site:` — `site:example.com/p/12345` — and got zero hits, then burned two
more rounds and five tool calls. The control, `site:example.com <title words>`, returned the target
as the first result.

**Fix.** Give a template with the correct shape already built and one blank:

```text
site:${hostname} <title keywords>
```

The path never has a chance to slip in.

**Guard test.** Pin both forms: the hint must contain the correct form and must not contain the known
wrong form.

**Evidence.** 2026-10-19, A/B against the real API. Rule: the model imitates, it does not parse
grammar. Give it a syntax name and it invents a shape; give it a filled example and it copies.

---

## T5 — Text mutation hazards

**Replacement-string patterns.** In JavaScript, `String.prototype.replace` treats `$&`, `$1`, `` $` ``
and `$$` in the *replacement* string specially. An edit tool that builds the replacement from user
content silently corrupts the file. Use a function replacement, which is taken literally:

```ts
text.replace(target, () => replacement);
```

**Split surrogate pairs.** Truncating by UTF-16 code units with `slice(0, n)` can cut an emoji in
half and leave a lone surrogate. Some providers reject the request with a message that points
elsewhere (`400 … unexpected end of hex escape`), which reads like a network truncation. Three traps:

- The file on disk is clean, because the cut happens at load time. Scanning files finds nothing.
- The same content was sent successfully before, because the live array had not been folded yet.
- Retrying fails identically, which looks like a deterministic transport fault.

**Confirm.** Rebuild the request body with the real loader, offline, and scan the transformed strings
for lone surrogates. The index matches the `messages[N]` in the provider's error. To finish the
proof, POST the body with a fake model name: parsing runs before model validation, so it costs
nothing.

**Fix.** Surrogate-safe head and tail slicers at every cut whose product reaches the model, plus an
output sanitizer on the request path as the last line of defense. Limit the scope to cuts that enter
model messages; cuts used only for logs or the UI cannot cause this.

**Guard test.** Build a string of length `n − 1` plus an emoji, truncate at `n`, and assert the
result is well-formed. Check code units, not `includes`.

**Evidence.** 2026-08-04 (replace patterns); 2026-11-13 (surrogate split, a session that failed on
every load).

---

## T6 — Long outputs

- **Head and tail to the model, full copy on disk.** Feeding first 20 and last 40 lines cut
  end-to-end characters by 56% with no loss of task success. Store the full output and tell the model
  where to read more.
- **Say when you cut.** A truncation without a marker is a lie by omission. In one small agent, a
  stderr line reading `FATAL: build failed` was dropped after 1,990 characters of stdout, and the
  model concluded the build was fine. Keep the tail (errors live there), append a marker with the
  size of what was omitted, and never let an over-long single line collapse to "(no output)" — that
  is a false empty result.
- **Order is a security invariant.** Store the full copy *after redaction and before truncation*.
  Storing before redaction writes secrets to disk in clear text.
- **Pre-truncate oversized results deterministically.** One oversized tool result sent to an
  auxiliary model produced repeated 400s and a hard stall whose error message blamed the network.
  Pre-truncate in batches before the call, and make the stall message name the real cause.

---

## T7 — Capability detection by name

Deciding what a model can do from its identifier ("vision" in the name) misjudges. In one incident a
multimodal model was classified as text-only and went looking for an OCR tool. Prefer optimistic
send, learn from the 400, cache the answer per model, and allow an explicit override.
