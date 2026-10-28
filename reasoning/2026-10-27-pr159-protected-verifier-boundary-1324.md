---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
decisions:
status: current
supersedes:
tags: verification, trap
summary: Original verifier itself is manifested; transient edit restored before signing or delivery, with remaining hardening prepared only for owner amendment.
---

# Protected verifier discovery

The original wiki/gate1/testing-infrastructure.manifest explicitly includes scripts/check-advanced-spec.js. The coordinator initially directed the signer worker to fix its two related PATH-based SSH invocations, then checked the manifest and found this signed boundary. The worker was immediately instructed to restore that exact file from HEAD and retain its diff only as an unapplied proposal. The restore is complete; git diff reports no change to that file and node scripts/approve-gate1.js status verifies the original 16 files and 95 cases. No signature, manifest or original protected test changed.

The safe source fix covers the unprotected approval/signing helper and runtime policy verification through one platform tool resolver. The original verifier's PATH dependence remains an owner-only amendment. A separate original-oracle patch, exact manifest and confirmation digest are being prepared for the same review session as the already prepared AI-SDLC amendment. They share the existing root, but each original signed message remains independently verified and requires its proper owner signature. No agent may apply either amendment live.

The hostile-PATH regression must therefore avoid claiming that the unamended original verifier is hardened. It checks the unprotected approval/signing route with its normal final checker disabled solely in that disposable unit-test fixture; actual repository checks remain enabled and unchanged. Real-key signatures outside hostile PATH are verified normally. The residual original verifier issue is reported explicitly, not silently marked fixed. This discovery adds a required protected handoff item and does not justify relaxing real release signatures or sandbox isolation.

The independent sandbox/workflow rerun completed 28/28 with zero skips and exit 0. The official Gitleaks scanner is present for the final complete npm gate, eliminating its three optional-tool skips on this machine. Two Linux-specific controls cannot execute on this macOS machine and retain separate hosted Linux proof.
