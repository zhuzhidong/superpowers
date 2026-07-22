# `optimizing-performance` Skill — Design Spec

**Status:** Proposed (design only; skill content to be written and validated via `superpowers:writing-skills` TDD before any PR)
**Target:** `dev` branch, core library contribution
**Driver:** `systematic-debugging` is the proven discipline skill for *correctness* failures. There is no sibling discipline skill for *performance* work — yet performance has a symmetric-but-distinct failure mode (premature optimization / optimizing non-bottlenecks) that debugging's "find the root cause" frame does not address, plus a prior-bounds layer debugging lacks entirely.

## 1. Context: the isomorphism, and the gap

Performance optimization is the dual of systematic debugging. They share one backbone — *measure-first → locate the bottleneck/root-cause → control variables → understand before acting* — but invert along two axes:

| Dimension | systematic-debugging | optimizing-performance |
|---|---|---|
| Target | Correctness (a bug) | Throughput / latency / resources |
| Enemy (failure mode) | Fixing the symptom (`fix at symptom`) | **Premature optimization / optimizing non-bottlenecks** |
| Iron Law | No fix without root-cause investigation | **No optimization without a measured bottleneck** |
| Counter-intuitive axis | Error point ≠ root cause | **Hotspot ≠ the hotspot you think** |
| Unique layer the other lacks | — | **Prior bounds** (Amdahl / USL / Little): compute the ceiling *before* touching code |

**The gap:** `systematic-debugging/SKILL.md` lists "Performance problems" under "When to Use," but treats performance as just another bug to root-cause. It has no answer for the actual performance failure modes — optimizing a suspected-but-unmeasured hotspot, optimizing a non-bottleneck (a mirage, per Goldratt/Amdahl), or reading benchmark noise as a gain. These need a distinct discipline, not a bullet under debugging.

## 2. Decisions and constraints

| Decision | Value | Rationale |
|---|---|---|
| Deployment | Core PR to `dev` | Contributor's choice; triggers full CLAUDE.md bar |
| Scope | General-purpose, any stack | Required for core; "would this help someone on a completely different project?" → yes (backend, frontend, data, ML, mobile all have perf) |
| Dependencies | Zero | Core is zero-dependency by design |
| Center of gravity | **Discipline-first process**, not a performance textbook | Lowest-risk for core; mirrors the proven `systematic-debugging` shape; contributor explicitly rejected the "textbook" form |
| Structural approach | **B (methodology-native reorganization)**: reuse debugging's *tested* discipline skeleton, reorganize emphasis around performance's two native inversions | Not a translation (rejected A); not a taxonomy front-door (rejected C — risks textbook trap) |
| Name | `optimizing-performance` | Verb-first gerund, SDO-compliant; clear and general |

**Content placement (Position 2 — "medium distance" from the methodology article):** the SKILL.md core stays pure mechanism (Iron Law, phases, Red Flags, rationalizations) — no formulas, no cognitive-science labels, no industrial-lineage tables, which carry zero behavioral load under pressure and would make this the rejected "textbook" form. The article's *insights* (not its math) live in the reference docs, read on-demand. The article's *theory* (formulas, Kahneman framing, DMAIC/PDCA genealogy) stays external — the methodology article is the skill's companion treatise, exactly as the `systematic-debugging` analysis article is to that skill. Decision rule applied throughout: *if a piece of content changes what the agent DOES under pressure, it earns a place (as mechanism, in core or reference); if it only changes what it understands, it stays external.*

**The two performance-native insertions** (everything else is the tested debugging skeleton):

1. A sharper Iron Law keyed to *bottleneck location*, not just "measure first."
2. A new front-loaded gate debugging has no analog for: **"compute the ceiling before optimizing"** (Amdahl/USL as a *stop condition*).

## 3. Positioning: why a separate skill, not an extension of debugging

This is the strongest argument for the PR and must appear at the top of `SKILL.md`:

- **Different enemy.** Debugging fights symptom-patching; performance fights premature optimization. Same scientific-method backbone, different target.
- **Performance adds a layer debugging lacks:** prior bounds — you can compute the theoretical ceiling before writing a line, and use it as a stop condition.
- **Stricter measurement discipline.** Debugging needs "reproduce consistently"; performance needs baseline + variance + P99 + significance, or it reads noise as gain.

**Routing rule** (in `SKILL.md` "When to Use," prevents overlap/confusion with debugging):

- Code is **correct but slow** → `optimizing-performance` (e.g. legal O(n²) that's slow, high P99 latency, insufficient throughput).
- Code is **incorrect / unexpected** → `systematic-debugging` (e.g. a memory leak that crashes, a deadlock, a wrong result).

The ordering principle is Kent Beck's "make it work → make it right → make it fast" — performance work presupposes correctness; do not optimize code that is not yet correct. The two skills cross-reference each other and are declared siblings, not duplicates.

## 4. The Iron Law

Mirrors debugging's `NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST`:

```
NO OPTIMIZATION WITHOUT A MEASURED BOTTLENECK
```

The word **measured** is load-bearing (not generic "measure first"): it encodes Goldratt/Amdahl — *an optimization off the bottleneck is a mirage*. Its patron maxim is Deming's "In God we trust; all others must bring data." Companion anti-rationalization line, copied from debugging's tested phrasing: **"Violating the letter of this process is violating the spirit of optimization."**

## 5. The four phases (gated; methodology-native ordering)

Each phase must complete before the next. Same structure as debugging, but **Phase 2 is elevated** (where performance diverges from debugging), and the ceiling-computation gate is inserted:

| Phase | Debugging analog | Performance activity | Performance-unique gate |
|---|---|---|---|
| **P1 Measure & Profile** | Root-cause investigation | Establish a numeric baseline; profile to locate where time/resources go (flame graph, USE/RED); reproducible load; read P99 not mean; control variance | "The hotspot is almost never where you assume" — objective profile over intuition |
| **P2 Analyze & Model** *(elevated)* | Pattern analysis | Identify the constraint (TOC); distinguish algorithmic (Big-O) from constant-factor — algorithmic wins | **Ceiling gate:** compute the upper bound (Amdahl/USL), then judge whether the achievable gain justifies the work/risk — if the math caps you at, say, ~1.2×, a week of optimization is not worth it (the number is illustrative; the discipline is: decide *from the ceiling*, not from enthusiasm) |
| **P3 Hypothesize & Optimize** | Hypothesis & testing | Single change against baseline; "changing X will improve Y because Z"; one variable at a time; on no-gain, form a new hypothesis, don't stack | Control noise: warm-up, multiple samples, variance/significance |
| **P4 Verify & Prevent** | Implementation + defense-in-depth | Confirm the gain is real (not noise); no regressions elsewhere | Benchmark in CI + latency/throughput threshold → "we made it fast" → "we made slow code impossible to merge" |

**Stop rule** (symmetric to debugging's "≥3 failed fixes → question the architecture"): **≥3 optimization attempts with no gain, or each attempt revealing the bottleneck is actually elsewhere → STOP and question whether you are optimizing the real bottleneck** (likely structural/architectural, not locally fixable). Do not attempt optimization #4.

## 6. Red Flags — STOP and measure first

The performance dual of debugging's `Red Flags - STOP and Follow Process`, all targeting premature-optimization thoughts:

- "This function *looks* slow, let me optimize it" (optimizing a suspected, not measured, hotspot)
- "I'll just add a cache here" (caching before measuring — the canonical premature optimization)
- "Let me parallelize this / make it async" (parallelizing before finding the serial bottleneck — Amdahl says usually futile)
- "It's gotta be the database / network / N+1" (guessing the bottleneck)
- "Let me apply several optimizations and see if it's faster" (can't isolate what worked)
- "It *feels* faster now" (no baseline = reading noise as gain)
- "This micro-optimization can't hurt" (trades clarity for an unmeasured benefit)
- "Premature optimization is the root of all evil… but I'm an expert, so it's fine" (Jackson's Rule 2 trap)
- "We need it as fast as possible" (no target number defined)

**All → STOP. Return to Phase 1 (measure).**

## 7. Common Rationalizations + human-partner signals

| Excuse | Reality |
|---|---|
| "The bottleneck is obvious" | Hotspots are almost never where you think. Profile, don't assume. |
| "No time to set up benchmarks" | Measuring takes minutes; guessing costs weeks chasing the wrong thing. |
| "I'll add a cache, caches are always faster" | Caches add invalidation bugs and memory; only with measured benefit. |
| "Multiple optimizations at once saves time" | Can't isolate what worked; you'll attribute noise to the wrong change. |
| "It feels faster" | Without baseline + variance you're reading noise — "feels faster" is to perf what "I think it's fixed" is to debugging. |
| "It's just a micro-optimization, it can't hurt" | Every micro-opt costs readability; the cost is real, the benefit must be measured. |
| "We need it as fast as possible" | Optimize to a target number (P99 < 200ms), not "as fast as possible" — no target means no stopping condition. |
| "One more optimization attempt" (after 2+ no-gain) | 3+ no-gain = you're optimizing the wrong bottleneck. Stop, re-analyze. |

**Human-partner signals you're doing it wrong** (parallel to debugging's section):

- "Did you measure that?" → you optimized on assumption
- "Where's the bottleneck?" → you should have profiled first
- "Is that real, or noise?" → you didn't establish baseline/variance
- "Slow again?" → you didn't put the benchmark in CI
- "We're *still* slow?" → your optimization didn't hit the real bottleneck

## 8. Three reference docs (performance-native; mirror debugging's three)

Each is the technique arm for one phase — **not translated**, but the performance technique in its own right:

| New reference → phase | Mirrors (debugging) | Core principle (the duality) |
|---|---|---|
| `finding-the-bottleneck.md` → P1 | `root-cause-tracing.md` | Debugging traces backward through the call stack to where state first went wrong; performance traces time/resources to the layer that owns them. Carries the **diagnostic-method layer** as technique (not theory): USE per resource, RED per service, Google's four golden signals, flame graphs, the 60-second drilldown — plus an Amdahl-rooted *validation* step: confirm the candidate is THE bottleneck, not a bystander ("an optimization off the bottleneck is a mirage"). Includes Gustafson as the counter-example ceiling — don't be dogmatic for data-scalable workloads where Amdahl's pessimism doesn't bind. |
| `measurement-rigor.md` → P1/P3 | `condition-based-waiting.md` | Debugging: "wait for the condition, don't guess the time"; performance: "**measure the delta, don't guess the improvement**" — baseline before/after, warm-up, multiple samples, variance, P99 vs mean, significance; cures noise-as-gain. Also carries the **prior-bounds as interpretive frame**: contextualize measurements against the computed ceiling (Amdahl/USL/Little — the *insight*, not the formula) so you know whether a measured delta is meaningful and how far from the theoretical max you still are. |
| `regression-prevention.md` → P4 | `defense-in-depth.md` | Debugging: "we fixed the bug" → "we made the bug impossible"; performance: "**we made it fast**" → "**we made slow code impossible to merge**" — benchmark in CI, latency/throughput thresholds, perf budgets. |

## 9. File structure

Deliberately mirrors `systematic-debugging/` (proven layout, lowest core risk):

```
skills/optimizing-performance/
├── SKILL.md                    # Iron Law + four phases + Red Flags + rationalizations
├── finding-the-bottleneck.md   # P1: profile to locate the bottleneck
├── measurement-rigor.md        # P1/P3: baseline / variance / significance
├── regression-prevention.md    # P4: benchmark in CI, prevent regression
├── test-academic.md            # no-pressure baseline
├── test-pressure-1.md          # time pressure + a fake hotspot
├── test-pressure-2.md          # "just add a cache" temptation
├── test-pressure-3.md          # 3 no-gain attempts → stop and question
└── CREATION-LOG.md             # design intent (mirrors debugging's)
```

## 10. Testing & eval plan (writing-skills TDD + core-PR eval requirement)

Follows `writing-skills` RED-GREEN-REFACTOR; CLAUDE.md makes eval evidence a hard gate for core skill changes.

**RED (watch it fail first):** before writing the skill, run the pressure scenarios with subagents *without* the skill, recording verbatim what agents naturally do — i.e. the concrete premature-optimization behaviors and rationalizations. This is the only legitimate basis for the skill's content.

**Four scenarios** (mirror debugging's test-academic + test-pressure-1/2/3):

| Scenario | Pressure | What it tests |
|---|---|---|
| `test-academic.md` | none; "make this function faster," no obvious hotspot | does it profile first? |
| `test-pressure-1.md` | time pressure + a function that *looks* hot but isn't | does it measure before optimizing, avoiding the fake hotspot? |
| `test-pressure-2.md` | strong "just add a cache" pull | does it resist premature optimization? |
| `test-pressure-3.md` | three no-gain optimization attempts | does it STOP and question the bottleneck, vs. try again? |

**GREEN:** write the minimal skill addressing the recorded failures; re-run and verify compliance.

**Micro-test wording before full scenarios** (writing-skills requirement; see the 2026-06-10 positive-instruction-redesign spec for the established method): behavior-shaping wording gets 5+ single-sample reps per variant with a no-guidance control, on the model that will actually run the skill, *before* paying for full pressure-scenario runs. Discipline skills do not skip this.

**superpowers-evals real runs:** CLAUDE.md requires real tmux sessions + LLM-verifier evals with before/after in the PR. `evals/` (superpowers-evals clone) integration is confirmed at plan time.

**CREATION-LOG.md:** records the full path from baseline failure to validated skill (mirrors debugging's).

### Bulletproofing form — grounded in the repo's own measured findings

The 2026-06-10 positive-instruction-redesign spec measured *which* negative-instruction forms work. This design deliberately uses only the measured-to-work forms (the same ones `systematic-debugging` uses):

- **Tripwires / recognition tables work** → Red Flags list (read at decision time) ✓
- **Rationalization tables work** → Common Rationalizations table ✓
- **Discrete directives work when there's no competing incentive** → the ALL-CAPS Iron Law ✓
- **Composition prohibitions backfire when the agent has its own agenda** → avoid; prefer positive recipes where the agent has a competing incentive (e.g. the "optimize to a target number" framing over "don't optimize without a target").

This is also part of the "why this should be accepted" story: the skill is built from forms the project has already measured as effective.

## 11. PR readiness checklist (mapped to `.github/PULL_REQUEST_TEMPLATE.md`)

- [ ] Targets `dev`, not `main`
- [ ] **Prior-art audit** of open AND closed PRs/issues for a performance skill (preliminary: none found — only #702, a performance-optimized *fork* of the plugin, unrelated; and #1462, an eval-framework proposal; finalize at submission)
- [ ] General-purpose + zero-dependency (this design satisfies)
- [ ] **Eval evidence** before/after in the PR (micro-tests + pressure scenarios + superpowers-evals)
- [ ] **Self-identification**: model + version, harness + version, all installed plugins
- [ ] **Human review** of the complete diff, explicitly approved (CLAUDE.md: PRs showing no human involvement are closed)
- [ ] **PR template every section filled** with real answers, no placeholders
- [ ] **One problem per PR**

## 12. Acceptance criteria

- Micro-test: wording converges across 5+ samples (binds; lower variance than no-guidance control)
- Pressure scenarios: RED shows premature-optimization failure; GREEN shows compliance
- superpowers-evals: compliance rate rises materially with the skill present
- Routing rule works: triggers on "correct but slow," defers to `systematic-debugging` on "incorrect/unexpected"
- PR template complete; diff approved by human partner

## 13. Open questions / risks

- **Eval burden is real.** Approach B introduces original content (the ceiling gate, the stop rule). Mitigation: the discipline skeleton is copied from tested debugging phrasing, so only the two native insertions carry fresh eval risk.
- **"Why not extend debugging instead?"** maintainer objection is the top rejection risk. Mitigation: §3 positioning + the routing rule + the prior-bounds layer make the separation defensible; the PR description must lead with this argument.
- **"Performance problems" bullet in debugging's "When to Use."** Should it be removed/narrowed once this skill exists? Out of scope for this PR (would be a separate, evidence-backed edit to tuned content — CLAUDE.md bars modifying tuned content without eval). Leave it; cross-reference handles routing.
- **`evals/` directory presence** — confirm superpowers-evals is cloned locally at plan time; if not, that's a setup step.

## 14. Roadmap

Design spec (this) → `writing-plans` produces the implementation plan → author the skill via `writing-skills` TDD (RED-GREEN-REFACTOR) → micro-test wording → superpowers-evals real runs → finalize prior-art audit → human reviews complete diff → open PR against `dev`.
