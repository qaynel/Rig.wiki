---
date: 2026-10-24
source: agent
topics: gate1-signing, host-and-ci-coverage
status: current
summary: Reconciled the signed contracts and the working tree; the built public archive passes the offline install proofs; only the FIDO signing test remains red; catalogue CI shards now slice the one test file.
---

# AI-SDLC verification and catalogue shards — 2026-10-24

## What was checked

Both signed contracts verify on this working tree. `node scripts/approve-gate1.js status --programme ai-sdlc` reports the ai-sdlc contract protected for `gate1-owner`. `node scripts/approve-gate1.js status` reports the 6.0.0 oracle protected: 16 files, 95 acceptance cases, same principal. No protected test was edited.

`node scripts/run-ai-sdlc.js` with `RIG_PUBLIC_ARCHIVE` set to the archive from `node scripts/build-public-archive.js` (`.context/dist/rig-public-6.0.0.tar.gz`, sha256 `e535d1fb6cd41742f60babc2cd531e487c796a5b83db1074397efa2a20bd9c34`) finished **88 tests, 87 pass, 1 fail**. The failure is PT-017, environment-bound: no `sk-ssh-ed25519@openssh.com` key is configured. PT-037, PT-068, and PT-077 passed. That archive is a locally built candidate, not the GitHub tag tarball and not a published release.

The journey interruption test was run unsandboxed five times in isolation and passed each time. It waits until the effect file contains `sent` before the kill. The earlier full-suite failure (`'' !== 'sent'`) was from the previous wait, which returned as soon as the file existed. The full `npm test` gate had not been re-run after that edit when this trace was written.

`node scripts/check-rule-copies.js` reports the projection reproducible (38 generated files), no corpus twin, and 8 rule invariants. `node scripts/project-repo.js --check` agrees. The one-router install check passed. The staged kit still omits the two instruction documents that are already installed as the live router and onboarding playbook; that omission is what keeps the signed one-router count at one. Restoring those two bytes inside the kit needs the owner to exclude the kit from that scan and re-sign the 6.0.0 oracle. This session did not apply that edit.

## Catalogue shards

Node's `--test-shard` assigns whole files. `tests/catalogue-all-services.test.js` is one file, so four of the five CI shards ran zero tests and exited 0. The workflow now sets `CATALOGUE_SHARD=N/5`, and the file registers only that slice. Unset, every service still runs. A partition test checks that five slices cover each service once.

## Amendments still required

B1–B5 are still required. The signed tests still expect name-only publish to succeed (PT-046, PT-072), simulated learning replay (PT-060), a FIDO key type (PT-017), and self-asserted reclaim flags (PT-030). The owner already chose to batch those into the next signing session. They were not applied.

B6 is not required to make the signed one-router check pass. It remains the only way to put the router and playbook back into the staged kit without a second discovered copy.

A markdown acknowledgement is not a second signing mode. An agent can write that file, so it is not the human act the release rule requires, and it must not replace a missing trust root. Reviewer separation in the current loop is a different identifier in another session, not a second signer. A second signer would contradict the single trust root.

## Next

Run the full `npm test` gate on this tree and record the exit status in `IMPLEMENTATION-STATUS.md`. Do not treat this trace as that result.
