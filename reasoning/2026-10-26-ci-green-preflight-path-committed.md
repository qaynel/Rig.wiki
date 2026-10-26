---
date: 2026-10-26
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes: 2026-10-26-ci-green-preflight-path-fix-ready.md
tags: security, review, verification
summary: The reproduced phase-state symlink escape is fixed, reviewed and committed as 2ae699d6; focused checks pass and the final full gate is pending.
---

Binding review attempt 1 found a major path-safety defect in AI-SDLC phase
transitions. A disposable reproduction proved that an escaping `.rig` symlink
and planted predictable temporary-file symlink let `preflight.enter()` write
outside the repository. Archive reused the existing `policyPath` and
`policy-transaction.atomicWrite`; non-frozen tests now cover both attacks.
Luna's independent read-only diff review found no blocker, and the focused suite
passes 10/10. Both Gate 1 verifiers, version checks and `git diff --check` pass.
The scoped fix/test/changelog are committed as `2ae699d60761f2b820319eb97a245e6da3576d71`.
The previous full gate applies to prior bytes only; final caffeinated
`npm test` and binding review attempt 2 remain pending.
