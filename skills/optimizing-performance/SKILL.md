---
name: optimizing-performance
description: Use when code is correct but slow — high latency, low throughput, or heavy CPU/memory/IO use — and you are about to change it for speed, before writing any optimization
---

# Optimizing Performance

## Overview

Optimizing code that isn't the bottleneck is wasted effort that adds complexity for no gain. Guessing at hotspots usually misses.

**Core principle:** ALWAYS locate the measured bottleneck before optimizing. An optimization off the bottleneck is a mirage.

**Violating the letter of this process is violating the spirit of optimization.**

## The Iron Law

```
NO OPTIMIZATION WITHOUT A MEASURED BOTTLENECK
```

If you haven't completed Phase 1, you cannot propose optimizations. Patron maxim (Deming): "In God we trust; all others must bring data."

## When to Use

Use for ANY performance work where code is **correct but slow**: high latency (P99 spikes, slow endpoints), low throughput, heavy CPU/memory/IO.

**Use `superpowers:systematic-debugging` instead when code is incorrect or behaves unexpectedly** (a crash, deadlock, wrong result). Ordering principle (Kent Beck): "make it work → make it right → make it fast" — do not optimize code that is not yet correct.

**Use ESPECIALLY when:** under time pressure; a function "looks" slow or "everyone knows" it's the problem; "just add a cache / make it async / parallelize it" seems obvious; you've tried several optimizations with no gain; you have no baseline or latency target.

## The Four Phases

Complete each phase before proceeding to the next.

### Phase 1: Measure & Profile

1. **Numeric baseline.** What is the current number (latency / throughput / resource)? Define the target (e.g. P99 < 200ms). No "it feels slow."
2. **Profile to locate the bottleneck.** Where does the time/resource actually go? The hotspot is almost never where you assume — let the profile name it. See `finding-the-bottleneck.md`.
3. **Measure rigorously** — reproducible load, P99 not mean, control variance. See `measurement-rigor.md`.
4. **Can't measure it?** You can't optimize it. Set up measurement first.

### Phase 2: Analyze & Model

1. **Identify the constraint.** This single bottleneck governs throughput (TOC). An optimization off it cannot help.
2. **Compute the ceiling.** What is the theoretical best (Amdahl/USL)? Decide from the ceiling, not enthusiasm — if the math caps the gain at ~1.2×, a week of work isn't worth it. (The number is illustrative; the discipline is: judge from the ceiling.)
3. **Algorithmic vs constant-factor.** O(n²)→O(n log n) is a large win; micro-tweaks are minor. Algorithmic changes beat any micro-optimization.

### Phase 3: Hypothesize & Optimize

1. **Single hypothesis.** "Changing X will improve Y because Z."
2. **One variable at a time.** Smallest change to test it. Don't bundle — you can't isolate what worked.
3. **Measure the delta vs baseline**, accounting for variance. No gain → NEW hypothesis; don't stack changes on a failure.

### Phase 4: Verify & Prevent

1. **Confirm it's real** — outside the noise band; no regressions elsewhere.
2. **Prevent regression** — put the benchmark in CI with a threshold. See `regression-prevention.md`. "We made it fast" → "we made slow code impossible to merge."
3. **If 3+ attempts yield no gain: STOP and re-analyze.** Under 3: return to Phase 1 with fresh profiling. **3+ (or each attempt reveals the bottleneck is elsewhere): you are optimizing the wrong thing — it is structural, not local.** Discuss with your human partner before attempt #4.

## Red Flags — STOP and Measure First

- "This function looks slow, let me optimize it"
- "I'll just add a cache here"
- "Let me parallelize this / make it async"
- "It's gotta be the database / network / N+1"
- "Let me apply several optimizations and see if it's faster"
- "It feels faster now"
- "This micro-optimization can't hurt"
- "Premature optimization is the root of all evil… but I'm an expert, so it's fine"
- "We need it as fast as possible" (no target number)

**All of these mean: STOP. Return to Phase 1.**

## Common Rationalizations

| Excuse | Reality |
|---|---|
| "The bottleneck is obvious" | Hotspots are almost never where you think. Profile, don't assume. |
| "No time to benchmark" | Measuring takes minutes; guessing costs weeks chasing the wrong thing. |
| "I'll add a cache, caches are always faster" | Caches add invalidation bugs and memory; only with measured benefit. |
| "Multiple optimizations at once saves time" | Can't isolate what worked; you'll credit noise to the wrong change. |
| "It feels faster" | Without baseline + variance you're reading noise. "Feels faster" is to perf what "I think it's fixed" is to debugging. |
| "It's just a micro-optimization, it can't hurt" | Every micro-opt costs readability; the benefit must be measured. |
| "We need it as fast as possible" | Optimize to a target number — no target means no stopping condition. |
| "One more attempt" (after 2+ no-gain) | 3+ no-gain = you're optimizing the wrong bottleneck. Stop, re-analyze. |

## your human partner's Signals You're Doing It Wrong

- "Did you measure that?" — you optimized on assumption
- "Where's the bottleneck?" — you should have profiled first
- "Is that real, or noise?" — you didn't establish baseline/variance
- "Slow again?" — you didn't put the benchmark in CI
- "We're *still* slow?" — your optimization didn't hit the real bottleneck

**When you see these:** STOP. Return to Phase 1.

## Quick Reference

| Phase | Key Activities | Success Criteria |
|-------|----------------|------------------|
| **1. Measure & Profile** | Baseline, profile, locate bottleneck | A MEASURED bottleneck + a target |
| **2. Analyze & Model** | Identify constraint, compute ceiling, Big-O vs constants | Know it's worth fixing + the ceiling |
| **3. Hypothesize & Optimize** | Single change, measure delta | Confirmed gain or new hypothesis |
| **4. Verify & Prevent** | Confirm real, benchmark in CI | Gain locked, regressions blocked |

## Supporting Techniques

- **`finding-the-bottleneck.md`** — profile to locate the bottleneck (USE/RED, four golden signals, flame graphs, 60-second drilldown)
- **`measurement-rigor.md`** — baselines, variance, P99, significance, prior bounds as a frame
- **`regression-prevention.md`** — benchmark in CI, thresholds, performance budgets

**Related skills:** `superpowers:systematic-debugging` (sibling — for incorrect/unexpected behavior); `superpowers:verification-before-completion` (verify the gain is real before claiming success).
