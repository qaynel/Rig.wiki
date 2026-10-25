---
date: 2026-10-25
source: agent
topics: gate1-signing
decisions:
status: current
supersedes:
tags: trap
summary: AI-SDLC status review 2026-10-25: contract and sign-off amendment are signed; acceptance lane is 84/88 with three environment-bound and one evidence-gap failure, not 87/88 with PT-017 alone.
---

# AI-SDLC status review, 2026-10-25

Documentation review of `wiki/specs/ai-sdlc-harness/` against the working tree
and the signing record. Read-only checks; no code and no protected file touched.

## What was verified

- **Programme signature.** `node scripts/approve-gate1.js status --programme ai-sdlc`
  reports `protected: principal=gate1-owner`. The signed message
  (`rig-ai-sdlc-freeze-v1` + the current `contract.manifest`) hashes to
  `44a1d91b…ac9ff80`, which is the amended programme digest in the sign-off
  delta, not the older `2b2dc128…` digest in `signing-instructions.md`.
  The 6.0.0 oracle still verifies (16 files, 95 cases).
- **Acceptance lane.** `node --test tests/ai-sdlc/*.test.js`: 88 tests, 84 pass,
  4 fail. Not 87/88 with one failure. The four:
  - PT-017 (hardware signing): environment-bound, needs `RIG_GATE1_SIGNING_KEY`.
  - PT-068 (offline install query) and PT-077 (real-download install): environment-bound,
    need `RIG_PUBLIC_ARCHIVE` pointing at a really downloaded archive.
  - PT-046 (readiness report cannot execute a protected action): a real evidence gap.
    It reports missing `independent-review` and `scenario-coherence` evidence.
- **Code state.** Four files modified in the working tree
  (`rig/catalog/baseline/user-signoff.js`, `rig/lib/memory-guarded-exec.js`, and
  two tests). The WP01–WP11 modules exist under `rig/catalog/baseline/`.

## Stale wording found

- `ORACLE-DELTA-2026-10-24.md` and `22-oracle-amendment-request.md` still say
  "waiting for the owner" / "not applied or signed". The deployment tracker and
  the signed manifest say the amendment was applied and signed on 2026-10-24.
- `00-executive-summary.md` says "proposed product; no new implementation is
  authorised" and that memory, routing and retrieval are proposed. That predates
  the bounded implementation that has landed locally.
- `07-capability-inventory.md` and `10-current-state.md` are 2026-10-23
  snapshots. The second describes branch `vaibhav-kodiyan/gstack-pasted-text`,
  not the current branch.

## Not claimed

- Implementation is not "complete". The deployment tracker still lists
  remediation in progress and a pending integration freeze.
- Nothing is committed, pushed, reviewed by an exact-byte receipt, or published.
- The close-everything task list has no open AI-SDLC programme task. Its only
  AI-SDLC rows are T-3.10 and T-7.1/T-7.2, all already ticked.

## Next

Update status descriptions in the non-protected pages only. The protected
pages are `15-gate1-contract.md`, `16-test-manifest.md` and
`17-customer-lifecycle.md`, and the contract manifest lists them. Do not edit them.
