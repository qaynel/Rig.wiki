---
date: 2026-10-27
source: intent owner
topics: what-rig-is
decisions:
status: current
supersedes:
tags: product-direction, approach
summary: Owner chooses to rebuild the whole distribution (forked latest upstreams, forward-deployed selection, locked acceptance tests) but only after the product definition is nailed down.
---

# Office hours — approach chosen (2026-10-27)

Context: office-hours session, D7 offered A (benchmark first), B (rebuild the
whole distribution, then benchmark), C (thin forward-deployed layer over forked
ECC, benchmark as milestone one; recommended). Session log:
[office-hours session log](../specs/office-hours/2026-10-27-session-log.md).

Owner's answer, verbatim:

> That is also the key. That is also the thing about the security key, right? If you lock the tests under lock and key, then only you have the agents run around and do not have them cheat on the acceptance base. We can do that.
>
> What we can do is rebuild the whole distribution with forward-deployed hard-forward-deployed harnessing and this lock-in-key thing, which we already have implemented. We do that. The idea is that first we need to nail down what the product is, right? I think some sort of product ideation and what exactly we are delivering: we need to nail all of that down. We'll fork whatever is the latest on GitHub, get that, and have actually good harnessing, which competes with the benchmarks and all.

## Agent reading at time of filing

- Choice: B, rebuild the whole distribution, not the recommended C.
- Three pillars: (1) forked latest upstreams, (2) forward-deployed selection,
  (3) owner-locked acceptance tests the agent cannot edit, already implemented
  in Rig, named by the owner as a key differentiator ("agents can't cheat on
  the acceptance base").
- Sequencing: product definition first ("nail down what the product is and
  what exactly we are delivering"), then forking and building, then the
  benchmark.
- Agent risk note: B is the path the external audit warned about (breadth
  before proof). Mitigation to carry into the design: the product definition
  must fix the benchmark target and first-user test before the build starts.
