---
date: 2026-10-27
source: intent owner
topics: distribution-and-release, review-receipts, gate1-signing
decisions: PR159-LIFECYCLE, PR159-CONVERGENCE, PR159-PROVENANCE
status: current
summary: Owner separates ordinary QA CI, production certification and published-byte verification; authorizes convergence fixes and one prepared amendment batch.
---

# Rig v6.0.1 — Owner Clarifications and Revised Instructions

I've reviewed the pending owner questionnaire. I want to clarify several architectural decisions before proceeding.

## 1. Separate ordinary CI from production release certification

**Why are release-specific checks being imposed on the feature-to-QA workflow?**

I want you to examine the existing CI/CD pipeline and explain which tests genuinely require an authenticated release, which can run against an ordinary candidate, and why they are currently placed where they are.

The intended lifecycle is:

**Feature branch → `qa-prod` → `prod` → authenticated public release**

These stages have different responsibilities.

**Feature branch → `qa-prod`:**
- Run ordinary CI: builds, unit tests, integration tests, security checks and applicable regression tests.
- Verify that the candidate is suitable for QA.
- Do not require release signing, a GitHub release, published archive digests, or public-download evidence.
- Avoid unnecessary privileged or interactive owner actions.

**`qa-prod` → `prod`:**
- This is the production promotion boundary.
- Run the comprehensive release-readiness gates, provenance verification, required binding review and release-contract checks.
- Require the relevant trusted evidence and approvals.
- Fail closed if genuine production-release prerequisites are not satisfied.

**After authenticated production publication:**
- Verify the real published artifact.
- Validate its trusted SHA-256 digest.
- Run public-download and offline-installation acceptance against the actual published bytes.
- Do not substitute a locally generated archive for authenticated publication evidence.

A release check must not create a circular dependency in which a release is required to pass the gate that authorises that very release.

Where appropriate, use pre-publication validation followed by post-publication verification.

**Do not disable ordinary CI or weaken quality gates. Relocate release-only requirements to the correct lifecycle phase.**

Before modifying any protected acceptance contracts, identify exactly which existing workflow, test and policy requirements must change and why.

## 2. Evidence provenance and signing

For Question 1, I select **verified external checks plus one signed integration batch**.

However, I do not want a design that requires my interactive signature every time an ordinary feature branch enters QA.

Reuse the existing CI provider, identity verification and signing infrastructure. Avoid unnecessary new trust roots.

Distinguish between:
- Routine CI evidence.
- Provisional local worker evidence.
- Production-release certification.
- Authenticated publication evidence.

Explain where signing is genuinely necessary, then implement the minimum defensible mechanism.

For Question 2, I authorise preparation of the combined acceptance-contract amendment, including the stronger entrypoint and asset-mutation proofs.

Preserve mandatory real-signature requirements for actual release publication. Prepare the complete amendment, evidence and digest for my review before requesting a signature.

## 3. Binding reviews — the original intent of the attempt limit

I want to clarify the fundamental reason I introduced a limit on binding reviews.

**This was not a cost-saving measure. It was a safeguard against endless review and regression cycles.**

The problem I encountered was:

1. The agent submits code for review.
2. The reviewer identifies issues.
3. The agent fixes those issues.
4. Another full review identifies additional, previously unreported issues.
5. The agent fixes those.
6. Another review identifies something else.
7. This continues indefinitely.

I do not want an agent that spends its entire lifecycle reviewing and fixing its own work without ever converging.

Equally, **I do not want arbitrary review caps that prevent legitimately necessary verification**.

I want you to redesign the review lifecycle around convergence, completeness and deterministic acceptance.

My preferred model is:

**A. Comprehensive preflight**

Before consuming a binding review attempt:
- Run all deterministic tests and acceptance checks.
- Perform independent, nonbinding code reviews where useful.
- Examine the complete candidate against the relevant requirements and architecture.
- Consolidate, deduplicate and resolve all known findings.
- Ensure the candidate is frozen and the relevant CI is green.

**B. One comprehensive binding review**

Conduct one independent binding review of the final candidate, with the expectation that it examines the complete relevant change rather than progressively discovering obvious issues over successive attempts.

**C. Targeted remediation**

If findings are reported:
- Record every finding against the exact candidate and affected requirements.
- Fix the complete batch.
- Add deterministic regression tests where appropriate.
- Verify the fixes and their interactions.
- Avoid restarting a full open-ended review merely because a fix was applied.

**D. Controlled re-review**

An additional binding review should establish whether the reported findings have been resolved and whether the remediation introduced material regressions.

Do not treat every remediation cycle as an opportunity to generate an unrelated, unbounded new backlog.

However, never suppress a genuinely serious new defect simply because it was previously missed. Record and address it explicitly.

**E. Termination criteria**

Design an explicit convergence and termination policy:
- No infinite automatic review loops.
- No silently resetting attempt counters.
- Provider errors and timeouts must not consume valid review attempts.
- No declaring success while mandatory findings remain unresolved.
- No repeatedly reopening unchanged findings without new evidence.
- Clear escalation when the process genuinely fails to converge.

The goal is **maximum accepted, tested engineering work with minimum unnecessary iteration**, not minimising review expenditure at the expense of correctness.

For the existing v6.0.1 candidate, I authorise **exactly one additional binding review attempt after the candidate is genuinely ready**, if still required by the current contract.

Do not consume that authorisation prematurely.

I want a permanent solution to this review-loop problem, not another temporary increase in the attempt counter.

## 4. Production release responsibility

For Question 4, I select the existing guarded release handoff.

But clarify the lifecycle distinction:

**A feature branch entering `qa-prod` is not a production release.**

The release process belongs at the `qa-prod` → `prod` promotion/publication boundary.

The agent should automate all unprivileged preparation, verification and artifact generation.

I will perform the genuinely necessary interactive authentication with my existing enrolled signing key.

I am also the repository administrator, so I can configure `RIG_PUBLIC_ARCHIVE_SHA256` after the authentic published archive digest has been established.

Do not ask me to perform tasks that can safely be automated.

## 5. Private vulnerability reporting

For Question 5, I approve GitHub private vulnerability reporting.

**I am the repository administrator, and I will enable it.**

You should:
- Provide the exact setting that needs to be enabled.
- Verify through a read-only check once I have enabled it.
- Update the security documentation only after verifying that the setting is active.

Do not claim this is already complete.

## 6. What I expect next

First, inspect the current workflow, review policy and protected acceptance requirements. Do not assume the existing gates are correctly placed.

Give me a concise diagnosis of:

1. **CI/CD boundaries:** Which release checks are unnecessarily imposed on feature-to-QA promotion, and which truly belong to production promotion or post-publication?
2. **Review convergence:** Why did the present implementation require repeated binding reviews, and what permanent design will prevent an endless review/fix cycle?
3. **Evidence and signing:** Which operations genuinely need my authenticated involvement?
4. **Contract amendments:** What protected policies and tests need to change to implement this correctly?

Then prepare and implement the necessary authorised, non-protected engineering changes, with runnable proving tests.

For protected contract changes, follow the established owner-amendment procedure and present the complete, signable amendment rather than modifying protected files without approval.

Preserve provenance, independent evidence verification, security boundaries and production-release correctness.

**My objective is a straightforward workflow: develop → validate → QA → promote to production → publish and verify.**

I do not want production-publication bureaucracy imposed on routine QA work, nor an endless loop of reviewers finding one new issue after another.

Build a robust solution to both problems and make these behaviours permanent properties of Rig, not one-off exceptions for v6.0.1.