---
date: 2026-10-24
source: agent
topics: agent-working-conventions
decisions:
status: current
supersedes:
tags: trap
summary: A double-quoted inspection argument containing literal Markdown backticks triggered unintended shell command substitution and a second full test run.
---

A final read-only inspection command embedded the literal Markdown phrase `Full `npm test`` inside a double-quoted shell argument. The shell treated the inner backticks as command substitution and launched an unintended second full test run.

The exact new process group was identified and terminated immediately. No evidence from that run was used, no files were changed by it, and the completed intended test counts remain authoritative.

Root cause: unsafe backticks in an exec command string. Prevention: never put literal backticks inside a shell command argument. Use single-quoted fixed-string patterns or separate safe commands when searching for Markdown containing backticks.
