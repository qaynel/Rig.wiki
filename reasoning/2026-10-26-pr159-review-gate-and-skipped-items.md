---
date: 2026-10-26
source: review
topics: ai-sdlc-harness, release-promotion, test-adequacy
decisions:
status: current
tags: review
summary: PR 159 local full gate exits 0 (1446/1451 pass, 5 environment skips); the five previously unreviewed areas are now covered, adding items N-17 to I-20.
---

# PR 159, second review pass: full gate plus the previously skipped areas

Follows `2026-10-26-pr159-qa-prod-review.md`, which closed with five areas
left unreviewed. All five are now covered.

## Local full gate

`npm test` exits 0. Stage counts: 15/15, 1451 tests with 1446 pass and 0 fail
and 5 skipped, 15/15, 6/6. Zero `not ok` lines across the whole log.

The five skips each state an environment reason: two are Linux only
(`Xvfb` process group teardown, `PR_SET_PDEATHSIG`), and three need
`RIG_TEST_GITLEAKS` pointed at official Gitleaks 8.30.1. Those three are the
real pinned scanner proofs for the secret history path, so in a default local
run the only secret scanning proof that executes is the self contained
`tests/repo-secret-hygiene.test.js`. That matters for the wiki publish finding:
its fix must not depend on an optional binary.

## New items from the previously skipped areas

- **N-17 catalogue shards.** `inShard` is correct and self proving (the new
  partition test asserts each service index is claimed exactly once and that
  `0/5` and `6/5` throw). The weakness is that the denominator `5` is
  hardcoded in three places: the workflow matrix, the workflow spec string,
  and the test assertion. Dropping the matrix to four entries while the spec
  still reads `/5` would leave about 23 services unrun with every job green.
- **N-18 proving test oracle strength.** PT-066 compares host independent step
  names, so that assertion cannot fail for a host specific defect. PT-077
  asserts the digest field is 64 hex characters rather than asserting that a
  tampered asset is refused, so weakening `inferenceAssets` would leave it
  green. Both files are frozen, so these are owner amendments.
- **M-11 environment bound reporting.** `_harness.environmentBound()` throws,
  so an unobtainable evidence criterion emits the same `not ok` shape as a
  regression, and `run-ai-sdlc.js` merges both into one `failures` array. A
  reader of `result.json` cannot tell a broken capability from evidence that
  cannot be gathered on that host. `_harness.js` is frozen.
- **I-19 pi-extension and Hermes.** The diff touches `plugin.yaml` only, for
  the 6.0.1 version pin. No pi-extension source, no `__init__.py`, no Hermes
  test changed. `check-versions.js` confirms 8 files at 6.0.1. No finding.

## Correction to the first pass

The first pass listed the self attestation release path as a code defect.
PT-046 in the frozen test set asserts `declared.published === true` for an
acknowledgement backed release, so the signed contract requires the behaviour
that owner decision 26 forbids. It is an owner decision, not an agent fix.
