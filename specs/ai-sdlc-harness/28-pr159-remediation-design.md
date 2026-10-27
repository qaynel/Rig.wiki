# PR159 remediation technical design

Working design, 2026-10-26. Companion decision/progress records are the dated
PR159 resolution traces under wiki/reasoning; live outcomes are in the
[review tracker](25-pr159-review-tracker.md). Neither this page nor the tracker
changes the signed acceptance contract.

## Implemented boundaries

- Publication scans staged Git blobs using one repository-owned deterministic
  secret floor, including NUL-containing bytes. Read/list failures stop before
  commit/push. Scanner diagnostics omit matched bytes; optional Gitleaks is
  additional evidence, never a prerequisite for this control.
- The Claude reviewer receives Read/Grep/Glob tools. No command-execution tool
  can mutate the candidate through that driver.
- Replay uses the existing probed OS sandbox, separate read-only copied fixture
  inputs and writable scratch output. The repository is not readable from the
  replay child. Copied buffers must match per-file hashes from the original
  candidate snapshot, and the candidate digest is checked again after replay.
  Node VM restrictions are convenience only; the OS mount/profile is the
  security boundary. Missing sandbox support produces a named evidence gap.
- Worker artifact bytes join the candidate digest; worker state/leases remain
  mutable. Release signatures cover the exact evidence-log digest using the
  existing trust root. These changes prevent byte substitution but do not
  authenticate the origin of writable local evidence records.
- Unavailable platform sign-off requires an enrolled root for recovery.
  Recovery can only strengthen to cryptographic mode, verified under that
  same root over the exact policy transition. No automatic downgrade exists.
- Baseline archive installation compares the complete file set, every byte and
  metadata against the independently trusted checkout before projecting bytes.
  The actual public-download CI path also requires an independent expected
  archive digest. A checksum supplied by the downloaded archive is insufficient.
- Embedding loads verify all asset digests before retaining immutable buffers.
  File identity, size and nanosecond mtime/ctime changes invalidate the cache;
  a 256-entry, bounded-input process cache supplies caller-independent vectors.
  index() warms that same cache. Persisted index vectors are not trusted input.
- The model is explicitly binary. Upstream model/base/vocabulary/source pins,
  inherited MIT/Apache notices and reproducible conversion provenance ship in
  the archive. Runtime integrity metadata matches the changed embedding bytes.
- Proving-test discovery admits digit/underscore/dotted safe basenames and
  refuses traversal. Catalogue CI derives shard coordinates from the actual
  job strategy. The acceptance runner classifies explicit missing-environment
  diagnostics separately while retaining original failures and exit status.

## Decisions and rejected approaches

Reuse the existing sandbox, signer and deterministic secret patterns; no new
runtime dependency, signing key, vector service or host-specific harness was
introduced. Remove the stale inline-replay spawn allowlist exemption.

Rejected: PATH-only replay isolation; repository-readable VM-only isolation;
post-copy source rehash without binding copied buffers; self-certifying archive
checksums; a new shell-installer self-manifest check that supplied no independent
authority; unconditional asset rehash per query; mutable cached vectors as
trusted evidence. The final two security gaps remain contract work, rather than
being hidden with a signature label or an unsigned readiness pass.

## Owner answers and current certification boundary

The [2026-10-27 directive](../../reasoning/2026-10-27-pr159-owner-lifecycle-and-convergence.md) settles all questionnaire choices. Existing-CI verification plus one existing-root signed integration batch is implemented; local worker/readiness records remain provisional. Publication now always requires a real signature and validates historical artifact signatures rather than self-authored hashes. The [current working design/SOW](29-pr159-lifecycle-convergence-design.md) records lifecycle, provenance and convergence changes; the [acceptance checklist](30-pr159-closeout-acceptance.md) includes all pending proving obligations.

The [complete owner amendment](27-pr159-oracle-amendment-request.md) is unapplied and unsigned. The live lane retains its two old unsigned-publication failures and three environment gaps; the isolated corrected lane passes87/88 with only the enrolled-key environment gap, using local archive mechanism evidence. No signature, binding attempt or real public-download proof was invented. The [answered questionnaire](26-pr159-owner-questionnaire.md) records only remaining stage-specific owner actions. Final ordinary verification is tracked in the dated traces and reviewer packet.
