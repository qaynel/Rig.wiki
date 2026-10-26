# Pending owner questionnaire

Prepared 2026-10-26 after the autonomous review fixes. Answer later; no answer
is inferred from silence. This questionnaire contains only unresolved decisions
or actions. Completed engineering fixes are recorded in the
[review tracker](25-pr159-review-tracker.md).

## 1. Which authority should certify independent evidence?

Worker completion and release readiness still trust locally writable execution,
review and check records. An agent with file access can fabricate these records.
The existing owner signature now binds the exact release evidence log, and
worker artifact changes invalidate the candidate digest, but those safeguards
do not prove who produced a successful check.

- [ ] **Verified external checks plus one signed integration batch (recommended).**
  Verify release checks directly against their existing CI identities and exact
  candidate; certify locally integrated worker evidence in one batch using the
  existing owner key. This reuses current CI and the sole trust root, but local
  completion remains provisional until that integration batch is signed.
- [ ] **Owner-signed evidence batch for all evidence classes.** Local and hosted
  records are accepted only after the existing owner key certifies their exact
  bytes and candidate. This works without depending on one CI provider, but
  increases human review/signing work and still requires inspection of the
  underlying check provenance.

Choice / constraints: ______________________________

The agent will prepare the exact evidence contract and tests for the selected
option before presenting a signing digest. Neither option adds a signing key or
allows an unsigned release.

## 2. When can you review and sign the corrected acceptance batch?

The frozen contract explicitly permits acknowledgement-only release publication,
while your settled policy requires a real signature for a release. Two frozen
proofs also need stronger assertions: one must inspect generated entrypoint
bytes, and another must reject a same-length asset mutation. The evidence
provenance rule selected above must join the same amendment session.

- [ ] **One combined review and signing session after the evidence contract is ready (recommended).**
  Preserve the existing key and ordinary configurable sign-off modes; require
  its real signature for release publication, then sign all approved oracle
  corrections together.
- [ ] **Defer signing and keep delivery blocked.** Keep the current signed
  bytes and all affected acceptance results unchanged until a later session.

Preferred time / handoff: ______________________________

The [filled amendment request](27-pr159-oracle-amendment-request.md) identifies
the exact affected tests and required assertions. A preliminary, unapplied
patch is retained locally at `.context/pr159-owner-amendment.patch`; it is an
inspection aid, **not a complete or signable amendment**. In particular the
positive post-release fixture and the chosen provenance protocol must be
completed before signing. No protected source, test, manifest or signature was
edited during this remediation.

## 3. May one additional binding review run on the final candidate?

The two allowed binding reviews were exhausted before this task. Independent
nonbinding Luna reviews covered these fixes, but they do not reset that counter
or create the release receipt. A fresh binding review must cover the final
candidate after the full suite passes.

- [ ] **Authorize exactly one further attempt after the candidate is frozen (recommended).**
  Keep the existing attempt history and use the explicit extra-review option;
  if it fails, its findings remain open and no further attempt is implied.
- [ ] **Keep the cap and defer the binding receipt.** Retain the reviewed diff
  for inspection, with delivery still blocked.

Answer: ______________________________

The command will use `--base origin/qa-prod`, the existing receipt/history paths,
the `ci-green-601-20261025` author context, and `--force-rereview`. Existing
reports remain intact. No extra binding attempt has been run by this session.

## 4. Who will perform the authenticated release and publish its trusted digest?

Your release-first choice remains in force. Local candidate archives do not
prove a real public download. After the amended contract, final gate, binding
receipt and exact-QA prerequisites pass, the release still needs your real
interactive authentication. The real-download workflow now refuses to run
without an independently trusted expected archive digest.

- [ ] **Use the existing guarded release handoff, then configure the authenticated digest (recommended).**
  The agent prepares exact candidate/archive bytes and the release request;
  you perform the enrolled-key authentication. An authorized repository admin
  sets `RIG_PUBLIC_ARCHIVE_SHA256` from that authenticated archive, after which
  the public-download/offline checks rerun on those exact bytes.
- [ ] **Defer publication and public-download acceptance.** Keep the candidate
  unpublished and leave the real-download criteria pending.

Release operator / admin / timing: ______________________________

Fresh GitHub lookup still reports no v6.0.1 release. Reading the repository digest variable is denied to this integration (HTTP 403), so its configured value is unverified; an authorized admin must inspect it.

Separately, the enrolled-key integration proof needs your local interactive
ceremony. A throwaway CI key proves only the mechanism. Run the hardware-signing
acceptance file with your existing local `RIG_GATE1_SIGNING_KEY` configuration
when you are ready; the agent has not invoked the enrolled key.

## 5. Who can enable a private vulnerability-reporting channel?

The earlier security review recorded that private vulnerability reporting was
disabled. Public documentation discloses that gap; changing repository security
settings remains an owner/admin action, outside the engineering authorization.
A fresh read-only GitHub check on 2026-10-26 confirms the setting is false. This session has not changed it or claimed the gap closed.

- [ ] **Have an authorized repository admin enable GitHub private vulnerability reporting (recommended).**
  This supplies a private route within the existing repository; verify the
  enabled setting and update the disclosure instructions afterward.
- [ ] **Provide another monitored private reporting route.** Name the actual
  monitored address/service and operator before it is advertised publicly.

Responsible admin / route: ______________________________

## Acceptance bookkeeping

Unresolved items: mutable evidence provenance; mandatory authenticated release
versus frozen acknowledgement publication; the two protected proof-strength
corrections; exhausted binding-review authorization; enrolled-key evidence;
authenticated publication and real public-download evidence; repository admin
security/digest configuration. Pending acceptance results remain unchanged.
Environment-bound result classification was fixed outside the frozen harness
and is deliberately absent from this questionnaire.
