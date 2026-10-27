# Review receipts

The [standalone compatibility freeze](../reasoning/2026-10-23-standalone-compatibility-final-freeze.md) records the final shared-seam repair: only an actual adjacent fix/verifier pair advances inputs; standalone mutation and preceding read-only steps keep their correct semantics. Execution callers pass140 host/66 Linux, final Linux autofix/dispatch19/19 and oracle16/95. Complete verification and a fresh passing receipt on final bytes remain before push/required PR checks. Original criteria/counter12 are intact; no owner command or QA readiness is claimed.

The [previous repaired-candidate checkpoint](../reasoning/2026-10-22-repaired-candidate-final-freeze.md) and [scope](../specs/close-everything/2026-10-22-qa-closure-scope.md) retain all eighteen finding mappings, cross-review and macOS/Linux evidence. The [unchanged acceptance criteria with ledger](../specs/close-everything/2026-10-21-code-mode-review-acceptance.md) remains the closure bar. Run `.context/qa-closure/handoff.sh`; [HANDOFF.md](../../.context/qa-closure/HANDOFF.md) preserves model recovery. No new signing action is required. Current-byte full npm, fresh passing binding receipt and required exact-head PR checks remain delivery gates.

## What a receipt proves

A release receipt is wrapper-authored, report-only evidence from a fresh review context. It binds the technical-spec digest, catalogue and referenced fragments, exact PR implementation worktree and base, reviewer context, timestamp, one verdict per current acceptance case, findings and unresolved cases. It is valid only for those exact bytes. It does not authorize implementation or sign Gate 1.

The reviewer returns verdicts and findings. The wrapper computes digests, starts the fresh context, records reviewer/model metadata and writes the receipt. Validation requires distinct author and reviewer contexts, current byte bindings, the exact acceptance-ID set, a passing verdict for every case, `unresolved: []`, and no blocker. Review receipts are excluded from the implementation digest to avoid self-reference; other tracked and publishable untracked files are included.

## Current review state

The [October21 rejected review](../sources/reviews/v6.0.0-2026-10-21-code-mode.failed.review.json) and [October22 seven-gap rejected report](../sources/reviews/v6.0.0-2026-10-22-qa-candidate.failed.review.json) are retained. The latter followed a green exact-candidate full gate1292+15+6 and exposed shipping seams that helper tests missed. Those seams now have real public-process proofs and cross-review repairs. No current passing receipt exists at this checkpoint. Preserve author context and counter11 for the necessary post-fix review; a pass is valid only on final unchanged bytes.

The owner authorizes completing the existing scope without repeat permission prompts. The exact final binding review still follows the receipt path after the candidate is ready; preserve author context and counter. A provider usage limit means preserve logs and resume from the scope and handoff. It never changes a finding's status or authorizes an automatic retry.

## Re-review cap

`review-receipt.js` tracks failures per `--author-context` in a sibling attempts file. A failed review increments the count; a pass clears it. Once capped, another attempt requires an explicit owner-authorized `--force-rereview`. `--interim` is non-binding and cannot write a receipt. The wrapper tests and historical RIG-124 evidence are linked from the [decision index](../index/decisions.md) and [reasoning index](../index/reasoning.md).

## Authorities

- Review intent: [business specification](../gate1/business-spec.md)
- Working mechanism: [technical specification](../gate2/technical-spec.md)
- Acceptance IDs: [acceptance index](../index/acceptance-cases.md)
- Historical review sources: [reviews](../sources/reviews/)
- Delivery sequence: [change-management policy](../../rig/corpus/standards/change-management.md)

The [2026-10-27 owner directive](../reasoning/2026-10-27-pr159-owner-lifecycle-and-convergence.md) supersedes release-first-on-PR instructions: ordinary QA uses unprivileged CI; production certification and authenticated publication remain separate, and post-publication checks use actual trusted published bytes. Review remediation must converge without losing history; protected corrections are prepared together for owner signing.

Current preparation: [diagnosis and worker boundaries](../reasoning/2026-10-27-pr159-diagnosis-0656.md).

[Integration checkpoint](../reasoning/2026-10-27-pr159-integration-0701.md): lifecycle checks pass; provenance and review remediation are still being verified.

[Review preflight](../reasoning/2026-10-27-pr159-review-preflight-0705.md) found five concrete convergence gaps now in batch remediation.

[Amendment draft](../reasoning/2026-10-27-pr159-amendment-draft-0710.md) exists unapplied; primary-test coverage and historical publication proof remain under verification.

[Isolated amendment and targeted re-review](../reasoning/2026-10-27-pr159-isolated-amendment-0713.md): graph complete; convergence fixes pass; disposition check results remain reviewer assertions.

[Verification checkpoint](../reasoning/2026-10-27-pr159-verification-0717.md): integrated56/56; isolated proposed88/89, one owner-key gap; provenance freshness in progress.

[Final gate start](../reasoning/2026-10-27-pr159-final-gate-start-0721.md): source frozen, focused63/63, full npm and live/proposed acceptance evidence renewing.

[Handoff boundary correction](../reasoning/2026-10-27-pr159-handoff-boundary-0724.md): superseded gate stopped for required trust-root projection repair; live acceptance remains83/88 with five explicit pending results.

[Handoff reproduction](../reasoning/2026-10-27-pr159-handoff-reproduction-0729.md): deterministic trust-root projection failure reproduced; narrow same-root repair in progress.

[Final verification](../reasoning/2026-10-27-pr159-final-verification-0733.md): code frozen; proposed87/88 (owner key), live83/88 (five named pending); full gate active.

[Hash and handoff verification](../reasoning/2026-10-27-pr159-hash-and-handoff-0736.md):84 unique primary tests, all proposal hashes verified, parent handoff8/8; full gate active.

[Gate progress](../reasoning/2026-10-27-pr159-gate-progress-0739.md): frozen bytes unchanged; full gate active; wiki preflight853/zero findings.

[Source validation](../reasoning/2026-10-27-pr159-source-validation-0747.md): installed-context index gap recorded, no policy weakened; generated output removed from candidate; frozen hash restored.

[Full gate green](../reasoning/2026-10-27-pr159-full-gate-green-0753.md): core1478/1483, five skips; secrets19/19, Pi15/15, MCP6/6; frozen bytes unchanged.
