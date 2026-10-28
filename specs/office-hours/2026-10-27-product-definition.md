# Rig product definition and critical overview

Compiled 2026-10-27 from the office-hours and CEO-review session.
Status: DRAFT for owner review. Replaces the
[design doc](2026-10-27-design.md) as the single statement of what Rig is.
Every claim in Part 1 traces to an owner statement; nothing new is added.
Sources: CLAUDE.md North stars 29–33, the
[session log](2026-10-27-session-log.md) and the owner traces it links.

---

## Part 1 — What Rig is (owner's decisions, compiled)

### One sentence

Rig is one coordinating harness built from the best open-source agent
harnesses, fitted to each repository, with acceptance tests the agent cannot
weaken, proven by benchmark to make a cheaper model do the work of a stronger
one.

### Who it is for (next 90 days)

- Individual developers and professionals new to coding agents who want one
  end-to-end kit rather than assembling harnesses themselves.
- Idea-rich, product-minded builders with weak engineering fundamentals (the
  owner's own profile).
- Not: college hardware or embedded teams.

### The problem

A plain coding agent behaves like an intern: syntax-correct, but it drifts from
intent, bloats, skips verification, forgets context, and can claim work it did
not do. Hundreds of open-source harnesses each fix one gap. Users must find,
install, reconcile and maintain them, or prompt their own.

### What the user gets

1. **One install.** The latest and greatest of the top harnesses, as of a
   pegged snapshot.
2. **A harness fitted to the repository.** The user's agent reads the project
   and adds, upgrades or removes pieces so only what the project needs is
   present (no security pack for a calculator, integration-testing tools for
   an integration service, no UI tooling without a UI).
3. **Re-fit as scope grows.** When the project changes shape, the fit changes.
4. **One coordinated system, not disjointed harnesses.** Each upstream keeps
   its specialty and gets a role. Owner's example: gstack thinks and plans,
   Ponytail keeps code minimal, Superpowers executes through subagents. Rig's
   own contribution is the coordination: who does what, and who wins when
   they disagree. Prompts and the upstreams' code both come along.
5. **Small subagents for bounded tasks.** Lightweight, cheaper models do a
   scoped task and report back, instead of one large model holding everything.
6. **Locked, strong acceptance tests.** Tests come out of product discovery,
   the user signs them, and the agent cannot edit them. The harness asserts
   that tests meet written strength standards before signing. This is a
   security feature against an agent claiming work it did not do.
7. **The best open-source memory**, adopted rather than built.
8. **A portable profile.** Personal preferences and tweaks (for example "less
   gstack-style exhaustiveness") travel between projects, like editor
   settings. Per-repository tailoring is discarded when the user moves on.

### How Rig is made

- **Fork, don't invent.** Take existing open-source harnesses, Chinese
  ecosystems included; proprietary sources excluded. Not purist about
  source-level forks: take what works. Rig writes only what no upstream
  provides; the coordinator is that part.
- **Union per capability, composed by role.** Where several harnesses cover a
  capability, keep the de-duplicated union of their features, assigned to
  roles, not merged into one long prompt.
- **Pegged snapshot.** Phase 1 is pegged to 2026-10-27. Maintenance automation
  (an update bot raising pull requests) is deferred; later updates take only
  significant upstream releases, for cohesion.
- **Benchmark loop built in.** The current prod release is the baseline. Every
  release is benchmarked against it. The headline measure is uplift: a cheaper
  model with Rig matching a stronger model without it, which is also the token
  economy. Benchmarks are what separate improvement from slop.
- **Build order.** Define clearly, rebuild the coherent final state, benchmark,
  fine-tune. A one-shot rebuild is acceptable once the definition is clear.
- **Phase 2.** Research intake (for example recursive self-improvement
  repositories): integrate, benchmark, iterate until better, release.

### Existing settled rules this must obey

- One central corpus; the user's own agent unpacks it; Rig code does not infer
  what the project needs.
- Requirements, acceptance criteria and the test manifest lock together under
  the single owner key before technical design, one requirement to one
  criterion to one test.
- Sign-off is configurable with no silent default. The owner holds that sudo
  is human approval because agents are not given sudo.
- Offline meaning-based memory search on a fresh install, no network or
  provider account.
- Least expensive reliable mechanism first.
- Never frame scope, tests or support per host.
- No secrets in any installed repository or anything that reaches GitHub.

---

## Part 2 — Critical overview, first pass

Ranked by how likely each is to sink the product.

### 1. The coordinator is the product, and it has no specification

Everything distinctive (roles, conflict rules, handoffs between upstreams,
when a subagent is used) lives in the coordinator, and nothing describes it.
The upstreams were not built to be composed. Each assumes it owns the session.
In this session alone:

- gstack's preamble demands completeness;
- Ponytail demands the least code;
- Superpowers demands invoking a skill at a 1% chance of relevance;
- the host demands no subagents unless asked.

Without written precedence, the "one coherent system" is whatever the model
improvises each time.

**Required before build:**

- a role map (which upstream owns which lifecycle phase);
- a precedence table for every known conflict;
- a handoff contract between roles (what one role passes to the next);
- the profile's override points.

### 2. Composing upstreams means patching them, which breaks later upgrades

To make gstack defer to Ponytail, someone must change gstack's instructions.
Once Rig edits upstream text, every later upgrade is a merge against Rig's
edits. The snapshot is pegged and maintenance is deferred, but this choice is
made now.

**Required:** keep each upstream byte-identical at its pinned version, and put
every Rig change in a separate overlay or patch file applied on top. Then a
later upgrade replaces the pristine copy and re-applies the overlays. The one
vendored upstream today (gstack, ~30 versions behind with edits mixed in)
shows the failure mode.

### 3. The uplift claim is the whole pitch and has never been measured

"A cheaper model with Rig matches a stronger one" is a strong, falsifiable
claim. If it fails, the product's reason to exist fails with it.

**The baseline must be measured before any rebuild work.** It cannot be
reconstructed after prod has moved.

**Required:**

- a benchmark design fixed in writing:
  - arms (cheap model plain, cheap model with prod Rig, cheap model with
    full ECC, strong model plain);
  - tasks (at least 30, including vague-intent full-stack tasks);
  - runs (at least 3 per task per arm);
  - metrics: hidden-test pass rate, cost per solved task, and
    acceptance-test tampering rate;
- the pass bar, set by the owner.

### 4. Subagents can raise total cost instead of lowering it

Subagents protect the main context but start cold and re-read what they need.
Multi-agent systems are reported to use several times the tokens of a single
agent (unverified figure, see Part 3). The token economy holds only if:

- subagents run on cheaper models;
- tasks are bounded;
- reports are compact.

Some hosts cannot set a subagent's model. Where that is true, the claim does
not hold, and the benchmark should run where it does.

**Required:** cost per solved task is a primary metric, not tokens alone.

### 5. The union fights the context budget

Even composed by role, the union of every top harness is large. Hosts drop
skill descriptions past a listing budget, and similar skills become
indistinguishable.

**Required:** the fit is checked deterministically after the agent proposes
it:
- it fits the host's listing budget;
- no two installed skills trigger on the same words;
- every capability the project needs is present.

This validates the agent's choice, so "Rig code does not infer" still holds.

### 6. Test strength needs a tool, not an opinion

"The harness asserts test strength" fails if the agent judges its own tests.

**Required:** mutation testing. Existing open-source tools such as Stryker
(JavaScript), mutmut (Python) and PIT (Java) plant small bugs and confirm the
tests catch them. Each language's minimum score is a written standard. Where
no tool covers a language, report that as a named gap; never fall back to an
agent opinion. This also closes the hole where weak tests are written before
signing.

### 7. Sudo counts as approval only where the agent cannot run it

The owner's rule holds on a machine where sudo prompts for a password. It
fails on:
- common cloud images (the default user has passwordless sudo);
- containers running as root;
- a sudo password the machine still remembers.

**Required:** during onboarding Rig runs a non-interactive sudo probe. If it
succeeds without a password, sudo is not counted as human approval and the
user is told to choose another mode. This is consistent with the existing
sign-off rule.

### 8. The rebuild must pass Rig's own gate before an agent builds it

Rig's rules lock requirements, acceptance criteria and the test manifest under
the owner key before technical design. General implementation of the current
AI-SDLC programme is not authorised. "Have an agent build it out" therefore
starts with:

- the agent producing the signed contract for this definition;
- the owner signing it in one batched session;
- only then, building.

Skipping this makes Rig's flagship feature something its own build ignored.

### 9. The base to build on is undecided

The open AI-SDLC change (about 42,000 lines, unmerged) contains the lock, the
traceability validator and memory work. Building the rebuild on top of an
unmerged change compounds risk. Building on prod discards working pieces.

### 10. Memory must be offline, which narrows "the best"

"Best open-source memory" must also meet the settled rule: meaning-based
search offline on a fresh install, no provider account. Many popular memory
projects call a hosted model to extract or summarise. Selection must apply
the offline rule first.

### 11. Licences and size

- A union of many packs means many licences. Packs with missing or
  incompatible licences are excluded. The Chinese packs are unchecked.
- The full download (all packs plus the local search model) needs a size
  budget.

### 12. Demand is still unproven

The benchmark proves the claim, not that anyone wants it. There are zero
outside users.

---

## Part 3 — Second pass: checking the critique itself

| # | Holds? | Why |
|---|---|---|
| 1 Coordinator unspecified | Holds, strongest | Observed directly in this session. |
| 2 Patching upstreams | Holds | Cheap to prevent now, expensive later. |
| 3 Uplift unmeasured | Holds | The baseline-first point is time-critical. |
| 4 Subagent cost | Partly | The direction is right, but the figure behind it is from memory, not checked. It is a metric to watch, not a blocker. |
| 5 Context budget | Partly | The budget numbers come from community posts that disagree. The mechanism (descriptions dropped under load) is real; the threshold needs checking against the host's own documentation. |
| 6 Test strength | Holds | Mutation runs are slow on large projects. Run them on changed code only. |
| 7 Sudo | Holds, narrow | It matters only on the setups listed. The probe is one command. |
| 8 Own gate | Holds | Follows from the settled rules; not a new opinion. |
| 9 Base | Holds | A decision, not a defect. |
| 10 Memory offline | Holds | Direct consequence of an existing rule. |
| 11 Licences and size | Holds, low severity | Mechanical work. |
| 12 Demand | Holds, owner has accepted the risk | Recorded, not re-raised. |

**Dropped from earlier critiques:**

- "Merging prompts makes one bloated prompt." Answered by composition by role.
- "Build in stages to attribute gains." The owner chose a one-shot rebuild.
  Attribution can instead come from turning roles off in the benchmark (an
  ablation run), which needs no staged release.
- "Copying is not a moat." The coordinator and the locked, strength-checked
  tests are original work no upstream provides.

**Net verdict:** the direction is coherent and defensible. Three items decide
success:
- the coordinator specification (1);
- measuring the baseline before anything changes (3);
- keeping upstreams pristine with overlays (2).

The rest are standard engineering checks.

---

## Part 4 — Decisions only the owner can make

Everything else is delegated to the build agent under this definition.

1. **Benchmark pass bar.** What counts as uplift. Suggested default:
   - the cheap model with Rig solves at least as many hidden tests as the
     strong model plain (95% confidence interval on the difference includes
     or exceeds zero);
   - at no more than half the cost per solved task;
   - with zero acceptance-test tampering.
2. **Build base.** Rebuild on prod or on the open AI-SDLC change.
3. **Ship or fetch.** The current rule fetches third-party skills during
   onboarding; a pegged snapshot can be either fetched at pinned versions or
   shipped inside the release.
4. **Conflict precedence defaults.** For example, when completeness and
   minimal code disagree, which wins by default before a profile overrides it.

---

## Part 5 — Build brief for the implementing agent

Do these in order. Each produces evidence filed in the wiki.

1. **Baseline.** Fix the benchmark design (Part 2, item 3) and run it against
   the current prod release before changing anything. Publish raw results.
2. **Contract.** Turn Part 1 into atomic requirements, one primary acceptance
   criterion and one proving test each, including:
   - the coordinator;
   - fit and re-fit;
   - the fit validator;
   - mutation-based test strength;
   - the sudo probe;
   - the profile;
   - memory;
   - the benchmark.

   Hand to the owner for one batched signing session. No implementation before
   signature.
3. **Inventory and snapshot.**
   - List the top harnesses with an inclusion bar (adoption, licence,
     maintained).
   - Pin each at its state on 2026-10-27, stored pristine with licence and
     notice.
   - Record exclusions with reasons.
4. **Capability and role map.**
   - Group every upstream piece by capability and lifecycle phase.
   - Assign roles and write the precedence table and the handoff contracts.
5. **Overlays.** Express all Rig changes to upstream behaviour as overlays on
   the pristine copies.
6. **Coordinator.** Routing that assigns roles, dispatches bounded tasks to
   cheaper subagents where the host allows it, and applies the precedence
   table and the profile.
7. **Fit, re-fit and validation.**
   - The agent proposes adds, upgrades and removals from repository evidence.
   - The deterministic validator checks listing budget, trigger collisions and
     required capabilities.
   - The user approves.
   - An install manifest with per-file hashes keeps the user's local edits safe.
8. **Locked tests and strength.** Carry the existing signed-oracle lock into
   installed repositories, add mutation-score standards per language, and add
   the sudo probe to onboarding.
9. **Memory.** Select the best open-source memory that passes the offline
   rule; adopt, do not build.
10. **Profile.** Export and import of personal preferences, separate from
    per-repository state.
11. **Benchmark and tune.** Same design as step 1, plus a run with each role
    switched off to attribute gains. Tune and re-run until the owner's pass
    bar is met. Publish all results, losses included.
