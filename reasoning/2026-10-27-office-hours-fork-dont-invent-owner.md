---
date: 2026-10-27
source: intent owner
topics: what-rig-is
decisions:
status: current
supersedes:
tags: product-direction, open-source-reuse, landscape
summary: Owner directs Rig to fork current GitHub harnesses (including Chinese ones) instead of inventing; landscape search finds Everything Claude Code is already a consolidated pack and SkillsBench shows focused skills beat big bundles.
---

# Office hours — fork, don't invent; landscape findings (2026-10-27)

Context: office-hours session, asked for permission to search the harness field.
Session log: [office-hours session log](../specs/office-hours/2026-10-27-session-log.md).

Owner's answer, verbatim:

> Yeah look it up. I've been asking you. I think this AI SDLC harness, AI SDLC branch, should have forked a lot of other Chinese harnesses and all but that was the entire point. Don't invent things yourself. Just fork it from whatever the current thing is on GitHub.

## Landscape search results (agent, 2026-10-27; third-party star counts, unverified on GitHub)

- Most-installed packs: obra/superpowers (~250-300k stars), Everything Claude
  Code by affaan-m (~227-285k), mattpocock skills (~255k), anthropics/skills
  (~181k), the Karpathy-inspired single CLAUDE.md (~210k), ui-ux-pro-max,
  caveman, taste-skill.
- Everything Claude Code already positions itself as a consolidated
  cross-agent pack: agents, 100+ skills, hooks, rules, memory, security
  scanning, MCP configs; runs on Claude Code, Cursor, Codex, OpenCode.
- Spec-driven: GitHub Spec Kit (~111k), OpenSpec (~52k), BMAD (~49k; heaviest,
  one cited run took 5.5 h vs 12 min with OpenSpec).
- Chinese ecosystem: Qwen Code (Alibaba, Apache-2.0, skills/sub-agents/hooks/
  MCP), Kimi CLI (Moonshot, Apache-2.0), Trae Agent (ByteDance, MIT),
  superpowers-zh (translation plus 6 original skills), harness-zh-release
  (from revfactory/harness), awesome-skills-zh lists. Rig already ports one
  Alibaba component (open-code-review finding key).
- Benchmarks to fork rather than invent: SkillsBench (benchflow-ai/skillsbench,
  arXiv 2602.12670): curated skills +16.2 pp on average but only +4.5 pp in
  software engineering, 16 of 84 tasks worse, focused 2-3-module skills beat
  comprehensive docs. RigorBench (arXiv 2606.22678): 30 process-discipline
  tasks, Superpowers and Agent-Skills vs a baseline; artifacts claimed open but
  repository not located; paper's tables are internally inconsistent.

## Rig reuse at time of filing

- Vendored source: gstack 1.60.1.0 (upstream 1.91.x).
- Doctrine merged into phase skills (not forked source): superpowers, mattpocock.
- Small code ports: Model2Vec, easy-bert, DeepAgents, Hermes, Alibaba
  open-code-review.
- Not present: Everything Claude Code, anthropics/skills, Spec Kit / OpenSpec,
  Karpathy guidelines, any Chinese harness or skill pack.
