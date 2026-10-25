---
date: 2026-10-25
source: agent
topics: distribution-and-release, testing-strategy
decisions:
status: current
supersedes:
tags: interdependency
summary: PT-046's signed fixture needs a two-list amendment; the offline test is green on built bytes, while the published v6.0.0 release has no matching asset and private vulnerability reporting is disabled.
---

# PR 159 readiness boundaries checkpoint

At 2026-10-25 07:29 UTC, the focused `node --test --test-name-pattern='PT-046' tests/ai-sdlc/release.test.js` reproduced the advisory failure locally: the final publication setup lacks `independent-review` and `scenario-coherence`. Signed R071 and passing PT-071 require those classes. A precise two-list fixture amendment was prepared in `wiki/specs/ai-sdlc-harness/24-pr159-pt046-amendment-request.md`; no signed byte was edited. PT-017 still requires the enrolled owner key and a real owner action.

The local archive and install regression suite passed 7/7 (`node --test tests/ai-sdlc-archive-install.test.js scripts/ci-preparation.test.js`). This demonstrates current built bytes, not a published real-download install. GitHub release v6.0.0 remains latest and has zero attached release assets. The CI offline job downloads its older source tarball and correctly fails the new archive-manifest proofs.

The GitHub API reports `private-vulnerability-reporting.enabled=false` for `qaynel/Rig`. Current `SECURITY.md`, `CODE_OF_CONDUCT.md`, and the issue contact link claim the disabled private advisory endpoint. This is a public documentation defect for the final cleanup; enabling the feature is an owner-controlled repository setting. Branch protection details returned HTTP 403 to this integration, although `gh pr checks 159 --required` identifies the main test, process cleanup, and Gate 1 pin checks.

In flight: Luna A investigates coherence, Luna B investigates Linux lint-format; neither has integration/push authority. Next: integrate evidence and repairs, then clean up public docs, review independently, run the final gate, and push the candidate if locally green. Release approval and signed amendment remain owner-only.
