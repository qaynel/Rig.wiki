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

`review-receipt.js` tracks failures per `--author-context` in a sibling attempts file. A completed failing binding review increments the count; pass/interim results preserve cumulative failures and audit history. Once capped, another attempt requires explicit owner-authorized `--force-rereview`; the extra authority is one-use and never resets the counter. `--interim` is non-binding and cannot write a receipt. The wrapper tests and historical RIG-124 evidence are linked from the [decision index](../index/decisions.md) and [reasoning index](../index/reasoning.md).

## Authorities

- Review intent: [business specification](../gate1/business-spec.md)
- Working mechanism: [technical specification](../gate2/technical-spec.md)
- Acceptance IDs: [acceptance index](../index/acceptance-cases.md)
- Historical review sources: [reviews](../sources/reviews/)
- Delivery sequence: [change-management policy](../../rig/corpus/standards/change-management.md)

The [2026-10-27 owner directive](../reasoning/2026-10-27-pr159-owner-lifecycle-and-convergence.md) supersedes release-first-on-PR instructions: ordinary QA uses unprivileged CI; production certification and authenticated publication remain separate, and post-publication checks use actual trusted published bytes. Review remediation must converge without losing history; protected corrections are prepared together for owner signing.

Current PR159 work: [design](../specs/ai-sdlc-harness/29-pr159-lifecycle-convergence-design.md), [44 criteria](../specs/ai-sdlc-harness/30-pr159-closeout-acceptance.md), [tasks](../specs/ai-sdlc-harness/31-pr159-closeout-task-list.md), and [complete owner batch](../specs/ai-sdlc-harness/27-pr159-oracle-amendment-request.md). Source follow-up `c01e84dc` is pushed, including the 67 existing owner-decision lines and unprotected signer/policy PATH hardening. Local full npm exits0: core1484/1486 (only two Linux-specific skips), secrets19/19, Pi15/15, MCP6/6. Both live signatures remain unchanged and the working tree is clean. All nine required checks and both full hosted workflows, including five catalogue shards each, now pass on this head. Fresh advisory remains Linux/macOS86/88 and Windows85/88; its frozen failures are explicit, not passed. N-15's original-verifier companion is protected and remains owner-only with the complete AI-SDLC amendment. Native Windows replay remains unsupported. Additional binding authority is unused.

[Actual-layout amendment check](../reasoning/2026-10-27-pr159-amendment-layout-0817.md): corrected proposed helper path; real clone evaluation; narrow PT060 diagnostic retains a nonzero result.

[Actual-layout result](../reasoning/2026-10-27-pr159-actual-layout-proposal-0820.md): proposal87/88 (only owner-key gap); hashes and live roots intact; earlier-head hosted gate green; correction gate active.

[Completed local correction gate](../reasoning/2026-10-27-pr159-local-gate-complete-1207.md): all stages completed without failures; fresh exact-head hosted checks follow. Concurrent owner prose remains outside the correction commit.

[Correction pushed](../reasoning/2026-10-27-pr159-correction-pushed-1209.md):18d37412, exact-head CI active; amendment integrity and private reporting reverified.

[Hosted replay and scanner evidence](../reasoning/2026-10-27-pr159-hosted-replay-and-scanner-1210.md): LinuxPT060 passed, real scanner11/11; remaining frozen failures explicit, full hosted gate active.

[Final packet audit](../reasoning/2026-10-27-pr159-final-packet-audit-1214.md):43 criteria, lifecycle7/7, real scanner11/11; awaiting full hosted gate only.

[Required CI wait](../reasoning/2026-10-27-pr159-required-ci-wait-1218.md): full-suite jobs active; no source changes, retries or binding attempt.

[Final required CI green](../reasoning/2026-10-27-pr159-required-ci-green-1220.md): all nine entries pass;43-criterion packet ready; protected and publication boundaries remain explicit.

[Remaining non-release checks](../reasoning/2026-10-27-pr159-final-green-request-1318.md): owner requests all safe engineering completed; signer PATH and Windows replay are assigned to Luna; frozen release-policy conflicts remain owner-only.

[Non-release boundary audit](../reasoning/2026-10-27-pr159-final-green-boundaries-1321.md): hostile-PATH signer defect reproduced; native Windows remains unsupported; 44 supplemental criteria and all ordinary skip coverage are recorded.

[Protected verifier boundary](../reasoning/2026-10-27-pr159-protected-verifier-boundary-1324.md): original verifier restored unchanged; sibling PATH hardening is prepared only as an owner-applied amendment.

[Final signer gate](../reasoning/2026-10-27-pr159-final-signer-gate-1330.md): signer/policy21/21 and sandbox28/28; full gate restarted on stable Windows validation; original checker hardening remains owner-only.

[Complete owner batch](../reasoning/2026-10-27-pr159-all-amendments-ready-1335.md): both unapplied patches and signing digests are ready; refreshed live83/88 remains honest; full ordinary gate active.

[Full-gate progress](../reasoning/2026-10-27-pr159-full-gate-progress-1338.md): stable source, original/process checks progressed, catalogue still active; independent report and complete owner packet retained.

[Catalogue wait](../reasoning/2026-10-27-pr159-catalogue-wait-1342.md): full gate still active on unchanged six-file SHA inventory; no premature push or owner ceremony.

[Long-running gate](../reasoning/2026-10-27-pr159-gate-still-active-1347.md): unchanged source and no new failure; full catalogue gate still active before delivery.

[Catalogue process verified](../reasoning/2026-10-27-pr159-catalogue-running-1351.md): expensive full matrix remains actively running; no prompt block, bypass or source drift.

[Full matrix wait](../reasoning/2026-10-27-pr159-catalogue-wait-1354.md): CPU-active catalogue remains slower than prior baseline; no bypass, source edit or push.

[Follow-up full gate green](../reasoning/2026-10-27-pr159-followup-full-gate-green-1359.md): complete npm exit0, core1484/1486 with only two Linux skips; six source hashes intact; staged scan/push and fresh CI next.

[Follow-up pushed](../reasoning/2026-10-27-pr159-followup-pushed-1405.md): c01e84dc, full npm/staged scans pass, owner CLAUDE committed, clean worktree; fresh CI active.

[Fresh advisory confirmed](../reasoning/2026-10-27-pr159-fresh-advisory-confirmed-1413.md): c01e84dc has no new advisory failure; current cleanup/pin and five push shards green; full hosted test jobs still active.

[Final QA verdict](../reasoning/2026-10-28-pr159-final-qa-verdict-0414.md): exact c01e84dc has all required CI green; production/protected assertions remain pending, and public digest is never a QA merge prerequisite.
