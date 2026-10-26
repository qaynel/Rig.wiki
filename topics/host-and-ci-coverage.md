# Host and CI coverage

## What it is

Host onboarding is detection-driven and CI integration is separately approved.
No absent host tree is inferred. The CI roster is exactly GitHub Actions,
GitLab CI, CircleCI, Jenkins, Buildkite, and Azure Pipelines.

## Current implementation

The [owner's host-hook ruling](../reasoning/2026-10-18-host-hook-honest-gap-owner-decision.md)
requires a third, honest status for supported hooks that Rig does not install:
available but not integrated. `emitted` requires a real host-consumed artifact
and byte-landing proof; `unsupported` is reserved for vendor absence. The
registry and the signed host acceptance cases are being reconciled to this
decision.
[Implementation checkpoint](../reasoning/2026-10-18-qa-host-gap-checkpoint.md):
hook declarations now use the gap status, while instruction, native skill, and
MCP output claims are being checked against their host writer paths.

All six CI providers now render a provider-visible repository check and apply
it through a bounded additive path. Compatible existing configuration keeps its
unrelated bytes, approved absent-provider bootstrap creates the canonical file,
repeat apply is byte-stable, and every mutation is journaled for teardown. The
job runs `.rig/bin/check.js --scope repo`, requests no repository secrets, and
does not upload local finding detail.

That installed runner now enforces its per-binding resource ceilings and
declared network state through the same canonical implementation as local
checks. Raised ceilings and required network access require a committed
per-service execution-policy grant; legacy undeclared network use remains
visible during the additive rollout. [Capability close-out](../archive/2026-08/shell-trust-and-capability-policy.md)

Teardown derives the exact provider artifact paths from this same registry, but
does not treat the editable install journal as proof that a pipeline file or an
arbitrary line inside it belongs exclusively to Rig. The dedicated Rig-named
GitHub workflow is removed as a whole file. An existing GitHub workflow keeps
its user bytes; uninstall removes only the exact pointer line the adapter
appended. Common GitLab, CircleCI, Jenkins, Buildkite, and Azure pipeline files,
and other files inside provider directories, are retained as best-effort.
[Safety follow-up](../archive/2026-08/uninstall-ownership-and-ci-journal-trust.md)
[Intent-owner safety ruling](../archive/2026-08/uninstall-ownership-and-ci-journal-trust.md)
[CI managed-line ruling](../archive/2026-08/uninstall-ownership-and-ci-journal-trust.md)
[CI path-identity ruling](../archive/2026-08/uninstall-ownership-and-ci-journal-trust.md)
[CI realpath ruling](../archive/2026-08/uninstall-ownership-and-ci-journal-trust.md)

Provider evidence is a first-wire matrix that seeds compatible user config,
plans with separate approval, applies twice, preserves the sentinel, and checks
the repository command at the provider path. Unknown CI markers remain
byte-identical and unverified until a supported provider is selected.

Host discovery uses the registry and exact marker provenance. Each host
has separate `instruction`, `native_skill`, `shell_hook`, `web_hook`,
`mcp_hook`, and `mcp_config` contracts that name its vendor path, event, input
schema, matcher, denial/exit behavior, namespace, merge boundary, and
first/repeat apply behavior. Pi MCP is not a vendor refusal: the host exposes
MCP through an installed extension, and Rig does not auto-write that
configuration because there is no first-party file it can safely merge. Any
pre-existing legacy file is left unchanged. Git and CI remain separate deterministic
surfaces. Unsupported axes are explicit no-emit contracts rather than inferred
gaps. Inspection discovers all marker-present hosts by default and records the
marker provenance; an explicit host remains a compatibility override.
The neutral payload is independent of host detection, so bare repositories get
the complete neutral product without receiving `.claude`, `.agents`, or other
fabricated host trees.

Inside Rig's own repo, the committed `.claude/skills/` and `.agents/skills/`
authoring trees are held identical by a relative-path parity check in
`scripts/check-rule-copies.js` (in the `npm test` gate): any skill file under
one root and not the other fails the build. This closed a drift where
`wiki-maintenance` and `rig-enforcement` existed only under `.claude/skills/`.
A single-source expander that would make the duplication unnecessary is a
deferred feature, not adopted —
[parity-check trace](../reasoning/2026-09-02-skill-tree-parity-check.md).

The GitHub Actions test job enables Ubuntu 24.04's rootless user-namespace
setting and probes a working network namespace before running the suite. It
also installs the bundled `rig-mcp` dependencies before the root oracle runs;
the OpenClaw fixture copies those installed modules into its fake runtime.
This is CI setup only: a real host that cannot create the namespace receives
Rig's explicit `network_isolation_unavailable` result.

Hermes is a first-class host surface, not a candidate to prune: the root
`plugin.yaml` and `__init__.py` are Rig's Hermes plugin, and its test suite —
including the `.venv`/pandas-backed benchmark import — is part of the supported
`npm test` run, not a thing to deprecate or relocate.

Subagent mode propagation (RIG-106) follows researched host capabilities:
Claude, Codex/vscode-codex, and Copilot/Copilot CLI have a confirmed subagent
lifecycle hook that can inject context, and all three are wired
(`hooks/claude-codex-hooks.json`, `hooks/copilot-hooks.json` ->
`hooks/rig-subagent.js`, tested in `tests/hooks.test.js`). Other hosts are
recorded N/A for a specific, evidenced reason — no
subagent-scoped hook event, a subagent hook that can only gate/observe rather
than inject, or no hook mechanism at all — see host-coverage-spec §3.1a and
[the disposition trace](../archive/2026-08/host-coverage-and-mcp-wiring.md).

MCP disposition is derived once by `rig/lib/mcp-hosts.js` from the researched
registry; renderer and shipped contract share it. Antigravity stays manual-global,
CodeWhale uses its explicit `DEEPSEEK_MCP_CONFIG` redirect, pi emits no config
and preserves legacy user files, and OpenClaw uses nested `mcp.servers`.
The shared JSON merger preserves unrelated bytes, is idempotent, and refuses
malformed JSON/JSON5 or primitive paths. HTTP MCP uses the same policy evaluator
as shell/web. These contracts and the remaining project/global exception are
recorded in [the MCP wiring source](../archive/2026-08/host-coverage-and-mcp-wiring.md).

Antigravity MCP is first-class manual setup by owner decision (RIG-105), not an
automatic global write. Onboarding renders the exact selected stdio
`mcpServers` object for `~/.gemini/config/mcp_config.json` and prints
`.rig/bin/rig check --host antigravity`; that check structurally verifies the
selected entries and reports missing, malformed, or drifted configuration.
The repository template remains empty and explanatory while upstream CLI issue
#60 makes the project-local `.agents/mcp_config.json` path unreliable.

## Authorities and sources

- Frozen host/CI intent: [business specification](../gate1/business-spec.md)
- Working contracts: [technical specification](../gate2/technical-spec.md#11-host-and-ci-coverage-one-uniform-path)
- Captured provider research: [host/CI reference](../sources/reference/host-ci-capability-verification.raw.md)
- Production findings: [intent-owner trace](../archive/2026-08/release-install-and-distribution.md)
- Hermes first-class ruling: [intent-owner trace](../archive/2026-08/host-coverage-and-mcp-wiring.md)
- Current QA/prod sequence: [deployment policy](../../rig/corpus/standards/change-management.md)

## Remaining work

No CI-provider or shared-host-contract implementation blocker from the
production findings remains. The owner's package-scripts re-sign now verifies;
final tests, review and required CI still need to prove the current candidate.
See the [QA/prod checkpoint](the-overhaul.md).
The [maximal lint CI correction](../reasoning/2026-10-19-qa-closeout-ci-binding-correction.md)
binds an approved CI artifact into the installed check while preserving a
named gap when that separate approval is absent.

The [offline-lane continuation](../reasoning/2026-10-24-ai-sdlc-continuation-session-checkpoint.md)
adds the `test-offline` Docker lane in the advisory ai-sdlc workflow against
the owner-supplied public archive URL and records the confirmed Secure Enclave
signing key that no shared runner can enrol.
The [verification trace](../reasoning/2026-10-24-ai-sdlc-verification-and-catalogue-shards.md)
records that a locally built public archive passes the offline install proofs,
and that catalogue CI slices the single catalogue file with `CATALOGUE_SHARD`
because Node's file-level shard flag was exiting four of five jobs with zero tests.

The [host-directory cleanup audit](../reasoning/2026-10-24-host-directory-break-relocation-audit.md)
confirms that the tracked host trees remain functional discovery adapters at
vendor-fixed paths. Moving them below `.break/` would disable those integrations;
the focused host suite passes 78/78 with the paths intact.

Current repair: both signed oracles verify; wiki restoration and contract artifact sharing repair the hosted missing-input failure. Fresh-checkout and network-disabled Docker candidate runs pass all 88 tests. The owner chose to retain public-download PR checks and prepare an authenticated 6.0.1 release first; publication proof remains pending.

Sources: [request](../reasoning/2026-10-25-ci-green-owner-request.md), [diagnosis](../reasoning/2026-10-25-ci-green-exact-log-diagnosis.md), [signature boundary](../reasoning/2026-10-25-ci-green-signature-boundary.md), [owner signature](../reasoning/2026-10-25-ci-green-owner-signature-verified.md), [fresh checkout](../reasoning/2026-10-25-ci-green-fresh-checkout-pass.md), [suite](../reasoning/2026-10-25-ci-green-full-gate-progress.md), [source choice](../reasoning/2026-10-25-ci-green-source-lifecycle-choice.md), [offline pass](../reasoning/2026-10-25-ci-green-offline-pass-full-gate-wait.md).

[Owner release-first decision](../reasoning/2026-10-25-ci-green-owner-release-first.md); [release/amendment preparation](../reasoning/2026-10-25-ci-green-release-preparation-and-amendment.md).

[Guarded amendment and release handoff](../reasoning/2026-10-25-ci-green-guarded-amendment-ready.md): owner signature pending; focused checks pass.

[Version amendment verified](../reasoning/2026-10-25-ci-green-version-amendment-verified.md): both oracles and the6.0.1 install check pass; final gate next.

[Signed candidate gate](../reasoning/2026-10-25-ci-green-final-signed-gate-running.md): commit 29ee1f73 is under final verification before push.

[Committed offline proof](../reasoning/2026-10-25-ci-green-committed-offline-proof.md): 29ee1f73 passes 88/88; final full gate remains active.

[Final-gate checkpoint](../reasoning/2026-10-25-ci-green-final-gate-ten-minute-checkpoint.md): candidate unchanged; full suite still active.

[Public URL prepared](../reasoning/2026-10-25-ci-gate-url.md): CI targets the expected 6.0.1 release asset; the full gate is still running.

[Gate progress](../reasoning/2026-10-25-ci-gate-running-1629.md): candidate remains unchanged; full suite still active.

[Current final gate](../reasoning/2026-10-26-ci-green-phase-fix-fullgate-pass-0454.md): final npm gate exited0 on b2d6bd2a; core1446/1451 (five skips), Pi15/15 and MCP6/6. Owner approval is required before any third binding review.
