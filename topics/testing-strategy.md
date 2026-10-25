# Testing strategy

The [stronger public-flow checkpoint](../reasoning/2026-10-20-qa-closeout-stronger-public-flow-proof.md)
records real writer/entrypoint candidate cases, the test-only security-key
protocol boundary, and fresh integration runs in flight.

The [runtime and host remediation checkpoint](../reasoning/2026-10-20-qa-closeout-runtime-and-host-remediation.md)
records real red-green grade, status, adapter and catalogue checks rather than
using the still-unsigned candidate as release evidence.

The [fresh independent findings](../reasoning/2026-10-20-qa-closeout-independent-findings.md)
separate passing original acceptance regressions from four newly reproduced
runtime failures and still-incomplete candidate oracle proofs.

The [October 20 evidence inventory](../reasoning/2026-10-20-qa-closeout-evidence-inventory.md)
confirms eight failures in the retained full run and starts fresh acceptance
and amendment-strength verification; no unsigned diagnostic counts as a
passing release gate.

The [October 19 QA resume](../reasoning/2026-10-19-qa-closeout-resume.md)
uses maintained regressions for the repaired closeout behavior; older scratch
injection scripts depend on source instructions and return shapes that changed
during the repair. The catalogue authoring failures found during the semantic
cleanup have been corrected; final-byte matrix verification is pending.
The [integration checkpoint](../reasoning/2026-10-19-qa-closeout-integration-checkpoint.md)
records the diagnostic 70/72 mixed-suite result, 15/15 host checks, and the
restored signed-oracle verifier. Final candidate testing waits for code freeze.
The [grade and oracle checkpoint](../reasoning/2026-10-19-qa-closeout-grade-and-oracle-checkpoint.md)
records the projected local grade path, the isolated unsigned acceptance patch
checks, and remaining final-byte validation.
The [candidate reconciliation](../reasoning/2026-10-19-qa-closeout-candidate-reconciliation.md)
retains exact test titles in both proving-ticket links and the proposed signed
oracle, so traceability checks still exercise the strengthened assertions.

[Current grade-receipt boundary](../reasoning/2026-10-18-qa-grade-receipt-boundary.md):
lint-format Context and Evidence need a digest-bound review and replayable
command receipt before either can report a pass.
[Local implementation checkpoint](../reasoning/2026-10-18-qa-grade-receipt-implementation-checkpoint.md)
records the former installed-path gap. The current installed runner projects
the same grade evaluator and writes a request after clean Policy commands;
the repository agent supplies an exact request-bound Context review, and
maximal reruns those commands into a local Evidence receipt. The
[operator guide](../../docs/advanced/operator.md#local-lint-and-format-grades)
gives the file locations and command. CI remains a separate approved adapter.

The [runtime-correction checkpoint](../reasoning/2026-10-18-qa-review-runtime-corrections.md)
records the observed-execution grade fix and the resulting expected failures
in the frozen lint-format cases pending owner amendment.

The [binding review checkpoint](../reasoning/2026-10-18-qa-binding-review-remediation-start.md)
records that `f8140b72` passed the full npm gate, local exact-commit archive
E2E and real-npm MCP retry, but independent semantic review failed. Those
earlier passing logs are evidence for that commit only; all final-byte checks
must be renewed after remediation.

The [QA follow-up checkpoint](../reasoning/2026-10-18-qa-closeout-followup-progress.md)
records passing focused normal and resumed migration replacement checks while
integrated final-byte verification remains pending.
The [integration checkpoint](../reasoning/2026-10-18-qa-closeout-followup-migration-integration.md)
and [platform verification checkpoint](../reasoning/2026-10-18-qa-closeout-followup-platform-verification.md)
record the protected-projection regression and passing macOS and Linux migration
checks. The final-byte full npm gate remains pending.
The [candidate-preparation checkpoint](../reasoning/2026-10-18-qa-closeout-followup-candidate-prep.md)
records the installed README assertion and stronger transaction-byte recovery check.

The current hubs were shortened to restore the wiki budget without extending
waivers. [Budget trace](../reasoning/2026-10-14-closure-wiki-budget.md)

The completed service matrix, installed CLI checks, recovery-boundary tests and
health workflow tests are part of the current suite. Earlier traces that say a
candidate check was pending are historical snapshots; final delivery evidence
is always renewed for the exact committed candidate.

## What it is

Gate 1 freezes acceptance behavior; tests execute that behavior through the same boundaries used by the product. Local work uses the smallest relevant test file, while CI runs the full gate. A passing test must execute, assert the intended result, and fail on a meaningful violation. [Gate 2 §9.2 and §13–14](../gate2/technical-spec.md#13-acceptance-traceability)

## Why it is this way

Inventory, file presence, source text and exit status alone can all pass while behavior is broken. Exact identity, observable effects, failure cases and installed-path coverage make omissions visible. [Known traps](../index/traps.md)

## What binds it

G7–G9 define TDD, debugging and independent review; AD-18 drives the executable oracle. Each Gate 2 §13 acceptance row names a mechanism and target. [Foundational decisions](../sources/logs/grill-decisions.md) · [acceptance index](../index/acceptance-cases.md)

## Lessons retained

- Test the installed path as well as library seams; the fresh-checkout MCP prerequisite is recorded in the [AT-HOME-1 closeout](../archive/2026-08/review-receipts-and-test-infrastructure.md).
- Reproducibility checks must vary the external factor that can drift; see the [tree-digest test](../reasoning/2026-09-02-catalogue-tree-digest-reproducibility.md).
- Fault injection must match the current recovery boundary, and a separate test should catch real regressions the frozen oracle misses. The review sequence is summarized in [test ratchets](../reasoning/2026-09-03-onboarding-hardening-oracle-review.md) and the [review/context-burn finding](../reasoning/2026-09-04-structural-workflow-fix-design.md).

## What was rejected

Implementation-authored acceptance, title-only evidence, trusting exit status, file-presence checks, no-op bindings, and treating missing targets as pass. Frozen tests change only through the owner's signed amendment. [Rejected approaches](../index/rejected.md)

## Authorities

- Frozen oracle: [Gate 1 acceptance](../gate1/acceptance.md)
- Traceability: [Gate 2 §13–14](../gate2/technical-spec.md#13-acceptance-traceability)
- Captured sources: [testing pipeline](../sources/reference/testing-pipeline-vision.raw.md), [mutation taxonomy](../sources/reference/mutation-testing-taxonomy.raw.md)
- Fixture prerequisite: [AT-HOME-1](../archive/2026-08/wiki-and-agent-working-conventions.md)

The current executed-test evidence gate is called by check-coherence.js. The
final local gate is npm test, run on the exact candidate before delivery.

The [2026-10-18 follow-up](../reasoning/2026-10-18-review-received-followup-fixes.md)
adds exact publication and post-migration interruption seams missed by prior
focused coverage, plus an editable check for current release documentation.
The [publication follow-up](../reasoning/2026-10-18-review-received-publication-followup.md)
records the remaining red pre-link parent substitution regression and why it
blocks the final migration acceptance gate.
The [directory-relative fix](../reasoning/2026-10-18-review-received-dirfd-fix.md)
records the 38/38 migration result and why the interrupted full `npm test` run
does not count as a green gate.
The [cleanup follow-up](../reasoning/2026-10-18-review-received-cleanup-followup.md)
adds external-sentinel tests for pre-publication root-swap cleanup and absent-
path marker-creation races; full migration verification is still in flight.
The [recovery-boundaries trace](../reasoning/2026-10-18-review-received-recovery-boundaries.md)
adds a substituted-regular-file preservation regression and a crash between
exclusive marker write and its applied journal append. Twenty focused checks
and the real-download retry pass; the full migration-file command did not
complete and remains unverified.
The [temp-retention trace](../reasoning/2026-10-18-review-received-temp-retention.md)
records the parent-symlink regression's updated transaction-temp expectation
after the first `npm test` run exposed it.
The [final gate retry trace](../reasoning/2026-10-18-review-received-final-gate-retry.md)
records the refreshed generated indexes and size hints needed before the final
`npm test` run.
The [full-gate trace](../reasoning/2026-10-18-review-received-full-gate-passed.md)
records the successful repository, Pi-extension and MCP test suites.

The current closeout regressions cover unsafe migration entries, replayed
intent conflicts, pinned upstream delivery, deselection, receipt integrity,
wrong-shaped global configuration, and health-result reporting at their public
boundaries. [Remediation trace](../reasoning/2026-10-18-qa-closeout-remediation.md)

The October [source index](../index/reasoning.md) retains the earlier
full-gate, oracle, mirror and CI-binding checkpoints.

The AI-SDLC acceptance lane lives in `tests/ai-sdlc/` and is deliberately
outside the repository gate: `npm test` runs `tests/*.test.js`, which does not
match a subdirectory, so a new programme's expected red never turns the
existing CI red. The lane is run on its own with
`node --test tests/ai-sdlc/*.test.js`. Its harness resolves each proving test's
capability from `rig/catalog/baseline/`, so an unimplemented requirement fails
by naming the exact missing module.
[Implementation trace](../reasoning/2026-10-24-ai-sdlc-implementation-wave1.md)
records the initial 88-case lane. Current exact-head failures and their
environment boundaries are in the PR 159 checkpoints below.

The [PR 159 repair checkpoint](../reasoning/2026-10-25-pr159-ci-repair-start.md)
records the newer exact-head advisory evidence: PT-017 needs the enrolled
owner key, PT-046's protected fixture lacks required readiness evidence, and
the v6.0.0 source download cannot prove the new self-contained archive cases.
The [readiness checkpoint](../reasoning/2026-10-25-pr159-readiness-boundaries-checkpoint.md)
records the focused PT-046 red and local archive/install 7/7 result with their
different evidentiary limits.
The [required-CI root-cause checkpoint](../reasoning/2026-10-25-pr159-required-ci-root-causes.md)
records the 1/1 current coherence pass and the 24/24 versus 23/24 Node 22
catalogue differential that isolates Linux sandbox preparation.
The [documentation and review checkpoint](../reasoning/2026-10-25-pr159-doc-review-checkpoint.md)
records passing actionlint and focused checks before the final repository gate.
The [first green full gate](../reasoning/2026-10-25-pr159-first-full-gate-green.md)
records the 1440/1445 main result and passing secret, Pi, and MCP suites.
Earlier in-flight traces: [gate](../reasoning/2026-10-25-pr159-final-gate-in-flight.md),
[suite](../reasoning/2026-10-25-pr159-suite-progress-and-protection-gap.md),
[catalogue wait](../reasoning/2026-10-25-pr159-catalogue-full-suite-wait.md),
[final suite](../reasoning/2026-10-25-pr159-final-suite-catalogue-pass.md),
[long rerun](../reasoning/2026-10-25-pr159-final-gate-long-catalogue.md).
The [final local gate result](../reasoning/2026-10-25-pr159-final-local-gate-green.md)
records exit 0 on the nine-file tracked diff: main 1440/1445 pass, 0 fail,
5 skipped; secret, Pi, and MCP suites all pass.
The [pushed checkpoint](../reasoning/2026-10-25-pr159-pushed-ci-and-clean-install.md)
records exact-SHA hosted CI in progress, macOS clean-install success, and
the workflow-dispatch permission gap.
