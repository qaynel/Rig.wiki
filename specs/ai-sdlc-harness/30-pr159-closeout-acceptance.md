# PR159 closeout acceptance checklist

Derived from the owner's 2026-10-27 directive and prior pending questionnaire.
These are supplemental implementation/regression criteria and proposed oracle
corrections, not replacements for the signed primary criteria. A pending result
never counts as a pass. Full evidence and exact commands are recorded in the
final reviewer packet. The [design/SOW](29-pr159-lifecycle-convergence-design.md)
assigns disjoint ownership and sequencing.

| Acceptance criterion | Proving observation / command | Stage |
|---|---|---|
| Feature pushes and QA PRs retain ordinary tests and security checks. | Full `npm test`; lifecycle workflow regression. | QA |
| QA needs no interactive signature, published release, public digest or download proof. | Candidate job conditions and executed asset-selector cases in `tests/ai-sdlc-workflow-lifecycle.test.js`. | QA |
| CI candidate archives are explicitly provisional transport evidence. | Workflow labels; no candidate sidecar treated as publication authority. | QA |
| Production checks exact current QA SHA and refuses stale requests. | `release-eligibility.yml` equality before/after dependent jobs; deployment-gate tests. | Production |
| Prepublication clean install downloads exact candidate source and compares its complete tree. | `clean-install-e2e.js --sha <exact-QA-SHA>`; never uses a future public release. | Production |
| Published-asset checks run only after stable authenticated publication. | Lifecycle regression verifies release.published, stable-only, exact-tag checkout, clean container. | Published |
| Asset selection rejects wrong host/tag, missing/duplicate matching assets. | Execute the actual embedded asset selector against positive/negative fixtures. | Published |
| Missing or mismatched independent trusted SHA-256 refuses downloaded bytes. | `tests/public-archive-digest.test.js`. | Published |
| Actual public bytes perform offline meaning search without provider/account/model download. | Protected PT-068 after real publication; local archive is mechanism evidence only. | Published; pending artifact |
| All pinned inference assets are present and reject same-length mutation. | Proposed PT-077 mutation/restore/query controls; actual published archive required for final acceptance. | Amendment + published |
| Generated host instruction bytes route to the actual installed central router. | Proposed PT-066 inspects both real surfaces and router bytes. | Amendment |
| Local worker fields cannot certify independent origin. | Provenance forgery tests; local acceptance explicitly provisional. | QA + production |
| A single integration batch is signed under the existing sole root. | Real throwaway-key mechanism tests; owner certification remains a separate enrolled-key action. | Production |
| Candidate/evidence/worker-state mutation invalidates signed integration certification. | Tamper and stale-candidate controls in provenance suite. | Production |
| External CI identity is fetched and verified against repository, workflow, exact Git SHA and success. | Wrong identity/SHA/status and forged-local-record controls; API outage fails closed. | Production |
| Acknowledgement, typed name, forged flags and platform receipts cannot publish. | Unprotected sign-off regressions; proposed protected PT-046. | QA + amendment |
| Valid existing-root signature authorizes only the exact candidate/evidence. | Signed positive fixture and substituted-evidence negative controls. | Production + amendment |
| Post-release failure records exact artifact digest and recovery action. | Proposed signed PT-072 fixture; no unsigned positive publication. | Amendment |
| Review preflight consolidates findings, green checks and frozen candidate before binding attempt. | Review wrapper regression + documented operator sequence. | Production |
| Completed review reports retain full finding batch, candidate and audit history. | Review convergence tests; pass/interim cannot erase counters/history. | QA |
| Remediation re-review checks the batch, changed interactions and all required verdicts. | Review convergence prompt/input tests and complete disposition controls. | QA |
| Mandatory unresolved findings prevent success. | Shipped review-loop refuses bare pass or incomplete dispositions. | QA |
| Unchanged resolved findings require new evidence to reopen. | Shipped review-loop reopening regression. | QA |
| Serious new defects remain reportable during targeted re-review. | Remediation prompt and ledger controls. | QA |
| Provider errors/timeouts/malformed output consume no valid verdict attempt. | Existing and new review attempt-accounting tests. | QA |
| No automatic retry loop or silent counter reset occurs. | One wrapper invocation, preserved cap/history; exhausted authorization refuses. | QA |
| Exactly one additional PR159 binding attempt runs only after final readiness. | Existing history retained; no actual attempt during preparation. | Pending final frozen candidate |
| Private vulnerability reporting is enabled before documentation claims it. | Read-only GitHub API returned enabled=true on 2026-10-27. | Verified admin prerequisite |
| Both original signed contracts remain unchanged during preparation. | Both status checks + exact protected-file SHA-256 inventory comparison. | QA |
| Combined amendment has complete files, manifest, digest, traceability and owner command. | Unapplied patch dry-run, isolated candidate checks, digest verification. | Prepared owner handoff |
| No key material or signing identity reaches tracked/publishable artifacts. | Mandatory secret scanner and full npm hygiene gate. | QA + publication |
| Full integrated ordinary suite passes final bytes, with skips identified. | Fresh `npm test` log, exact exit and suite counts. | QA |
| Real enrolled-key integration is never represented by a disposable CI key. | Protected PT-017 integration lane, owner interactive authentication. | Pending owner ceremony |
| No production-ready claim precedes certification, publication and real public-byte checks. | Reviewer postscript explicitly distinguishes completed, proposed and pending evidence. | Closeout |
| A public release appears only after all signed assets verify on its draft and final authorization repeats. | `.context/ci-green/publish-release.test.js` proves upload/verification/check/publication order and failure leaves a draft. | Production |
| Replay cannot access repository/network; copied replay inputs match the approved snapshot. | `tests/ai-sdlc-review-hardening.test.js` sandbox and copy-substitution controls; unavailable sandbox stays a named gap. | QA |
| Archive comparison rejects changed metadata/bytes and added or missing files. | `tests/ai-sdlc-archive-install.test.js`; complete trusted checkout comparison. | QA + published |
| Binary model bytes survive transport and every inherited component has complete licence/provenance. | `tests/ai-sdlc-memory-integrity.test.js`, `tests/ai-sdlc-source-reuse.test.js`, archive install regression. | QA + published |
| Oracle discovery includes dotted/underscored/digit basenames and refuses traversal. | `tests/pr159-oracle-discovery.test.js`. | QA |
| Wiki publication scans exact staged blobs including ignored and NUL-containing content, failing on scanner read errors. | `tests/repo-secret-hygiene.test.js`; mandatory publisher preflight. | QA + wiki publication |
| Every actual catalogue matrix partition is covered without hard-coded omission. | `tests/catalogue-matrix-coverage.test.js` exercises changed matrix sizes. | QA |
| Acceptance failures retain nonzero exit and distinguish missing environment from regressions; recovery retains exact candidate binding. | `tests/release-blockers.test.js`, `tests/ai-sdlc-release-security.test.js`; preserved live and proposed result JSON/logs. | QA + production |
| Authorization that expires or changes during the latest-CI network lookup cannot create publication files. | `tests/ai-sdlc-release-security.test.js` clock-advance regression; full signature/message reverified after await. | Production |
| A repository-controlled PATH cannot substitute the Gate 1 signer or verifier tool. | Nonprotected signer-tool regression exercises hostile PATH; trusted platform binary is used or lookup fails closed. The original manifested verifier additionally requires the prepared owner amendment. | QA + owner amendment |
