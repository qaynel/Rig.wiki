---
date: 2026-10-24
source: agent
topics: distribution-and-release
decisions:
status: current
supersedes:
tags: qa, checkpoint
summary: Current signed Wiki snapshot is published and restored byte-identically; diagnostic npm suite found one host-coverage failure while still running.
---

The owner confirmed that the main code repository keeps the Wiki local but the separate GitHub Wiki tab may carry its community snapshot. The local Wiki was published at GitHub Wiki commit `0beeace`. A disposable detached worktree ran `node scripts/ensure-wiki.js`; its restored AI-SDLC manifest, signature and contract specification match the local signed bytes byte-for-byte. The current worktree's AI-SDLC signature verifies. A final clean-checkout verification after committing the candidate remains necessary because current uncommitted protected tests are not in `HEAD`.

The diagnostic `npm test` run, started before the two focused code repairs, verified the 6.0.0 oracle and passed the secret hygiene gate. Its main Node suite has reported one failure in `AT-P4 host and CI coverage is the uniform detected-host contract`; it is still running. The failure must be reproduced in isolation and fixed or classified from evidence before a final full-gate run.

The independent review identified two release-signoff gaps, and focused workers repaired publication readiness and signed `key_protection` binding with red-then-green regressions. Platform mode still mints a receipt without a platform action. An owner choice between fail-closed behavior and a fresh lower-assurance sudo prompt is pending; no platform behavior has been changed yet.

Next: collect the full test diagnostic, fix any real failure, resolve platform behavior, update the Wiki to the final branch state, then freeze and run the final exact-byte test/review/QA sequence.
