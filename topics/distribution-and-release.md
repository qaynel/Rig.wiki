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
The [Review Received full-gate trace](../reasoning/2026-10-17-review-received-resolution-full-gate.md)
records the earlier local full-suite run and the still-pending final-candidate
verification. The [late findings trace](../reasoning/2026-10-17-review-received-resolution-late-findings.md)
records the exact-SHA archive/tree checks and the owner-controlled Linux/macOS
workflow evidence that remains open.
The [clean-install harness trace](../reasoning/2026-10-17-review-received-resolution-clean-install.md)
records the explicit MCP opt-in and disposable OpenClaw fixture. The
[exact-candidate E2E trace](../reasoning/2026-10-17-review-received-resolution-exact-e2e.md)
records the passing local-archive E2E and real-npm public-upgrade evidence,
with the distinction from GitHub-hosted Linux/macOS checks.

The [follow-up review fixes](../reasoning/2026-10-18-review-received-followup-fixes.md)
record durable coverage for migration publication cleanup and interrupted
upgrade MCP setup, along with the current upstream-fetch and exact-SHA E2E
documentation contract.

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
paired with its published `vocab.txt`; inference is a wordpiece tokenisation, a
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

The [deployment handoff](../reasoning/2026-10-24-ai-sdlc-deployment-handoff.md)
turns that open leg into an ordered procedure:
[archived handoff](../archive/2026-10-24-implementation-handoff/NEXT-AGENT-INSTRUCTIONS.md) names the five phases
between the current branch and a publishable candidate, and the four owner
decisions that gate them.

The [readiness remediation](../reasoning/2026-10-24-ai-sdlc-readiness-remediation-start.md) starts independent review and fresh verification; signatures remain intact. Owner amendment is needed for hardware-only signing and name-only release assertions. No deployment readiness is claimed.

The [security checkpoint](../reasoning/2026-10-24-ai-sdlc-readiness-security-checkpoint.md) records eighteen independently found defects, active repairs, and the additional protected replay/publication contradictions.

The [current owner directive](../reasoning/2026-10-24-ai-sdlc-readiness-owner-directive.md) authorises implementation, independent subagents, verification and cleanup before deployment, while preserving acceptance tests.

The [baseline and relocation checkpoint](../reasoning/2026-10-24-ai-sdlc-readiness-baseline-and-relocation.md) records the completed quiet-machine baseline and preserved handoff. The [live tracker](../specs/ai-sdlc-harness/23-deployment-tracker.md) owns current readiness; the [amendment request](../specs/ai-sdlc-harness/22-oracle-amendment-request.md) remains unapplied.

The [integration checkpoint](../reasoning/2026-10-24-ai-sdlc-readiness-integration-checkpoint.md) records complete kit staging, genuine inference/source adaptations, memory preservation and independent rereview. Four protected assertions remain red; no final readiness claim is made.

The [rereview checkpoint](../reasoning/2026-10-24-ai-sdlc-readiness-rereview-checkpoint.md) records the further evidence-lineage repairs and the stale-lease fixture conflict.

The agent wiki is not part of the release archive. Publish it with `node scripts/publish-wiki.js`. [Local wiki closeout](../reasoning/2026-10-24-local-wiki-untrack-closeout.md).

The [QA repair loop](../reasoning/2026-10-24-qa-automation-loop-in-progress.md)
found release-signoff defects. The [Wiki checkpoint](../reasoning/2026-10-24-qa-automation-wiki-and-test-checkpoint.md)
confirms the signed contract restores byte-identically; a host-coverage test
failed, and final clean-checkout verification awaits a candidate commit.

The [PR 159 repair checkpoint](../reasoning/2026-10-25-pr159-ci-repair-start.md)
records signed-contract and public-archive boundaries.
The [PT-046 amendment candidate](../specs/ai-sdlc-harness/24-pr159-pt046-amendment-request.md)
proposes only the two missing passing-evidence fixture lists; no protected
bytes change before owner authorization and signing.
The [readiness checkpoint](../reasoning/2026-10-25-pr159-readiness-boundaries-checkpoint.md)
records missing public and private reporting evidence.
The [required-CI root-cause checkpoint](../reasoning/2026-10-25-pr159-required-ci-root-causes.md)
records current coherence passing against live issue state and the catalogue
job's missing Linux sandbox setup.
The [documentation and review checkpoint](../reasoning/2026-10-25-pr159-doc-review-checkpoint.md)
records the QA PR guidance and truthful security-reporting text; an actual
private intake channel remains an owner-controlled release prerequisite.
The [gate start](../reasoning/2026-10-25-pr159-final-gate-in-flight.md),
[first pass](../reasoning/2026-10-25-pr159-first-full-gate-green.md), and
[final rerun](../reasoning/2026-10-25-pr159-final-byte-gate-progress.md)
trace the local verification sequence.
The [final local gate result](../reasoning/2026-10-25-pr159-final-local-gate-green.md)
records a green local gate before commit and hosted CI.
The [pushed CI and clean-install checkpoint](../reasoning/2026-10-25-pr159-pushed-ci-and-clean-install.md)
records commit `6636ac3f`, passing macOS exact-SHA E2E, and the denied
Linux/macOS workflow dispatch.
The [Windows advisory checkpoint](../reasoning/2026-10-25-pr159-windows-advisory-root-causes.md)
records checkout byte drift and native path separators that block Windows
release evidence; a four-file repair is under verification.

The [owner CI-green directive](../reasoning/2026-10-25-ci-green-owner-request.md) requests a Luna-led fix loop. The [exact-log diagnosis](../reasoning/2026-10-25-ci-green-exact-log-diagnosis.md) identifies the missing contract wiki setup across the current OS jobs and the obsolete public archive in Docker; repair and a concrete authenticated release handoff are in progress.

The [signature-boundary checkpoint](../reasoning/2026-10-25-ci-green-signature-boundary.md) records the implemented wiki-input repair, independent Luna review, and the three preexisting protected deltas requiring owner authentication; the old public archive still lacks the new manifest.

The [owner signature verification](../reasoning/2026-10-25-ci-green-owner-signature-verified.md) records the authenticated digest, both passing oracle checks, and the minimal allowlist that includes the new programme manifest and signature in git.
