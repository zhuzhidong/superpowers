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
