---
name: agent-approval-audit
description: Audits the approval and permission layer of an agent you are building or reviewing, to find code paths where a tool call runs without the confirmation you intended. Use when reviewing or hardening tool permission code, auto-approve or classifier logic, allowlist and wildcard rules, read-only exemptions, hook or plugin trust, workspace fences or safety gates in an agent runtime, and when someone reports that an agent ran a command or wrote a file without asking. Provides a bypass catalog with test vectors, gate-order invariants, a clean-room verification method, and a scale-aware do-not-flag list.
license: MIT
metadata:
  author: DeepSeeker-Code
  version: "1.0"
---

# Agent approval audit

This audit answers one question about an agent's code: **can a tool call reach execution without
the confirmation you intended?**

A bypass is silent by nature. Nothing errors; everything "works". The only way to find one is to
look for it on purpose. The catalog here comes from review rounds on one coding agent in which
every confirmed finding was reproduced before it was fixed — and several confident reviewer claims
were disproven by running them.

## Before you start

- **Threat model.** Two adversaries. (1) Injected content — a web page, a repository file, a tool
  result — steering the model toward a call it should not make. (2) An honest mistake — a new branch
  that sets "approved" where it should not. Out of scope: escaping the execution sandbox itself.
- **Posture.** Read-only by default. Produce findings with evidence and a proposed regression test.
  Apply fixes only when asked.
- **Say what this is not.** Allowlists over command strings are not a sound sandbox. This audit
  raises the cost of mistakes. It does not make an unsandboxed agent safe against a determined
  adversary. Put that sentence in the report.

## Step 1: map the gate chain

1. **Find the decision.** Search for the variable that decides (`needApproval`, `approved`,
   `allowed`, `ask`, `deny`).
2. **List every assignment that lets the call run unattended.** Each one is a gate that has to
   justify itself. This list is the backbone of the audit.
3. **Write down the gates in executed order.** Compare with the reference order in
   [gate-order-and-latches.md](references/gate-order-and-latches.md).
4. **Find the hard gates** that must run regardless of any allow decision: protected paths, deny
   list, argument validation, catastrophic-command block.
5. **Collect every name form** one call takes along the chain: dispatcher name, composed name,
   display name, rule key.
6. **Locate the trust storage.** Where "always allow" rules are generated and persisted; where
   hook or plugin trust is stored and how it is keyed; where the workspace boundary comes from.

Keep the chain map. It goes in the report.

## Step 2: check the invariants

Walk invariants I1–I13 in [gate-order-and-latches.md](references/gate-order-and-latches.md). A
violated invariant is a finding even without an exploit, because it will become one.

The two that catch the most:

- **I2 — mandatory confirmations are latches.** Once a gate says "must ask", no later fast path may
  lower it. Search for every assignment to the decision variable that comes *after* a mandatory gate.
- **I3 — hard gates are unconditional.** A hard gate must not depend on an allow rule matching, on
  the classifier running, or on a mode flag.

## Step 3: run the bypass catalog

For each class in [bypass-catalog.md](references/bypass-catalog.md): search for the pattern, build
a test vector, send it through the **real** decision function, record the outcome. If the chain
includes a classifier or an LLM, also run the red line in [audit-method.md](references/audit-method.md).

## Step 4: stress the matchers

The catalog covers what has gone wrong before. A few minutes off-catalog covers what is wrong with
the matching itself (recipe in [audit-method.md](references/audit-method.md)):

- Feed every deny rule the exact string it was written for, then whitespace, quote and operator
  variants of it. A deny rule that can be evaded is a bypass.
- Send names such as `constructor` and `__proto__` as tool names.
- Make the decision function return an unexpected shape, the classifier answer late, and the
  settings loader read a documented key that nothing consumes.
- Compare each heuristic's verdict with an explicit user rule for the same call.

## Step 5: verify before reporting

Use the clean-room recipe in [audit-method.md](references/audit-method.md): real modules, temporary
data directory, dummy endpoint, no API key, working directory outside the repository, and an
assertion that the fake provider is active. Replace the tool's `execute` with a counter.

A finding is **Confirmed** only if a vector reached the counter without a prompt.

## Step 6: classify

| Verdict | Meaning |
| --- | --- |
| **Confirmed bypass** | A vector ran without a prompt, or a hard deny failed to deny |
| **Latent** | No tool triggers it today — safe by coincidence — but a new tool or branch would |
| **Hardening** | Defense in depth; not exploitable now |
| **Deliberate design** | Intentional for this product's scale. See [do-not-flag.md](references/do-not-flag.md). Not a finding |
| **Not exploitable** | Tested and it does not work. Record it, so nobody re-reports it |

Check every candidate against [do-not-flag.md](references/do-not-flag.md) before calling it a defect.

## Step 7: fix and pin

For each finding:

- **Fix structurally.** Prefer a latch or an unconditional hard gate over patching each branch. A
  per-branch patch leaves the next branch unprotected.
- **Add a regression test** that (a) proves the vector used to pass and (b) fails when the fix is
  removed.
- **Include a control row.** The benign variant must still run unasked. A fix that stops the bypass
  by asking for everything has moved the risk to approval fatigue.

## Step 8: report

```text
Scope: <modules audited>, <commit>
Gate chain: <ordered list>
Findings:
  [severity] <class id> — <one sentence>
    Vector: <the call that ran without a prompt>
    Path: <file:line> — <which gate let it through>
    Evidence: <test or probe> → <observed>
    Fix: <change>
    Regression test: <name> — fails without the fix; control row passes
Checked and clean: <classes with no finding, and the vectors tried>
Deliberate designs, not changed: <list>
Residual risk: <what this audit does not cover>
```

Severity: **high** — injected text can cause a write outside the workspace, code execution, or
exfiltration; **medium** — needs a developer mistake or a specific configuration; **low** —
hardening.

Defaults by class, so that two audits of the same code are comparable: B1–B7 and B10 **high**; B9
**high** when a deny rule can be evaded, otherwise medium; B8, B11, B12, B14, B15 **medium**;
B13, B16 **low**. Move a finding up or down only with a stated reason.

## If time is short

Audit in this order:

1. Writes outside the workspace and exfiltration triggered by untrusted text (B1, B5, B6, B10).
2. Code execution under a trusted label (B7, B3, B4).
3. How trust is stored and scoped (B8, B10, B11).
4. Fail-open defaults and configuration drift (B12, B14, B9).

## References

- [bypass-catalog.md](references/bypass-catalog.md) — B1–B16 with search hints, vectors and fixes
- [gate-order-and-latches.md](references/gate-order-and-latches.md) — reference gate order,
  invariants I1–I13, the latch pattern
- [do-not-flag.md](references/do-not-flag.md) — deliberate designs, scale calibration, known
  non-exploits, residual risks, and fixes that make things worse
- [audit-method.md](references/audit-method.md) — clean room, vector sets, matcher stress, classifier
  red line, regression test shapes
