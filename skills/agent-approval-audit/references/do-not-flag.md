# Do not flag

An audit that reports intentional designs as defects gets ignored, and its real findings with it.
Check every candidate against this list before calling it a defect.

## Deliberate designs in a single-user local tool

Confirm with the owner, then record them as intentional (a test comment such as "intentional — do
not fix"). Both of the following were once "fixed" as high-severity defects and had to be reverted
at the owner's request.

| Design | Why it is intentional for a local tool |
| --- | --- |
| **The approval prompt has no timeout.** An abort signal is the only cancel channel; a pending prompt never expires. | The user may walk away and return hours later to approve. An expiry would turn a wait into a lost prompt. |
| **Background-tool locks check, then act.** A quick "is the lock held?" check, acquisition at execution time. No atomic pre-acquisition before approval. | With one user, the window is not reachable in practice, and a pre-acquisition would hold a lock through an approval that may never come. |

The test file for the approval gate in the source project carries the comment "intentional design,
do not fix".

## Scale calibration

Ask what the product is before rating severity.

| Concern | Single-user local tool (CLI, IDE extension) | Shared machine, CI, or multi-user service |
| --- | --- | --- |
| Approval timeout | Not needed | Required |
| Atomic lock acquisition | Check-then-act is fine | Pre-acquire |
| Transport security for the local API | Loopback only is enough | Required |
| Tenant isolation | Not applicable | Required |
| OS-level sandbox | Desirable | Required |
| Cross-process lock coordination | Not needed (single instance by heartbeat) | Required |
| Unattended auto-approval | Scoped to the unattended batch mode | Required |
| Poisoned project-level memory | **Matters** — it spreads through version control to every clone | **Matters** |

The last row is the trap: most concerns relax at local scale, but anything that persists and
travels (memory, hooks, configuration in a repository) does not.

## Known non-exploits

Record these as "tested, does not work" so that nobody re-reports them — and scope each entry to
the runtime it was tested on. A trick that fails on one stack can succeed on another. A path such as
`repo/.git./hooks/x` lands in a literal `.git.` directory when the runtime keeps the trailing dot,
and inside the real `.git` when the platform strips it. Measured on one Windows machine: the same
`mkdir` created `.git.` through Node, and the real `.git` through the command shell. Test on the
stack the agent actually uses before writing "not exploitable".

- **Plausible claims that measurement disproved.** In one review, a claim that the local token
  estimate was systematically inflated — which would have meant compaction firing too late — was
  disproven by comparing estimated against real tokens over hundreds of rounds. Applying the
  suggested fix would have made compaction fire early and damaged the cache. A second claim, that an
  oversized-message fallback would spin forever, only held for window sizes no configured model has.

Lesson for the auditor: a finding you have not executed is a hypothesis — and so is a dismissal.

## Residual risks: state them, do not fix them at the wrong scale

- **Origin tracking is per turn.** Injected content that entered the context in an earlier turn is
  not caught in later turns.
- **A classifier has false negatives.** That is why the red line exists
  ([audit-method.md](audit-method.md)) and why hard gates must not depend on it.
- **Allow rules skip the classifier by design.** The safety of an allow rule is exactly the safety
  of its scope (B3, B5, B8).
- **Parallel sessions sharing one working tree** can sweep each other's half-finished changes into
  a commit. A process concern, not a permission one.
- **An accepted classifier decision.** If the owner lets the classifier approve script runners or
  interpreters, record it as an accepted risk (B7) instead of reporting it again.

## Fixes that make things worse

| Tempting fix | Why it backfires | Do instead |
| --- | --- | --- |
| "Any shell metacharacter → ask" | Blocks `2>&1 \| head`; restores a hundred prompts per task and trains the user to click through | Decide by whether the code that runs changes (B3) |
| Merge more patterns into the sensitive-file list | The root cause was structural: path tokens were invisible to the check | Judge the path surface (B4) |
| Widen the workspace fence with a fallback when legitimate writes are blocked | The fallback directory is added permanently and silently (B11) | Read the root from exact sources |
| Remove a rollback or a guard because of a race | The race was in unsynchronized writers | Serialize writes per path |
| Set "must ask" at the gate and move on | A later fast path lowers it again (B1) | Use a latch |
| Accept the reviewer's report as written | Some claims do not survive being run | Reproduce before reporting |
| Stop the bypass by asking for everything | Approval fatigue: users stop reading prompts | Keep a control row in every regression test |
