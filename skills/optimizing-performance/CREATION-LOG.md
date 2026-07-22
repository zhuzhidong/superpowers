# Creation Log: Optimizing Performance Skill

## Status: personal/draft skill — theory-informed, pending real-use evidence

This skill was designed from a methodology (the performance/debugging isomorphism) and is deployed for the author's personal use. It is **not** backed by an observed baseline failure on the models available during development. Real-world usage is expected to either validate it (surfaces premature-optimization failures the skill corrects) or show it is redundant on current models. This log records that honestly so the skill's evidence status is never misrepresented — and so a future core contribution can be gated on real data.

## Source material

- **The isomorphism with `systematic-debugging`:** performance optimization shares the scientific-method backbone (measure → locate → control variables → verify) but inverts the enemy (premature optimization instead of symptom-patching) and adds a layer debugging lacks (prior bounds / ceiling computation).
- **Industrial methodology:** TOC (Goldratt); Amdahl/USL/Little; USE/RED/four-golden-signals (Brendan Gregg, Tom Wilkie, Google SRE); DMAIC/PDCA; Knuth / Jackson / Kent Beck / Deming maxims.
- **Structural template:** `skills/systematic-debugging/` (proven, in-core) — same gated four-phase shape, Iron Law, Red Flags, rationalization table.

## Design decisions

- **Discipline-first, not textbook.** `SKILL.md` core is pure mechanism; insights (USE/RED, prior bounds) live in reference docs; formulas and industrial lineage stay external. A skill that read like a perf textbook would be the wrong form.
- **Position 2 — medium distance from the methodology article.** Behavior-shaping content (Iron Law, phases, Red Flags, rationalizations) is in the hot-path core; supporting technique/insight in on-demand references; pure theory external. Decision rule used throughout: content earns a place only if it changes what the agent does under pressure.
- **Bulletproofing forms chosen from measured-to-work patterns** (per the repo's 2026-06-10 positive-instruction-redesign findings): Red Flags recognition table, rationalization table, ALL-CAPS discrete directive — the forms that hold. Avoided composition-prohibition forms that measurably backfire.

## Testing approach (RED-GREEN-REFACTOR) — and what RED found

Following `writing-skills` TDD, the RED phase (baseline without the skill) was run before writing the skill. **The baseline did not fail on the available model.**

- **Model caveat:** the only model available in this environment is **GLM 5.2** (all "tiers" map to it). Claude models — the target ecosystem for a core contribution — were **not** tested.
- **Abstract A/B/C dilemmas** (`test-pressure-1/2/3`): 6/6 (GLM 5.2) chose the systematic answer without the skill. Caveat: these scenarios spoon-feed the systematic framing, so they are weak baseline tests.
- **In-session probe 1** (decoy O(n²) sort + hidden per-order I/O): 2/2 (GLM 5.2) measured first, found the real bottleneck, ignored the decoy, verified before/after. Caveat: the prompt asked for "before/after timing," which may have nudged measuring.
- **In-session probe 2** (harder: hidden accidental-O(n²) list-membership + obvious decoy, **unprimed** — no timing/process request): 9/9 (GLM 5.2) found the real bottleneck, measured spontaneously, treated the decoy as minor, verified correctness. This resolves the priming caveat.
- **Fixture-difficulty caveat:** the in-session fixtures use textbook anti-patterns (N+1 fetch, list-membership O(n²)) that models recognize from training. "Solved" may reflect pattern-recognition, not measurement discipline. A genuinely novel/non-textbook problem was not tested.

**Honest read:** on GLM 5.2, across 17 samples and three modalities, no premature-optimization failure was observed. This is **inconclusive for the target ecosystem** (Claude, untested) and **inconclusive for novel problems** (textbook patterns only). The skill's value is therefore a **hypothesis**, not a demonstrated necessity.

## Why ship it anyway (as a personal skill)

- It is a **guardrail**, not a cure: it codifies correct discipline and catches slips, weaker models, future regressions, and harder cases — even if a strong model on an easy problem does not need the reminder.
- The content is sound regardless of whether the current best model needs it.
- `systematic-debugging` itself was extracted from **real observed failures** in the author's `CLAUDE.md`. The legitimate path when you cannot pre-observe failures is: ship a personal version, use it in real sessions, let real failures refine it and eventually justify a core contribution.

## How to gather the missing evidence

Use this skill in real sessions. When it catches a premature optimization you would otherwise have made, record it here: the excuse you were about to use, and what the skill made you do instead. Accumulating those instances is the evidence base a future core PR would need. If, after sustained real use, no such instances appear, that is itself the answer: the skill is redundant on the models you use, and the design exercise was still worth it.

## Bulletproofing elements

- **Language:** "ALWAYS" / "NO … WITHOUT" (not "should"/"try"); "STOP and re-analyze"; "Violating the letter … is violating the spirit."
- **Structural defenses:** Phase 1 is required (cannot skip to optimization); single-hypothesis rule; explicit 3-no-gain stop rule; anti-patterns section.
- **Redundancy:** the measure-first mandate appears in the Iron Law, Phase 1, the Red Flags, and the rationalization table.

## Key insight

This skill is the disciplined-process skeleton of `systematic-debugging`, retargeted from correctness to throughput/latency. Its integrity depends on honest evidence accounting: it is shipped as a hypothesis for real-world validation, not as a proven necessity. Update this log as real-usage data arrives.
