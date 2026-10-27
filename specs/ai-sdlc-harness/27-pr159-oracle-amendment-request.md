# PR159 combined frozen-contract amendment request

Status: **complete, unapplied, unsigned; prepared for owner review** on 2026-10-27.
The owner authorised preparation in the [verbatim directive](../../reasoning/2026-10-27-pr159-owner-lifecycle-and-convergence.md). This is not permission for an agent to apply or sign protected bytes.

The [execution skill](../../../.agents/skills/rig-execution/SKILL.md) requires:
“A frozen test changes only after a filled unfreeze request records the evidence and the human key holder re-runs `node scripts/approve-gate1.js`.”
The owner-locked rule separately reserves protected edits/signing to the human.

## Exact scope and reasons

| Protected source | Required correction and proof |
|---|---|
| `tests/ai-sdlc/_harness.js` | Clearly labelled offline GitHub transport fixture plus real disposable-key signatures; no fabricated claim of hosted CI, owner approval or public publication. |
| `tests/ai-sdlc/workers.test.js`, PT-031 | Reject forged labels; prove valid existing-root integration batch and worker-state mutation invalidation. |
| `tests/ai-sdlc/release.test.js`, PT-044/PT-045/PT-046 | Preserve stale/failed/missing health/install controls; refuse wrong repository/workflow/SHA/status and cloned proof; identify provisional local evidence; refuse every unsigned publication mode and prove signed certified positive. One primary proving test per ID. |
| `tests/ai-sdlc/public-release.test.js`, PT-072 | Replace acknowledgement publication with signed certified fixture; retain exact artifact/incident/rollback observations. |
| `tests/ai-sdlc/portability.test.js`, PT-066/PT-077 | Inspect emitted instruction/router bytes; same-length mutation of every inference asset refuses offline query; exact restoration recovers cited search. Real public bytes remain required for final distribution acceptance. |
| `tests/ai-sdlc/review.test.js`, PT-034/PT-035/PT-036 | Exact carried finding batch, concrete candidate-file digest dispositions, no bare-pass resolution, drift preservation and cumulative history after passing review. Reviewer check assessments are declarations, not authenticated command execution. |
| Signed `15-gate1-contract.md`, `16-test-manifest.md`, `17-customer-lifecycle.md` | Align primary criteria/fixtures/journeys with provenance, mandatory signed publication and finite review remediation. Ordinary QA has unprivileged CI; exact-QA production checks use candidate source downloads; actual public-asset validation follows authenticated publication, avoiding circular publication prerequisites. |
| `wiki/gate1/ai-sdlc/contract.manifest` | Recomputed hashes for the complete protected set, same sole root; no original 6.0.0 oracle changes. |

## Evidence and candidate bytes

- The prior signed PT-046 and PT-072 explicitly required acknowledgement publication; that conflicts with mandatory real release authentication. Current code refuses it; the live lane honestly retains these two failures until the owner applies/signs this amendment.
- The live lane remains 83/88, with those two contract conflicts and three named environment gaps; no protected assertion was edited or recategorised as a pass.
- The isolated complete proposed lane runs 88 tests: 87 pass, one enrolled-owner-key environment gap, exit 1 preserved. All changed proving cases pass. A disposable-key CI mechanism check passes 2/2 separately and is not owner approval.
- The offline archive in that isolated run is local mechanism evidence only. Actual public-download criteria remain pending authenticated publication and trusted digest configuration.
- Deterministic graph remains 84 requirements, 84 primary criteria, 84 proving tests, 30 fixtures, 20 journeys and 11 packages. Both live signatures verify and all 32 programme-protected bytes match the original inventory.
- Complete local patch: `.context/pr159-owner-amendment-complete.patch`; inspectable candidate files: `.context/pr159-amendment-input/`; per-file before/proposed digests: `.context/pr159-amendment-digests.json`. `git apply --check` passes. The earlier preliminary patch is superseded and must not be used.

Patch SHA-256: `0bf447780bd4826fcf866d92f0ea03d96b044f654edcf53338a2870a16b1f2a6`.

Proposed contract-manifest SHA-256: `9d4cc62d673ef5d7e2a0f7fd3324ca92b0241e1f8944022301aebcff7faaacc9`.

Signing confirmation digest: `2b90216fec218b4ab36de40a0a3ea9953af788873fbf5edf5f63bab48e29bd25`.

## Owner-only apply and signature

Review the exact patch and digest inventory first. In the existing owner terminal, apply the reviewed patch and sign under the existing configured key:

```sh
git apply --check .context/pr159-owner-amendment-complete.patch
git apply .context/pr159-owner-amendment-complete.patch
node scripts/check-traceability.js
node scripts/approve-gate1.js lock --programme ai-sdlc --confirm-digest-delta 2b90216fec218b4ab36de40a0a3ea9953af788873fbf5edf5f63bab48e29bd25
node scripts/approve-gate1.js status --programme ai-sdlc
node scripts/approve-gate1.js status
```

This exact digest authorises only the displayed proposed bytes. If any candidate file changes, do not reuse it: regenerate the bundle and review the new digest. No key reference, personal identity or private material belongs in the patch, commit or GitHub upload. Both live signatures remain intact now; no owner ceremony ran during this remediation.

After the owner applies/signs, rerun current-byte ordinary and acceptance checks. Preserve existing binding-review history; use the authorised extra attempt only after the final committed candidate and required CI are ready. The unmodified live oracle is never passed off as the proposed one.

## Human record

Preparation authorised: owner directive, 2026-10-27. Application/signature: **pending owner action**. New signature: **not produced**. The protected proposal is reviewable and runnable; it is not production certification.
