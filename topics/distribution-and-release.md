# Distribution and release

## What ships

The public `install rig` command downloads a named release archive to disk,
extracts it locally, then runs the bundled installer. It does not pipe network
bytes to a shell. The installed product is projected from the central
`rig/corpus/`; the installer adds the runtime, pinned skill catalogue and
upstream metadata, and the required Rig entry skills for the hosts it detects.
It leaves repository instructions intact and ends by directing the local agent
to invoke `rig-onboarding`.

Optional skill trees are not copied into agent discovery during install. When
an approved onboarding plan selects third-party resources, the runtime fetches
the pinned upstream data, verifies digests, applies recorded local patches and
projects only the selected resources. Missing or altered upstream data becomes
a named gap. Rig's current per-skill vendored reference tree supports digest
and patch verification; it is not the install payload. The detailed history of
the migration is retained in the [central-corpus archive](../reasoning/2026-10-13-corpus-03-slice6-contract.md)
and [fetch trace](../reasoning/2026-10-13-corpus-03-slice4-upstream-fetch.md).

Known host entrypoints are deterministic projections from the corpus. Where no
projector exists, the repository's own agent follows the shipped
[unpacking playbook](../../rig/corpus/onboarding/unpack.md) and proposes a
deterministic projector for review and approval. Rig does not infer which
capabilities a repository needs. See the [onboarding flow](onboarding-flow.md).

The launcher is POSIX `sh` compatible, restricts release-tag input before URL
and path use, and records the resolved tag in the append-only install journal.
The default install does not run npm or create the optional MCP runtime,
including on a v5 upgrade. An explicit `SETUP_MCP=1` migration request installs
the runtime on a v5 upgrade only when the selected host emits MCP configuration;
fresh installs and non-emitting hosts skip it. `--openclaw-mcp` is the opt-in to
install that runtime and register it globally. The installed runtime provides
journaled apply and removal. The
[public-upgrade retry trace](../reasoning/2026-10-17-review-received-resolution-public-upgrade.md)
records the recovery behavior; the
[documentation clarification trace](../reasoning/2026-10-17-review-received-resolution-mcp-emission-docs.md)
records the emitted-host condition.

## Release controls

The release process is the ordered policy shipped in
[`rig/corpus/standards/change-management.md`](../../rig/corpus/standards/change-management.md).
It binds a review receipt, checks and release evidence to the exact candidate
bytes. QA-to-production promotion runs only against the exact QA commit and
requires automated health plus the reusable real-download clean-install matrix
on both Ubuntu and macOS. Eligibility depends on that matrix result and
supplies it the same resolved SHA as health; the post-publication tagged-
download smoke remains a separate later step.
The exact-SHA E2E compares the downloaded archive tree with the checked-out
commit and passes the archive and extracted-tree digests to the public
installer, which verifies both before executing the bootstrap. Since the
default path no longer installs optional MCP dependencies, this E2E explicitly
opts into MCP through a fake OpenClaw CLI and isolated config under its
disposable HOME. It runs real dependency downloads and an MCP tool call.
[`release-eligibility.yml`](../../.github/workflows/release-eligibility.yml)
enforces the promotion evidence; [`health.yml`](../../.github/workflows/health.yml)
runs scheduled and manual health checks and reports one issue per failing SHA.
Any change after evidence is gathered re-enters the sequence at its full-gate
step.
Earlier audits: [full gate](../reasoning/2026-10-17-review-received-resolution-full-gate.md),
[lineage](../reasoning/2026-10-17-review-received-resolution-late-findings.md),
[install fixture](../reasoning/2026-10-17-review-received-resolution-clean-install.md),
[exact E2E](../reasoning/2026-10-17-review-received-resolution-exact-e2e.md), and
[cleanup](../reasoning/2026-10-18-review-received-followup-fixes.md).
These remain historical evidence, not certification of newer bytes.

## Evidence

- `tests/path-b-install.test.js` runs the public installer against a tagged
  archive fixture and checks the install handoff, repeatable host selection,
  and preservation of repository instructions.
- `tests/path-b-catalog.test.js` verifies the deterministic pinned catalogue,
  absence of preinstalled optional skill trees, and the required discovery set.
- `tests/upstream-shelf.test.js` verifies digest-pinned upstream fetching and
  that fetched bytes, rather than a vendored fallback, supply optional skills.
- The clean-install E2E workflow checks fresh and configured repositories,
  real MCP traffic, an approved service check, and journaled uninstall.
- The deployment checker automates the signed-oracle, clean-tree, full-test,
  review-receipt, changelog/version, and tracker-coherence gates. Documentation
  accuracy and QA branch-protection requirements are separate owner checks;
  the script does not inspect either one.

## Authorities and history

- Frozen distribution requirements: [Gate 1](../gate1/business-spec.md)
- Working distribution design: [Gate 2](../gate2/technical-spec.md#124-distribution)
- The prior release and install design is retained in the
  [August archive](../archive/2026-08/release-install-and-distribution.md).
- The 2026-10 closeout evidence is indexed from the
  [current status](../status.md) and
  [close-everything delivery plan](../specs/close-everything/statement-of-work.md).

The October [source index](../index/reasoning.md) preserves the earlier
dependency, migration, review and full-gate checkpoints. Current release
eligibility is governed by the exact-commit sequence above.

The closeout correction makes healthy health runs non-mutating and renews the
current installed guidance and delivery checks. [Remediation trace](../reasoning/2026-10-18-qa-closeout-remediation.md)

Offline meaning-based memory search ships inside the public archive. The
selected model is `minishlab/potion-base-2M` (MIT), a model2vec static
distillation of `baai/bge-base-en-v1.5`, int8-quantised to 2,007,904 bytes and
paired with its published `vocab.txt` (retaining inherited Apache-2.0 vocabulary terms alongside MIT); inference is a wordpiece tokenisation, a
table lookup and a mean, so there is no ONNX runtime, no native binary, no
model server and no first-run download on any supported platform. Assets,
licence, sizes and sha256 digests are declared in
`rig/catalog/baseline/assets/potion-base-2m/model.json`, and
`scripts/build-public-archive.js` packs them with a per-file digest manifest.
[Implementation trace](../reasoning/2026-10-24-ai-sdlc-implementation-wave1.md)
records why the heavier MiniLM/ONNX and GloVe options were rejected against the
owner's smallest-complete-footprint test, and states the one leg still open:
the archive has been built and installed clean offline, but not yet downloaded
from a published release, so the real-download half of PT-077 is unproven.

Earlier AI-SDLC design, remediation, security review and deployment handoffs remain in the [reasoning index](../index/reasoning.md). The [live deployment tracker](../specs/ai-sdlc-harness/23-deployment-tracker.md) records current readiness; historical checkpoints never certify newer bytes.

The agent wiki is not part of the release archive. Publish it with `node scripts/publish-wiki.js`. [Local wiki closeout](../reasoning/2026-10-24-local-wiki-untrack-closeout.md).

The [QA repair loop](../reasoning/2026-10-24-qa-automation-loop-in-progress.md)
found release-signoff defects. The [Wiki checkpoint](../reasoning/2026-10-24-qa-automation-wiki-and-test-checkpoint.md)
confirms the signed contract restores byte-identically; a host-coverage test
failed, and final clean-checkout verification awaits a candidate commit.

Earlier PR 159 evidence: [repair](../reasoning/2026-10-25-pr159-ci-repair-start.md), [amendment](../specs/ai-sdlc-harness/24-pr159-pt046-amendment-request.md), [readiness](../reasoning/2026-10-25-pr159-readiness-boundaries-checkpoint.md), [CI diagnosis](../reasoning/2026-10-25-pr159-required-ci-root-causes.md), [docs/review](../reasoning/2026-10-25-pr159-doc-review-checkpoint.md), [gate start](../reasoning/2026-10-25-pr159-final-gate-in-flight.md), [first pass](../reasoning/2026-10-25-pr159-first-full-gate-green.md), [rerun](../reasoning/2026-10-25-pr159-final-byte-gate-progress.md), [local pass](../reasoning/2026-10-25-pr159-final-local-gate-green.md), [push/install](../reasoning/2026-10-25-pr159-pushed-ci-and-clean-install.md), [Windows](../reasoning/2026-10-25-pr159-windows-advisory-root-causes.md). These are historical observations, not current-candidate certification.

## Current CI repair

The owner chose a new authenticated release before PR public-download checks can pass. Keep those checks against the public release; candidate artifact tests are local evidence only. Both oracles verify after the owner signature, and fresh-checkout/network-disabled Docker replays passed all 88 tests. The first full suite failed only this hub's byte budget; concise synthesis replaces repeated progress summaries. Version 6.0.1 preparation is in flight; no release is published.

Sources: [request](../reasoning/2026-10-25-ci-green-owner-request.md), [logs](../reasoning/2026-10-25-ci-green-exact-log-diagnosis.md), [signature boundary](../reasoning/2026-10-25-ci-green-signature-boundary.md), [owner signature](../reasoning/2026-10-25-ci-green-owner-signature-verified.md), [fresh checkout](../reasoning/2026-10-25-ci-green-fresh-checkout-pass.md), [suite](../reasoning/2026-10-25-ci-green-full-gate-progress.md), [source choice](../reasoning/2026-10-25-ci-green-source-lifecycle-choice.md), [offline pass](../reasoning/2026-10-25-ci-green-offline-pass-full-gate-wait.md).

[Owner release-first decision](../reasoning/2026-10-25-ci-green-owner-release-first.md); [release/amendment preparation](../reasoning/2026-10-25-ci-green-release-preparation-and-amendment.md).

[Guarded amendment and release handoff](../reasoning/2026-10-25-ci-green-guarded-amendment-ready.md): owner signature pending; focused checks pass.

[Version amendment verified](../reasoning/2026-10-25-ci-green-version-amendment-verified.md): both oracles and the6.0.1 install check pass; final gate next.

[Signed candidate gate](../reasoning/2026-10-25-ci-green-final-signed-gate-running.md): commit 29ee1f73 is under final verification before push.

[Committed offline proof](../reasoning/2026-10-25-ci-green-committed-offline-proof.md): 29ee1f73 passes 88/88; final full gate remains active.

[Final-gate checkpoint](../reasoning/2026-10-25-ci-green-final-gate-ten-minute-checkpoint.md): candidate unchanged; full suite still active.

[Public URL prepared](../reasoning/2026-10-25-ci-gate-url.md): CI targets the expected 6.0.1 release asset; the full gate is still running.

[Gate progress](../reasoning/2026-10-25-ci-gate-running-1629.md): candidate remains unchanged; full suite still active.

[Current final gate](../reasoning/2026-10-26-ci-green-phase-fix-fullgate-pass-0454.md): final npm gate exited0 on b2d6bd2a (core1446/1451, five skips; Pi15/15; MCP6/6). Gate1 verifies. Owner packet proposes—but does not run—one `--force-rereview`; explicit approval required. Public Docker 404 remains separate.

2026-10-27: [owner](../reasoning/2026-10-27-pr159-owner-lifecycle-and-convergence.md), [diagnosis](../reasoning/2026-10-27-pr159-diagnosis-0656.md), [integration](../reasoning/2026-10-27-pr159-integration-0701.md), [review](../reasoning/2026-10-27-pr159-review-preflight-0705.md). QA uses CI; production certifies exact QA; public-asset verification follows publication. Convergence gaps remain under remediation.
