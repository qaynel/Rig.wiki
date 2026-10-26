---
date: 2026-10-26
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes: 2026-10-26-ci-green-binding-review-failed.md
tags: security, review, interdependency
summary: The binding review's phase-state path escape was reproduced and fixed with the existing safe writer; both symlink regression cases pass, with final gate pending.
---

The binding review's major finding was independently reproduced in a disposable
temporary repository: an escaping `.rig` symlink plus a planted
`run.json.<pid>.tmp` symlink let `preflight.enter(repo, 'onboarded')` return
allowed and overwrite an outside victim. Archive fixed only
`rig/catalog/baseline/preflight.js` and non-frozen
`tests/ai-sdlc-phase-safety.test.js`, reusing `policyPath` and
`policy-transaction.atomicWrite`. New tests cover both attacks; the focused
suite passes 10/10, `git diff --check` is clean, and neither changed file is in
the Gate 1 contract manifest. Independent diff review found no blocker. The
candidate now needs its final full gate, then one remaining binding review
attempt; the first failed attempt remains recorded and was not retried.
