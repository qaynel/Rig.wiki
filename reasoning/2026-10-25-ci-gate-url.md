---
date: 2026-10-25
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: current
supersedes: 2026-10-25-ci-green-final-gate-ten-minute-checkpoint
tags: interdependency
summary: Public CI URL now names the expected 6.0.1 release asset; the signed full gate is still active without a reported failure.
---

At 2026-10-25 16:24 UTC, the repository variable RIG_PUBLIC_ARCHIVE_URL was set and read back as https://github.com/qaynel/Rig/releases/download/v6.0.1/rig-public-6.0.1.tar.gz. This is the actual public-release source selected by the owner, not an Actions artifact. The asset is not published yet; download failure remains correct until the exact-QA release is authenticated and published. No key, secret or signing material was uploaded by this configuration change.

The final local npm gate on committed candidate 29ee1f73 is still active in the catalogue, with no reported failure. The source tree is unchanged. Fresh offline 88/88, both signed oracles, coherence and the reviewer CLI preflight already passed. Next: inspect the final exit, obtain the binding review receipt, push and verify hosted jobs, then prepare the authenticated exact-QA release. No tag/release or promotion has happened.
