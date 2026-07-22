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
