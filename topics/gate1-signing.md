# Gate signing

## Current state

The human-signed oracle covers business intent, acceptance, and manifested
testing infrastructure. The owner re-signed the applied test:e2e package-script
amendment on 2026-10-17; verification now passes for 16 files and 95 cases.
The [binding review checkpoint](../reasoning/2026-10-18-qa-binding-review-remediation-start.md)
found contradictions inside the signed prose and executable oracle after the
candidate passed local tests. The owner must apply the prepared batch amendment
and re-sign before a corrected candidate can receive a new binding review.
The [unsigned amendment progress](../reasoning/2026-10-18-qa-review-remediation-progress.md)
also records the approval-identity and signer-namespace gaps that require
owner changes to frozen testing infrastructure.
The [host-hook owner ruling](../reasoning/2026-10-18-host-hook-honest-gap-owner-decision.md)
selects an explicit available-but-not-integrated gap; its frozen host cases
must be amended and signed in the same batch.
[Host implementation checkpoint](../reasoning/2026-10-18-qa-host-gap-checkpoint.md)
records the hook correction and remaining frozen-oracle work.
[Grade-receipt boundary](../reasoning/2026-10-18-qa-grade-receipt-boundary.md)
sets the runtime evidence needed before AT-LF-7/8/9 can be amended.
[Current readiness](../reasoning/2026-10-17-qa-readiness-inventory.md) ·
[owner runbook](../specs/close-everything/owner-runbook.md)

## What the gate protects

Agents cannot move their own acceptance goalposts. An SSHSIG signature binds
the combined oracle digests to the single owner identity in
`wiki/gate1/gate1.allowed-signers`. The technical design is checked for
presence and remains editable; it has no second freeze. The same key is Rig's
only signing key at runtime: every approval verifies against the installed copy
([one trust root](../reasoning/2026-10-20-one-trust-root-owner-decision.md)).
[The gate](the-two-gates.md) · [frozen acceptance](../gate1/acceptance.md)

Local verification alone is not a barrier against a repository writer.
The trusted base-branch `gate1-pin` workflow checks the signature against a
fingerprint held outside the repository. That check must be required on QA and
production. Current protection must be verified at the release boundary; a
reporting-only check is insufficient.
[CI anchor](../reasoning/2026-09-02-gate1-ci-pin-anchor-implemented.md) ·
[anchor deployment](../reasoning/2026-09-02-gate1-ci-pin-anchor-armed.md)

## Changing the oracle

The requester files an [unfreeze request](../gate1/unfreeze-request.template.md)
with the exact proposed change and evidence. Only the human key holder applies
and signs frozen changes. Agents may prepare candidates and never run or
simulate the signing helper.

The owner runs `node scripts/approve-gate1.js`. On a re-sign, its first refusal
prints the proposed combined oracle digest and a command with
`--confirm-digest-delta`. The owner reviews the delta and runs that printed
command, then verifies with `node scripts/check-advanced-spec.js`. A single
file hash is not the confirmation digest. This is a batched re-sign, not a
new product grilling session.

Key configuration stays local and outside installed repositories. The key
holder is responsible for the required live-human act; SSH signature
verification proves identity and does not by itself prove hardware presence.
There is no signer recovery bypass. See the
[platform signing instructions](../gate1/signing-instructions.md).

## History

The [August gate archive](../archive/2026-08/gate-model-and-the-one-lock.md)
preserves the collapse to one gate and the rejected trust models. The
[September oracle review](../reasoning/2026-09-03-onboarding-hardening-oracle-review.md)
and [subsequent re-sign](../reasoning/2026-09-03-code-review-and-trace-fixes.md)
record earlier corrections. Those historical signature states are superseded
by the current verifier. The
[package-script incident](../reasoning/2026-09-04-gate1-package-scripts-break-and-revert.md)
explains why even test-command edits belong to the signed surface.
The [October diagnostic](../reasoning/2026-10-19-qa-closeout-oracle-diagnostic.md)
records the additional lint fixture updates needed in the current owner-only
amendment before the next signature.

The [trust-root review fixes](../reasoning/2026-10-20-trust-root-review-fixes-progress.md) trace prepares a second owner-only amendment (seven oracle case bodies, no title changes) after the failed re-review; it is unapplied until the owner signs.
The [verification record](../reasoning/2026-10-20-trust-root-review-fixes-verified.md)
confirms the prepared amendment's isolated oracle passes; it does not replace
the required owner signature or final-byte full gate.
The [applied-amendment checkpoint](../reasoning/2026-10-20-owner-amendment-applied-full-gate-wiki-budget.md)
confirms the owner applied and signed those exact amended bytes. The amended
cases and [final-byte full gate](../reasoning/2026-10-20-final-byte-full-gate-green.md)
pass. A fresh review receipt and exact-QA-commit promotion evidence remain.

The [ai-sdlc continuation checkpoint](../reasoning/2026-10-24-ai-sdlc-continuation-session-checkpoint.md)
confirms the new ai-sdlc contract signature pins the protected tests as they
were at signing — the five prepared amendments (hard-refuse publish, executable
learning fixtures, real-PID reclaim, Secure Enclave key acceptance) were not
applied to the test files before the ceremony and, by owner decision, batch
into the next signing session.
The [verification trace](../reasoning/2026-10-24-ai-sdlc-verification-and-catalogue-shards.md)
re-checked both signatures and the same five amendments. The staged-kit scan
exclusion is not required for the current one-router result; it is only the
way to copy those two documents into the kit as well.

The amended AI-SDLC contract is owner-signed and protected at approved digest
`44a1d91b56b3c51f8df9fd2af4552eda7ea540ba74e0a1a3b6ac79ac5ae9ff80`. Root
independently verified principal `gate1-owner` against the current bytes. The
6.0.0 oracle is unchanged. [Signing trace](../reasoning/2026-10-24-ai-sdlc-contract-signed.md)

The [2026-10-27 owner directive](../reasoning/2026-10-27-pr159-owner-lifecycle-and-convergence.md) supersedes release-first-on-PR instructions: ordinary QA uses unprivileged CI; production certification and authenticated publication remain separate, and post-publication checks use actual trusted published bytes. Review remediation must converge without losing history; protected corrections are prepared together for owner signing.

Current PR159 work: [design](../specs/ai-sdlc-harness/29-pr159-lifecycle-convergence-design.md), [44 criteria](../specs/ai-sdlc-harness/30-pr159-closeout-acceptance.md), [tasks](../specs/ai-sdlc-harness/31-pr159-closeout-task-list.md), and [complete owner batch](../specs/ai-sdlc-harness/27-pr159-oracle-amendment-request.md). Source follow-up `c01e84dc` is pushed, including the 67 existing owner-decision lines and unprotected signer/policy PATH hardening. Local full npm exits0: core1484/1486 (only two Linux-specific skips), secrets19/19, Pi15/15, MCP6/6. Both live signatures remain unchanged and the working tree is clean. All nine required checks and both full hosted workflows, including five catalogue shards each, now pass on this head. Fresh advisory remains Linux/macOS86/88 and Windows85/88; its frozen failures are explicit, not passed. N-15's original-verifier companion is protected and remains owner-only with the complete AI-SDLC amendment. Native Windows replay remains unsupported. Additional binding authority is unused.

[Actual-layout amendment check](../reasoning/2026-10-27-pr159-amendment-layout-0817.md): corrected proposed helper path; real clone evaluation; narrow PT060 diagnostic retains a nonzero result.

[Actual-layout result](../reasoning/2026-10-27-pr159-actual-layout-proposal-0820.md): proposal87/88 (only owner-key gap); hashes and live roots intact; earlier-head hosted gate green; correction gate active.

[Completed local correction gate](../reasoning/2026-10-27-pr159-local-gate-complete-1207.md): all stages completed without failures; fresh exact-head hosted checks follow. Concurrent owner prose remains outside the correction commit.

[Correction pushed](../reasoning/2026-10-27-pr159-correction-pushed-1209.md):18d37412, exact-head CI active; amendment integrity and private reporting reverified.

[Hosted replay and scanner evidence](../reasoning/2026-10-27-pr159-hosted-replay-and-scanner-1210.md): LinuxPT060 passed, real scanner11/11; remaining frozen failures explicit, full hosted gate active.

[Final packet audit](../reasoning/2026-10-27-pr159-final-packet-audit-1214.md):43 criteria, lifecycle7/7, real scanner11/11; awaiting full hosted gate only.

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
