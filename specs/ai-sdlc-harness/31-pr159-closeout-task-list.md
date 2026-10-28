# PR159 execution and closeout

Scope and ownership: [design/SOW](29-pr159-lifecycle-convergence-design.md).
Behavioral acceptance: [complete checklist](30-pr159-closeout-acceptance.md).
Existing protected criteria stay unchanged until the human applies/signs the
[complete proposed amendment](27-pr159-oracle-amendment-request.md).

- [x] Separate ordinary candidate CI and authenticated-publication verification.
  Accept: no release/digest/signature prerequisite on QA; post-publication asset
  verification refuses wrong-source, absent/duplicate or untrusted bytes.
  Prove: `node --test scripts/ci-preparation.test.js tests/public-archive-digest.test.js tests/ai-sdlc-workflow-lifecycle.test.js` — 7/7.
- [x] Enforce independent evidence and mandatory real release signatures.
  Accept: local rows stay provisional; exact GitHub origin/SHA/workflow is fetched
  again before publication; signed batch/artifact/expiry controls fail closed.
  Prove: `node --test tests/worker-provenance.test.js tests/ai-sdlc-release-security.test.js tests/user-signoff.test.js` — final focused 24/24.
- [x] Implement finite review remediation and preserve authorization/history.
  Accept: complete batch and exact evidence references, one-use extra binding
  authorization, no silent counter reset, corrupt state refuses, serious new
  findings remain reportable. Provider failures do not consume verdict attempts.
  Prove: focused wrapper commands and 32 passing journey/hardening/protected
  review checks in `.context/pr159-review-convergence-report.md`; independent
  targeted follow-up in `.context/pr159-convergence-independent-review.md`.
- [x] Keep the existing guarded release handoff executable and ordered.
  Accept: real owner integration/publication signatures and local certification
  precede all external release writes; complete draft assets verify before final exact-QA/signature checks and public publication.
  Prove: `node --test .context/ci-green/publish-release.test.js` — parent 11/11; combined handoff/security/sign-off30/30.
- [x] Verify private reporting before changing the security policy.
  Accept: documentation names a working private channel, not a claimed setup.
  Prove: `gh api repos/qaynel/Rig/private-vulnerability-reporting` returned
  `enabled: true` on 2026-10-27; no administrative write occurred.
- [x] Prepare the complete owner amendment, hashes and proving cases.
  Accept: unapplied patch and full manifest consistent; 84 unique primary
  proving tests map to 84 requirements/criteria; live protected bytes unchanged.
  Prove: `git apply --check .context/pr159-owner-amendment-complete.patch`;
  `node scripts/check-traceability.js --dir .context/pr159-amendment-root/wiki/specs/ai-sdlc-harness`;
  `.context/pr159-amendment-integrity-current.log` and both live oracle status checks.
- [x] Evaluate the isolated proposal and preserve the live lane honestly.
  Accept: changed cases pass without editing live oracle; enrolled owner and
  actual-publication evidence remain distinct from disposable/local fixtures.
  Prove: `.context/pr159-amendment-actual-layout-evaluation.log` — 87/88, one owner-key
  environment gap; `.context/pr159-live-acceptance-result.json` — 83/88, two
  protected policy conflicts and three named environment gaps, both exit 1.
  Disposable CI signing mechanism passes 2/2 separately.
- [x] Confirm exact-head hosted CI for the pushed Linux correction and record its result.
  Accept: hosted checks for `18d374126392dfb92f438366ab6960f4188b88b1` pass; final local pipeline evidence is recorded without inventing a process exit status.
  Prove: hosted full push40501166119 and PR40501173083 pass; all nine required entries green. `.context/pr159-linux-final-npm-test.log` records all stages through MCP with zero reported failures: secrets19/19, core1479/1484 (five skips), Pi15/15, MCP6/6. Candidate implementation snapshot: `.context/pr159-linux-commit-source-snapshot.json` (`e52993a802aa228089407cb9306e134c36fe028f7cd68e60c75636e494117da6`, 2294 files); this is not a whole-worktree before/after digest comparison. Supplemental Gitleaks journal suite: 11/11, exit 0; log `.context/gitleaks-global-journal-test.log`.
- [x] Publish the current wiki and final reviewer postscript.
  Accept: mandatory exact-staged secret preflight passes; no false production
  certificate; complete current commands, counts and remaining owner boundaries.
  Prove: `node scripts/publish-wiki.js`; `.context/PR159-REVIEWER-POSTSCRIPT.md`.
- [ ] 🔒 Owner applies and signs the reviewed protected amendment.
  Accept: existing root verifies exactly the proposed digest; original oracle
  still verifies; no key/identity/private material is published.
  Prepared input: complete patch, digest inventory and owner-only commands in
  the amendment request. Agent has not applied or signed it.
- [ ] 🔒 Perform actual enrolled-key and production/publication ceremonies later.
  Accept: exact-QA hosted checks and binding receipt, real owner authentication,
  authentic public asset/digest and actual offline public-download acceptance.
  Prepared input: `.context/ci-green/OWNER-RELEASE.md`; the extra binding attempt
  remains unused until final candidate readiness. These never gate ordinary QA.


## Final non-release follow-up

- [x] Fix signer/public-key/policy PATH resolution once, project the resolver into installed runtime, and prove hostile-PATH and Windows root controls. Parent signer/policy21/21; sandbox/workflow28/28; independent report has no unprotected blocker.
- [x] Preserve and commit the 67 owner-decision lines with the tested fix: `c01e84dc6474ff67e8778d1cd9e7dc4a87bfc471`, pushed to PR159; worktree clean.
- [x] Full final ordinary npm exits0: secrets19/19, core1484/1486 with only two Linux-specific skips, Pi15/15 and MCP6/6. All six source hashes match the tested snapshot. Both complete-index and six changed staged-blob scans report zero secret hits.
- [x] Prepare the original-verifier supplement and combine it with the AI-SDLC owner batch. Proposed checker regression4/4 and manifest17/95; live original16/95 and all32 AI-SDLC protected bytes unchanged. Complete patch dry-runs clean against the committed source.
- [x] Confirm new exact-head hosted checks: all nine required entries and both full six-job workflows pass on c01e84dc. Current source/PR advisory counts are86/88 Linux/macOS and85/88 Windows, with the same real failures. Reviewer packet/wiki are refreshed with this evidence.
- [ ] Owner reviews/applies/signs both messages in the complete batch; this is the remaining original-checker and frozen release-policy boundary. Binding authority remains unused.

Native Windows PT-060 cannot be made green by removing isolation. There is no verified native adapter; the existing supported route is Linux (including WSL only when its bwrap probe succeeds). That is Linux evidence, not native Windows evidence. Actual enrolled-owner and published public-archive checks remain distinct from disposable/candidate mechanism tests.
