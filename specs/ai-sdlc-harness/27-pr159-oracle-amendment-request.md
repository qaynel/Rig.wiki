# PR159 combined frozen-contract amendment request

Status: **complete, unapplied, unsigned; prepared for owner review** on 2026-10-27. The current all-amendments bundle includes the AI-SDLC corrections below plus the original-verifier hardening discovered in the final PATH audit. Both messages use the same existing owner root; neither has been applied or signed.
The owner authorised preparation in the [verbatim directive](../../reasoning/2026-10-27-pr159-owner-lifecycle-and-convergence.md). This is not permission for an agent to apply or sign protected bytes.

The [execution skill](../../../.agents/skills/rig-execution/SKILL.md) requires:
“A frozen test changes only after a filled unfreeze request records the evidence and the human key holder re-runs `node scripts/approve-gate1.js`.”
The owner-locked rule separately reserves protected edits/signing to the human.

## Exact scope and reasons

| Protected source | Required correction and proof |
|---|---|
| `tests/ai-sdlc/_harness.js` | Repository-relative helper path verified in a real separate Git checkout; clearly labelled offline GitHub transport fixture plus real disposable-key signatures; no fabricated claim of hosted CI, owner approval or public publication. |
| `tests/ai-sdlc/learning.test.js`, PT-060 | Preserve required executed replay and nonzero failure; only explicit missing sandbox tool or unsupported platform gets a precise environment-bound diagnostic. Probe failures and arbitrary replay errors remain regressions. |
| `tests/ai-sdlc/workers.test.js`, PT-031 | Reject forged labels; prove valid existing-root integration batch and worker-state mutation invalidation. |
| `tests/ai-sdlc/release.test.js`, PT-044/PT-045/PT-046 | Preserve stale/failed/missing health/install controls; refuse wrong repository/workflow/SHA/status and cloned proof; identify provisional local evidence; refuse every unsigned publication mode and prove signed certified positive. One primary proving test per ID. |
| `tests/ai-sdlc/public-release.test.js`, PT-072 | Replace acknowledgement publication with signed certified fixture; retain exact artifact/incident/rollback observations. |
| `tests/ai-sdlc/portability.test.js`, PT-066/PT-077 | Inspect emitted instruction/router bytes; same-length mutation of every inference asset refuses offline query; exact restoration recovers cited search. Real public bytes remain required for final distribution acceptance. |
| `tests/ai-sdlc/review.test.js`, PT-034/PT-035/PT-036 | Exact carried finding batch, concrete candidate-file digest dispositions, no bare-pass resolution, drift preservation and cumulative history after passing review. Reviewer check assessments are declarations, not authenticated command execution. |
| Signed `15-gate1-contract.md`, `16-test-manifest.md`, `17-customer-lifecycle.md` | Align primary criteria/fixtures/journeys with provenance, mandatory signed publication and finite review remediation. Ordinary QA has unprivileged CI; exact-QA production checks use candidate source downloads; actual public-asset validation follows authenticated publication, avoiding circular publication prerequisites. |
| `wiki/gate1/ai-sdlc/contract.manifest` | Recomputed hashes for the complete AI-SDLC protected set, same sole root. The original-oracle changes are separately specified below. |

## Evidence and candidate bytes

- The prior signed PT-046 and PT-072 explicitly required acknowledgement publication; that conflicts with mandatory real release authentication. Current code refuses it; the live lane honestly retains these two failures until the owner applies/signs this amendment.
- The live lane remains 83/88, with those two contract conflicts and three named environment gaps; no protected assertion was edited or recategorised as a pass.
- The isolated complete proposed lane runs 88 tests: 87 pass, one enrolled-owner-key environment gap, exit 1 preserved. All changed proving cases pass. A disposable-key CI mechanism check passes 2/2 separately and is not owner approval.
- The offline archive in that isolated run is local mechanism evidence only. Actual public-download criteria remain pending authenticated publication and trusted digest configuration.
- Deterministic graph remains 84 requirements, 84 primary criteria, 84 proving tests, 30 fixtures, 20 journeys and 11 packages. Both live signatures verify and all 32 programme-protected bytes match the original inventory.
- Complete local patch: `.context/pr159-owner-amendment-complete.patch`; inspectable candidate files: `.context/pr159-amendment-input/`; per-file before/proposed digests: `.context/pr159-amendment-digests.json`. `git apply --check` passes. Earlier preliminary and pre-PT060 patches/digests are superseded and must not be used.

Patch SHA-256: `64e470ddf9e0cb03a5a42fe50c1f6e05263e91d17042e39cccfbf807dce97766`.

Proposed contract-manifest SHA-256: `0c42557b98dd212cc3146a0bd246af29f9a2742137f0311075f8800aa84b6ef0`.

Signing confirmation digest: `684d18f0120e16d4e4811db2404c1330caa2443b7c4e1ab64b16b82c8c536d68`.

## Original-verifier supplement and complete bundle

N-15 also affects two PATH-based SSH calls in the original signed checker. Its live file is protected and remains unchanged. The supplement changes `scripts/check-advanced-spec.js` to use the shared platform resolver, updates the manifested `tests/advanced-spec-gate.test.js` with a hostile-PATH regression and the copied resolver dependency, and updates `wiki/gate1/testing-infrastructure.manifest`. It adds the exact delivered `rig/lib/ssh-keygen.js` bytes as a seventeenth signed entry. The helper is already part of the unprotected source commit and is not added by this oracle patch.

The isolated proposed checker suite passes 4/4; proposed manifest/coverage validates 17 files and 95 cases. Evidence: `.context/pr159-original-verifier-input/advanced-spec-gate.tap`. The live original signature still verifies 16 files/95 cases. The two related live checker calls remain pending this owner action, so N-15 is not fully closed merely by the unprotected signer/runtime fix.

Applicable tested source: `c01e84dc6474ff67e8778d1cd9e7dc4a87bfc471`. Complete all-amendments patch: `.context/pr159-owner-all-amendments.patch`; SHA-256 `eede4ba648701633868636c1659dc94083c912619db7de9a361e160b60376ede`. Metadata: `.context/pr159-owner-all-amendments.json`. It combines the unchanged AI-SDLC component with `.context/pr159-original-verifier-amendment.patch` (SHA-256 `9e06b7c02f29fc428d64f5580398c89746fedcc2e79d771c511dcbabb37596cf`). `git apply --check` passes against the current source tree. Required helper SHA-256: `4495489f9441c87bd14375ae3014a75e49971cd57abc8c5e90a54494fd224a04`.

Original proposed manifest SHA-256: `68409f60b7279619cdc891a3c4d080cf29bfd810df831ea1d5f5665fd4ae8794`. Original signing-confirmation digest: `a216975325959ef584163d0708ceba6cba50a15c498274403d1160446ac5da93`. Full before/proposed hashes and exact message: `.context/pr159-original-verifier-amendment.json`. Verify the current helper and component hashes before applying; if any bytes differ, regenerate and review instead of reusing these confirmations.

## Owner-only apply and signature

Review the exact patch and digest inventory first. In the existing owner terminal, apply the reviewed patch and sign under the existing configured key:

```sh
git apply --check .context/pr159-owner-all-amendments.patch
git apply .context/pr159-owner-all-amendments.patch
node scripts/check-traceability.js
node scripts/approve-gate1.js lock --confirm-digest-delta a216975325959ef584163d0708ceba6cba50a15c498274403d1160446ac5da93
node scripts/approve-gate1.js lock --programme ai-sdlc --confirm-digest-delta 684d18f0120e16d4e4811db2404c1330caa2443b7c4e1ab64b16b82c8c536d68
node scripts/approve-gate1.js status --programme ai-sdlc
node scripts/approve-gate1.js status
```

These exact digests authorise only their respective displayed proposed messages. Both signatures are required for the complete batch. If any candidate file changes, do not reuse it: regenerate the bundle and review the new digest. No key reference, personal identity or private material belongs in the patch, commit or GitHub upload. Both live signatures remain intact now; no owner ceremony ran during this remediation.

After the owner applies/signs, rerun current-byte ordinary and acceptance checks. Preserve existing binding-review history; use the authorised extra attempt only after the final committed candidate and required CI are ready. The unmodified live oracle is never passed off as the proposed one.

## Human record

Preparation authorised: owner directive, 2026-10-27. Application/signature: **pending owner action**. New signature: **not produced**. The protected proposal is reviewable and runnable; it is not production certification.
