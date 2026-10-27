---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
status: current
summary: Complete initial unapplied amendment patch exists; exact coverage and historical publication-proof hardening remain in flight.
---

Built the first complete unapplied amendment covering protected harness, release/public-release/worker/review/portability cases, requirement register, test manifest, customer lifecycle and recomputed contract manifest. The generated patch passes git apply --check. Its digest remains provisional until the workers finish final schema and proof corrections; no signing handoff digest is final yet. The candidate retains 84 one-to-one requirement IDs; parent is checking each changed primary criterion is actually proven by its own protected test rather than an unrelated supplemental suite. A root publication-integrity gap was identified at validatePublished: matching local artifact and mutable publish hashes cannot authenticate publication. The provenance worker is adding historical verification using the same existing-root release signature and exact artifact binding, plus a forged-record regression. Publication events must not invalidate their own integration batch. The review worker is finishing all five independent findings before targeted re-review. Next: final isolated amendment evaluation, integrated ordinary tests and final full gate. Actual protected files and signatures remain unchanged.
