---
date: 2026-10-25
source: intent owner
topics: host-and-ci-coverage, distribution-and-release
decisions:
status: current
supersedes:
tags: interdependency
summary: Owner requests Luna-led repair and verification until all advisory checks are green, with concrete owner-only actions prepared.
---

Run the loop until you get the CI/CD green, right? Run the loop with Luna agents, implement the fix using Luna agents, and do it. Then whatever is required from my side, ask me to do that. Clearly explain what to do and then get the CI/CD green.

## Resolution plan

The run names and durations indicate where to begin, but the actual cause cannot be confirmed without the first failed step and its log. Treat the failures as four runner families, not eight unrelated problems.

### 1. Collect the minimum evidence

For one pull request run and one push run on each runner, record:

- Run URL
- Commit SHA
- First failed step
- Failed command
- Complete error output
- Whether a retry on the same commit also fails
- Whether the run uses secrets, repository variables, downloaded dependencies, or network access

Start with these representative runs:

1. Ubuntu pull request
2. macOS pull request
3. Windows pull request
4. Docker pull request
5. One push run to check whether it fails at the same step

Do not troubleshoot later error messages until the first failed step is understood.

## 2. Triage by runner family

| Priority | Runs | Timing signal | What to investigate first |
|---|---|---|---|
| 1 | Ubuntu PR and push | 12s and 16s | Checkout, runtime setup, missing command or file, dependency installation, immediate validation failure |
| 2 | macOS PR and push | Both 14s | Same shared setup, plus macOS command or executable availability |
| 3 | Windows PR and push | Both 59s | Shell selection, quoting, path separators, executable lookup, line endings, permissions |
| 4 | Docker archive PR and push | 25s and unknown | Image build, missing archive inputs, network dependency, offline validation, container path or permission |

### Ubuntu

Because both runs fail quickly, check:

- Whether checkout completed
- Whether the expected runtime and package manager were installed
- Whether referenced scripts and files exist in the checked-out commit
- Whether executable permissions are preserved
- Whether dependency installation failed
- Whether the advisory command exits nonzero immediately

If Ubuntu and macOS fail at the same step, fix that shared step first.

### macOS

The identical 14-second duration suggests one deterministic cause.

Check:

- The same shared setup items as Ubuntu
- Commands or utilities assumed to exist on macOS
- Architecture-sensitive binaries
- Case-sensitive filename assumptions
- Shell compatibility and executable permissions

### Windows

The identical 59-second duration suggests a repeatable Windows-specific boundary or a shared test reached after slower setup.

Check:

- Which shell executes each command
- Bash syntax accidentally running in PowerShell or Command Prompt
- Backslash and forward-slash handling
- Quoting and environment-variable syntax
- Executable extensions and command lookup
- CRLF-sensitive scripts
- File locking and permission behavior

Do not rewrite the whole workflow for Windows. Fix the first confirmed portability problem.

### Offline Docker archive

This job must succeed without relying on undeclared external state.

Check:

- Every copied file exists in the build context
- Ignore rules are not excluding required inputs
- The archive is created at the expected path
- The container can read and execute the archive contents
- Dependencies needed during offline verification are already included
- The validation step does not download packages, tools, models, or metadata
- File ownership and executable permissions survive archive creation
- The push run fails at the same step as the pull request run

## 3. Determine whether event type matters

Compare the first failed step for each pull request and push pair.

- If both fail at the same command with the same error, treat them as one implementation defect.
- If the pull request fails because a secret is unavailable, review whether that secret should be required at all.
- If only push has deployment permissions, confirm that the advisory test does not accidentally require them.
- If forked pull requests are involved, do not expose privileged secrets merely to make the test pass.

## 4. User actions

- [ ] Capture the first failed step and complete error output from each runner family.
- [ ] Confirm whether all runs use the same commit.
- [ ] Retry one representative run without changing the commit.
- [ ] Check repository Actions permissions and configured variables.
- [ ] Identify whether the failing pull request comes from a fork.
- [ ] Provide support with the run links, commit SHA, failed commands, and logs.
- [ ] Avoid adding secrets or disabling checks as a workaround.

## 5. Support team actions

- [ ] Group matching pull request and push failures into shared root causes.
- [ ] Reproduce the Ubuntu failure first because it is the fastest feedback loop.
- [ ] Fix shared setup or validation logic before platform-specific behavior.
- [ ] Reproduce and fix the macOS-specific failure, if one remains.
- [ ] Correct the first confirmed Windows portability issue.
- [ ] Run the archive validation locally with networking disabled.
- [ ] Add a focused regression check for every confirmed defect.
- [ ] Improve failure output so missing files, commands, permissions, or offline inputs are named clearly.
- [ ] Run the complete matrix after each root-cause fix.

## 6. Recommended execution order

1. Inspect the first failure in Ubuntu.
2. Fix it and rerun Ubuntu pull request and push.
3. Rerun macOS to determine whether the shared fix resolves it.
4. Diagnose the first remaining Windows failure.
5. Diagnose the Docker archive with networking disabled.
6. Run all eight jobs on one unchanged commit.
7. Merge only after the entire matrix is green.

## Green completion criteria

All work is complete when:

- macOS, Ubuntu, and Windows pass on both pull request and push events.
- The Docker archive passes on both events.
- A retry on the same commit remains green.
- Pull request checks do not depend on unavailable or unsafe secrets.
- Offline archive verification performs no network downloads.
- Confirmed failures have focused regression coverage.
- No job was made green by ignoring failures or forcing successful exit codes.
