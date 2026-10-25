# Sign-off amendment — prepared, not applied

Status (2026-10-25): applied and signed on 2026-10-24. The signed programme digest is `44a1d91b…ac9ff80`, which matches the signed `contract.manifest`. The steps below are the original instructions, kept for provenance. Do not sign the earlier “everyone must have a key” text. That proposal is withdrawn.

The owner’s later decision is that user sign-off is configurable. A typed name is not a signature. A missing key does not select a weaker mode. A written acknowledgement is a real choice and is labeled as a declaration, not as a signature. A release that must be signed still requires a signature that verifies against the one existing trust root. This owner’s own key remains the Secure Enclave key gated by Touch ID. Shared runners do not have that key, so the key proof stays an environment failure there rather than a simulated pass.

## What the owner confirms

Current programme digest: `2b2dc1287194224cfbbfeeb7c432997068fd699e5ed9c4462aaaa610ab03f56c`

Proposed programme digest, for this exact protected-byte patch and nothing else: `44a1d91b56b3c51f8df9fd2af4552eda7ea540ba74e0a1a3b6ac79ac5ae9ff80`

Recompute before signing with `node scripts/preview-signoff-amendment.js`. After the protected files are edited, the lock command prints the digest to confirm. If it differs, the bytes are not this patch.

## Protected text

Apply the replacements in `scripts/preview-signoff-amendment.js`. They are the whole protected diff:

- The hardware proof accepts the enrolled key’s algorithm, including the Secure Enclave P-256 key, and still refuses a missing key and a second signer.
- Publish refuses a typed name. An explicit acknowledgement can publish and is recorded as unsigned.
- The public-release rollback proof publishes through that same explicit acknowledgement.
- Learning without an executed check is a gap. A declared flag is not a caught failure. An executed before/after replay can still be admitted.
- Worker reclaim refuses a live process even when a flag says it exited, refuses changed bytes, and reclaims a dead process whose reserved bytes are unchanged.
- The requirement rows and fixture descriptions for those four proofs say the same thing.

## Code that must land in the same commit

These files are not in the signed set. The amended tests fail until these edits land with them. They are not applied yet, because applying them now fails the tests that are still signed.

1. In release publication, delete the branch that publishes on a typed name when no mode and no trust root are present. Return a refusal.
2. In learning evaluation, stop copying a declared flag into the caught result. Leave it empty and keep the gap.
3. In worker reclaim, stop trusting an exit flag and stop skipping the process check for the current process. Reclaim only when the recorded process has exited or its id has been reused, and the reserved bytes still match.

Do not add a separate signing-constants module. The allowed algorithms already live on the trust-root checker, and the new sign-off code calls that checker.

## Security effect

- A typed name can no longer publish, including when no key is enrolled.
- Acknowledgement is opt-in, labeled forgeable, and never sets a cryptographic signature.
- Cryptographic mode fails closed when the trust root is missing. It does not fall through.
- Weakening the mode through the supported change path requires a signature under the current mode.
- A raw rewrite of the policy file can still aim a new unsigned candidate at acknowledgement. It cannot produce a signed artifact. That ceiling is stated on the acknowledgement record.
- `sudo`, a password prompt, and a cached credential are not recorded as human presence.
- Worker recovery no longer accepts a self-declared exit.
- Learning is not admitted from a fixture flag.

## Left alone

The staged kit still omits the router and the onboarding playbook so a default install does not contain two discovered copies. The copy that agents load is the projected one. Putting those two documents back into the kit fails the already signed one-router check. Restoring them is a separate amendment of that older contract, not part of this programme’s digest. Do not sign it in this ceremony.

## After you agree

1. Apply the preview-script replacements and the three code edits above. Do not edit any other protected file.
2. Run `node scripts/preview-signoff-amendment.js` only before applying. After applying, run the lock, compare the printed digest with `44a1d91b56b3c51f8df9fd2af4552eda7ea540ba74e0a1a3b6ac79ac5ae9ff80`, and confirm it with Touch ID.
3. Run `node --test tests/ai-sdlc/release.test.js tests/ai-sdlc/public-release.test.js tests/ai-sdlc/learning.test.js tests/ai-sdlc/workers.test.js tests/user-signoff.test.js`. The hardware proof passes on this machine only when `RIG_GATE1_SIGNING_KEY` points at the enrolled key. A shared runner without that key still fails closed.
4. Commit. Do not push, publish, or promote until you decide to.
