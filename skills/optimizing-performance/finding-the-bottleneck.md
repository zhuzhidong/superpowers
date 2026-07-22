# Finding the Bottleneck

## Overview

Your instinct points at whatever looks inefficient. The real bottleneck is almost never there. Let the profile name it, not your eye.

**Core principle:** trace time/resources to the layer that actually owns them — then confirm that layer is THE bottleneck, not a bystander.

## Diagnostic Methods (choose by what you're looking at)

### USE — for a resource (CPU, disk, NIC, DB connection pool)

Per resource, check three things:

- **U**tilization — how busy it is (e.g. CPU %)
- **S**aturation — how much work is queued (e.g. runqueue length, queue depth)
- **E**rrors — failures counted (e.g. retried I/O, dropped packets)

A resource near 100% utilization with rising saturation is a bottleneck.

### RED — for a service / endpoint

Per service, check:

- **R**ate — requests/sec
- **E**rrors — error rate
- **D**uration — latency distribution

Use when the question is "is this endpoint slow or erroring?"

### Four golden signals (SRE)

Latency, traffic, errors, saturation — the minimum dashboard for any service. (RED + saturation; USE + rate.)

### Flame graphs

A flame graph shows where CPU time is spent, stacked by call. Look for the **widest plates** — the functions/levels that own the most wall time. It turns "where is the time going?" into a picture you can read at a glance.

### The 60-second drilldown (Linux first pass)

A standardized first screen when you don't know where to look: `uptime` → `vmstat` → `mpstat` → `pidstat` → `iostat` → `free` → `sar` → `top`. Run them in order; usually one lights up and points you at CPU, memory, disk, or network.

## Confirm it's THE bottleneck, not a bystander

Once you have a candidate, estimate what fraction of total time it owns. Amdahl's lesson: only work on the bottleneck matters — an optimization elsewhere is a mirage ("an hour saved at a non-bottleneck is a mirage"). If your candidate owns 5% of the time, fixing it cannot help much; keep looking.

## Don't be dogmatic about the ceiling

Amdahl assumes a fixed problem size. For workloads where the problem grows with available compute, the real ceiling is higher than Amdahl predicts (Gustafson). Before concluding "the math says we're capped," check whether your workload scales with resources — if it does, the cap may not bind, and there may be more headroom than the fixed-size math suggests.

## Key principle

The bottleneck is rarely where you assume. Profile, don't guess — and once you find a candidate, confirm it owns enough of the total time to be worth fixing.
