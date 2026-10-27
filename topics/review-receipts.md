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

Current PR159 work: [design](../specs/ai-sdlc-harness/29-pr159-lifecycle-convergence-design.md), [43 criteria](../specs/ai-sdlc-harness/30-pr159-closeout-acceptance.md), [tasks](../specs/ai-sdlc-harness/31-pr159-closeout-task-list.md), and the [complete unsigned amendment](../specs/ai-sdlc-harness/27-pr159-oracle-amendment-request.md). Correction `18d37412` is pushed; both full hosted push/PR suites and all nine required check entries are green. The recorded local gate completed all stages through MCP with zero reported failures (core1479/1484, five skips), but its top-level exit was not captured. Hosted advisory run 40501173044 recorded Linux86/88 and macOS86/88 (PT-060 passes), Windows85/88 (PT-060 fails on unsupported sandbox); all platform jobs failed on PT-046/PT-072, and post-publication was skipped. See the [current tracker](../specs/ai-sdlc-harness/25-pr159-review-tracker.md) for exact limitations. Production/enrolled-key/publication proofs remain pending. Additional binding authority is unused.

[Actual-layout amendment check](../reasoning/2026-10-27-pr159-amendment-layout-0817.md): corrected proposed helper path; real clone evaluation; narrow PT060 diagnostic retains a nonzero result.

[Actual-layout result](../reasoning/2026-10-27-pr159-actual-layout-proposal-0820.md): proposal87/88 (only owner-key gap); hashes and live roots intact; earlier-head hosted gate green; correction gate active.

[Completed local correction gate](../reasoning/2026-10-27-pr159-local-gate-complete-1207.md): all stages completed without failures; fresh exact-head hosted checks follow. Concurrent owner prose remains outside the correction commit.

[Correction pushed](../reasoning/2026-10-27-pr159-correction-pushed-1209.md):18d37412, exact-head CI active; amendment integrity and private reporting reverified.

[Hosted replay and scanner evidence](../reasoning/2026-10-27-pr159-hosted-replay-and-scanner-1210.md): LinuxPT060 passed, real scanner11/11; remaining frozen failures explicit, full hosted gate active.

[Final packet audit](../reasoning/2026-10-27-pr159-final-packet-audit-1214.md):43 criteria, lifecycle7/7, real scanner11/11; awaiting full hosted gate only.

[Required CI wait](../reasoning/2026-10-27-pr159-required-ci-wait-1218.md): full-suite jobs active; no source changes, retries or binding attempt.

[Final required CI green](../reasoning/2026-10-27-pr159-required-ci-green-1220.md): all nine entries pass;43-criterion packet ready; protected and publication boundaries remain explicit.
