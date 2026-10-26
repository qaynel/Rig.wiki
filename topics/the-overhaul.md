# QA and production closeout

The [standalone compatibility freeze](../reasoning/2026-10-23-standalone-compatibility-final-freeze.md) records the final shared-seam repair: only an actual adjacent fix/verifier pair advances inputs; standalone mutation and preceding read-only steps keep their correct semantics. Execution callers pass140 host/66 Linux, final Linux autofix/dispatch19/19 and oracle16/95. Complete verification and a fresh passing receipt on final bytes remain before push/required PR checks. Original criteria/counter12 are intact; no owner command or QA readiness is claimed.

The [previous repaired-candidate checkpoint](../reasoning/2026-10-22-repaired-candidate-final-freeze.md) and [scope](../specs/close-everything/2026-10-22-qa-closure-scope.md) retain all eighteen finding mappings, cross-review and macOS/Linux evidence. The [unchanged acceptance criteria with ledger](../specs/close-everything/2026-10-21-code-mode-review-acceptance.md) remains the closure bar. Run `.context/qa-closure/handoff.sh`; [HANDOFF.md](../../.context/qa-closure/HANDOFF.md) preserves model recovery. No new signing action is required. Current-byte full npm, fresh passing binding receipt and required exact-head PR checks remain delivery gates.

The GitHub test job was red on Linux for three runner-only reasons (shallow checkout, `CI=true` output mode, bwrap loopback errno), none visible on macOS; the [diagnosis](../reasoning/2026-10-23-ci-red-linux-runner-diagnosis.md) records each cause and fix. The workflows now check out full history and run the suite with the CI markers hidden, because it asserts local-mode output.

PR 153's test plan found the never-run clean-install E2E and release-eligibility/health workflows stale against the code (unsigned repository binding, CI env leaking into the gate, shallow checkout, missing setup-python); the [trace](../reasoning/2026-10-23-pr153-testplan-e2e-and-eligibility-fixes.md) records the fixes and the unverified `health` label risk.

## Current release checkpoint

The [October 21 code-mode review](../reasoning/2026-10-21-code-mode-binding-review-result.md) failed with four blockers and fourteen major findings. The [rejected report](../sources/reviews/v6.0.0-2026-10-21-code-mode.failed.review.json) and attempt history are preserved. All eighteen findings now have reviewed regression evidence in the closure ledger. The signed oracle is valid; the remaining delivery conditions are a full npm pass on final committed bytes, a fresh exact-byte passing review receipt, and green required checks on the pushed PR head.

Finding13's supported-provider execution remains honestly `unverified/first_run_required` wherever no real execution exists, as its acceptance contract permits; this never substitutes for GitHub PR checks. The release candidate is `6.0.1` (unreleased). Follow the ordered [deployment policy](../../rig/corpus/standards/change-management.md) and [closeout task list](../specs/close-everything/task-list.md). Production promotion requires automated health plus real-download clean-install evidence on the exact QA commit. No evidence carries across candidate changes.

The [host cleanup audit](../reasoning/2026-10-24-host-directory-break-relocation-audit.md)
keeps required host discovery trees at their vendor-defined paths. Current
candidate `29ee1f73` is committed locally and clean; its final full gate is
running. Fresh-checkout network-disabled Docker passes all 88 acceptance tests,
while public-release download evidence remains pending the authenticated 6.0.1
publication. [Current proof](../reasoning/2026-10-25-ci-green-committed-offline-proof.md).

The [PR159 remediation closeout](../reasoning/2026-10-26-pr159-resolution-complete-0845.md) records fourteen autonomous corrections and a green final full gate: core1463/1468 (five environment skips), secrets19/19, Pi15/15, MCP6/6. Both frozen contracts verify. The [review tracker](../specs/ai-sdlc-harness/25-pr159-review-tracker.md) preserves each acceptance outcome; the [owner questionnaire](../specs/ai-sdlc-harness/26-pr159-owner-questionnaire.md), [amendment request](../specs/ai-sdlc-harness/27-pr159-oracle-amendment-request.md) and [technical design](../specs/ai-sdlc-harness/28-pr159-remediation-design.md) record the remaining protected evidence/signing/release/admin boundaries. The ordinary lane is85pass, zero regressions and three environment gaps. No public-release proof or production readiness is claimed.

## Historical records

Earlier October closeouts and the September overhaul remain available in the [reasoning index](../index/reasoning.md), [close-everything scope](../specs/close-everything/), and [timeline](../index/timeline.md). They explain prior decisions and snapshots; they do not certify the current candidate. Rig remains one central corpus with agent-led, repository-aware onboarding. See [What Rig is](what-rig-is.md) and [Onboarding flow](onboarding-flow.md).
