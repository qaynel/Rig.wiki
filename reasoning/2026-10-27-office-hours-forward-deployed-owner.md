---
date: 2026-10-27
source: intent owner
topics: what-rig-is, onboarding-flow
decisions:
status: current
supersedes:
tags: product-direction, open-source-reuse, onboarding
summary: Owner confirms Rig is a distribution, will fork Everything Claude Code and ship it to all hosts, and defines the forward-deployed harness: per repository, install or upgrade only what the project needs.
---

# Office hours — distribution confirmed; the forward-deployed harness (2026-10-27)

Context: office-hours session, five premises put to the owner (distribution;
ECC is the incumbent; selection over size; fork an existing benchmark;
automatic upstream freshness). Session log:
[office-hours session log](../specs/office-hours/2026-10-27-session-log.md).

Owner's answer, verbatim:

> Yeah I think rig is distribution. Everything Claude Code: we'll fork that, we'll fork everyday Claude Code, get everything Claude Code shipped for all the other hosts. We'll take whatever is the latest and greatest. We'll just get everything.
>
> I think there's also a point about forward-deployed harnesses, right? I should have mentioned this earlier: setting up your harness based on what the project is, right? For example we are not going to install a security-based harness for a calculator app. If it's an integration we are going to get more integration testing apps and we do not want to install UI-based harnesses, right?
>
> I think a forward-deployed engineer goes to the customer side, understands their problem, and builds a product. A forward-deployed harness goes to a repository, only installs or upgrades the existing harnesses, and buffs out the entire thing so that only what is necessary is installed and everything else is not installed. I think that point should be taken into consideration also.

## Agent reading at time of filing

- Premises 1 (distribution) and 2 (fork ECC) confirmed explicitly; 3
  (selection) confirmed through the forward-deployed definition; 5 (latest
  upstream) confirmed by "whatever is the latest and greatest". Premise 4
  (fork an existing benchmark) not contradicted; benchmark wanted since turn 2.
- "Get everything" applies to the distribution's corpus; "install only what is
  necessary" applies per repository. Consistent with North stars 2 and 25.
- New element: the harness upgrades harnesses a repository already has instead
  of adding duplicates.
- ECC facts verified on its GitHub page at filing: MIT; ~290k stars, ~43k forks;
  release 2.2.3 (2026-10-01); 71 agents, 311 skills, 97 commands, hooks, rules,
  MCP configs; hosts include Claude Code, Codex, Qoder (native), Cursor,
  OpenCode, Copilot CLI (beta), and Qwen, Kimi, CodeBuddy, JoyCode, Hermes,
  Gemini, Zed (experimental). It already offers install profiles, per-skill
  selection and a `consult` command that suggests components for a task, but
  only from its own pack and only by manual flags.
