---
date: 2026-10-27
source: intent owner
topics: gate1-signing, review-receipts
decisions:
status: current
supersedes:
tags: verification
summary: Owner requests every safely fixable non-release check green; Luna tasks cover signing PATH and Windows sandbox, with protected amendment preserved.
---

# Owner request

Just make all the changes where you can, for most of the test screens, and absolutely do not forget the ones which you can absolutely not forget. I don't see why we cannot get all the test screens apart from the one which requires a release clause or something like that. Apart from that I don't see why we can't get every other test screen.

# Execution boundary and current evidence

Current source head is 18d37412. The existing 67-line CLAUDE.md owner-decision addition is still uncommitted; this task includes preserving and committing it. Three Luna workers investigate N-15 signer-tool PATH resolution, Windows PT-060 sandbox support, and every remaining acceptance failure/skip. Implementation is limited to signer tool resolution, existing sandbox/runner seams and nonprotected regression tests. Frozen tests, manifests and signatures remain unchanged; the prepared owner amendment is evaluated separately. No owner key or binding review attempt will be used.

The digest-variable API was rechecked read-only and remains HTTP 403. An unavailable public digest is a post-publication proof boundary, not a feature-to-QA prerequisite under North star 28. PT-046/PT-072 cannot be made green by restoring acknowledgement publication, because real signatures are mandatory. The investigation will establish whether Windows replay can execute with an existing safe adapter; hiding its failure is outside scope. Final candidate changes require a new complete npm gate and fresh exact-head hosted evidence.
