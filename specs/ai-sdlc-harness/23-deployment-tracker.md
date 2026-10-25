# Deployment readiness tracker

PR 159 is open from `vaibhav-kodiyan/ai-sdlc-harness` to `qa-prod` at
`6636ac3f655eb0ba98a9bd6fa1d9eb617a7e8114`. The CI repair and public-doc
cleanup are pushed and exact-head hosted checks are in progress; no new release is published. This tracker
supersedes the live-state role of the [archived handoff](../../archive/2026-10-24-implementation-handoff/README.md).
The historical source tree is retained for provenance; its status claims are
snapshots, not current release evidence. Raw inherited output is retained locally
at `.context/verification/inherited-npm-test-2026-10-24.log`.

## Evidence on 2026-10-25

| Check | Latest observed result | Evidence |
|---|---|---|
| AI-SDLC acceptance lane | 88 total, 84 pass, 4 fail. PT-017 needs `RIG_GATE1_SIGNING_KEY`; PT-068 and PT-077 need `RIG_PUBLIC_ARCHIVE` (a really downloaded archive); PT-046 reports missing `independent-review` and `scenario-coherence` evidence | `node --test tests/ai-sdlc/*.test.js` |
| Programme signature | `ai-sdlc contract protected`; signed digest `44a1d91b…ac9ff80` | `node scripts/approve-gate1.js status --programme ai-sdlc` |
| Required PR CI repair | Coherence now passes 66/66 live tracker declarations and focused integration 1/1; catalogue shard 5 lacked the full job's sandbox setup, now copied into the uncommitted workflow edit | `node scripts/check-coherence.js`; focused coherence test; Docker Node 22 shard 24/24 with namespaces, 23/24 without; actionlint |
| Advisory/public archive boundaries | PT-046's signed fixture lacks two required evidence classes; PT-017 requires owner key; v6.0.0 has no self-contained archive asset | [amendment candidate](24-pr159-pt046-amendment-request.md); old exact-head advisory logs |
| Integrated local repository gate | Final exact-byte run exited 0: main 1440/1445 pass, 0 fail, 5 skipped; secrets 15, Pi 15, MCP 6 pass. | `.context/pr159-npm-test-final.log` |
| Exact-SHA clean install | macOS arm64 fresh and existing repository scenarios passed; Linux/macOS hosted dispatch denied by HTTP 403 integration permission | `.context/pr159-clean-install-e2e.json`; GitHub dispatch error |
| Windows advisory | 15 failures on first repair SHA, including CRLF tokenizer drift, native backslash manifest/diff paths, known PT-017/PT-046 and downstream failures. Four-file follow-up repair is uncommitted and under test. | `.context/pr159-advisory-6636ac3f.log`; isolated `core.autocrlf=true` clone |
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

The configurable sign-off amendment's owner ceremony is complete. The current
task authorises CI repair, committing and pushing to existing PR 159. It does
not authorise editing or re-signing the protected PT-046 fixture, using the
enrolled owner key, changing GitHub security settings, merging or publishing.
The old exact-head CI is red; the next candidate needs a fresh hosted run. No
published real-download proof, production validation or release readiness is
claimed.

## Next authorised work

Finish the CI workflow repair and public documentation cleanup, review the
integrated code, then run the full repository gate on final bytes. Commit and
push the verified candidate to PR 159; inspect every required check on its
exact head. Preserve any honest protected failure; prepare the PT-046 amendment
for owner action and never manufacture passing release evidence.
