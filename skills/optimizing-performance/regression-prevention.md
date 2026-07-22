# Regression Prevention

## Overview

"We made it fast" is reactive. "We made slow code impossible to merge" is structural — the performance dual of defense-in-depth ("we fixed the bug" → "we made the bug impossible"). An unguarded gain silently regresses with the next refactor.

## Benchmark in CI

The gain must be protected by an automated check that runs on every change — not a one-time measurement in your terminal. If the benchmark isn't in CI, it doesn't exist as far as the codebase is concerned.

## Latency / throughput thresholds

Fail the build when a key metric regresses past a declared threshold (e.g. "P99 of endpoint X must stay under 200ms"). This catches the slow creep that no individual PR is responsible for.

## Performance budgets

Declare a ceiling per endpoint/component up front ("this endpoint's budget is 150ms"). A budget turns "is this fast enough?" from a feeling into a checkable fact, and makes regressions visible against a fixed reference instead of a drifting baseline.

## Guard the gain at multiple layers

Different layers catch different regressions:

- a **unit benchmark** for the hot function
- an **integration benchmark** for the endpoint
- a **budget check** at the service level

Don't rely on one — each catches cases the others miss. (A micro-benchmark won't catch an N+1 query introduced at the integration layer; the integration benchmark won't catch a constant-factor regression in a leaf function.)

## Key principle

A performance fix without a regression guard is temporary. Lock the gain behind an automated check so the codebase cannot get slow again without somebody seeing it.
