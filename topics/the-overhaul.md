# QA and production closeout

**v6.0.0 is shipped.** Tag and GitHub release `v6.0.0` (2026-10-24) are the
public install pin. GitHub issues are at zero. Remaining product ideas live
only on the [redesign backlog](../specs/redesign-backlog.md); they are not
open 6.0.0 work.

Install:

```sh
git clone --depth 1 --branch v6.0.0 https://github.com/qaynel/Rig.git /tmp/rig-v6.0.0 && /tmp/rig-v6.0.0/install rig --version v6.0.0 --target /path/to/repository
```

Release: https://github.com/qaynel/Rig/releases/tag/v6.0.0 ·
[CHANGELOG 6.0.0](../../CHANGELOG.md) ·
[distribution and release](distribution-and-release.md).

Tracker closeout: PR #157 merged delivered issues as completed. The five
never-started items closed as not planned with per-item reasons
([trace](../reasoning/2026-10-24-v6-release-tag-and-wiki-closeout.md)).

## How we got here

The [standalone compatibility freeze](../reasoning/2026-10-23-standalone-compatibility-final-freeze.md)
records the final shared-seam repair. PR 153's test-plan fixes and the Linux
CI diagnosis are in
[2026-10-23-pr153-testplan-e2e-and-eligibility-fixes](../reasoning/2026-10-23-pr153-testplan-e2e-and-eligibility-fixes.md)
and
[2026-10-23-ci-red-linux-runner-diagnosis](../reasoning/2026-10-23-ci-red-linux-runner-diagnosis.md).
Issue keywords attached after
[2026-10-24-qa-closeout-issue-attachment](../reasoning/2026-10-24-qa-closeout-issue-attachment.md);
PR #157 carried them onto `prod`.

Follow the ordered
[deployment policy](../../rig/corpus/standards/change-management.md)
for later versions. This hub is the 6.0.0 shipped checkpoint, not a remaining
QA task list.

## Historical records

Earlier October closeouts and the September overhaul remain in the
[reasoning index](../index/reasoning.md),
[close-everything scope](../specs/close-everything/), and
[timeline](../index/timeline.md). They explain prior decisions; they do not
reopen 6.0.0. See [What Rig is](what-rig-is.md) and
[Onboarding flow](onboarding-flow.md).
