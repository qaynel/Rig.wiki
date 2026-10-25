---
date: 2026-10-25
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes: 2026-10-25-ci-green-release-preparation-and-amendment
tags: interdependency
summary: Guarded three-file version-authority amendment is independently reviewed and awaits owner invocation; authenticated release helper passes fixture-key recovery checks.
---

At2026-10-25 16:01 UTC, the guarded owner packet is ready at.context/ci-green/UNFREEZE-AT-DIST-1.md, batch-proposed.diff and apply-at-dist-1-amendment.js. Independent Luna recomputed every old/proposed hash and exact digest9844c38869271237765816473f326e68cd2b35a4d9125ced56a0a2e10950ee66. The live original oracle remains unchanged and verifies. The helper changes only the reviewed version-authority batch when the owner invokes it in a terminal, then delegates to the existing signer; cancellation/failure rolls back all six oracle/manifest/signature/signer files to original bytes, as verified in a temporary fixture. The owner has been asked to execute this required signing step.

Version6.0.1 checks pass; focused archive/preparation/standards tests17/17, MCP6/6, and wiki budget/index29/29 pass. The index synthesis was condensed within its existing byte waiver rather than raising the limit. The complete prior suite failed only the repaired wiki hub budget; a new full suite cannot pass the6.0.1 candidate until the owner applies the version pin amendment.

The ignored publication helper now selects release-eligibility.yml, uses an exact-SHA detached evidence worktree, verifies one-root owner SSHSIG before any public write, checks fresh exact-QA eligibility and deterministic archive digest, and resumes missing uploads without clobbering conflicting tag/assets. Operator auth inputs stay local; no new public attestation is authorized. Fixture-key flow tests cover wrong key, stale QA, missing eligibility, partial publication resume and conflicting assets. Owner-only sign mode loads the existing local signer configuration and Secretive socket, requires a TTY and saves signature mode0600 without printing key paths. Final independent helper review is in flight.

No real owner key, merge, tag, release or push has been invoked by the agent. Next: receive the owner-amended oracle, run the exact-byte final repository gate and fresh release review, commit/push, then finish exact-QA authenticated release preparation and preserve real-public-download PR verification as chosen.
