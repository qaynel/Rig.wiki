# Deployment readiness tracker

Current PR159 remediation is tracked in the [review resolution tracker](25-pr159-review-tracker.md). Earlier evidence below is historical and does not certify the changed candidate.

This tracker supersedes the live-state role of the [archived handoff](../../archive/2026-10-24-implementation-handoff/README.md).
The historical source tree is retained for provenance; its status claims are
snapshots, not current release evidence. Raw inherited output is retained locally
at `.context/verification/inherited-npm-test-2026-10-24.log`.

## Current status — 2026-10-27

Follow-up source `c01e84dc6474ff67e8778d1cd9e7dc4a87bfc471` is now pushed with the owner CLAUDE decisions and unprotected signer/policy PATH fix. Full local npm exits0 (core1484/1486, two Linux-only skips; secrets19/19, Pi15/15, MCP6/6). Both live signatures verify and the worktree is clean. All nine required checks and both full hosted workflows (push40517385141/PR40517394725, all five catalogue shards each) pass for this head. Fresh advisory40517384772/40517394644 retains Linux/macOS86/88 and Windows85/88, exactly the prior frozen failures, with no new regression. The previous-head hosted results below remain historical. N-15's protected original checker companion is prepared, unapplied and unsigned in the complete owner batch.

PR 159 is open from `vaibhav-kodiyan/ai-sdlc-harness` to `qa-prod` at source
HEAD `18d374126392dfb92f438366ab6960f4188b88b1`. Both hosted ordinary full-suite
runs pass on that exact source head; all nine required check entries are green.
The hosted AI-SDLC advisory lane is not green: Linux and macOS each pass 86/88,
and Windows passes 85/88. PT-046 and PT-072 fail on all three platforms under
the unchanged signed assertions; Windows also fails PT-060 on its unsupported
sandbox path. The top-level advisory workflow reports success only because
these platform jobs use `continue-on-error`. See
`.context/pr159-hosted-advisory-18d37412-summary.md` and
`.context/pr159-required-checks-18d37412.json`.

The unchanged live acceptance lane passes 83/88. PT-017 requires the enrolled
owner key; PT-068 and PT-077 require a real public-release archive. These are
named environment gaps. PT-046 and PT-072 are the two frozen-policy conflicts,
not implementation passes. The prepared, unapplied amendment passes those two
cases in isolation (87/88 overall, with PT-017 still environment-bound); it
must remain unapplied until owner review and signature. See
`.context/pr159-live-acceptance-result.json`,
`.context/pr159-amendment-actual-layout-evaluation.log`, and the
[amendment request](27-pr159-oracle-amendment-request.md).

The ordinary hosted full suite reports core 1475/1484 with nine explicit
skips, zero failures; secrets 19/19, Pi 15/15, MCP 6/6, and catalogue shards
5/5. The six Bun-dependent process checks passed separately on Linux, macOS
and Windows; the three Gitleaks checks passed separately using the pinned
official scanner. Evidence is indexed in `.context/pr159-required-checks-18d37412.json`
and `.context/PR159-REVIEWER-POSTSCRIPT.md`.

The original review's 20 findings reconcile as 15 fixed, three requiring the
owner amendment, N15 still open, and B05 as-designed. N15's checker-side change
is protected by the original signed testing-infrastructure manifest, so that
part remains an owner-amendment candidate; do not count it as fixed until the
protected change is signed and its final evidence is recorded. B05 was
accounted for as an intentional design disposition, not reported as a fixed
defect. No new release, production certification, owner authentication or
publication is claimed. Actual release-asset checks run only after stable
`release.published`; they cannot gate the publication that starts them.

## Historical release preparation — 2026-10-25 16:01 UTC

The owner chose to retain public-release downloads on PRs and prepare a new authenticated release first. Version6.0.1 metadata and public examples are prepared locally; v6.0.0 remains unchanged. No new tag/release/push or QA promotion is claimed.

The AI-SDLC programme verifies at owner-signed digest e98d7997812acfb0bb368739ebef6bc57f76eab4321b72801d4061390e0c5093. The original95-case oracle now verifies after the owner applied and signed the version-authority amendment at digest9844c38869271237765816473f326e68cd2b35a4d9125ced56a0a2e10950ee66. The6.0.1 install test passes; both signatures are valid.

Fresh-checkout and network-disabled Docker candidate runs passed88/88. The earlier full suite passed1439/1445 with1 wiki-budget failure and5 skips; the hub budget is now repaired (wiki checks29/29). Version/archive/preparation/standards17/17 and MCP6/6 pass. The owner amendment is complete; final full gate and fresh release review are next. Local candidate archive success is not public-release evidence. The guarded local publication helper is under final independent review; it requires exact-QA eligibility and a fresh owner SSHSIG before publication.

Details: [current handoff](../../reasoning/2026-10-25-ci-green-guarded-amendment-ready.md), [owner release-first choice](../../reasoning/2026-10-25-ci-green-owner-release-first.md).

## Earlier evidence on 2026-10-25

| Check | Latest observed result | Evidence |
|---|---|---|
| AI-SDLC acceptance lane | 88 total, 85 pass, 3 fail as of `57c9fd4f` (PT-046 fixed; row below was stale at 84/88). PT-017 needs `RIG_GATE1_SIGNING_KEY`; PT-068 and PT-077 need `RIG_PUBLIC_ARCHIVE` (a really downloaded archive) — all three environment-bound by design | `node --test tests/ai-sdlc/*.test.js` |
| Programme signature | `ai-sdlc contract protected`; owner re-signed at the `57c9fd4f` digest delta (`bb4594d7…ce0573c`) on 2026-10-25 | `node scripts/approve-gate1.js status --programme ai-sdlc` |
| Required PR CI repair | Coherence now passes 66/66 live tracker declarations and focused integration 1/1; catalogue shard 5 sandbox setup fix is committed (`6636ac3f`) | `node scripts/check-coherence.js`; focused coherence test; Docker Node 22 shard 24/24 with namespaces, 23/24 without; actionlint |
| Advisory/public archive boundaries | PT-046 fixed and owner-signed (`57c9fd4f`); PT-017 requires owner key; v6.0.0 has no self-contained archive asset | old exact-head advisory logs |
| Integrated local repository gate | Final exact-byte run exited 0: main 1440/1445 pass, 0 fail, 5 skipped; secrets 15, Pi 15, MCP 6 pass. | `.context/pr159-npm-test-final.log` |
| Exact-SHA clean install | macOS arm64 fresh/existing scenarios passed locally; re-dispatched hosted `clean-install-e2e` on 2026-10-25 and both `install (macos-latest)` and `install (ubuntu-latest)` passed — the earlier HTTP 403 did not reproduce | `.context/pr159-clean-install-e2e.json`; https://github.com/qaynel/Rig/actions/runs/40193272621 |
| Windows advisory | 15 failures on first repair SHA, including CRLF tokenizer drift and native backslash manifest/diff paths. Four-file follow-up repair is committed (`bb107789`, `6a3921ef`); confirmed green on the latest hosted run. | `.context/pr159-advisory-6636ac3f.log`; isolated `core.autocrlf=true` clone; `gh pr checks 159` on `57c9fd4f` |
| Independent repair-diff review | No additional code/doc defect; one high operational gap: no private reporting channel | `.context/pr159-independent-review.md` |

## Evidence on 2026-10-24

| Check | Latest observed result | Evidence |
|---|---|---|
| Both signed oracles | Verify; the approved sign-off amendment is protected under `gate1-owner` and the 6.0.0 oracle is unchanged | `node scripts/approve-gate1.js status` and `status --programme ai-sdlc` |
| Atomic graph | Complete: 84 requirements/criteria/tests, 30 fixtures, 20 journeys, 11 packages | `node scripts/check-traceability.js` |
| Quiet-machine full gate | Root suite 1360 tests: 1354 pass, 1 fail, 5 skipped, no cancellations; stopped before child suites | `.context/verification/npm-baseline.log` |
| Cause of that failure | Loose historical handoff log matched retired-path check; moved out of live tree | Root directory removed; original records retained in wiki archive/local evidence |
| Prior reported hang/temp-deletion failures | Neither reproduced in fresh run | Baseline log above; no stray test processes found before launch |
| Initial acceptance with local archive | 88 total, 87 pass, 1 fail | `.context/verification/acceptance-baseline.log` |
| Acceptance after real authorization repair | 88 total, 85 pass, 3 fail; additional learning gap under repair | `.context/ai-sdlc/result.json`; rebuild before final reliance |
| Release security regression | 4/4 pass | `.context/verification/release-security-green.log` |
| Phase/recovery/package checks | 11/11 pass; additional positive/negative phase checks 5/5 | `.context/verification/phase-security-green.log`, `phase-positive.log` |
| Memory/integrity checks | 20/20 pass before source-inheritance follow-up | `.context/memory-integrity-report.md` |
| Deterministic archive/runner checks | 2/2 pass | `.context/ci-archive-report.md` |
| Independent initial review | 18 actionable findings; remediation in progress | `.context/ai-sdlc-review.md` |
| Configurable sign-off amendment | Signed digest `44a1d91b56b3c51f8df9fd2af4552eda7ea540ba74e0a1a3b6ac79ac5ae9ff80`; post-signing focused suite 27/27 | `IMPLEMENTATION-STATUS.md` and programme status check |
| Host projection cleanup audit | No safe relocation candidates; 38 generated files reproducible and focused host suite 78/78 | `node scripts/check-rule-copies.js` and focused Node tests |

## Work and ownership

| Work | State |
|---|---|
| Authentication, public evidence enforcement and protected-byte digest | Implemented with new regression checks; final independent rereview pending |
| Phase input verification, durable pending effects, evidence completion and dependencies | Implemented with checks; final independent rereview pending |
| Corrupt-memory preservation, scope boundaries and model/tokenizer integrity | Implemented; source-library inheritance follow-up in progress |
| Workers, race-safe leases, spending, learning, safe uninstall and efficiency | Remediation in progress with independent integration review to follow |
| Deterministic public archive and advisory download matrix | Prepared locally; no hosted run claimed |
| Archive-driven trusted projection and complete installed kit | Integration and compatibility checks in progress |
| MIT notice and host-agent capability description | Landed locally; final archive must be rebuilt |
| Frozen-oracle corrections | Configurable sign-off amendment applied, owner-signed and independently verified; 6.0.0 oracle unchanged |
| Final complete repository suite, scenario/security rereview and cleanup | Pending integration freeze |

## Remaining owner/external boundaries

The owner reviewed and re-signed the PT-046 fixture amendment at `57c9fd4f`
(digest delta `bb4594d7…ce0573c`); that boundary is closed. PR 159's required
and advisory checks are green on that head except the three environment-bound
cases (owner key, real-download archive ×2), which are expected and by design.
Still outside this task's authorisation: merging PR 159, publishing a release,
changing GitHub security/permission settings, or using the enrolled owner key
for anything beyond the ceremony the owner already ran. No published
real-download proof, production validation or release readiness is claimed.

## Next authorised work

The CI repair is done and verified on `57c9fd4f`; exact-SHA clean-install
evidence is now captured on Linux and macOS (the prior HTTP 403 did not
reproduce on retry). Windows is covered by the AI-SDLC advisory lane rather
than this workflow. The one piece left is owner-gated: publishing a real
release archive (closes PT-068/PT-077) requires separate authorisation per
North star 26/27 — not implied by today's signature, not started.

Final authority: [2026-10-28 exact-head QA verdict](../../reasoning/2026-10-28-pr159-final-qa-verdict-0414.md). Public digest access remains403/unverified, but North star28 places that prerequisite after authenticated publication; it does not block ordinary QA merge.
