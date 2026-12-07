# Approval wiring (A1–A2)

These are *wiring* defects: the safety logic is present and correct, but it is connected to the
wrong name or scoped to the wrong argument. Two opposite symptoms come from the same family — too
many prompts, and an "always allow" that never works. For paths where a call runs **without** the
confirmation you intended, use the companion skill `agent-approval-audit`.

---

## A1 — Name mismatch

**Symptom 1 (prompt storm).** A single browser-automation task required more than one hundred
approval clicks. An allow list was configured the whole time.

**Root cause.** The approval step received the bare dispatcher name (`mcp_call`). The allow list was
registered under the composed name (`mcp__server__tool`). Hooks, rules and the classifier all used
the composed name. Every link in the chain worked on its own; the names never met, so the rule never
matched and every call prompted.

**Symptom 2 (dead "always allow").** "Always allow" for `move_file` had no effect.

**Root cause.** The rule was keyed on an argument that the implementation did not use — a drift
between the tool's declaration and its implementation.

**Confirm.** Log the identifier each stage sees for one call: hook matcher, rule matcher, classifier,
approval prompt, audit record. Any disagreement is the finding.

**Fix.** One identifier per call, end to end, produced by one function. Support a per-server
wildcard so one rule covers a whole server. Remember approvals within one ticket. Add a drift test
that calls each tool with its declared primary argument and asserts the rule matches.

**Evidence.** 2026-11-10: prompt storm fixed by unifying the name, adding per-server wildcards and
remembering within a ticket — 123 clicks down to 23. 2026-10-21: the `move_file` drift.

---

## A2 — Rule scope

"Always allow" produces a persisted rule. Its scope decides how much the single click unlocks.

**Too wide.** Taking the first token and appending `:*` turns `npm test` into `run_command(npm:*)`,
which also silently allows `npm install <anything>`, `npm publish`, and a chained
`npm test; <anything>`. A bare tool name for a dangerous tool allows every future call of it.

**Narrow by default.** Derive the narrowest scope the argument allows:

| Argument kind | Rule | Example |
| --- | --- | --- |
| Script runner with an entry file | Entry prefix, then a space and `*` | `run_command(npx tsx ./build.ts *)` |
| Script runner without an entry, or a non-runner command | Exact command string | `run_command(npm test)` |
| File path under a directory | Top-level directory and `*` | `edit_file(src/*)` |
| Anything else (url, query, pattern) | Exact value | |

**No safe scope → do not persist.** If the primary argument is missing, non-string or unmapped,
return no rule and fall back to allow-once. An earlier version fell back to the bare tool name,
which silently allowed every later call.

**Refused by design.** An allow rule that is a bare name for a dangerous command tool is rejected at
parse time.

**Confirm.** Trigger "always allow" for a tool without a primary argument and inspect what was
persisted.

**Guard test.** Each row of the table, plus the unmapped-argument case: nothing persisted.

---

## Read-only exemptions, in general

Exempting read-only commands from approval removes most of the fatigue (the source project went
from 123 clicks to 23 mostly this way), and it is where bypasses concentrate. Three rules for the
exemption logic:

- **Segment first.** Split the command with quote awareness, then require every segment to be
  read-only. A chain of read-only commands is read-only.
- **Ask on anything that changes what runs.** Command substitution, a redirect outside a small
  allowlist, or any non-read-only segment.
- **Check the path surface, not only the command head.** `cat ~/.aws/credentials` has a read-only
  head. See the bypass catalog in `agent-approval-audit`.

False positives cost trust too: a pure question ("what was the last commit?") was classified as a
write operation because `git rev-list --count` was missing from the read-only list, and opened a
whole coding ticket. Grow the list from your own trace.

**Rule.** More prompts do not mean more safety. Every unnecessary prompt trains the user to click
"Allow" without reading, which is the real hazard.
