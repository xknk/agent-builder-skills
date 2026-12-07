# agent-builder-skills

[English](./README.md) | [简体中文](./README_zh-CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE) ![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-7f7f7f)

> Skills for people who **build** coding agents: an audit checklist for the approval layer, and a symptom-indexed triage guide for silent runtime failures.

Most agent skills teach an agent to do a job. These two teach an agent to help you harden and debug the agent *you* are writing — the loop, the event stream, tool results, compaction, approvals and cost accounting.

Both come from six months of building [DeepSeeker-Code](https://github.com/xknk/deepseeker-code): 359 commits, 129 of them bug fixes. Every failure class in them happened, was reproduced, and was fixed with a test that fails without the fix.

| Skill | Use it when |
| --- | --- |
| [`agent-approval-audit`](./skills/agent-approval-audit/SKILL.md) | You want to know where a tool call can run without the confirmation you intended |
| [`agent-silent-failure-triage`](./skills/agent-silent-failure-triage/SKILL.md) | Your own agent hangs, drops a message, claims a command succeeded, returns plausible but wrong data, forgets constraints, or costs more than the trace shows — and nothing throws |

## Install

```bash
npx skills add xknk/agent-builder-skills
```

Or copy either `skills/<name>` folder into the directory your agent reads: `.claude/skills/` for Claude Code, `.agents/skills/` for Codex and other agents that share that folder. The format is the open [Agent Skills](https://agentskills.io) standard, so any agent that supports `SKILL.md` can load it.

## Use

Point your coding agent at the code of the agent you are building, and name the skill:

```text
Use agent-approval-audit on src/agent/permissions. Find every path where a
tool call can run without asking, and verify each one.
```

```text
Use agent-silent-failure-triage. My agent's tool call is stuck on "running"
and later input gets no reply. Repros are in demo.mjs.
```

Both skills are method guides. They ask the agent to reproduce the failure, confirm the cause with a probe, and pin the fix with a test that fails without the fix.

## What is in them

**`agent-approval-audit`** — sixteen classes of bypass with test vectors, the gate-order invariants to check, a clean-room method that verifies a finding before it is reported, and a list of what *not* to flag:

- auto-approval paths that override a mandatory confirmation
- allow rules that swallow a second command, or escape their directory through `..`
- read-only exemptions that ignore which file is being read
- package managers and interpreters that run repository code under a trusted label
- hook and plugin trust: who grants it, and where it is stored
- fail-open defaults, and the configuration typo that silently switches a control off

**`agent-silent-failure-triage`** — a symptom index of about thirty failure classes, each with a probe, a fix and a guard test:

- lifecycle: a start event with no end, a busy flag that never clears, input dropped mid-run, resume failures, retries that never fire, async-generator and timer plumbing
- tool results: the missing exit code behind "success", success inferred from text, silent fallbacks, hints without a copyable example, text mutation
- compaction: anchors that do not survive a summary, half-written summaries, a fallback that does nothing
- cost: untracked auxiliary calls, billing units, prompt-cache churn

## How they were tested

Each skill was handed to a fresh coding agent, blind, on a small project with deliberately planted
defects — once with the skill and once without. Same model, same task.

| Test | Without the skill | With the skill |
| --- | --- | --- |
| Audit: 14 planted bypasses, plus 9 unplanned real ones | 10 of 14 planted, 9 of 9 unplanned | 14 of 14 planted, 5 of 9 unplanned |
| Audit, run again with the revised skill | — | 14 of 14 planted, 9 of 9 unplanned |
| Triage: seven reported failures, each with a repro | 7 of 7 found | 7 of 7 found; fixes applied on a copy and verified by a test that scores 0 of 10 on the original code and 10 of 10 after |
| Triage: pre-release review, no symptom list | all found | all found |

What this shows, and what it does not:

- **The audit skill did improve discovery.** The classes the model missed without it — a mandatory
  confirmation overridden by a fast path, script runners approved by a classifier, a workspace root
  taken from a fallback, a path rule escaped with `..` — are the ones that take experience to think of.
- **The first run was not the whole story.** The model found other defects on its own that the
  catalog lacked: deny rules that a leading space evades, an unescaped glob, a lookup through the
  prototype. They are in the catalog now, and the skill has a step for stress-testing matchers. The
  second audit run, with the revised skill, found both sets.
- **On a few hundred lines, a capable model finds silent failures on its own.** The triage skill did
  not improve discovery there. It changed how far the agent went: it verified its fixes instead of
  describing them. On a large, unfamiliar code base this has not been measured.
- **Cost.** With a skill, a run took between 1.1 and 2.4 times as long.

## What they are not

- Not "harness engineering" — configuring an existing coding agent with instructions files and hooks is a different job, with plenty of its own material.
- Not a fix for a misbehaving model. If the plumbing is correct and the model still loops or quits early, these skills will tell you so and stop.
- Not a sandbox. The audit raises the cost of mistakes in an approval layer; it does not make an unsandboxed agent safe against a determined adversary.

## Source

- [DeepSeeker-Code](https://github.com/xknk/deepseeker-code) — the agent these were distilled from
- [The full ledger](https://github.com/xknk/deepseeker-code/blob/main/docs/%E7%BB%8F%E9%AA%8C%E6%B1%87%E6%80%BB.md) — fourteen chapters of pitfalls in Chinese, with a symptom lookup table

## License

[MIT](./LICENSE)
