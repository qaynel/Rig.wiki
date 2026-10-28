---
date: 2026-10-27
source: intent owner
topics: what-rig-is
decisions:
status: current
supersedes:
tags: product-direction, definition, sudo, benchmark
summary: Owner says a one-shot rebuild is fine once the product is clearly defined, and that the recurring failure is drifting from what is wanted; sudo is human approval because agents are not given sudo; benchmarks prove improvement rather than slop.
---

# CEO review — owner on definition first and sudo (2026-10-27)

Context: reply to the remaining points in the
[session log](../specs/office-hours/2026-10-27-session-log.md), turn 15.

Owner's answer, verbatim:

> we can just rebuild and all, that wouldn't be an issue unless we have clearly defined what we are doing. I think we just always steer away from what we want and that is what.
>
> Pseudo does mean that the human approves it. You don't give pseudo access to agents. Agents cannot do pseudo, only you can do pseudo. Benchmarks would prove that it's actually an improvement and not just slop

## Agent reading at time of filing

- One-shot rebuild accepted by the owner; the precondition is a clear written
  definition. The owner names drift from the stated intent as the recurring
  failure.
- "Pseudo" = sudo. Owner position: sudo is human approval because agents are
  not given sudo. North star 27 already says sudo must not be described as
  human presence when the agent could supply it; the two agree when Rig checks
  that the agent cannot run sudo without a password (for example `sudo -n true`
  fails) before counting it. Common defaults where the agent can: cloud images
  with passwordless sudo, containers running as root, a cached sudo timestamp.
- Benchmarks are the proof against slop.
