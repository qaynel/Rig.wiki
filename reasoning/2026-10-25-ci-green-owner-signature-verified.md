---
date: 2026-10-25
source: intent owner
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: current
supersedes:
tags: interdependency
summary: Owner authenticated the exact AI-SDLC digest; both oracles verify, and the new programme manifest/signature are now explicitly included for committing.
---

Owner supplied this terminal result verbatim:

```text
node scripts/approve-gate1.js lock --programme ai-sdlc --confirm-digest-delta e98d7997812acfb0bb368739ebef6bc57f76eab4321b72801d4061390e0c5093
ai-sdlc contract signed; the 6.0.0 oracle is unchanged
```

Independent verification passed for both programmes after this action. The new programme manifest/signature were ignored by wiki/gate1/* and absent from the candidate git tree. Luna added a two-file allowlist under wiki/gate1/ai-sdlc, leaving signing instructions and all other wiki content local. The owner-authored signature and manifest will now travel with the CI candidate, while the three contract docs restore from the published wiki and are checked against that committed manifest. No private key or owner authentication input is staged.

The superseded local suite was stopped after the owner signature changed candidate bytes; the final full npm test restarted against the now-stable candidate. Independent Luna supplemental review found no new findings. All 88 acceptance tests passed under hosted-mode simulation with a locally built archive; this is built-byte evidence only, not public-release evidence. The existing v6.0.0 public source archive remains incompatible with the new archive manifest. Next: fresh-checkout replay, final suite, commit/push, hosted matrix verification, and explicit public-release boundary.
