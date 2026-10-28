# Office hours session log — 2026-10-27

Living log of the office-hours session on Rig's direction. Updated each turn.
Owner statements are filed verbatim as reasoning traces; this page is the
running summary. Branch: `vaibhav-kodiyan/ai-sdlc-harness`.

## Inputs

- Brief: "Design a Forward-Deployed AI Harness for Organisational SDLC"
  (overview, open-source benchmark standards, architecture, vanilla integration,
  deployment checklist, roadmap; constraints: vanilla, open-source only, no
  production disruption, one unified standard).
- External product audit of Rig (27 Oct 2026). Headline: strong engineering,
  weak proof of value. Scorecard: architecture 4/5, safety 4/5, release
  discipline 3/5, positioning 2/5, onboarding 2/5, proof of real-world value
  1/5, contributor experience 2/5.

## Turn 1 — agent framing

- The brief already matches settled Rig decisions (one central corpus, agent-led
  grafting, source-level open-source reuse, exact-commit automated promotion,
  owner-signed releases). Re-deriving them adds nothing.
- The audit's central point holds: Rig proves its own machinery, not user
  outcomes. No outside users; no no-Rig baseline.
- Two audit findings already outdated: private vulnerability reporting was
  verified enabled on 2026-10-27; the QA-CI vs release-certification split was
  decided by the owner the same day.
- Not re-verified: the audit's claim that the weekly health run on `prod` is red.
- Asked D1: who is this for in the next 90 days (internal org / outside
  adopters / open-source research)? Recommended internal org.

## Turn 2 — owner answer (verbatim trace: `wiki/reasoning/2026-10-27-office-hours-target-audience-owner.md`)

- Audience: outside adopters, not an internal org. Recommendation A was not taken.
  - Primary: idea-rich, coding-light, PM-minded builders, "people like me";
    college hackathon and side-project peers first.
  - Secondary: professionals new to a coding-agent subscription who want
    fundamentals, memory and current best practice.
- Thesis: clear intent → production-grade code; unclear intent → production
  grade but does little. Rig turns a syntax-level "intern" agent into a "senior"
  one that cuts code and gives architecture and delivery guidance.
- Stage: pre-adoption. Targets are not yet using it or trusting it.
- First proof requested: benchmark against existing harnesses, with the
  auditor's concerns as the agenda.
- Session mode: startup diagnostic (pre-product route: demand, status quo,
  specific person).

## Agent position after turn 2

- The thesis is testable. "Senior vs intern" can be measured as hidden
  acceptance tests passed, lines of code, tokens and human interventions on the
  same tasks, with and without Rig.
- Risk: hackathon builders want speed, and Rig's visible flow includes heavy
  ceremony. If that audience meets signing keys and frozen tests in the first
  ten minutes, they leave before the benchmark matters.
- A benchmark persuades strangers. Watching one peer use it shows what to fix.
  Both are needed; the second is cheaper and comes first.

## Turn 3 — owner answer to D2 (verbatim trace: `wiki/reasoning/2026-10-27-office-hours-adoption-objection-owner.md`)

- No one other than the owner uses Rig.
- Professionals want a benchmark, or a reason to switch from Claude Code,
  OpenRouter or their own setup.
- Students' reaction: "this guy just prompted his", one standard among many,
  so why not prompt your own.

## Agent position after turn 3

- The objection is right about prompts. Any skill file can be copied in an
  afternoon, and dozens of prompt harnesses already exist.
- What a prompt cannot copy:
  1. **Checks that run outside the model.** Scripts and tests that block a bad
     change whatever the agent says. A prompt asks the agent to behave; a check
     makes it.
  2. **Measured results.** A published comparison on the same tasks.
- Candidate pitch: *"Anyone can prompt a harness. You can't prompt a guarantee."*
- Benchmark shape implied by the audience: today's coding benchmarks hand the
  agent a precise issue. Rig's users start from a vague product idea. The
  distinctive benchmark is **vague intent → verified working code**: hidden
  acceptance tests, lines of code, tokens, human interventions. Arms: plain
  agent, agent plus popular prompt harnesses, agent plus Rig.
- If Rig loses that comparison, that is the most useful result available; it
  says where to cut.

## Turn 4 — owner answer to D3 (verbatim trace: `wiki/reasoning/2026-10-27-office-hours-student-teams-owner.md`)

- Candidates: college engineering teams (Formula Student, drones, robotics).
  Groups, not yet a named person. Much of their code is embedded electronics.
- Owner has pitched them. Reaction: "it's vibe-coded AI slop". Owner agrees
  this is largely true and can't yet say what makes Rig distinct.

## Agent position after turn 4

- **Fit check.** Rig has no embedded, firmware, microcontroller, ROS or
  hardware-in-the-loop tooling (repo search, 2026-10-27); it leans to web/JS.
  Pitching firmware teams today means Rig fails where they work, which
  confirms "slop".
- **Persona drift.** The stated primary user is idea-rich and coding-light.
  These teams are engineering-heavy skeptics. The overlap is the coding-light
  members inside them (mechanical and electrical members who must still write
  telemetry, data-logging, dashboards and analysis scripts), plus the yearly
  handover when seniors graduate and the team's code knowledge leaves with them.
- **"Vibe-coded" can't be argued away, only out-evidenced.** A pitch doesn't
  change a skeptic's mind; their own reviewer approving a diff on their own
  repository does. "Yes, I built it with AI; the harness is why AI-built code
  holds up" only works if the output survives their review.
- **Wedge candidate:** one team, one non-firmware software task (telemetry
  pipeline, data-logger analysis, dashboard, test rig script), done with Rig,
  reviewed by their strongest engineer.

## Turn 5 — owner answer to D4 (verbatim trace: `wiki/reasoning/2026-10-27-office-hours-consolidated-pack-owner.md`)

- Agent's bridge premise was wrong: the teams have dedicated software,
  firmware and AI/ML members; hardware members don't want to write software.
  Embedded is not a goal.
- College hardware teams are a small subset and not the marketing target.
- End-goal user: individual software developers and professionals dabbling in
  AI who want one end-to-end, full-stack kit rather than building their own.
- Thesis: every GitHub harness fills one gap; users must find, install and
  combine them. Rig forks them into one consolidated pack and maintains it.

## Agent position after turn 5

- **This answers "why not just prompt your own?"** The value isn't the prompts;
  it's that someone already picked, combined, de-duplicated, tested and keeps
  updating them. Rig is a distribution (Ubuntu to Linux, Homebrew to packages).
- **Live evidence from this session.** The agent here has superpowers, gstack,
  mattpocock and Rig installed side by side: 4+ code-review skills and 3+
  brainstorming/grilling skills with overlapping triggers. Stacking harnesses
  yourself produces collisions. **A distro's real job is de-duplication and
  one router, not bundling.** Rig's router and merge rule already aim at this.
- **A distro lives or dies on freshness.** Rig's vendored gstack is 1.60.1.0;
  upstream is 1.91.x. "Latest and greatest" is the promise, and the pack is
  already about 30 releases behind. Upstream sync must be a mechanism, not a
  chore.
- **Benchmark arm this implies:** besides plain agent and agent+Rig, add
  **"stack them yourself"**: the same agent with the raw upstream harnesses
  installed together. That's the user's real alternative and the claim Rig
  must beat.

## Turn 6 — owner answer to D5 (verbatim trace: `wiki/reasoning/2026-10-27-office-hours-fork-dont-invent-owner.md`)

- Yes, search. The AI-SDLC branch should have forked many harnesses, Chinese
  ones included. "Don't invent things yourself. Just fork it from whatever the
  current thing is on GitHub." Added as CLAUDE.md North star 30.

## Landscape findings (details and sources in the trace)

- **The consolidated pack already exists:** Everything Claude Code, ~230-285k
  stars, cross-agent, agents + 100+ skills + hooks + memory + security. That's
  the incumbent for Rig's distribution pitch.
- **More skills isn't better:** SkillsBench found curated skills help on
  average (+16 pp) but only +4.5 pp for software engineering, 16 of 84 tasks got
  worse, and focused 2-3-part skills beat big documentation.
- **Benchmarks exist to fork:** SkillsBench (open, with/without skills) and
  RigorBench (process discipline; Superpowers vs baseline).
- **Chinese ecosystem:** Qwen Code, Kimi CLI, Trae Agent, superpowers-zh,
  harness-zh-release; none in Rig yet.
- **Rig today:** forks gstack (30 releases stale), paraphrases superpowers and
  mattpocock, ports five small components. No ECC, anthropics/skills, Spec Kit,
  OpenSpec or Chinese source.

## Agent position after turn 6 (eureka)

- Conventional wisdom: a bigger pack is better. Evidence: for coding, extra
  skills barely help and sometimes hurt. **The distribution's product is the
  selection, not the bundle**: per task, load the two or three right skills
  from forked upstreams and block bad output with checks outside the model.
  The benchmark must prove that selection beats both "plain agent" and "install
  everything".

## Turn 7 — owner answer to D6 (verbatim trace: `wiki/reasoning/2026-10-27-office-hours-forward-deployed-owner.md`)

- Premises accepted. Rig is a distribution; fork Everything Claude Code and
  ship it to every host; always take the latest upstream; "get everything".
- New, the core idea: a **forward-deployed harness**. Like a forward-deployed
  engineer who goes to the customer, Rig goes to the repository, works out what
  the project is, and installs or **upgrades** only the harness pieces it needs.
  No security pack for a calculator app; integration-testing tools for an
  integration service; no UI tools where there's no UI.
  Added as CLAUDE.md North star 31.

## ECC facts (verified on GitHub, 2026-10-27)

- MIT; ~290k stars; release 2.2.3 (1 Oct 2026); 71 agents, 311 skills,
  97 commands, hooks, rules, MCP configs.
- 15+ hosts, including Chinese ones (Qwen, Kimi, CodeBuddy, JoyCode) at
  experimental level.
- **Already has partial selection:** install profiles, per-skill flags, and a
  `consult` command that suggests components for a task, but only from its own
  pack, chosen by hand.

## Agent position after turn 7

- Rig's distinct job, what ECC doesn't do: **the agent reads the repository
  and picks across all upstream packs** (ECC, Superpowers, Pocock, gstack,
  Spec Kit/OpenSpec, Chinese packs), **upgrades or de-duplicates harnesses
  already installed**, and backs the pick with checks outside the model.
- Benchmark core comparison: "Rig's forward-deployed selection from ECC + others"
  vs "full ECC install" vs "plain agent".

## Turn 8 — owner answer to D7 (verbatim trace: `wiki/reasoning/2026-10-27-office-hours-approach-owner.md`)

- Chose **B**: rebuild the whole distribution (forked latest upstreams +
  forward-deployed selection + locked acceptance tests, already built), not
  the recommended C.
- Locked tests named as the key differentiator: the agent can't cheat on the
  acceptance tests.
- Order: nail down the product definition first, then fork and build, then
  benchmark.

## Design doc

- Draft: [2026-10-27-design.md](2026-10-27-design.md) (copy in the gstack
  project store for downstream review skills).
- One round of independent review: score 6/10, 10 issues. 9 fixed: contradictions
  with settled decisions (host agent selects, not Rig code; fetch-vs-ship;
  locked tests proven only in Rig's own repo and only under signature mode),
  missing constraints, edge cases (rollback, licences, supply chain), vague
  pass bar, pinned benchmark snapshot, install manifest. One kept: the
  "what I noticed" section, which the session template requires.
- New owner decision needed: do forked upstreams ship inside the corpus, or
  are they fetched at onboarding as currently settled?
- Assignment: install full ECC on one real project, build one feature, list
  every unneeded piece, collision and test shortcut.

## Turn 9 — owner answer to D8: revise (verbatim trace: `wiki/reasoning/2026-10-27-office-hours-all-harnesses-refit-owner.md`)

- Not just Everything Claude Code: fork every available harness, pick the best
  of each, package it all, and ship unpacking instructions for the host agent.
- New capability: re-fit the harness when the project's scope grows.
- Make it defensible and something people would use.
- North star 31 widened accordingly.

## Design doc revision 2

- Four pillars: every harness, best of each; forward-deployed unpacking;
  re-fit as the project grows; locked acceptance tests.
- New sections: what makes it defensible (public per-capability evaluation
  record, locked tests, freshness pipeline, re-fit keeps it installed) and
  why people would use it.
- New open questions: harness inventory and inclusion bar; re-fit triggers;
  cost of per-capability evaluation.
- New success criterion: re-fit passes the same hidden tests after a scripted
  scope change as a fresh fit does.

## Turn 10 — owner: route through gstack, critique for adoption

- Office hours closed with revision 2 as DRAFT (not formally approved);
  handed to the gstack CEO review in adoption-critical mode.
- Step 0 findings filed as `wiki/reasoning/2026-10-27-ceo-review-adoption-step0.md`:
  nine adoption risks. Headline: the forward-deployed selection is itself a
  prompt, so the defensible part must be deterministic validation of the
  agent's pick. Claude Code's skill-listing budget drops descriptions when too
  many skills are installed, which is concrete evidence for selection. The
  incumbent install channel is `npx skills add`.

## Turn 11 — owner answers D1 with the strategy

- Verbatim: `wiki/reasoning/2026-10-27-office-hours-research-intake-owner.md`.
- No outside users, so no adoption gates. Keep forking the latest open-source
  harness and research releases (example: recursive self-improvement repos),
  show how each applies to an AI SDLC, release; users upgrade to get it.
- Fixed parts: AI-SDLC integration of each fork, forward-deployed engine,
  locked acceptance criteria, best open-source memory.
- Owner asked whether this means a complete overhaul. Agent answer: no. Keep
  corpus, installer, signed oracle, traceability, memory search. Add an intake
  pipeline (watch, fork pinned, map to an SDLC phase, evaluate, release) and
  per-capability slots that can be swapped when something better appears.
- Agent critique: most research repos are demos; adding unproven ones can make
  the pack worse, so each intake needs a measured gate before release. Locked
  tests make a self-improving loop safe (it cannot edit its own score).
- CLAUDE.md North star 32 added.

## Turn 12 — owner answers D2 and sets phasing

- Verbatim: `wiki/reasoning/2026-10-27-ceo-review-benchmark-loop-phasing-owner.md`.
- Benchmarking is built into the system: integrate, benchmark, iterate until
  it beats the current result (D2 = A).
- Phase 1: fork the best existing harnesses, package, distribute.
- Phase 2: research intake (recursive self-improvement etc.) via the same loop.
- CLAUDE.md North star 32 amended with the gate and phasing.

## Turn 13 — owner: peg, union, stop planning, critique honestly

- Verbatim: `wiki/reasoning/2026-10-27-ceo-review-peg-union-owner.md`.
- Snapshot pegged to 2026-10-27; maintenance bot deferred; only significant
  upstream releases later. Per capability: de-duplicated union of features.
- Section-by-section review stopped at the owner's request.
- Agent verdict (blunt): right problem, wrong centre of gravity.
  1. Union contradicts the selection premise and the evidence: merged prompts
     from many authors get longer and less coherent, and a merged skill is
     Rig's own text, so upstream updates no longer flow in (breaks fork, don't
     invent in practice).
  2. Forking is not a moat: skills install in one command, and ECC is already
     the union distribution. Rig's reasons to exist are locked tests, measured
     selection and traceability, which no harness upstream provides.
  3. Host vendors keep absorbing harness features (memory, plan mode,
     subagents), so a pure prompt distribution shrinks with each model release.
  4. The audience (beginners, PM-minded builders) is the least tolerant of the
     key-signing ceremony that the lock-and-key moat depends on.
  5. Scope widened four times in one day with nothing cut; still zero outside
     users.
  6. The claim "intern to senior engineer" is unmeasured; the cheapest test
     (vanilla vs full ECC vs current Rig on ~30 tasks) settles whether the
     distribution plan matters at all, and should run before any forking.

## Turn 14 — owner rebuts: composition by role, token economy, profiles

- Verbatim: `wiki/reasoning/2026-10-27-ceo-review-composition-profile-owner.md`.
- Union = composition by role (gstack thinks, Ponytail constrains code,
  Superpowers executes via subagents), prompts and code; owner's orchestration
  is the product. Value = cheaper model reaches stronger model's results.
  Locked tests = security feature; key setup acceptable. Portable preference
  profile across projects. Build final state, then benchmark and fine-tune.
- Agent response: concedes union, metric and profile. Holds four objections:
  (1) the composed harnesses contradict each other (gstack completeness vs
  Ponytail minimalism vs Superpowers mandatory invocation, all live in this
  session), so the conflict rules are the real product and are unwritten;
  (2) subagents cut the main context but multiply total tokens, which works
  against the token economy; (3) on Linux, sudo is a mode the agent can supply,
  so the lock does not hold there, and the lock does nothing about weak tests
  written before signing; (4) build-everything-then-benchmark cannot tell which
  part helped or hurt; benchmark each layer as it is added.
- CLAUDE.md North stars 32 amended and 33 added.

## Turn 15 — owner: one coordinator, light subagents, test strength, baseline

- Verbatim: `wiki/reasoning/2026-10-27-ceo-review-coordinator-test-strength-owner.md`.
- Answers objections 1, 2, 3b and 4: the coordinator is Rig; subagents are
  small cheap models; the harness asserts test strength; benchmark prod as the
  baseline, then every release.
- Agent verdict: on the right track. Remaining: make the first rebuild several
  releases, not one, so the per-release benchmark can attribute changes; test
  strength should use mutation testing (existing open-source tools), not an
  agent's opinion; Linux sudo lock gap still open; zero outside users means the
  benchmark proves the claim, not demand.
- CLAUDE.md North star 33 amended.

## Turn 16 — owner: define first, sudo is human approval

- Verbatim: `wiki/reasoning/2026-10-27-ceo-review-define-first-sudo-owner.md`.
- One-shot rebuild is fine once clearly defined; drift is the recurring fault.
- Sudo: owner says agents never get it. Agent: true on a well-set-up laptop,
  false on common defaults (passwordless sudo on cloud images, root in
  containers, cached timestamp). Proposed: Rig checks the agent cannot sudo
  without a password before counting sudo as approval; consistent with North
  star 27, so no change to it.
- Next step offered: consolidate turns 2-16 into one locked product
  definition page that replaces the drifting design doc.

## Turn 17 — compile, critique, re-critique, build brief

- Owner asked to compile everything, critically analyse and re-analyse, and
  hand to a build agent.
- Written: `wiki/specs/office-hours/2026-10-27-product-definition.md`
  (supersedes the design doc). Parts: definition; 12-point critique; second
  pass that keeps 3 decisive items (coordinator spec, baseline before change,
  pristine upstreams with overlays); 4 owner-only decisions; 11-step build
  brief.

## Open questions

- Owner-only (turn 17): benchmark pass bar; build base (prod or the open
  AI-SDLC change); ship or fetch the snapshot; default conflict precedence.

- CEO D1 answered turn 11: continuous fork-and-release, no adoption gates.
- CEO D2 answered turn 12: benchmark gate with an iterate-until-better loop.
- Review mode: expansion (stated default, not objected to). Review now scoped
  to phase 1 (fork best harnesses, package, distribute).
- CEO D3 (asked turn 12, section 1 architecture): how forks stay current.
  Evidence: the one vendored upstream (gstack) is ~30 versions behind, and the
  repo has no upstream-sync tooling. Options: off-the-shelf bot bumps pinned
  versions and runs tests + benchmark in a pull request (recommended) / manual
  refresh each release / always pull latest at install time.
- CEO D3 answered turn 13: bot later; peg snapshot to 2026-10-27; significant
  releases only. Review sections 2-11 not run (owner asked for verdict instead).

## Decisions so far

- 90-day audience = independent builders (turn 2), clarified in turn 5:
  individual developers/professionals wanting one end-to-end kit; college
  hardware teams are not the target. CLAUDE.md North star 29 amended.
- Fork, don't invent; include Chinese harnesses (turn 6). CLAUDE.md North star 30.
- Premises 1-5 accepted; forward-deployed harness defined (turn 7). North star 31.
- Continuous research intake; no adoption gates; no overhaul (turn 11). North star 32.
- Benchmark gate; phase 1 = fork best harnesses and distribute; research later (turn 12).
- Snapshot pegged 2026-10-27; union per capability; maintenance deferred (turn 13).
- Composition by role; uplift metric; portable profile; build then benchmark (turn 14). North star 33.
- One coordinator; light subagents; harness-asserted test strength; prod baseline then per-release benchmark (turn 15).
