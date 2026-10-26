# PR159 frozen-contract amendment request

Status: prepared for owner decisions; no human authorization or re-sign exists.
This is a review request, not permission for an agent to edit protected bytes.
The [execution skill](../../../.agents/skills/rig-execution/SKILL.md) states:
“A frozen test changes only after a filled unfreeze request records the evidence
and the human key holder re-runs `node scripts/approve-gate1.js`.” The owner-locked
oracle rule independently requires the same human action.

## Tests and specification to change

- `tests/ai-sdlc/release.test.js`, PT-046: acknowledgement currently publishes;
  retain readiness as reporting, refuse acknowledgement/typed/platform-only
  publication, and prove a genuine existing-root signature can authorize the
  exact candidate and evidence batch.
- `tests/ai-sdlc/public-release.test.js`, PT-072: replace the positive
  acknowledgement-published fixture with an honestly labelled throwaway-key
  signature fixture; preserve real post-release artifact/incident assertions.
- `tests/ai-sdlc/portability.test.js`, PT-066: inspect the generated instruction
  surface and installed router relation, rather than only equal step labels.
- Same file, PT-077: mutate each installed inference asset without changing its
  length, assert rejection, restore it, and retain real-download/offline proof.
- `tests/ai-sdlc/workers.test.js`, PT-031, and release eligibility cases
  PT-044/PT-045/PT-046: add forged and tampered provenance controls plus valid
  independent authority fixtures after the owner chooses the evidence rule.
- `wiki/specs/ai-sdlc-harness/15-gate1-contract.md`: align the release
  authorization sentence and primary criterion with the existing mandatory
  release-signature policy; specify evidence provenance without adding another
  trust root. Update the proving-test manifest and lifecycle only where their
  described fixtures/mappings change; preserve one primary test per criterion.

## Proposed change and why

The signed lower-assurance publication expectation contradicts the owner's
settled release-authentication rule. Readiness and mutable local records cannot
establish independent origin. Current protected portability assertions also
miss concrete violations (wrong generated instruction bytes and same-length
asset corruption). Ordinary sign-off remains configurable; the release's real
signature requirement and one-key trust root do not change.

## Evidence

- [x] Encoded specification conflict: the second owner-supplied PR159 review
  identifies PT-046's `declared.published === true` assertion versus owner
  decision 26. PT-072 also requires acknowledgement publication and must be
  included, preventing a partial amendment.
- [x] Weak oracle: PT-066 checks equal step names; PT-077 checks only a
  64-character digest string. Their protected files remain unchanged.
- [x] Mutable provenance: independently reproduced local evidence records and
  worker journals can assert pass. Added hardening binds worker artifact bytes
  and release evidence bytes but does not certify record origin.
- [x] Existing independent authority mechanisms: one Gate 1 SSH trust root;
  existing exact-QA CI checks. Owner questionnaire selects their evidence role.

A preliminary diff exists at `.context/pr159-owner-amendment.patch` solely for
inspection. It is incomplete until the provenance choice and positive signed
publication fixture are included. Do not apply it as a signing instruction.

## Human authorization

Key holder: pending. Date: pending. Authorized scope/decision: pending.
No consent is inferred from autonomous engineering authorization.

## Re-sign record

After the owner approves and applies the complete batch, validate traceability,
then use `node scripts/approve-gate1.js lock --programme ai-sdlc`. The safe
first invocation refuses changed bytes and prints the exact digest delta; the
owner reviews that delta before adding `--confirm-digest-delta <printed hash>`.
Use the existing enrolled key; never put its identity or key reference into a
committed artifact. Verify both programme and original signatures afterward.
Current signatures remain valid; no signing command has run in this session.
