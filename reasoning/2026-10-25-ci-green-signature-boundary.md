---
date: 2026-10-25
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes:
tags: interdependency
summary: Luna repair restores wiki inputs and allows a public release URL; existing three-file protected delta requires owner re-signing before full CI can be green.
---

At 2026-10-25 15:20 UTC, Luna implemented archive-job wiki restoration using ensure-wiki, signature verification before contract artifact upload, and the same contract artifact download for all matrix and Docker jobs. A fresh-checkout integration verifies wiki restoration and preservation of tracked oracle bytes. The Docker URL now uses repository variable RIG_PUBLIC_ARCHIVE_URL with the original fallback; it continues to download and execute the unchanged lane. Helper suites pass 8/8 after the new regression. Hosted-mode PT-017 passes 2/2 with wiki available.

Independent Luna review found the repair safe and identified the trusted-maintainer assumption for the archive URL: it must point to the actual published Rig asset, while a same-download SHA sidecar is transport consistency rather than authenticated release provenance. No bypass or skip is introduced.

Read-only programme verification exposes three preexisting protected deltas against the last signed manifest: tests/ai-sdlc/_harness.js, tests/ai-sdlc/hardware-signing.test.js, and wiki/specs/ai-sdlc-harness/16-test-manifest.md. The latter two introduce the explicit hosted software-key mechanism lane versus the owner-only ceremony. No new protected bytes were edited in this task. The proposed digest is e98d7997812acfb0bb368739ebef6bc57f76eab4321b72801d4061390e0c5093; owner authentication is required to sign it. The original 6.0.0 oracle still verifies 16 files/95 cases.

The integration API retry returned 403; existing keychain CLI login successfully retried Ubuntu on the same commit (run40204774377 attempt2), so no owner permission change is required. The wiki snapshot was published as 5c9153d. In flight: exact-byte full local gate, protected-change handoff details, and owner-only publication path audit. No full CI-green or release-ready claim is made.
