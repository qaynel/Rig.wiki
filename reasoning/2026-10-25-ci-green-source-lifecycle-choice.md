---
date: 2026-10-25
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes:
tags: interdependency
summary: Luna prepared an evidence-preserving candidate/public-release lane split; owner choice is pending while the original six-file repair completes its full suite.
---

At 2026-10-25 15:36 UTC, the unchanged six-file repair still has no reported local npm failure after about fourteen minutes; catalogue remains CPU-active. A Luna draft under .context/ci-green/ separates current-commit downloaded archive validation from post-publication exact-tag public asset verification. Both run the complete unchanged lane with docker --network none; no failure filter or ignored exit is introduced. Candidate artifact transport cannot count as public-release proof. The public lane must run automatically on release publication and support exact-tag manual replay, restoring the contract wiki and verifying the owner-signed manifest before testing.

This addresses a lifecycle mismatch: the current PR/push Docker job tests immutable old v6.0.0 distribution bytes rather than the candidate. The alternative is to retain release-first ordering and prepare an owner-authenticated new release before the PR advisory can pass. The owner has been asked this one material choice; no dependent tracked change has been made. Published download proof remains mandatory in either approach.

Luna found no signed requirement demanding that every PR use an already published release URL, but the source distinction must be explicit: PT-077/R077 concern the public distribution, while the test itself consumes an archive path and does not authenticate its origin. The editable design/decision register must record a chosen separation; signed tests are untouched. The Docker image exists locally and an actual network-disabled candidate replay is now running. Next: inspect suite and Docker exits, receive owner source-lifecycle decision, then integrate/review/run the final gate if candidate bytes change before push.
