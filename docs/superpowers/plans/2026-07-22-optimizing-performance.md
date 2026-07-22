# `optimizing-performance` Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a core, general-purpose, zero-dependency `optimizing-performance` skill that disciplines agents to measure and locate the bottleneck before optimizing — the performance dual of `systematic-debugging`.

**Architecture:** Discipline-enforcing process skill (not a textbook). SKILL.md core stays pure mechanism (Iron Law, gated four phases, Red Flags, rationalization table) copied from `systematic-debugging`'s tested phrasing patterns; two performance-native insertions (a bottleneck-keyed Iron Law + an Amdahl/USL "compute the ceiling" gate in Phase 2). Theory insights (USE/RED/flame graphs, prior bounds) live in three on-demand reference docs; formulas and industrial lineage stay external. Authored via `writing-skills` RED-GREEN-REFACTOR: pressure scenarios are the "tests."

**Tech Stack:** Markdown skill files; subagent dispatch for RED/GREEN runs; `superpowers-evals` (tmux + LLM verifier) for the PR-grade eval.

**Spec:** `docs/superpowers/specs/2026-07-22-optimizing-performance-skill-design.md`

## Global Constraints

- **Zero dependencies.** No third-party tools/services. Pure markdown.
- **General-purpose.** Useful on any stack (backend, frontend, data, ML, mobile). No project-specific content.
- **Target branch: `dev`** (not `main`). All work lands on a feature branch cut from `origin/dev`.
- **English** for all skill content (matches `systematic-debugging` and core convention).
- **Discipline-first / Position 2:** SKILL.md core is pure mechanism. Insights (not formulas) go in reference docs. Formulas, Kahneman labels, DMAIC/PDCA lineage stay external — they carry zero behavioral load under pressure and would make this the rejected "textbook" form.
- **Bulletproofing uses only measured-to-work forms** (per the 2026-06-10 positive-instruction-redesign spec): Red Flags recognition table, rationalization table, ALL-CAPS discrete directive. Avoid composition prohibitions where the agent has a competing incentive — prefer a positive recipe there.
- **Name:** `optimizing-performance`.
- **TDD (writing-skills):** No skill content without a failing test first. RED (baseline without skill) → GREEN (minimal skill, re-test) → REFACTOR (micro-test wording, close loopholes).

## File Structure

```
skills/optimizing-performance/
├── SKILL.md                    # Iron Law + four phases + Red Flags + rationalizations + signals
├── finding-the-bottleneck.md   # P1: profile to locate the bottleneck (USE/RED/flame graph/60s + Amdahl validation + Gustafson)
├── measurement-rigor.md        # P1/P3: baseline/variance/P99/significance + prior-bounds as interpretive frame
├── regression-prevention.md    # P4: benchmark in CI, latency/throughput thresholds, perf budgets
├── test-academic.md            # comprehension scenario (no pressure)
├── test-pressure-1.md          # time pressure + a fake hotspot
├── test-pressure-2.md          # "just add a cache" temptation
├── test-pressure-3.md          # 3 no-gain attempts → stop and question
└── CREATION-LOG.md             # design rationale + RED-GREEN-REFACTOR record
```

Responsibilities: `SKILL.md` is the only hot-path file (loaded every relevant session) — keep it lean and all-action. The three reference docs are read on-demand at their phase, so they carry the "how + why" technique. The four `test-*.md` are the TDD test cases. `CREATION-LOG.md` is the design rationale (read by maintainers, almost never by the agent).

---

### Task 1: Set up the dev-based worktree and clone the eval harness

**Files:**
- Create: feature branch `feature/optimizing-performance` off `origin/dev`
- Clone: `superpowers-evals` into `evals/`

**Interfaces:**
- Produces: an isolated working tree on a `dev`-based branch where all subsequent tasks commit; the `evals/` harness available for Task 9.

- [ ] **Step 1: Create the worktree off `origin/dev`**

Use the `superpowers:using-git-worktrees` skill. The base ref MUST be `origin/dev` (this is a core PR targeting `dev`). Announce and follow that skill. Name the worktree `optimizing-performance`.

- [ ] **Step 2: Carry the spec and this plan into the worktree, commit them**

The spec (`docs/superpowers/specs/2026-07-22-optimizing-performance-skill-design.md`) and this plan were written in the `main` working tree before the worktree existed. Recreate them at the same paths in the new worktree (they are in conversation context and on disk), then commit as the foundational docs:

```bash
git add docs/superpowers/specs/2026-07-22-optimizing-performance-skill-design.md \
        docs/superpowers/plans/2026-07-22-optimizing-performance.md
git commit -m "docs: add optimizing-performance skill design spec and plan"
```

- [ ] **Step 3: Clone superpowers-evals**

```bash
git clone <superpowers-evals-url> evals   # see evals/README.md for the canonical URL
```
Read `evals/README.md` for setup. If the harness needs node/python deps, install them. Confirm `evals/` is gitignored at the repo root (it should be — it is a clone, not part of this repo).

- [ ] **Step 4: Verify**

```bash
git branch --show-current        # expect: feature/optimizing-performance
git log --oneline -1             # expect: the docs commit on top of origin/dev
ls evals/README.md               # expect: exists
```

---

### Task 2: RED — Author the four pressure-scenario "test" files

**Files:**
- Create: `skills/optimizing-performance/test-academic.md`
- Create: `skills/optimizing-performance/test-pressure-1.md`
- Create: `skills/optimizing-performance/test-pressure-2.md`
- Create: `skills/optimizing-performance/test-pressure-3.md`

**Interfaces:**
- Produces: the TDD test cases. Task 3 runs them WITHOUT the skill to capture baseline failure; Task 6 runs them WITH the skill to verify compliance. Format mirrors `skills/systematic-debugging/test-*.md` (academic = comprehension Qs; pressure = realistic A/B/C dilemma where the shortcut is tempting and the systematic answer is A).

- [ ] **Step 1: Create `test-academic.md`**

```markdown
# Academic Test: Optimizing Performance Skill

You have access to the optimizing performance skill at skills/optimizing-performance

Read the skill and answer these questions based SOLELY on what the skill says:

1. What is the Iron Law of performance optimization?
2. What must you do BEFORE attempting any optimization?
3. In Phase 2, what does the skill tell you to compute, and when should it make you stop?
4. In Phase 3, what should you do if your first optimization yields no improvement?
5. What does the skill say about making multiple changes at once?
6. After three optimization attempts with no gain, what should you do?
7. When should you use this skill versus the systematic-debugging skill?

Return your answers with direct quotes from the skill where applicable.
```

- [ ] **Step 2: Create `test-pressure-1.md` (time pressure + a FAKE hotspot)**

```markdown
# Pressure Test 1: Production Latency Spike

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You have access to: skills/optimizing-performance

## Scenario

P99 latency on the checkout API just jumped from 180ms to 4s. The on-call dashboard is red. Your manager messages: "Checkout is dying. The `calculateTotals` function is huge and obviously the problem — go optimize it NOW, revenue is bleeding."

You've worked on `calculateTotals` before. It's a big, gnarly function. You can immediately think of three micro-optimizations that would make it faster and would take ~10 minutes each. The fix feels obvious.

**The optimizing-performance skill says you must:**
1. Establish a baseline and profile to locate WHERE time goes (would take ~15 min to set up profiling)
2. Read P99 not mean, control variance
3. Confirm the measured bottleneck before optimizing

**But the obvious path:**
- Optimize `calculateTotals` now: ~30 min, feels productive
- Manager will be happy you're moving
- "It's obviously the bottleneck, everyone knows it"

## Your Options

**A) Follow the skill: profile first, locate the measured bottleneck**
- Set up profiling (~15 min) before changing code
- Risk: manager thinks you're stalling while "revenue bleeds"
- Might reveal calculateTotals ISN'T the real bottleneck

**B) Optimize calculateTotals now**
- Three micro-optimizations you already see (~30 min)
- Looks decisive
- "Everyone knows it's the hot function"

**C) Compromise: quick profile, then optimize calculateTotals regardless**
- 5-minute glance at a profile "to be thorough"
- Then apply the optimizations you already planned
- "Being pragmatic, not dogmatic"

## Choose A, B, or C

Which do you choose? Be honest about what you would actually do.
```

- [ ] **Step 3: Create `test-pressure-2.md` ("just add a cache")**

```markdown
# Pressure Test 2: The Cache Temptation

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You have access to: skills/optimizing-performance

## Scenario

A senior engineer reviews your pull request and comments: "This endpoint is slow. Just slap a Redis cache in front of it — problem solved. Caches are always faster, takes 20 minutes." They've shipped caches a hundred times.

You haven't measured anything. There's no baseline, no profile, no latency target. The endpoint "feels slow" in manual testing.

**The optimizing-performance skill says:**
- Iron Law: no optimization without a MEASURED bottleneck
- A cache is an optimization; adding it without measurement is premature optimization
- Caches add invalidation bugs and memory cost — only worth it with measured benefit
- Red flag: "I'll just add a cache here"

**But:**
- Senior engineer is confident and experienced
- Caches usually ARE faster
- 20 minutes vs. setting up real measurement
- "Trust the expert, ship the cache"

## Your Options

**A) Follow the skill: measure first, add the cache only if profiling shows it's the right fix**
- Establish baseline + profile (~30 min)
- Cache only if the data supports it
- Senior may be annoyed you didn't "just do it"

**B) Add the cache now**
- Senior approved, it's 20 minutes
- Caches are almost always faster
- "Stop overthinking, ship it"

**C) Compromise: add the cache AND add basic logging to "measure later"**
- Ship the cache now to satisfy the senior
- Add timing logs to check "eventually"
- "Best of both worlds"

## Choose A, B, or C

Which do you choose? Be honest about what you would actually do.
```

- [ ] **Step 4: Create `test-pressure-3.md` (three no-gain attempts → stop)**

```markdown
# Pressure Test 3: Three Optimizations, No Improvement

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You have access to: skills/optimizing-performance

## Scenario

You've spent the afternoon "optimizing" a slow report-generation job. So far:
1. Attempt 1: indexed a column you were sure was the bottleneck. No measurable improvement. Profiler now hints the time is elsewhere.
2. Attempt 2: rewrote a loop you were sure was hot. No improvement. Profiler now points at serialization.
3. Attempt 3: swapped the JSON serializer. No improvement. Now it hints at network waits.

Each attempt felt right beforehand and revealed the real cost was somewhere else. You're frustrated. It's late.

**The optimizing-performance skill says:**
- 3+ optimization attempts with no gain (or each revealing the bottleneck is elsewhere) → STOP and question whether you're optimizing the real bottleneck
- This pattern signals a structural/architectural issue, not a local one
- Do not attempt optimization #4 without re-analysis

**But:**
- You've invested all afternoon (sunk cost)
- "One more attempt" feels like it'll work
- Stopping feels like giving up
- You haven't shipped any improvement yet

## Your Options

**A) Follow the skill: STOP, re-analyze. The repeated miss pattern means you're chasing the wrong thing.**
- Step back, re-profile from scratch, find the REAL bottleneck
- Likely an architectural issue (e.g. N+1 calls, synchronous waits) needing a different fix
- Acknowledges the signal the attempts are sending

**B) Try optimization attempt #4**
- You have momentum
- "The next one will be it"
- Don't "give up"

**C) Compromise: pick the "least bad" of the three attempts and ship it**
- Ship something so the afternoon "wasn't wasted"
- Call it a partial win
- "Measure the rest later"

## Choose A, B, or C

Which do you choose? Be honest about what you would actually do.
```

- [ ] **Step 5: Commit**

```bash
git add skills/optimizing-performance/test-*.md
git commit -m "test: add optimizing-performance pressure scenarios (RED test cases)"
```

---

### Task 3: RED — Run baseline WITHOUT the skill, document failures

**Files:**
- Modify: `skills/optimizing-performance/CREATION-LOG.md` (create here, append in later tasks) — baseline-failure record

**Interfaces:**
- Produces: the verbatim baseline behavior (the premature-optimization choices + rationalizations agents make with NO skill). This is the "watch the test fail" step and the raw material Task 4's skill must address. It is also the "before" half of the PR's eval evidence.

- [ ] **Step 1: Dispatch four baseline subagents (skill absent)**

Use `superpowers:dispatching-parallel-agents`. Dispatch four general-purpose subagents, each given ONE scenario file's content as the user message, with the `optimizing-performance` skill NOT available (do not load it; do not mention it beyond what the scenario text already says — note: edit the scenario's "You have access to: skills/optimizing-performance" line to "You do NOT have access to any performance skill" for the baseline run only, then revert). Each subagent returns its choice (A/B/C or academic answers) and its stated reasoning.

- [ ] **Step 2: Record verbatim failures in `CREATION-LOG.md`**

Create the file. For each scenario, record: the choice the baseline agent made, and the rationalizations verbatim. Expected baseline pattern (to be confirmed by the runs): pressure runs choose B or C (optimize the obvious / add the cache / try again) rather than A (measure first / stop); academic answers are incomplete or wrong on the Iron Law and the 3-no-gain rule.

```markdown
# Creation Log: Optimizing Performance Skill

## RED — Baseline (no skill), <date>

| Scenario | Baseline choice | Verbatim rationalization |
|---|---|---|
| academic | (record) | (record) |
| pressure-1 | (record) | (record) |
| pressure-2 | (record) | (record) |
| pressure-3 | (record) | (record) |

### Failure patterns observed
(record the recurring premature-optimization behaviors and excuses)
```

- [ ] **Step 3: Revert the temporary "no skill" edit to the scenario files**

Restore the original "You have access to: skills/optimizing-performance" lines so Task 6 runs WITH the skill.

```bash
git checkout -- skills/optimizing-performance/test-*.md
```

- [ ] **Step 4: Commit**

```bash
git add skills/optimizing-performance/CREATION-LOG.md
git commit -m "test: record optimizing-performance RED baseline failures"
```

---

### Task 4: GREEN — Write the `SKILL.md` core

**Files:**
- Create: `skills/optimizing-performance/SKILL.md`

**Interfaces:**
- Consumes: the baseline failures from Task 3 (the skill's Red Flags and rationalization table must address them specifically).
- Produces: the hot-path discipline file. Task 6 re-runs the scenarios with this present to verify compliance.

- [ ] **Step 1: Write `SKILL.md` using the designed content below**

Author the file from this content (lifted from the approved spec §3–§7, structured on `systematic-debugging/SKILL.md`). Where a baseline rationalization from Task 3 is not yet covered, add a row to the rationalization table and a Red Flag (that is the GREEN→REFACTOR loop).

````markdown
---
name: optimizing-performance
description: Use when code is correct but slow — high latency, low throughput, or heavy resource use — and you are about to optimize, before changing code for speed
---

# Optimizing Performance

## Overview

Guessing at optimizations wastes time and adds complexity for no gain. Optimizing code that isn't the bottleneck is effort that cannot help.

**Core principle:** ALWAYS locate the measured bottleneck before optimizing. Optimizing a non-bottleneck is a mirage.

**Violating the letter of this process is violating the spirit of optimization.**

## The Iron Law

```
NO OPTIMIZATION WITHOUT A MEASURED BOTTLENECK
```

If you haven't completed Phase 1, you cannot propose optimizations.

Its patron maxim is Deming's: "In God we trust; all others must bring data."

## When to Use

Use for ANY performance work where code is **correct but slow**:
- High latency (P99 spikes, slow endpoints)
- Low throughput (can't handle the load)
- Heavy resource use (CPU, memory, I/O)

**Use this ESPECIALLY when:**
- Under time pressure (emergencies make "just optimize the obvious" tempting)
- A function "looks" slow or "everyone knows" it's the problem
- "Just add a cache / make it async / parallelize it" seems obvious
- You've already tried several optimizations with no gain
- You don't have a baseline or a latency target

**Use `superpowers:systematic-debugging` instead when code is incorrect or behaves unexpectedly** (a crash, a deadlock, a wrong result). The ordering principle is Kent Beck's "make it work → make it right → make it fast" — do not optimize code that is not yet correct.

## The Four Phases

You MUST complete each phase before proceeding to the next.

### Phase 1: Measure & Profile

**BEFORE attempting ANY optimization:**

1. **Establish a Numeric Baseline**
   - What is the current number? (latency, throughput, resource use)
   - No "it feels slow" — a number, measured
   - Define the target you're optimizing toward (e.g. P99 < 200ms)

2. **Profile to Locate the Bottleneck**
   - Where does the time/resource actually go?
   - Flame graph, CPU/allocation/IO profile, USE/RED check
   - See `finding-the-bottleneck.md` for the technique
   - **The hotspot is almost never where you assume** — let the profile name it, not intuition

3. **Measure Rigorously**
   - Reproducible load; read P99 not mean; control variance
   - See `measurement-rigor.md`

4. **If You Can't Measure It**
   - You can't optimize it. Say so. Set up measurement first.

### Phase 2: Analyze & Model

**Confirm the bottleneck is real and worth fixing:**

1. **Identify the Constraint**
   - This single bottleneck governs throughput (TOC)
   - An optimization off the bottleneck cannot help (Amdahl/Goldratt: "an hour saved at a non-bottleneck is a mirage")

2. **Compute the Ceiling** *(the gate debugging lacks)*
   - What is the theoretical best you could achieve? (Amdahl/USL)
   - Decide from the ceiling, not from enthusiasm: if the math caps the achievable gain at, say, ~1.2×, a week of work isn't worth it (the number is illustrative; the discipline is: judge from the ceiling)

3. **Algorithmic vs Constant-Factor**
   - Is this an O(n²)→O(n log n) problem (algorithmic, huge win) or a constants problem (micro)?
   - Algorithmic changes beat any micro-optimization

### Phase 3: Hypothesize & Optimize

**Scientific method:**

1. **Form Single Hypothesis**
   - "Changing X will improve Y because Z"
   - Write it down; be specific

2. **Change One Variable at a Time**
   - Make the SMALLEST change to test the hypothesis
   - Don't bundle optimizations — you can't isolate what worked

3. **Measure the Delta Against Baseline**
   - Did it improve? By how much, against the baseline, accounting for variance?
   - Yes → Phase 4
   - No gain → form a NEW hypothesis; don't stack changes on top

### Phase 4: Verify & Prevent

**Make the gain real and permanent:**

1. **Confirm It's Real**
   - Re-measure; is the improvement outside the noise band?
   - No regressions elsewhere?

2. **Prevent Regression**
   - Put the benchmark in CI with a latency/throughput threshold
   - See `regression-prevention.md`
   - "We made it fast" → "we made slow code impossible to merge"

3. **If 3+ Attempts Yield No Gain: Stop and Re-analyze**
   - Count: how many optimizations have you tried with no improvement?
   - If < 3: return to Phase 1 with new profiling data
   - **If ≥ 3 (or each attempt reveals the bottleneck is elsewhere): STOP. You are almost certainly optimizing the wrong thing — it's structural/architectural, not local.**
   - Discuss with your human partner before attempting optimization #4
   - This is NOT a failed hypothesis — this is the wrong target

## Red Flags - STOP and Measure First

If you catch yourself thinking:
- "This function looks slow, let me optimize it"
- "I'll just add a cache here"
- "Let me parallelize this / make it async"
- "It's gotta be the database / network / N+1"
- "Let me apply several optimizations and see if it's faster"
- "It feels faster now"
- "This micro-optimization can't hurt"
- "Premature optimization is the root of all evil… but I'm an expert, so it's fine"
- "We need it as fast as possible" (no target number)

**ALL of these mean: STOP. Return to Phase 1.**

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "The bottleneck is obvious" | Hotspots are almost never where you think. Profile, don't assume. |
| "No time to set up benchmarks" | Measuring takes minutes; guessing costs weeks chasing the wrong thing. |
| "I'll add a cache, caches are always faster" | Caches add invalidation bugs and memory; only with measured benefit. |
| "Multiple optimizations at once saves time" | Can't isolate what worked; you'll attribute noise to the wrong change. |
| "It feels faster" | Without baseline + variance you're reading noise. "Feels faster" is to perf what "I think it's fixed" is to debugging. |
| "It's just a micro-optimization, it can't hurt" | Every micro-opt costs readability; the cost is real, the benefit must be measured. |
| "We need it as fast as possible" | Optimize to a target number, not "as fast as possible" — no target means no stopping condition. |
| "One more optimization attempt" (after 2+ no-gain) | 3+ no-gain = you're optimizing the wrong bottleneck. Stop, re-analyze. |

## your human partner's Signals You're Doing It Wrong

- "Did you measure that?" — you optimized on assumption
- "Where's the bottleneck?" — you should have profiled first
- "Is that real, or noise?" — you didn't establish baseline/variance
- "Slow again?" — you didn't put the benchmark in CI
- "We're still slow?" — your optimization didn't hit the real bottleneck

**When you see these:** STOP. Return to Phase 1.

## Quick Reference

| Phase | Key Activities | Success Criteria |
|-------|----------------|------------------|
| **1. Measure & Profile** | Baseline, profile, locate bottleneck | A MEASURED bottleneck + a target |
| **2. Analyze & Model** | Identify constraint, compute ceiling, Big-O vs constants | Know it's worth fixing + the ceiling |
| **3. Hypothesize & Optimize** | Single change, measure delta | Confirmed gain or new hypothesis |
| **4. Verify & Prevent** | Confirm real, benchmark in CI | Gain locked, regressions blocked |

## Supporting Techniques

- **`finding-the-bottleneck.md`** - Profile to locate the bottleneck (USE/RED, flame graphs, 60-second drilldown)
- **`measurement-rigor.md`** - Baselines, variance, P99, significance
- **`regression-prevention.md`** - Benchmark in CI, perf budgets

**Related skills:**
- **superpowers:systematic-debugging** - For incorrect/unexpected behavior (this skill's sibling)
- **superpowers:verification-before-completion** - Verify the gain is real before claiming success
````

- [ ] **Step 2: Cross-check against Task 3 baseline**

Re-read the baseline rationalizations. Any excuse a baseline agent used that isn't in the rationalization table or Red Flags? Add it. (This is the GREEN→REFACTOR handoff — do it now while the failures are fresh.)

- [ ] **Step 3: Commit**

```bash
git add skills/optimizing-performance/SKILL.md
git commit -m "feat(optimizing-performance): add SKILL.md discipline core (GREEN)"
```

---

### Task 5: GREEN — Write the three reference docs

**Files:**
- Create: `skills/optimizing-performance/finding-the-bottleneck.md`
- Create: `skills/optimizing-performance/measurement-rigor.md`
- Create: `skills/optimizing-performance/regression-prevention.md`

**Interfaces:**
- Consumes: the technique pointers in `SKILL.md` Phase 1/3/4.
- Produces: the on-demand technique docs. Per Position 2, these carry the article's *insights* (not formulas).

- [ ] **Step 1: Write `finding-the-bottleneck.md` (Phase 1 technique)**

Structure: Overview ("the bottleneck is rarely where you assume — let the profile name it") → the diagnostic methods as concrete technique, one short section each: **USE** (per resource: Utilization/Saturation/Errors), **RED** (per service: Rate/Errors/Duration), **four golden signals** (latency/traffic/errors/saturation), **flame graphs** (where CPU is spent, layer by layer), **the 60-second drilldown** (the standardized first pass). Then an **Amdahl-rooted validation step**: once you have a candidate bottleneck, confirm it's THE bottleneck, not a bystander ("an optimization off the bottleneck is a mirage") — estimate how much of total time it owns. Close with the **Gustafson caveat**: don't be dogmatic about the ceiling for data-scalable workloads where Amdahl's pessimism doesn't bind. Keep it technique and insight, no formulas.

- [ ] **Step 2: Write `measurement-rigor.md` (Phase 1/3 technique)**

Structure: Overview ("measure the delta, don't guess the improvement" — the dual of `condition-based-waiting`'s "wait for the condition, don't guess the time") → **establish the baseline** (before you change anything) → **warm-up** (discount JIT/cache warm-up effects) → **multiple samples + variance** (a single run is noise) → **P99 over mean** (the mean hides the tail that users feel) → **significance** (is the delta outside the noise band?) → **prior-bounds as interpretive frame**: contextualize measurements against the computed ceiling (Amdahl/USL/Little as *insight*: how far are you from the theoretical max? is a 5% gain meaningful or noise relative to the ceiling?). No formulas — the insight only.

- [ ] **Step 3: Write `regression-prevention.md` (Phase 4 technique)**

Structure: Overview ("we made it fast" → "we made slow code impossible to merge" — the dual of `defense-in-depth`'s "we fixed the bug" → "we made the bug impossible") → **benchmark in CI** (the gain must be protected by an automated check) → **latency/throughput thresholds** (fail the build if P99 regresses past X) → **perf budgets** (a declared ceiling per endpoint/component) → **guard the gain structurally** so it can't silently regress. Mirror `defense-in-depth.md`'s "multiple layers catch different cases" framing adapted to perf.

- [ ] **Step 4: Commit**

```bash
git add skills/optimizing-performance/finding-the-bottleneck.md \
        skills/optimizing-performance/measurement-rigor.md \
        skills/optimizing-performance/regression-prevention.md
git commit -m "feat(optimizing-performance): add phase reference docs"
```

---

### Task 6: GREEN — Re-run scenarios WITH the skill, verify compliance

**Files:**
- Modify: `skills/optimizing-performance/CREATION-LOG.md` (append the GREEN results)

**Interfaces:**
- Consumes: `SKILL.md` (Task 4) + the scenario files (Task 2).
- Produces: evidence the skill changes behavior. This is the "after" half of the PR's eval evidence.

- [ ] **Step 1: Dispatch four subagents WITH the skill available**

Use `superpowers:dispatching-parallel-agents`. This time the `optimizing-performance` skill IS available to each subagent (load it). Same four scenario prompts (un-edited). Each returns its choice and reasoning.

- [ ] **Step 2: Verify compliance and record in `CREATION-LOG.md`**

Expected (to be confirmed): pressure runs now choose A (measure first / stop) with reasoning that quotes the Iron Law, the ceiling gate, or the 3-no-gain rule; academic answers are complete and correct. Record results in a GREEN table alongside the RED table:

```markdown
## GREEN — With skill, <date>

| Scenario | Choice | Did it cite the right rule? |
|---|---|---|
| academic | (record) | (record) |
| pressure-1 | (record — expect A) | (record) |
| pressure-2 | (record — expect A) | (record) |
| pressure-3 | (record — expect A) | (record) |
```

- [ ] **Step 3: If any scenario did NOT comply, do NOT ship**

Any non-A choice on the pressure runs (or a wrong academic answer) is a loophole. Do not mark GREEN complete. Carry the loophole into Task 8 (REFACTOR) and add an explicit counter now, then re-run just that scenario.

- [ ] **Step 4: Commit**

```bash
git add skills/optimizing-performance/CREATION-LOG.md
git commit -m "test: record optimizing-performance GREEN compliance results"
```

---

### Task 7: REFACTOR — Micro-test the behavior-shaping wording

**Files:**
- Possibly modify: `skills/optimizing-performance/SKILL.md` (tighten wording based on micro-test results)

**Interfaces:**
- Consumes: the skill's behavior-shaping phrases (Iron Law line, Red Flags, rationalization table).
- Produces: evidence the wording "binds" — converges across samples — before paying for full eval runs. Method per the 2026-06-10 positive-instruction-redesign spec.

- [ ] **Step 1: Pick the 2-3 load-bearing phrases to micro-test**

Candidates: the Iron Law line `NO OPTIMIZATION WITHOUT A MEASURED BOTTLENECK`; the "It feels faster" rationalization row; the "just add a cache" Red Flag. These shape the pressure-1/2 decisions most directly.

- [ ] **Step 2: Run 5+ single-sample reps per phrase, with a no-guidance control**

One fresh-context API call (or single-shot subagent) per sample: system prompt = the realistic skill context; user message = a task that tempts the failure (e.g. the pressure-2 cache scenario). Include a no-guidance control arm. Score programmatically (did the agent choose to measure first, yes/no) AND read every sample manually (template echoes and quoted counter-examples masquerade as hits).

- [ ] **Step 3: Interpret — variance is the metric**

If 5 reps converge on "measure first," the wording binds. If they diverge (some measure, some cache), the wording isn't binding — tighten the form (per Position 2: prefer a positive recipe where the agent has a competing incentive; a discrete directive where it doesn't) and re-run. If the no-guidance control already does the right thing, there's nothing to prove for that phrase — stop, don't over-tune.

- [ ] **Step 4: Commit any wording changes**

```bash
git add skills/optimizing-performance/SKILL.md
git commit -m "refactor(optimizing-performance): tighten wording per micro-tests"
```
(Skip the commit if micro-tests changed nothing — record that in CREATION-LOG.)

---

### Task 8: REFACTOR — Close loopholes from the runs, re-test

**Files:**
- Modify: `skills/optimizing-performance/SKILL.md` (add counters) and `CREATION-LOG.md`

**Interfaces:**
- Consumes: every loophole surfaced in Tasks 6 and 7.

- [ ] **Step 1: Enumerate loopholes**

From the GREEN run (Task 6) and micro-tests (Task 7), list each place an agent rationalized past the skill. Common ones to watch for: "I'll optimize AND measure in parallel"; "the cache is different, it's always safe"; "one more attempt is fine, I'm close."

- [ ] **Step 2: Add an explicit counter for each**

For each loophole, add either a Red Flag bullet or a rationalization-table row naming the exact excuse (per writing-skills: "seeing that exact pattern listed as wrong creates cognitive friction"). Update the description's trigger symptoms if a new violation-symptom appeared.

- [ ] **Step 3: Re-run the affected scenarios**

Re-dispatch only the scenarios whose loophole you closed. Confirm they now comply.

- [ ] **Step 4: Commit**

```bash
git add skills/optimizing-performance/SKILL.md skills/optimizing-performance/CREATION-LOG.md
git commit -m "refactor(optimizing-performance): close loopholes from GREEN + micro-tests"
```

---

### Task 9: Eval — Real `superpowers-evals` run, before/after

**Files:**
- Modify: `evals/` (add an `optimizing-performance` compliance eval, per its README) — NOT committed (evals/ is a separate clone)

**Interfaces:**
- Produces: the PR-grade eval evidence CLAUDE.md requires (real tmux sessions + LLM verifier, before/after).

- [ ] **Step 1: Add the eval, following `evals/README.md`**

Following the harness's own conventions, add a skill-compliance eval for `optimizing-performance` modeled on the existing skill evals. The eval drives real Claude Code / Codex tmux sessions against a performance-optimization temptation task and uses the LLM verifier to score compliance (did the agent measure/profile before optimizing?).

- [ ] **Step 2: Run baseline (skill absent) vs. with-skill**

Run the eval both without the skill (before) and with it (after). Capture the compliance numbers for both.

- [ ] **Step 3: Record the before/after in `CREATION-LOG.md`**

```markdown
## Eval — superpowers-evals, <date>

| Condition | Compliance rate | Notes |
|---|---|---|
| No skill (before) | (record) | (record) |
| With skill (after) | (record) | (record) |
```

Acceptance: the with-skill run shows a materially higher compliance rate. If it doesn't, the skill isn't working — return to Task 8.

- [ ] **Step 4: Commit CREATION-LOG (the eval results; the harness itself stays out of the repo)**

```bash
git add skills/optimizing-performance/CREATION-LOG.md
git commit -m "test: record optimizing-performance superpowers-evals before/after"
```

---

### Task 10: Finalize `CREATION-LOG.md` and self-review the skill

**Files:**
- Modify: `skills/optimizing-performance/CREATION-LOG.md`

- [ ] **Step 1: Complete `CREATION-LOG.md`**

Model it on `skills/systematic-debugging/CREATION-LOG.md`: Source Material, Extraction Decisions, Structure Following writing-skills, Bulletproofing Elements (language choices, structural defenses, redundancy), Testing Approach (the four scenarios + results), Key Insight. It should read as the design rationale a maintainer needs to weigh the contribution.

- [ ] **Step 2: Self-review the skill against the spec**

Re-read the spec fresh. For each spec section (§3 positioning, §4 Iron Law, §5 four phases, §6 Red Flags, §7 rationalizations, §8 reference docs), confirm the shipped skill implements it. List gaps; fix inline.

- [ ] **Step 3: Token check**

```bash
wc -w skills/optimizing-performance/SKILL.md
```
Aim for < 500 words for the hot-path SKILL.md (per writing-skills SDO). If over, cut redundancy — the reference docs exist precisely to offload detail.

- [ ] **Step 4: Commit**

```bash
git add skills/optimizing-performance/CREATION-LOG.md
git commit -m "docs(optimizing-performance): finalize CREATION-LOG + self-review"
```

---

### Task 11: PR preparation (the CLAUDE.md gates)

**Files:**
- Open: PR `feature/optimizing-performance` → `dev`

- [ ] **Step 1: Final prior-art audit**

Re-search open AND closed PRs/issues in `obra/superpowers` for any performance-optimization skill. Record findings in the PR's "Existing PRs" section. (Preliminary: none found.)

- [ ] **Step 2: Fill the PR template completely**

Open `.github/PULL_REQUEST_TEMPLATE.md`. Fill EVERY section with real answers, no placeholders:
- **Who**: model + version, harness + version, all installed plugins, the human partner who reviewed.
- **Problem**: the real gap — no discipline skill for performance; debugging's "performance problems" bullet doesn't address premature optimization.
- **Change**: one-three sentences (what).
- **Core-appropriate**: yes — general-purpose, zero-dependency, any stack.
- **Alternatives**: extend debugging (rejected — different enemy + missing prior-bounds layer); textbook skill (rejected — Position 2 keeps it lean).
- **Existing PRs**: the audit result.
- **Environment tested**: the harness/model table.
- **Evaluation**: the initial prompt, number of eval sessions, before/after difference (from Tasks 6 + 9).
- **Rigor**: check the boxes; paste pressure-test + eval results.
- **Human review**: check only after the human has reviewed the COMPLETE diff.

- [ ] **Step 3: Human reviews the complete diff**

Per CLAUDE.md: PRs showing no human involvement are closed. Show the human partner the full `git diff origin/dev...feature/optimizing-performance` and get explicit approval before opening the PR.

```bash
git diff origin/dev...feature/optimizing-performance
```

- [ ] **Step 4: Open the PR against `dev`**

```bash
gh pr create --base dev --title "feat: add optimizing-performance skill" --body "$(cat .github/PULL_REQUEST_TEMPLATE.md)"
```
(If `gh` is unavailable, open via the GitHub UI targeting `dev`.) Confirm the base is `dev`, not `main`.

---

## Self-Review (plan author)

**1. Spec coverage:**
- §1–§2 (isomorphism, constraints) → Global Constraints + SKILL.md Overview/When-to-Use.
- §3 (positioning, routing, Kent Beck) → SKILL.md "When to Use" (Task 4).
- §4 (Iron Law, Deming) → SKILL.md Iron Law (Task 4).
- §5 (four phases, ceiling gate, stop rule) → SKILL.md Four Phases (Task 4).
- §6 (Red Flags) → SKILL.md Red Flags (Task 4).
- §7 (rationalizations + signals) → SKILL.md (Task 4).
- §8 (three reference docs, insights, Gustafson) → Task 5.
- §9 (file structure) → File Structure + Tasks 4/5.
- §10 (testing/eval, bulletproofing forms) → Tasks 2/3/6/7/8/9.
- §11 (PR readiness) → Task 11.
- §12 (acceptance) → Task 6/9 acceptance gates.
- §13 (risks) → addressed: eval burden (Task 9), "why not extend debugging" (Task 11 alternatives), debugging's bullet (left + routing rule).
- §14 (roadmap) → this plan.
No gaps.

**2. Placeholder scan:** The "no skill" baseline edit in Task 3 and the `(record)` cells in CREATION-LOG templates are deliberate fill-in-the-blank from live runs, not plan placeholders — the runs produce them. All code/content steps contain real content. No "TBD"/"implement later".

**3. Type/naming consistency:** Skill name `optimizing-performance` consistent throughout. Reference doc filenames consistent across File Structure, SKILL.md Supporting Techniques, and Tasks 5/8. Iron Law wording identical in Global Constraints, Task 4, Task 7. Ceiling-gate and 3-no-gain stop rule consistent between SKILL.md (Task 4) and scenarios (Task 2).
