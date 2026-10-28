---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
decisions:
status: historical
supersedes:
tags: verification
summary: Shared signer/policy resolver and installed payload pass21/21; final full gate restarted after Windows root validation, original protected verifier amendment in preparation.
---

# Stable unprotected fix and final full gate

The stable source diff includes the existing 67 owner-decision lines in CLAUDE.md, a shared rig/lib/ssh-keygen.js resolver, approve-gate1.js callers, policy fingerprint/verification callers, installed baseline payload projection and two behavior regressions. Unix uses fixed platform tool paths. Windows uses its absolute OS-provided SystemRoot and refuses relative/current-drive-rooted values; the process environment remains a trusted OS configuration input and an attacker-chosen absolute root is outside this PATH-specific mitigation. There is no fallback to repository PATH.

Independent Luna read-only review found no blocker in this unprotected diff. A real malicious-PATH signer regression and four simulated Windows root shapes pass. Parent reran signer plus installed policy bundle:21/21, zero skips, exit0 (.context/pr159-followup-signer-policy.log). Existing sandbox/workflow regression passes28/28. Both protected contracts verify and no protected diff remains.

The first new full npm run was deliberately stopped with exit143 after review exposed a Windows rooted-current-drive validation gap. Its log/exit are preserved as .context/pr159-followup-npm-test-superseded.* and are not passing evidence. The validation and regression were fixed before a fresh final full npm run started (session17149, .context/pr159-followup-npm-test.log, explicit .exit file on completion). Hashes of all six changed source files are recorded in .context/pr159-followup-tested-files.json and will be compared before push. No source changes are planned while this final gate runs.

The original signed checker remains unchanged and still resolves its own two SSH calls through PATH. An isolated original-oracle amendment is being completed, including the newly required helper and any test fixture dependency, complete manifest and exact confirmation digest. This is a separate message under the same existing root in the same owner review session as the AI-SDLC amendment. N-15 must not be reported fully closed before that owner-only sibling change is applied and signed. Windows-native replay remains unsupported; no skip or isolation bypass was introduced. Production signing/publication and real public bytes remain separate from ordinary QA.
