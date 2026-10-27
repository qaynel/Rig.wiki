# PR159 execution and closeout

Scope and ownership: [design/SOW](29-pr159-lifecycle-convergence-design.md).
Behavioral acceptance: [complete checklist](30-pr159-closeout-acceptance.md).
Existing protected criteria stay unchanged until the human applies/signs the
[complete proposed amendment](27-pr159-oracle-amendment-request.md).

- [x] Separate ordinary candidate CI and authenticated-publication verification.
  Accept: no release/digest/signature prerequisite on QA; post-publication asset
  verification refuses wrong-source, absent/duplicate or untrusted bytes.
  Prove: `node --test scripts/ci-preparation.test.js tests/public-archive-digest.test.js tests/ai-sdlc-workflow-lifecycle.test.js` — 6/6.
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
  precede all external release writes; final exact-QA and signature checks repeat.
  Prove: `node --test .context/ci-green/publish-release.test.js` — parent 8/8.
- [x] Verify private reporting before changing the security policy.
  Accept: documentation names a working private channel, not a claimed setup.
  Prove: `gh api repos/qaynel/Rig/private-vulnerability-reporting` returned
  `enabled: true` on 2026-10-27; no administrative write occurred.
- [x] Prepare the complete owner amendment, hashes and proving cases.
  Accept: unapplied patch and full manifest consistent; 84 unique primary
  proving tests map to 84 requirements/criteria; live protected bytes unchanged.
  Prove: `git apply --check .context/pr159-owner-amendment-complete.patch`;
  `node scripts/check-traceability.js --dir .context/pr159-amendment-root/wiki/specs/ai-sdlc-harness`;
  `.context/pr159-amendment-integrity.log` and both live oracle status checks.
- [x] Evaluate the isolated proposal and preserve the live lane honestly.
  Accept: changed cases pass without editing live oracle; enrolled owner and
  actual-publication evidence remain distinct from disposable/local fixtures.
  Prove: `.context/pr159-amendment-evaluation-final.log` — 87/88, one owner-key
  environment gap; `.context/pr159-live-acceptance-result.json` — 83/88, two
  protected policy conflicts and three named environment gaps, both exit 1.
  Disposable CI signing mechanism passes 2/2 separately.
- [x] Finish the full ordinary gate and exact-source comparison.
  Accept: `npm test` exits 0 and the frozen publishable source digest is unchanged.
  Prove: `.context/pr159-final-npm-test.log` exits0: secrets19/19, core1478/1483 (five named skips), Pi15/15, MCP6/6; before/after implementation digests match.
- [ ] Publish the current wiki and final reviewer postscript.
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
