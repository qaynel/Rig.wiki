---
date: 2026-10-27
source: intent owner
topics: what-rig-is, onboarding-flow
decisions:
status: current
supersedes:
tags: product-direction, open-source-reuse, onboarding
summary: Owner widens the base from Everything Claude Code to every available harness (best of each, packaged), adds re-fitting the harness as project scope grows, and asks for defensibility and real use.
---

# Office hours — fork every harness, re-fit as scope grows (2026-10-27)

Context: office-hours session, design draft presented for approval (D8).
Session log: [office-hours session log](../specs/office-hours/2026-10-27-session-log.md).

Owner's answer, verbatim:

> Not just everything, Claude, but fork all the harnesses that are available. Pick the best from each, package it all, and then give the agent instructions on how to unpack it so that it best suits the repository.
>
> Also have the capability of changing the harness if the project scope has expanded, and so on and so forth, a lot of things. Make it defensible and something that people would use.

## Agent reading at time of filing

- D8 answer is "revise". "Not just everything, Claude" read as "not just
  Everything Claude Code".
- Base widens from ECC to all available harnesses; per capability, pick the
  best from each; package all; ship unpacking instructions for the host agent.
- New capability: re-fit. When project scope grows or changes, the harness is
  re-shaped (add, upgrade or remove pieces), not installed once and frozen.
- Requirement: the design must say what makes Rig defensible and why people
  would actually use it.
