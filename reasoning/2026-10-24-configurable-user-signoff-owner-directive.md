---
date: 2026-10-24
source: intent owner
topics: the-two-gates, onboarding-flow
decisions: 
status: current
supersedes: 
tags: 
summary: User sign-off is configurable; a typed name is not a signature; weakening a mode requires the current mode.
---

# RIG — FINAL OWNER DIRECTIVE: CONFIGURABLE USER SIGN-OFF, SECURITY CORRECTIONS & IMPLEMENTATION COMPLETION

## 1. Objective

Complete the outstanding Rig AI-SDLC implementation changes, using the following owner decisions as authoritative product requirements.

**The central principle is that Rig must distinguish owner-authorised actions from actions an AI agent can perform independently.**

Do not assume that every user owns a physical FIDO2 key, uses macOS, or wants the same level of security.

Rig should be adaptable to each user's environment and assurance preferences through its forward-deployed onboarding process.

I authorise the agent to implement the necessary unprotected code changes, prepare protected-contract amendments, build test infrastructure, run tests and resolve engineering defects.

I will personally review and approve protected acceptance-contract amendments, perform required owner sign-offs, and make the final Git commit.

Do not commit, push, re-sign protected contracts or deploy on my behalf.

## 2. Replace Hardware Signing With Configurable User Sign-Off

The product-level concept should be **User Sign-Off**, rather than mandatory hardware signing.

The purpose of user sign-off is to establish the level of owner authorisation required before an agent can perform sensitive actions.

During onboarding, Rig's forward-deployed harness must interview the user, inspect the supported operating environment, explain the available assurance levels and configure the chosen mechanism.

### Supported approaches

**A. Strong cryptographic sign-off**

Examples include:

- macOS Secure Enclave keys authorised through Touch ID.
- FIDO2/security keys.
- Other supported hardware-backed or strongly protected signing mechanisms.

This is my chosen configuration.

Do not restrict acceptance to one hardware-key algorithm. Accept appropriately verified, human-authorised signing mechanisms according to their actual security guarantees.

**B. Platform-mediated owner authorisation**

On supported platforms, investigate mechanisms such as:

- Native macOS authentication.
- Linux PAM/polkit authentication.
- Explicit privileged operations requiring fresh owner authentication.
- Equivalent platform facilities where supported.

Do not assume that `sudo` or a password prompt automatically proves human presence. An agent may have cached credentials, access to an authorised session or the ability to invoke a privileged command.

A platform-mediated mode must demonstrate that the required approval cannot be silently supplied by the agent under the stated threat model.

Where that cannot be guaranteed, label the mechanism accurately and do not claim strong human-only assurance.

**C. Simple owner acknowledgement**

Allow users who prefer convenience to select a clearly lower-assurance option, such as a recorded acknowledgement or Markdown approval.

This is an intentional product choice, not an accidental fallback.

Explain that an agent with file-writing access may be able to forge such acknowledgement. Therefore, it is a declaration or self-attestation, not proof of independent human authorisation.

The user may accept that risk for workflows where the configured policy permits it.

### Required behaviour

- No silently selected sign-off mode.
- No automatic downgrade when a strong key is missing.
- No falsely claiming that typed text, `sudo`, Touch ID and cryptographic signing provide equivalent guarantees.
- Clearly distinguish *interactive approval*, *verified signer identity*, *human presence*, and *cryptographic artifact integrity*.
- Support genuine cryptographic release verification separately wherever a signed artifact is required.
- Record the selected sign-off policy, assurance level and relevant verification evidence.
- Ensure agent-controlled input alone cannot satisfy a mode that promises independent owner authorisation.

The aim is configurable assurance with truthful security guarantees—not forcing every user through my exact setup.

## 3. Allow Sign-Off Preferences to Change After Onboarding

The initial choice must not be permanent.

Users should be able to ask their agent:

- Switch my Rig approval mode.
- Set up verified signing.
- Use a different supported authorisation mechanism.
- Explain the security differences between the available modes.

The agent may assist with setup and update Rig's settings under the appropriate authority.

However, changing or weakening an existing security policy must itself require authorisation under the currently effective policy.

An agent must not autonomously downgrade the assurance mode to bypass a blocked approval.

Changes should be explicit, auditable, testable and reversible where appropriate.

Avoid introducing a second signing trust root or competing policy authority.

## 4. Apply the Remaining Security and Correctness Changes

### Release authorisation

Separate the configurable user sign-off decision from the cryptographic requirements of the release-verification process.

A typed owner name must not be represented as a valid cryptographic signature.

Implement the agreed assurance-policy architecture and ensure each workflow enforces its configured guarantee.

Prepare the corresponding amendments to the existing signed acceptance tests.

### Learning and recursive improvement

Replace synthetic success/failure claims with genuine red/green execution evidence wherever actual learning is being admitted.

Required sequence:

1. Execute the relevant check.
2. Observe and preserve the actual failure.
3. Apply the proposed correction.
4. Rerun the check.
5. Observe actual success.
6. Run relevant regressions.
7. Admit the improvement only when its evidence meets the required contract.

If there is no executable check, report an evidence gap.

Synthetic fixtures may remain for unit tests but must never masquerade as actual production learning evidence.

### Worker recovery

Worker reclaim must not depend solely on a self-declared flag indicating that a process has exited.

Verify the actual termination or loss of ownership according to the defined process model.

Also verify the reservation-time file state or hash before allowing another worker to reclaim the work.

Test interrupted sessions, stale workers, process-ID reuse and concurrent modifications.

### Reviewer separation

Preserve configurable reviewer separation.

A single-user setup may use the same model in separate sessions, provided the process guarantee is described accurately.

Do not require multiple providers or expensive independent models by default.

Stronger independence requirements may be selected for higher-assurance workflows.

## 5. Preserve One Canonical Rig Corpus

The source of truth is the central Rig corpus.

All supported agents should receive their required instructions and services from that canonical source.

Do not maintain independently authored copies under `.claude`, `.cursor`, `.codex` or equivalent host-specific directories.

Where host-specific discovery files or adapters are necessary, generate them through Rig's existing builders.

The intended behaviour is:

1. Maintain one canonical authoring corpus.
2. Package the required canonical content.
3. Detect the target host during installation or onboarding.
4. Generate or project the minimal required host-specific integration files.
5. Ensure those generated files do not become separate authorities.
6. Verify that each supported agent can locate and use the required instructions and services.

Do not omit essential router or onboarding instructions merely to satisfy a file-counting test.

Resolve the router/kit duplication question at the level of effective authority and actual loading behaviour.

If the signed scan needs correction, propose the required amendment to the existing contract.

Do not create a second corpus or duplicate router implementation.

## 6. Complete Automated Testing

I do not want to manually provision ordinary test environments.

Use the existing Rig test tooling and CI infrastructure to create reproducible validation environments.

Use:

- Docker or equivalent isolated environments for Linux testing.
- Native macOS runners for macOS-specific behaviour.
- Native Windows runners for Windows-specific behaviour.
- Real supported owner-authentication mechanisms where required.
- Real release-candidate archives for install and offline tests.
- Temporary test repositories and isolated fixtures.

Use mock interfaces only for tests where simulation is the actual purpose.

Do not treat a Docker simulation as equivalent to proving a native operating-system security property.

Complete and validate:

- All authorised AI-SDLC acceptance changes.
- User sign-off selection and enforcement.
- Sign-off upgrades and downgrades.
- Trust-root-missing and forgery rejection scenarios.
- Learning red/green evidence.
- Worker reclaim.
- Canonical corpus and generated host projections.
- Complete catalogue-of-services tests.
- Linux, macOS and Windows coverage.
- Offline clean installation.
- Full `npm test`.

Use the existing CI sharding mechanism correctly and verify that every shard actually executes its assigned tests.

## 7. Preserve Gate 1 Integrity

The AI-SDLC contract is signed and protected.

Do not modify protected tests or requirements without the necessary owner-controlled amendment procedure.

Prepare the changes as one carefully reconciled batch.

The historical amendment list should be reviewed against my updated decision that **user sign-off is configurable**.

Do not blindly implement the old proposal that all users must have a cryptographic signing key.

Instead, update the proposed criteria to require the selected assurance mechanism to be enforced correctly, with explicit distinctions between security levels.

For my configuration, verified Secure Enclave / Touch ID signing remains required.

Where release integrity specifically requires a cryptographic signature, preserve that requirement independently from the convenience-oriented owner-approval mode.

Provide the exact proposed contract diff, affected tests, security implications and expected digest change.

Stop for my approval and signing before applying any change that requires a new owner signature.

Do not use an unapproved test modification to obtain a misleading green result.

## 8. Execution and Ownership

Proceed autonomously with work already authorised.

Use subagents only where parallelism is genuinely beneficial. Assign distinct files and responsibilities, prevent write conflicts and preserve shared context.

Investigate and fix genuine engineering defects rather than repeatedly restarting broad research.

Keep progress updated in `IMPLEMENTATION-STATUS.md`.

Do not declare a task complete unless its actual proving evidence has been examined.

If a protected-contract amendment blocks implementation, complete all independent work and prepare a precise handoff for the owner.

## 9. Required Final Deliverable

Give me one concise executive report containing:

1. **Completed work:** Exactly what was implemented and verified.
2. **Sign-off architecture:** The supported modes, their security guarantees and how onboarding configures them.
3. **Canonical Rig corpus:** Confirmation that host-specific files are generated rather than separately maintained.
4. **Contract amendments:** The exact amendments requiring my approval, including why they are necessary.
5. **Testing:** Passing, failing, skipped and unverified checks, with reasons.
6. **Remaining blockers:** Separate agent-resolvable issues from genuine owner actions.
7. **Commit readiness:** Exact changed files, test status and any blockers before I commit.
8. **Next steps:** Precise instructions for me to review, authorise/re-sign, commit, run QA and eventually promote to production.

## 10. Final Instruction

**Implement and verify everything the agent is authorised to do. Do not transfer ordinary engineering work back to me.**

My responsibilities are limited to genuine owner decisions, required sign-offs and the final commit/release authorisations.

Rig should be secure when users choose stronger assurance and appropriately flexible when they explicitly accept lower assurance.

The goal is not to force a particular signing device or operating system.

The goal is a configurable, reliable, agent-resistant authorisation system that accurately enforces the guarantee each user selected, integrated with one canonical Rig corpus and a complete, reproducibly tested AI-SDLC harness.

**Stop only at a genuine owner-authorisation boundary. Do not commit, push, sign or deploy without my explicit approval.**
