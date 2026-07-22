# Measurement Rigor

## Overview

"Measure the delta, don't guess the improvement." This is the performance dual of condition-based waiting ("wait for the condition, don't guess the time"): don't assert an improvement you haven't measured. Most "it's faster now" claims are noise.

## Establish the baseline first

Before changing anything, capture the current number under a fixed, reproducible load. No baseline → no way to know whether you improved anything. "Before" must exist before "after" means anything.

## Warm up

Discount the first runs — JIT / compilation / cache / connection-pool effects make early samples misleading. Discard warm-up runs, or run until timings stabilize, before recording.

## Multiple samples + variance

A single run is noise. Take many samples and look at the **variance/spread**, not just one number. If run-to-run spread is large relative to your claimed improvement, you can't tell signal from noise.

## P99, not mean

The mean hides the tail — and users feel the tail. Report percentiles (P95, P99): "average 50ms" can still mean "1 in 100 requests takes 2 seconds," which is the experience you actually care about.

## Is the delta real?

Ask: is the improvement larger than the noise band? If your baseline wobbles by ±10% and your "improvement" is 8%, you have proven nothing. When it matters, a quick significance check beats a victory lap.

## Prior bounds as an interpretive frame

Contextualize your measurement against the theoretical ceiling (Amdahl / USL for parallelism; Little's law L = λW for queueing and capacity). The point is not the formula — it's the question it answers: **how far are you from the theoretical best, and is the gain you measured meaningful relative to that ceiling?** A 5% gain on something already near its limit is large; a 5% gain with 90% of headroom untouched is noise-scale.

## Key principle

"It feels faster" is to performance what "I think it's fixed" is to debugging. Measure the delta against a baseline, account for variance, watch the tail — or you are reading noise.
