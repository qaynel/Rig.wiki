---
date: 2026-10-27
source: agent
topics: gate1-signing, review-receipts
decisions:
status: current
supersedes:
tags: verification
summary: Luna confirms no native Windows sandbox defect to patch safely; N-15 reproduced through hostile PATH and shared signer verification seams are being fixed.
---

# Remaining engineering and unavoidable boundaries

N-15 was reproduced: a fake PATH-first ssh-keygen executes during public-key derivation. Fixing only that caller would leave the same trust boundary in the original oracle verifier and runtime policy verifier. The Luna implementation scope therefore includes scripts/approve-gate1.js, scripts/check-advanced-spec.js and rig/lib/policy.js with one shared trusted-platform tool resolver and nonprotected hostile-PATH regression coverage. The protected oracle is unchanged.

The sandbox investigation found no WSL adapter to reuse. Native Windows lacks a verified sandbox and refuses before replay execution. A safe native adapter would introduce a new filesystem/network/process boundary and requires separate design and end-to-end proof; an untested WSL wrapper is not a fix. Existing sandbox/workflow regressions passed 28/28. WSL/Linux can run the current bwrap adapter only after its actual probe succeeds; that is Linux evidence, not Windows-native evidence. Details: .context/pr159-windows-replay-followup.md.

The acceptance audit confirms PT-046 and PT-072 already pass under the isolated prepared amendment, while the original frozen tests correctly remain red against stricter publication code. PT-017 requires the owner's real enrolled-key ceremony for owner evidence; hosted disposable-key passes prove only the signing mechanism. PT-068/PT-077 require actual published bytes for publication evidence. Every ordinary-CI skip on the previous head has separate executed coverage. The 20-finding ledger reconciles as 15 fixed + three owner amendments + N-15 open + B-05 as-designed. The mutable deployment tracker is updated without rewriting historical records. The supplemental acceptance list now has 44 criteria, adding hostile-PATH refusal.

Next: finish and independently review N-15, preserve and commit the 67 existing owner-decision lines, run complete npm with the available official scanner and Bun, refresh the proposed-amendment integrity, push only after green, and collect fresh exact-head CI. No binding review or owner signature is consumed.
