# Gate order and latches

## Reference order

The order below is the hardened order of one coding agent. Yours will differ in detail; the
*relative* positions are what matter.

| # | Gate | Notes |
| --- | --- | --- |
| 1 | Hooks that rewrite arguments | Deny here too, before any prompt |
| 2 | Argument validation | Against the tool schema; names the failing field |
| 3 | Protected paths | Hard |
| 4 | Explicit permission rules | `ask` and `deny` win over `allow` |
| 5 | Read-only exemption | Command semantics; only when the user set no explicit rule |
| 6 | Catastrophic-command block | Hard |
| 7 | Mutex locks | Background tools |
| 8 | Content-origin gate | After the permission rules (I8) |
| 9 | Classifier | Script-runner commands skip it (B7) |
| 10 | Human approval | Reads `needApproval` or `pinned` |
| 11 | Legacy pre-hooks | Deny only |
| 12 | Undo backup | Taken before execution |

**Why rewriting hooks come first.** The rewritten arguments are what every later gate must evaluate.
If a hook runs later, its rewrite bypasses the gates, or the user approves X while the hook has
already changed it to Y.

**Why the content-origin gate comes after the permission rules.** If it ran earlier, an injected
write could pass on an existing allow rule. Placed after, a "must confirm" from the gate overrides
the allow — provided it is a latch.

**Why explicit rules outrank every heuristic.** An ask or deny rule is the user's instruction. A
heuristic that runs later and lowers the decision silently cancels it: with an ask rule for `cat`,
`cat notes.txt` still ran unasked because the read-only exemption came after the rule.

---

## Invariants

Check each one against the chain map. A violation is a finding even if you have no exploit yet.

**I1 — One decision variable, and only the fast paths may lower it.** The decision starts at the
tool's declared level. From there a gate may only raise it (to ask or deny), with one exception: the
few fast paths that exist to reduce prompts — an explicit allow rule, the read-only exemption, a
classifier's "allow". Write that list down and justify each entry. Every fast path yields to
anything stricter: a mandatory gate (I2) and an explicit ask or deny rule (I13). Search for every
assignment of `false`, `allow` or `approved` to the decision variable; each one belongs to the list
or is a finding.

**I2 — Mandatory confirmations are latches.** Once a gate says "must ask", no later fast path may
lower it. See the pattern below.

**I3 — Hard gates are unconditional.** They must not depend on an allow rule matching, on the
classifier running, or on a mode flag (plan mode, auto mode, unattended mode).

**I4 — Deny short-circuits.** After a deny, later gates neither run nor execute. Verify by counter:
a denied call reaches the execution stub zero times, on every path.

**I5 — Treat an allow match as "skip the rest".** Whatever must survive an allow match belongs
before the rule check, or in an unconditional gate. Make the list explicit.

**I6 — Fail closed on unknowns.** An undeclared policy, a throwing gate, a classifier timeout, a
missing approval channel, an unreachable hook endpoint — each resolves to ask or deny.

**I7 — Rewriting hooks run first**, and their deny precedes every prompt.

**I8 — Mandatory-origin gates run after permission rules** and are latched (B1, B2).

**I9 — One name per call.** The same identifier reaches the hook matcher, the rule matcher, the
classifier, the approval prompt and the audit log.

**I10 — Trust is scoped to its source**, and the untrusted artifact cannot grant it. A project's own
configuration cannot switch off the first-run gate for its own hooks.

**I11 — Boundaries come from exact sources.** No fallback from the environment or the working
directory (B11).

**I12 — No safe scope, no persisted rule.** And the approval prompt shows what will run — the
content, not only a name (B2).

**I13 — Explicit rules beat heuristics.** An ask or deny rule written by the user outranks every
heuristic: the read-only exemption and the classifier may not lower a decision that an explicit rule
raised. An explicit allow rule is the user's "remember" and is honored — for script runners too
(B7), because "first run asks, afterwards it is remembered" is implemented exactly by such a rule.
Only a mandatory gate survives an explicit allow (I2).

---

## The latch pattern

```ts
const level = tool.safetyLevel;                        // declared on the tool
let needApproval = level === "mutation" || level === "danger";
let pinned = false;                                    // survives every later fast path
let denied = false;

const perm = await checkPermission(tool.name, args);   // 'allow' | 'ask' | 'deny' | null (no rule)
if (perm === "deny") denied = true;
else if (perm === "ask") needApproval = true;

if (tool.originGate) {                                 // after the permission rules (I8)
  let policy;
  try { policy = await tool.originGate(args, ctx); }
  catch { policy = "confirm"; }                        // I6: evaluation error → ask
  if (policy === "reject") denied = true;
  else if (policy === "confirm") { needApproval = true; pinned = true; }
}

// Fast paths exist to reduce prompts. None of them undoes a pin (I2) or an explicit ask rule (I13).
const mayLower = !denied && !pinned && perm !== "ask";
if (mayLower && isCommandTool && isReadOnlyCommand(args.command)) needApproval = false;
if (!denied && !isScriptRunner(args.command)) {        // script runners never reach it (B7)
  const auto = await classifier(...);
  if (auto === "deny") denied = true;
  else if (auto === "allow" && mayLower) needApproval = false;
}
if (perm === "allow" && !pinned) needApproval = false;  // "remembered" approval outranks heuristics

if ((needApproval || pinned) && !denied) {
  await requestApproval(tool.name, describe(args));    // I12: show the content
}
```

**Why a latch rather than setting `needApproval = true`.** After the gate there were two places
that set the variable back to `false`: the read-only exemption and the classifier. Setting it to
`true` at the gate would be undone by whichever ran next. With a separate flag, any future branch
that lowers `needApproval` is structurally unable to undo a mandatory confirmation.

**Evidence.** Before the latch, the mandatory gate was placed correctly and the variable was set
correctly — and a tool with both an origin gate and an auto-approval policy would have had its
mandatory confirmation silently dropped. No such tool existed. That is "safe by coincidence", and it
becomes an exploit the day someone adds one.

---

## Search hints

| Looking for | Search |
| --- | --- |
| Every way a call gets approved | `needApproval = false`, `approved = true`, `allowed = true`, `perm === "allow"` |
| Gates that can throw | `catch` blocks inside the decision function — what does each resolve to? |
| Hard gates | the protected-path function, the deny list, the catastrophic-command matcher — who calls them, and are those calls conditional? |
| Name forms | where the dispatcher name is mapped to a composed name; every place a tool name is passed |
| Trust storage | the file that persists "always allow" and hook trust; the key it is stored under |
| The boundary | the function that returns the writable roots; its fallbacks |
| Matchers | feed every deny rule the exact string it was written for, then whitespace, quote and operator variants of it |
| Lookups | how tool names and aliases are resolved — a `Map` or `Object.hasOwn`, never a property read on a plain object |
| Time budgets | the classifier's timeout against its measured latency — a budget below the latency makes the timeout path the only path |
