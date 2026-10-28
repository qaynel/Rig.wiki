# PR159 lifecycle, provenance and review convergence

Working technical design, 2026-10-27. Authority: the
[verbatim owner directive](../../reasoning/2026-10-27-pr159-owner-lifecycle-and-convergence.md).
This document and the [acceptance checklist](30-pr159-closeout-acceptance.md)
are editable; neither changes the signed oracle.

The problem is misplaced publication prerequisites, locally forgeable evidence
origin, and repeated reviews without durable finding-batch resolution. The
outcome is develop → ordinary CI → QA → exact-QA production certification →
authenticated publication → actual published-byte verification.

| Package / owner | Existing seam and deliverable | Evidence and ordering |
|---|---|---|
| Lifecycle / Luna | Move public-asset acceptance from candidate pushes to stable release.published; retain ordinary workflows and exact-QA source-download E2E. | Workflow selector execution, digest refusal tests; independent of other packages. |
| Review / Luna | Preserve wrapper audit; comprehensive first report and controlled remediation report; shipped review ledger requires finding dispositions and current evidence. | Focused wrapper and real journey checks; never automatically consume the extra binding authorization. |
| Provenance / Luna | Verify external CI through existing GitHub identity; keep local worker claims provisional; existing-root signature binds integrated batch; publish always requires a signature. | Forgery, stale candidate, wrong identity, batch tamper, valid signature and unsigned-release refusal checks. |
| Integration / coordinator | Maintain policy/docs, untouched protected-byte inventory, combined unapplied amendment and reviewer evidence packet. | Both signatures, graph, focused integration, full npm gate, separate acceptance lane, independent nonbinding review. |

Reuse current workflows, GitHub API, SSH verification and sole Gate 1 root.
Candidate content digests and Git commit SHAs remain distinct. Mutable local
records never become external authority merely by adding a provenance label.
The batch signature binds its exact candidate and included evidence bytes;
substitution invalidates certification. Provider unavailability is a named
failure, never a successful check. No new service, dependency or signing key.

The release operator performs only enrolled-key authentication. The agent
prepares the complete amendment, checks and digest first. The repository admin
sets the trusted public-asset digest after authentic publication. Private
vulnerability reporting was verified enabled read-only on 2026-10-27, so the
security policy now advertises its real private route.

Rejected: public release requirements on feature PRs; local archives as proof of
public publication; self-reported CI identity; another signing root; routine QA
owner signatures; deleting attempt history after a pass; endless full-review
restarts; automatically resolving findings from a bare pass; suppressing a
serious new defect to force convergence.

Protected changes are proposed separately: mandatory signed publication and
valid signed post-release fixture; origin-authenticated production evidence;
generated entrypoint and same-length inference-asset mutation proofs; explicit
candidate/public-release timing in the signed contract and fixture descriptions.
No protected file is edited by this design or its implementation workers.

Publication uses the async `release-evidence.publish` boundary: process-verified external checks are freshly fetched for the existing configured GitHub origin, then the complete signature/message is reverified after the network await. Expiry, evidence, artifact assurance, Git HEAD, source and signed integration are checked before writes. Historical validation verifies the signed deterministic artifact digest. The local public signature envelope stays in release state and is absent from shipped artifact JSON. A source checkout may project the installed public root only as exact Git-HEAD canonical bytes (regular copy or canonical symlink); all other untracked source still refuses. The guarded local handoff completes this certification and final QA recheck before any GitHub write.

Remote release publication stages a draft, verifies the complete signed asset set by download and hash, repeats exact-QA/integration/owner authorization, then makes the draft public. Upload or final-check failures leave the release draft; an incomplete public release is refused. This ensures release.published sees the complete asset set.


## Final non-release follow-up

The owner requests every safely fixable check green. N-15 is a signer-tool trust-boundary defect: signing and verification must select the existing trusted platform SSH binary instead of repository-controlled PATH. Reuse the trust-root resolver if it is already suitable; no new signing root or owner-key invocation. A hostile-PATH regression must fail before the fix and pass afterward. The original scripts/check-advanced-spec.js is itself manifested and must remain unchanged live; its sibling fix is prepared only in the original-oracle owner amendment. The pending 67-line CLAUDE.md owner-decision record is included unchanged in the final source commit.

Native Windows currently has no safe task-sandbox adapter. Running Linux Rig inside WSL uses the existing Linux/bubblewrap implementation; invoking native Windows Node remains unsupported. Do not swap platforms, bypass isolation, skip assertions or claim Windows-native proof. A new cross-platform sandbox adapter requires a separately specified and verified trust boundary, not an ad-hoc wrapper to make a test pass. Release-policy PT-046/PT-072 remain covered by the complete proposed owner amendment; public-archive verification remains post-publication. Only genuine implementation defects are fixed in this follow-up.
