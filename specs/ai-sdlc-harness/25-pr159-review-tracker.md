# PR159 review resolution tracker

Both owner-supplied review reports are preserved verbatim in [first pass](../../reasoning/2026-10-26-pr159-qa-prod-review.md) and [second pass](../../reasoning/2026-10-26-pr159-review-gate-and-skipped-items.md). This mutable tracker records remediation evidence, not changes to the signed acceptance criteria. Original finding numbers are used only where supplied by the reviews; descriptive names distinguish the remaining items without inventing identifiers.

## Resolved acceptance results

Entries are added only after the corresponding correction and focused verification are complete. Final integration verification is recorded below; it does not close owner-only acceptance gaps.
| Review item | Acceptance outcome | Verification and limitations |
|---|---|---|
| Protected proving-test discovery | PASS: digit, underscore and dotted basenames are included in the protected set; traversal references refuse instead of disappearing. | New regression failed on release_v2.test.js before the fix. `node --test tests/pr159-oracle-discovery.test.js tests/gate1-approval-script.test.js`: 10/10 pass on 2026-10-26. No protected bytes changed. |
| Wiki publication secret preflight | PASS: mandatory deterministic scanning reads the exact staged blobs, including ignored files and NUL-containing content; scan failures refuse publication. | Worker focused secret suites 19/19, including two isolated real-Git publisher cases showing unchanged remote refs for secret detection and index-read failure. Values are redacted; no optional scanner required. |
| Claude reviewer permissions | PASS: actual Claude invocation exposes only Read, Grep and Glob. | Invocation regression passed 1/1 in tests/release-blockers.test.js; no binding-review attempt consumed. |
| N-17 catalogue shard coverage | PASS: shard numerator and denominator derive from actual strategy.job-index/job-total; matrix size changes cannot omit a partition. | Workflow-command execution and actual inShard partition checks pass for 1, 4, 5 and 7 jobs. Each service is assigned exactly once. |
| Complete archive trust boundary | PASS: baseline installArchive compares every file and exact metadata against independent checkout bytes. | Worker archive/journey/digest/preparation checks include a forged runtime with recomputed self-manifest refused before installation. Parent removed an unnecessary shell-installer self-manifest check after independent review showed it added no authentication. Existing three-file pin is superseded by whole-file coverage. |
| Binary embedding asset | PASS: explicit binary attribute disables text normalization for embeddings.i8. | git check-attr confirms binary, -diff, -merge and -text; archive integrity tests pass. |
| Embedding repeated asset re-hash | PASS: verified immutable buffers and bounded caller-independent vectors are cached; metadata changes re-run integrity checks. | New regression went red with 12 asset reads and green with zero. Memory integrity and source-reuse suites 11/11, including same-length corruption after load and unchanged known vector. index() warms the same process cache used by recall; persisted index is an inspectable rebuild/export, never trusted as arbitrary vectors. |
| Base-model licence provenance | PASS: immutable potion/BGE source pins and model-card digests are recorded; complete BGE MIT notice ships. | Primary-source retrieval and byte-for-byte quantization reproduction; source-reuse/asset integrity suites pass 12/12. |
| Vocabulary inherited licence | PASS: shipped potion vocabulary matches its pinned upstream; its BGE superset matches the Apache-2.0 BERT vocabulary byte-for-byte. MIT and Apache terms are retained and tokenizer metadata names both. | Full licence digest regression and recorded upstream checks; no first-run dependency added. |
| Apache review-continuity source notice | PASS: full pinned Apache licence, copyright and explicit Rig modification notice retained. | Source-reuse notice/digest check passes; licence is under rig/ and ships in the complete archive. |
| M-11 missing-environment reporting | PASS: result.json distinguishes environment_gaps from regressions and preserves all original failures and nonzero exit. | Runner integration went red on absent classification, then green with one real regression and one missing-evidence fixture. No frozen harness byte changed. |
| Replay execution isolation | PASS: the existing probed OS sandbox reads only copied fixtures; no repository mount, network or candidate writes are available. | VM-escape regression cannot read/write excluded .context sentinel; sandbox absence fails closed. Targeted integrated slice 24/24 after final test cleanup; broader worker suite 82/82. |
| Replay candidate digest coverage | PASS: excluded/mutable paths are refused, and each copied buffer is verified against its per-file hash in the initial candidate snapshot before execution. | Deterministic copy-read substitution went red before the final fix and now produces a gap; candidate bytes remain unchanged. Source digest is checked again after replay. |
| Platform sign-off lockout | PASS: rootless unavailable platform selection refuses; enrolled-root repositories can recover only through a root-signed transition to cryptographic mode. | Real throwaway-key selection/recovery/downgrade controls pass; same existing trust root and exact signed transition fields. |

## Autonomous work still in progress

Autonomous implementation and independent targeted reviews are complete. The final current-byte full gate passed on 2026-10-27. Provenance and mandatory signed-publication code now enforce the owner directive; protected amendment application and real owner/publication evidence remain separate pending steps.

## Owner-only inventory (acceptance results unchanged)

The [answered questionnaire](26-pr159-owner-questionnaire.md) records the owner’s 2026-10-27 choices; do not re-ask them. The [complete amendment request](27-pr159-oracle-amendment-request.md) has the exact unapplied patch/digest and owner commands. The additional binding attempt is authorised once and unused. Private reporting was verified enabled read-only. Actual enrolled-key authentication, exact-QA production evidence, signed publication and trusted actual-public-archive checks remain pending at their correct stages. Ordinary QA does not need publication prerequisites.



## Earlier integrated verification (2026-10-26)

- Focused root integration: 55/55 before the final replay race correction;
  final release/hardening/signoff slice: 24/24 after it. Independent reviewer
  reran the exact copy-substitution reproduction and confirmed a refused gap.
- Ordinary acceptance lane: 88 total, 85 pass, 3 environment gaps, zero
  regressions; nonzero exit preserved. PT-017 needs the enrolled owner key;
  PT-068/PT-077 need a real public release archive. Results saved separately
  at `.context/pr159-acceptance-no-env.json`; pending criterion entries are
  unchanged. No local candidate archive is counted as real-download proof.
- Both existing oracle signatures verify; graph remains 84 requirements,
  84 primary criteria and 84 proving tests. Full repository gate exited 0: secret checks 19/19, core 1463/1468
  (five environment skips, zero failures), Pi 15/15, MCP 6/6. Log:
  `.context/pr159-resolution-npm-test-final.log`.
- Local candidate archive SHA256:
  `91532f724c7d87ef5b13dd99310223f142422afa49395a070012cf339e0adc4a`.
  All three inherited licence files are present. This is local candidate
  evidence only, not permission to publish or a future release checksum pin.
- Mandatory scanner finds zero issues in 831 local wiki files before staging;
  the publisher separately repeats scanning against the exact staged blobs.


## Prepared hardening for unresolved items (no acceptance-result update)

Public-download verification code now refuses a missing or mismatched independent
expected digest, with match/tamper/missing-authority regressions passing. The
end-to-end download-integrity item remains pending until authenticated publication
and authorized digest configuration exist. It is intentionally excluded from
resolved acceptance rows and remains in the questionnaire.

Worker artifacts now join the candidate digest, and cryptographic release
approval binds the evidence log. Origin authentication for mutable worker and
release records remains unresolved; no acceptance outcome is changed for it.

The second review's pi-extension/Hermes note is informational: source was not
changed there; the ordinary version check confirms eight files at 6.0.1.


The completed tracker, questionnaire and companion design were published to the
GitHub Wiki after the mandatory exact-staged-snapshot secret preflight passed
(initial remediation snapshot `e534baf`, 2026-10-26). Product source changes
remain local and uncommitted; no product branch push, release or merge occurred.

## Current verification and new owner-directed fixes (2026-10-27)

- Final `npm test` exits0 on frozen source: secrets19/19; core1478/1483 (five skips, zero failures); Pi15/15; MCP6/6. Both oracle signatures verify;32 programme-protected files are unchanged.
- Frozen publishable digest: `ff49ca25e243b85c4624266825cb0303599d27ccdd0bcae0efa1cec1bb94cafa`,2294 files; before/after hashes match. Final log `.context/pr159-final-npm-test.log`.
- Lifecycle split, existing-CI origin/latest-SHA verification, exact signed integration batch, mandatory real release signature, historical signed artifact proof, canonical-root projection and post-await authorization recheck are implemented. Final focused provenance/security/signoff24/24 passes; independent targeted review has no remaining findings.
- Review convergence preserves full batches, evidence references, per-context counters and one-use extra authorisation; malformed/provider outcomes do not consume valid verdicts. All five independent findings plus context corruption/reset controls are resolved. Named check results in a review disposition remain reviewer assessments; independent CI and the signed batch provide execution provenance.
- Parent guarded-handoff check8/8; worker combined27/27. Local strong certification and a final exact-QA/signature check precede external release writes. No owner key, binding review, GitHub release or deployment ran.
- Live acceptance remains83/88: two old unsigned-publication expectations conflict with the owner directive, and three actual-key/public-archive criteria lack their real environments. No protected byte was changed or failure relabelled as pass.
- Isolated complete proposal87/88: only enrolled-owner-key environment gap; disposable CI signing mechanics2/2 separately. The archive is local mechanism evidence, not public-release proof. Proposed graph84→84→84 and all patch/manifest/signing hashes verify.
- Current design/SOW,34 supplemental acceptance rows and closeout tasks: [design](29-pr159-lifecycle-convergence-design.md), [acceptance](30-pr159-closeout-acceptance.md), [task list](31-pr159-closeout-task-list.md).
- Installed-source-context validator reports a missing installed semantic-index review; raw diagnostic retained. The project’s full source CI and exact staged secret/harness scans remain the source-candidate verification. No policy was disabled or unsigned approval invented.
