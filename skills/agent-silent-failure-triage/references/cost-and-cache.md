# Cost and cache (K1–K3)

The quietest failures have no symptom except the bill. Functional tests never see them, so they need
their own measurement.

---

## K1 — Untracked auxiliary calls

**Symptom.** The usage report shows less than the provider's dashboard. Evaluation runs look cheaper
than they are.

**Root cause.** Only main-loop calls are metered. Compaction and summarization, risk classifiers and
sub-agent relays call the model too, and nobody added them up.

**Evidence.** In one measured evaluation run, the unbooked auxiliary calls cost more than the
entire main loop: the booked figure covered less than half of the real cost.

**Confirm.** Count model calls per run from the trace and compare with the number of usage records.
Every unmatched call is unmetered.

**Fix.** One usage hook that every model call reports to, auxiliary calls included. Keep auxiliary
usage as its own fields (calls, prompt, completion) instead of folding it into the main total, so
the split stays visible. If a model has no price entry, record `null`; never invent a number. Track
the cost of invalidated runs too — that money was still spent.

---

## K2 — Token count is not money

Before deciding that something is "expensive", check the billing rules:

- A provider's "total tokens" figure usually counts cached tokens **in full**. Billing does not. In
  the source project: hit ×0.1, miss ×1, output ×1. A task with 8M total tokens at a 94% hit rate
  billed like about 1.4M.
- Prices can vary by hour (peak at twice the off-peak rate) and a cache miss can cost fifty times a
  hit. Moving bulk work to off-peak hours halves the bill before any code change.
- Keep the price table versioned with a "verified at" date, so a stale price is visible. One bill
  mismatch (¥0.53 versus ¥0.19) came from a price table with a token-count error below 0.3% — the
  prices were simply not tiered.

**Where the tokens actually go**, in order of leverage: the **number of rounds** > repeated content
carried across runs > per-round context size > compaction timing. Reducing rounds beats shrinking
prompts.

---

## K3 — Prompt-cache churn

**Symptom.** No error, no slowdown. The bill rises, or a new session's cache hit rate is far lower
than a continuing session's.

**Mechanism.** Providers discount a prefix that is byte-identical to a recent request. Matching is
sequential from the start: the first differing byte invalidates everything after it. Anything
volatile placed early — reply language, the skill list, the memory index, a timestamp, locale —
discards the discount each time it changes.

**Evidence.** Volatile content was appended to the tail of the system prompt. Hit rate for new
sessions: 15%. After moving the volatile parts after the stable prefix and making injected content
byte-stable: 99.8%. On another day, trace analysis found three separate collapse points costing
about 23% of that day's bill.

**Patterns.**

- **Stable first, volatile last.** Tools and the system template come first. Sort directories by
  name. Inject the same bytes every time.
- **Rebuild deterministically.** If the system prompt is rebuilt each turn, stability across turns
  comes from the rebuild being a pure function of stable inputs. A memory index re-read every turn
  drifts; snapshot it once per session.
- **Sub-agents need a constant system prompt.** A task description inside the system prompt makes
  every sub-agent's prefix unique: first-turn hit rate 0%. Keep the system prompt constant and put
  the task in the first user message.
- **Parallel sub-agents may all miss.** Sub-agents launched at the same instant with identical
  prefixes hit 0% (a write-propagation race, seconds long). Launched serially: 95–98%.
- **Compaction moves the prefix.** Rewriting the summary slot invalidates everything after it. One
  failed compaction that wrote a half-made slot cost a full miss (see C2 in
  [context-compaction.md](context-compaction.md)).
- **Know when to stop.** A fresh session whose prefix differs because injected content legitimately
  evolved costs a fraction of a cent. Measure before treating it.

**Confirm.**

1. Use the usage block from the **response** as the meter. Request-side token counts are local
   estimates.
2. Log a hash per prefix segment on every request: tool table, system template, each injected
   segment, summary slot.
3. Compare consecutive requests or runs with the same tool table. The first segment whose hash
   differs is the cause.
4. Add a test that fails when the total tool-schema size passes a budget, so the stable prefix
   cannot creep up unnoticed.

Provider granularity differs — measure on your own provider instead of assuming whole-block or
byte-level behavior.

---

## Diagnosing "it got expensive"

1. Split the spend by rounds, per-round size and cache misses (K2's hierarchy).
2. Check that all model calls are metered (K1).
3. Check the hit rate. If it dropped, find the first differing segment (K3).
4. Only then look at the prompt text.
