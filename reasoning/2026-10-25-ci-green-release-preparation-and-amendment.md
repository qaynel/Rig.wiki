---
date: 2026-10-25
source: agent
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: superseded
supersedes: 2026-10-25-ci-green-offline-pass-full-gate-wait
tags: interdependency
summary: 6.0.1 metadata is prepared; old full suite failed only hub budget (now corrected), and the release exposes a three-file signed version-authority amendment requiring the owner.
---

At 2026-10-25 15:55 UTC, the owner selected release-first public-download verification. No lifecycle-source change was applied. Luna prepared 6.0.1 versions across manifests and mirrored MCP metadata, public install examples, changelog marked Unreleased, and one non-frozen README assertion deriving its version from package.json. Focused version/archive/docs tests pass.

The completed earlier full npm test was 1439/1445 pass, 1 fail, 5 skipped: only wiki/topics/distribution-and-release.md exceeded its 12000-byte cap due repeated progress summaries. Those summaries were consolidated with all immutable traces retained; focused wiki-budget/index checks now pass29/29 and the hub is10551bytes. No new waiver was created and no test was weakened.

Independent Luna review identified AT-DIST-1 in the signed original oracle hardcoding6.0.0, while unchanged AT-HD-5 specifies package-manifest version authority. Signed acceptance and business files also have current6.0.0 snapshots. The release cannot honestly pass without aligning all three signed artifacts. A guarded owner-only three-file proposal outside the live oracle changes the test to version-shape, acceptance to declared package version, and three business snapshots to the same authority. Expected batch digest9844c38869271237765816473f326e68cd2b35a4d9125ced56a0a2e10950ee66. Current live frozen files and signature remain unchanged; temporary focused test reproduced red then green. Owner review and signing remain required.

Luna also prepared an ignored authenticated publication helper using exact-QA workflow eligibility, deterministic archive bytes, and the existing single Gate1 key under rig-release. Its source-isolated worktree avoids altering the candidate. Independent review is tightening partial-publication recovery and end-to-end tests; no real key, merge, tag, release or push was invoked. No new public attestation/key upload is authorized. Next: finish the guarded owner packet, obtain required oracle signature, complete helper review, run final full gate, commit/push, and exact-QA release preparation.
