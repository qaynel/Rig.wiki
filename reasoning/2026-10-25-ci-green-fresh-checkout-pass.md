---
date: 2026-10-25
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes:
tags: interdependency
summary: Fresh-checkout hosted-mode replay passed all 88 acceptance tests; signed six-file candidate is staged and the final full local gate is active.
---

At 2026-10-25 15:25 UTC, a clone without wiki/specs restored the published wiki with ensure-wiki, verified the committed-candidate programme manifest/signature, built the public archive, and ran all 88 acceptance tests under GITHUB_ACTIONS=true with zero failures. Logs are .context/ci-green/fresh-checkout.log; this replay uses locally built bytes, not public-release evidence. The owner-signed wiki snapshot was published as 7919f32.

The six-file candidate is staged: workflow, ignore allowlist, CI-preparation regression, accurate runner summary, owner-authored manifest and signature. Independent Luna reviews cover the diff and supplemental signing-artifact inclusion. git diff --cached --check passes. The final npm test is active in the unsharded catalogue after several minutes, with no failure yet. No new tracked code edits are planned.

The optional installed-repository validate-commit CLI found no sanitation, exact-copy or secret issue, but reported absent .rig/context-index.json and semantic review; this source checkout has no installed context index. Its generated .rig/policy/control-evidence.json was moved to ignored .context/ci-green/validate-commit-control-evidence.json and empty generated directories removed. No denial was overridden. The repository secret gate is independently part of npm test.

Next: finish the local full gate, commit/push the six-file repair if green, inspect exact-head hosted matrix, then resolve the separately authenticated public-release prerequisite. Do not claim the Docker public-download criterion passed merely because the fresh-checkout built-archive replay passed.
