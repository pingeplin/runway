# Changelog

All notable changes to the `blueprint` TDD plugin are documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/);
versions follow SemVer.

## [4.4.0] — 2026-12-22

**Prompts that no longer contradict each other, and documents that read
less like a manual.** A second prompt audit found instructions that
disagreed across files. The main one: a request to critique a draft could
start an evaluator that edits the file. Not measured: no eval covers this
release.

### Changed

- **Output guideline for documents and replies.** `/blueprint`, `/design`,
  `/spec` and `/migrate-scenario-titles` no longer name ASD-STE100. They ask
  for simple words, active voice and consistent terms, with related ideas
  joined instead of split into short, separate statements. The two
  evaluators do the same for the text they add to a doc or spec. Commit
  messages and the `/verify`, `/review`, referee and evaluator reports keep
  the ASD-STE100 guideline.
- **A critique leaves the file unchanged.** `design-evaluator` and
  `spec-evaluator` now trigger after `/design` or `/spec`, or when the user
  asks to fix or tighten a document. For a read-only review, use `/review`.
  `references/review-design.md` says that its autonomous fixes are for the
  evaluator only.
- **Mini RFCs cover alternatives and the riskiest assumption,** because the
  evaluator requires both. The template has a new "Key assumption" section.
- **The spec's note to the implementing agent** states the requirement (a
  test catches the smallest breaking change) instead of describing how
  `/verify` checks it.

### Fixed

- `/blueprint` sent one-line fixes to `/verify`, which needs a spec. The
  repo's existing tests are now the check.
- `/design` listed ADR as a decision-making doc and as a record doc. It is a
  record doc.
- The design template header now matches the one `/design` writes.
- The word counts for small specs are gone, because the template's fixed
  sections alone could exceed them.
- The "after" example in `references/review-test.md` made the weak assertion
  that the same file rejects.
- `references/anti-patterns.md` accepts tests named after a scenario title.
- `/migrate-scenario-titles` lists every reference to clean up when it is
  removed.

### Removed

- A debugging note in `/verify` that the running agent could not use.

## [4.3.0] — 2026-11-24

**Scenarios have titles, not numbers, and the referee trusts the repo's
tools before its own judgment.** A spec with twenty scenarios gave each a
number such as `S7`. A person or an agent that read "S7 is vacuous" had to
open the spec to know what failed. A scenario now starts with a short,
unique title, and every report, punch list, test name and comment uses that
title. The referee now runs the repo's own formatter, linter, type checker,
dependency rules, coverage and mutation tools first. Its prompt keeps only
the design questions that no tool can decide, and it judges them against
the repo's own design principles before the plugin's.

**Possibly breaking** for specs written before this release: they still
number their scenarios. `/verify` and `/review` still read them and
recommend `/migrate-scenario-titles`. Not measured: no eval covers this
release.

### Added

- **`/migrate-scenario-titles`, a temporary skill.** It replaces `S1`,
  `S2`, … in specs, ledger siblings, design docs, tests and comments with
  titles, one spec at a time. It leaves a hit it cannot attribute to one
  spec and reports it. Remove it in the next major release, together with
  its mentions in `agents/referee.md` and `references/review-impl.md`.
- **Referee step "The repo's deterministic checks".** It finds the tools
  in the package manifest, task runner, pre-commit config and CI, and runs
  them in check mode, scoped to the change. It installs nothing. A category
  with no tool is reported as `not checked`, not replaced by judgment.

### Changed

- **Spec template.** Scenarios are `- **{Title}:** Given … when … then …`.
  A new section, "Scenario titles", gives the rules: unique, 3–8 plain
  words, says the behavior and the condition, stable after handoff, used in
  the test name. The implementing agent is told to name tests after the
  title and to pass the repo's own checks. The Definition of Done adds the
  repo's checks and puts the repo's design principles first.
- **Anti-vacuity.** The repo's mutation tool runs first, and its result is
  *proven*. Thought-mutation runs only where no tool answers, and its
  result stays *advisory-strong*. The report says which source decided each
  scenario. The referee compares `git status` before and after a mutation
  run, because some tools edit source files in place.
- **Test Desiderata and design review.** The repo's test conventions and
  design principles (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, ADRs,
  design docs) come first; the plugin's references fill the gaps. Before
  this release the plugin's references were authoritative.
- **`references/review-impl.md`** splits into deterministic checks (the
  repo's tools) and design judgment. Lint-type flags (unused imports, dead
  code, bare `except`, commented-out code) move to the tools. Stale
  docstrings, restated-*what* comments, task-referential rot, interface
  contract and error semantics stay as judgment. `/review --type=impl`
  reads the same file.
- **Spec review** (`references/review-spec.md`, `spec-evaluator`) flags a
  scenario with no title, a duplicate title, or a number used as a name,
  and the evaluator fixes it.
- **The referee runs six checks**, not five: tests, the repo's tools,
  coverage, anti-vacuity, Test Desiderata, design judgment. `/verify`, the
  `/blueprint` map, the README and `plugin.json` say so.

## [4.2.0] — 2026-11-11

**Prompts brought in line with the plugin as it is, and one output
guideline for everything it writes.** A prompt audit removed text left
from 2.x and 3.x and corrected instructions that the repository
contradicted. Every skill, command and agent now asks for output that is
80% of the way to ASD-STE100. The evaluation tiers are retired. The core
pipeline `/design → /spec → ⟦any coding agent⟧ → /verify → /commit` is
unchanged.

**Possibly breaking** for a repository that still keeps specs in a
root-level `specs/` directory: `spec-evaluator` no longer looks there.
Not measured: no eval covers this release.

### Removed

- **`evals/`, the triggering suite.** It was retired on 2026-09-18 together
  with every other evaluation tier in the repo: the FeatureBench benchmark
  and transcript analysis. The benchmark's headline number measured how
  well a spec finds code the benchmark had stripped out, not what a design
  doc or a spec is for. It pulled the plugin toward maximal scope three
  times. What v1 tried and the lessons for the next pipeline:
  `docs/designs/2609.0005_eval_v1_post_mortem.md`. The code and reports are
  at git tag `archive/evals-v1`. The README's Benchmark section is replaced
  by a pointer; its last numbers stay in the source as an HTML comment.
- **`references/eval-methodology.md`.** 13.5KB shipped to every user,
  describing the *manual* v3.3.1 → v3.4.0 comparison from May 2026: two
  config dirs, two tmux windows, a hand-written hidden oracle per task.
  It predates the FeatureBench harness, does not mention it, and no skill,
  agent or command has ever read it — `docs/designs/2609.0001` recorded it
  as "read by nothing", and the abandoned Ouroboros line had already
  scheduled its deletion for reasons unrelated to why that line was
  dropped. Methodology now lives where it is actually executable:
  `evals/blueprint-featurebench/README.md` for the benchmark tier and
  `plugins/blueprint/evals/README.md` for the triggering tier.
- **Prompt text left from 2.x and 3.x.** A prompt audit removed sentences
  that describe a workflow the reader never saw: the plan file (`/verify`,
  `referee`), `/plan` and `/run` (`/blueprint`), the duration rule for doc
  types (`/design`), and the "Premature Test Concretization" rule in
  `references/anti-patterns.md`, which prescribed an order of work that
  `/spec` says blueprint does not prescribe. The six quoted wordings of
  "commit" in the `/commit` description are now one sentence; `ALWAYS`
  stays.
- **`spec-evaluator` fallback to a root-level `specs/` directory.** No other
  skill or agent had it, and it skipped the 3.6 location. Specs live in
  `.blueprint/specs/`.

### Changed

- **Output guideline in every skill, command and agent.** Each of the nine
  prompt files now asks for output that is 80% of the way to ASD-STE100
  (Simplified Technical English): design docs, specs, reports, commit
  messages and replies. The two fix-loop evaluators apply it to their
  report and to the text they add, not to the author's text. Not measured:
  no eval covers its effect on design docs and specs.
- **The `referee` agent no longer has the `Edit` tool.** Five files said the
  referee never edits; the `tools:` line, kept from `run-evaluator`, still
  allowed it. `Bash` stays, because the referee runs the test suite.
- **The spec template no longer sends the implementing agent to plugin
  files.** The pointer to `references/test-desiderata.md` and
  `references/anti-patterns.md` and the `AP-n` codes went into every spec,
  where an agent without the plugin cannot resolve them. The Definition of
  Done now names the eight anti-patterns in words.
- **`references/test-desiderata.md` and `references/anti-patterns.md` speak
  to a reader who scores tests,** not only to a test generator. These files
  are no longer byte-identical to 4.0.0.

### Fixed

- **`/verify` named its rubric files with paths that did not resolve.** The
  three bare `references/…` paths are now `${CLAUDE_PLUGIN_ROOT}/references/…`.
  This matters most when `/verify` runs the checks inline.
- **`/review` still offered a `plan` review.** The type and its reference
  file were removed in 4.0.0. The argument hint now reads
  `--type=spec|design|test|impl`, and the description no longer names plans.
- **Stale facts in agent and reference text.** `spec-evaluator` no longer
  says "TDD workflow"; `referee` no longer names the removed
  `/test-conventions` skill; property 11 in `test-desiderata.md` is
  "Predictive"; `/review` lists three roles, not two; expected values come
  "from the spec", not "from the design doc specification".

- **`/verify` produced nothing when run headless.** The skill dispatched the
  `referee` subagent and ended the turn. A subagent is background work, and
  `claude -p` terminates background work after a bounded wait — so every
  non-interactive `/verify` ended with no report, after paying for the run.
  The tell was ~5 turns instead of ~50. `skills/verify/SKILL.md` now has a
  *Running headless* section: with no human in the loop, run the five checks
  inline, don't end the reply until the report exists, and state that
  fresh-context independence was traded for completion. Interactive sessions
  are unchanged and still dispatch.

  Found by `evals/blueprint-featurebench`, which had worked around it in its
  own harness prompt (`prompts/verify_headless.md` rule 0) rather than in the
  plugin; the bug affects any headless caller, not just that harness.

### Measurement — no plugin file changed

- **Benchmark claim corrected (2026-09-16).** README's Benchmark section
  reported "pass rate doubles" (A 0.42 → B 0.84) from one run per arm. A
  same-day re-run with the in-container agent pinned to a single Claude
  Code version, plus two control arms, gives mean pass rate A 0.48 /
  A_hint 0.46 / A_plan 0.40 / B 0.71 with resolved 2 / 1 / 0 / 0. The
  spec's advantage is one task of five — `lombscargle`, where the spec
  names a second stripped module the problem statement never mentions,
  patches it, and scores 0.96 on both runs while every other cell scores
  0.03. Without that task B − A is +0.06, inside the 0.55 swing the same
  spec produced on `vo` between runs. This supersedes the 0.84 figure
  quoted in the 4.1.0 notes below.
- **Neither cheaper explanation survives.** A generic implementation brief
  written by the same model in the same masked repo with blueprint
  disabled scored 0.40 — below handing over no document — because it
  fences scope by default. One sentence naming the breadth mechanism
  scored 0.46 against 0.48 for no document. Reading rules were registered
  before the run:
  `evals/blueprint-featurebench/reports/2609_control_arms_astropy_n5/`.
- **Referee measured; tests claim corrected (2026-09-16).** README's
  Benchmark section gains a referee subsection: against a one-sentence
  self-review, `/verify`'s verdict was indistinguishable on the
  pre-registered kill rate, and a post-hoc audit found it gets reasonable,
  bug-catching tests written but does not steer the agent to correct code.
  The same run corrects "the spec arm wrote tests on three of five tasks" to
  one of five. The README now shows only the latest numbers; superseded
  claims moved to an HTML comment in its source.
  `evals/blueprint-featurebench/reports/2609_armc_clean_astropy_n5/`.

## [4.1.0] — 2026-09-14

**Slimmed to the path actually used.** Three agents and two skills that
went unused through three months of 4.0 are removed. The core pipeline
`/design → /spec → ⟦any coding agent⟧ → /verify → /commit` is unchanged.

### Removed

- **`commit-writer` agent.** `/commit` writes the message inline — from
  the diff, never from the implementation conversation.
- **`/refactor` skill + `test-runner` agent.** Never invoked. Any coding
  agent refactors on its own; `/verify` gates the result.
- **`/test-conventions` skill + `conventions-evaluator` agent.** Never
  invoked. `/verify` still scores against a hand-written
  `docs/testing/test-conventions.md` when one exists.

**Breaking** for anything that dispatches `subagent_type: commit-writer`,
`test-runner` or `conventions-evaluator`, or invokes `/refactor` or
`/test-conventions`. Rationale: the Ouroboros post-mortem
(`docs/designs/2609.0003_blueprint_5_post_mortem.md`) found the same
deletions harmless; the benefit is maintenance, not quality.

### Benchmark surface

`agents/referee.md`, `agents/spec-evaluator.md` and `references/` are
byte-identical to 4.0.0 (the referee's `/test-conventions` mention is left
as-is). `skills/spec` and `skills/verify` each lose one cross-reference
line. Not re-measured on FeatureBench.

### Also in this release

- **Ouroboros (the 5.0 / 5.1 / 5.1.1 builds) abandoned (2026-09-10).** The name frees the version number for a future release; A slimmed plugin with a
  bounded produce → judge → revise loop at every stage was built,
  measured on the history-masked FeatureBench harness, and dropped: the
  document loop narrowed spec scope and cut hidden-test pass rate from
  0.84 (4.0) to 0.37, and its intended benefit — spec coherence — was
  never measured. Post-mortem: `docs/designs/2609.0003_blueprint_5_post_mortem.md`.
  Implementation preserved on branch `ouroboros`.
- **Benchmark numbers retracted and re-measured.** The 2608 run's spec
  writer could read the oracle through git history. README's Benchmark
  section now reports the clean paired run.

## [4.0.0] — 2026-06-05

**Blueprint becomes an intent producer + invariant referee. The
prescriptive TDD driver is deleted.** The pipeline collapses from
`/design → /spec → /plan → /run → /refactor → /commit` to
`/design → /spec → ⟦any coding agent implements⟧ → /verify → /commit`,
with `/refactor` and `/review` as standalone utilities.
Blueprint no longer drives the build; it produces the contract, hands
implementation to any coding agent, and referees the result.

Design doc: `docs/designs/2606.0001_blueprint_4_referee_architecture.md`.
Spec: `.blueprint/specs/2606.0001_blueprint_4_referee_architecture.md`.
Both were written with blueprint's own `/design` and `/spec`.

### Why

Most of `/run`'s choreography (slice DAG, batched tests, failing-test
commit, bounded fix loop) was model-compensation for 2024–25 weaknesses
that decays into overhead as models improve, and it bound the workflow to
one agent that would follow the procedure. "Any coding agent" is a
*protocol* problem: intent (design + spec + test-quality principles) is
portable; procedure is not. The one thing the procedure bought —
non-vacuous tests — is re-secured procedure-independently by the referee.

### Added

- **`/verify` skill** (`skills/verify/`) — the referee, the post-implementation
  gate. Dispatches the `referee` subagent on code of unknown provenance and
  runs five checks: test suite, scenario-coverage matrix, **anti-vacuity
  thought-mutation** ("smallest change that breaks this behavior — would any
  test catch it?"), Test Desiderata scoring, and implementation-quality flags.
- **`referee` agent** (`agents/referee.md`) — the transformed, renamed
  `run-evaluator`. Agent-agnostic: no plan-file dependency, no "after /run"
  assumption, treats input adversarially. Model bumped to `opus` — it is now
  the load-bearing quality gate and the anti-vacuity reasoning is subtle.

### Changed

- **`/spec` elevated to the agent-executable contract.** The output template
  gains an **Interface Contract** section (inherited from the design), a
  **For the Implementing Agent** instruction ("make every scenario pass with
  tests that would fail if the behavior were wrong") with the bundled
  test-quality principles, and a **Definition of Done** worded as exactly what
  `/verify` checks. Next-step points to the implementing-agent handoff and
  `/verify`, not `/plan`.
- **`references/review-impl.md`** — slice/plan-loop phases stripped; the
  spec cross-check and implementation-quality flags retained as the referee's
  inputs.
- **`references/review-spec.md`** — structural check now expects the new
  contract sections; verdict is "Ready for handoff" rather than "Ready for
  /plan".
- **`references/test-desiderata.md` + `anti-patterns.md`** — unchanged in
  content, but their role is now dual: bundled into the spec as generator
  guidance *and* enforced by the referee as its rubric.
- **`/refactor`** — the autonomous post-`/run` mode is gone (its dispatcher,
  `refactor-runner`, is deleted). Now purely a human-directed standalone
  utility.
- **`/tdd` orchestrator renamed to `/blueprint`.** "TDD" named the
  deleted executor loop; the orchestrator now chains produce→referee, so it
  takes the plugin's own name. `commands/tdd.md` → `commands/blueprint.md`
  (`name: blueprint`); all references updated.
- **`/design`, `/review`, `/blueprint`** — all docs and pipeline diagrams
  updated to the new flow; the v3.x "what's new" recaps removed from the
  orchestrator.
- **README** reframed from "TDD-pure executor" to "intent producer + invariant
  referee." Tests-as-contract survives and is described as strengthened.
- **Spec directory is now `.blueprint/specs/`** (was `blueprint/specs/`).
  Hidden, so the tooling artifact stops colliding visually with a project's
  own `blueprint/` and reads as "tooling, not primary content." Design docs
  stay in the human-facing `docs/designs/`. All skills, agents, and
  references updated.
- **`plugin.json` / `marketplace.json`** — version `4.0.0`; descriptions
  reflect the producer→referee architecture.

### Removed

- **`/run` skill** — the prescriptive TDD executor.
- **`/plan` skill** — its only purpose was ordering `/run`'s execution; that
  is now the implementing agent's job. No more plan-graph artifact.
- **Agents** — `plan-evaluator`, `test-batch-evaluator`, `refactor-runner`
  (all `/run`/`/plan`-internal stages).
- **References** — `review-plan.md`, `review-test-batch.md`.
- **`/migrate-paths` command** and `scripts/migrate_paths.sh` — a vestigial
  v3.6 path-migration aid built around the now-deleted `plans/` concept.
- **`/proto` command** — the prescribed spike procedure (discover → 2–4
  tests → implement → promote/discard) is itself the kind of choreography
  4.0 sheds. Prototyping is just using your coding agent directly; formalize
  with `/design` or `/spec` if a decision falls out.

### Breaking changes

- **The whole `/plan` + `/run` surface is gone.** In-flight 3.x plan graphs
  cannot be executed. There is no automated 3.x → 4.0 migration: finish
  in-flight work on 3.x, start new work on 4.0. Tests written under 3.x are
  unaffected — they were always the durable artifact.

### Out of scope (named follow-ups)

- Real mutation-testing integration (mutmut / Stryker / PIT) to back the
  thought-mutation check and upgrade the verdict from advisory-strong to proven.
- A seeded-vacuous-suite benchmark to measure the referee's catch rate.
- Machine-readable spec serialization for programmatic external-agent ingestion.
- Multi-agent / colony orchestration (the referee architecture enables it).

## [3.7.0] — 2026-05-29

**`/refactor` replaces `/simplify` as `/run`'s cleanup pass, and it runs
in its own spawned agent.** The post-`/run` cleanup was a `/simplify`
call buried inside `run-evaluator`. It is now a structure-only
`/refactor` run — Beck's two-hats discipline with the green test suite
as the safety net — performed by a dedicated fresh-context agent before
verification, so cleanup is no longer entangled with scoring.

### Added

- **`refactor-runner` agent** — dispatched by `/run` after the last slice
  and before `run-evaluator`. Invokes `/refactor` in autonomous mode over
  the run's diff (collapse duplication, improve names, flatten nesting, fix
  comment hygiene), keeps every test green, and reports what it changed plus
  any structure-sensitive tests or behavior-change follow-ups it left undone.
- **`/refactor` autonomous mode** — a "Two ways in" section documents how the
  skill adapts when dispatched by `refactor-runner`: skip the human
  confirmation gate, scope to the run's diff, run tests via `Bash` (the caller
  is already a subagent), and escalate blockers by reporting rather than
  blocking. Human-directed `/refactor` is unchanged.

### Changed

- **`run-evaluator` is now pure verification.** Its Step 1 `/simplify` is
  gone; remaining steps renumber to Test Suite → Scenario Coverage →
  Desiderata → Implementation Quality. The `Skill` tool is dropped from its
  frontmatter (no longer needed).
- **`/run` Post-Run section** now spawns `refactor-runner` then
  `run-evaluator`, in that order, and documents both.
- **Explicit refactor recommendation.** After both agents report, `/run` now
  ends with a one-read go/no-go: "run `/refactor` on targets X, Y" (with a
  reason each, drawn from refactor-runner follow-ups and run-evaluator flags)
  or "skip to `/commit` — tree is clean". `/tdd` Step 4 presents this as a gate
  for the human to act on, instead of silently deciding whether to refactor.
- **`/tdd`** workflow map, Step 3, Step 4, and step-to-skill table updated;
  Step 4's human-directed `/refactor` is reframed as the larger restructurings
  the autonomous pass leaves alone.
- **Comment hygiene moved upstream.** The no-slice-IDs / why-only /
  keep-docstrings-current rule now appears at the point of authoring in `/run`
  (test-writing sub-step 2 and implementation sub-step 6), not only in General
  Guidelines and `run-evaluator`'s post-run flagging. Test names must describe
  behavior, never plan coordinates (slice IDs / S-IDs).
- **Every agent now pins an explicit `model`** instead of inheriting the
  session model, so quality doesn't silently drop on a cheaper session and
  mechanical agents don't waste a frontier model. Right-sized by cognitive
  demand and blast radius: `haiku` for `test-runner` (mechanical); `sonnet`
  for `test-batch-evaluator`, `commit-writer`, `plan-evaluator`, and
  `run-evaluator` (structured verification/generation); `opus` for
  `spec-evaluator`, `design-evaluator`, and `refactor-runner` (subtle judgment
  or production-code mutation). `test-batch-evaluator` moves up from `haiku` to
  `sonnet` for a better catch rate on contradictions and hallucinated APIs.

## [3.6.1] — 2026-05-20

**Curb stale comments in `/run` and flag them post-run.** Implementation
loops in `/run` were producing verbose docstrings and inline comments
that drifted out of sync with the code as the fix loop iterated.

### Changed

- **`/run` General Guidelines** add a "Docstrings and comments" rule:
  function/method docstrings are still encouraged when they capture
  purpose, contracts, or non-obvious behavior, but they must be updated
  or deleted in the same edit when the fix loop changes a function's
  signature or behavior. Inline comments only for the *why*. No
  task-referential comments (e.g. "added for slice A2") — that context
  belongs in the commit message.
- **`review-impl.md` Phase 3** adds a "stale or low-value comments and
  docstrings" scan category covering stale docstrings, restated-*what*
  comments, task-referential rot, and commented-out code.
- **`run-evaluator` agent** gains a new **Step 5 — Implementation
  Quality** that applies the Phase 3 scan over the run's diff and
  surfaces hits in a `File:Line | Flag | Detail` table. Flagging only;
  the human decides the fix. Verdict gains an `Implementation quality`
  line alongside `Test quality`.

## [3.6.0] — 2026-05-18

**Path migration.** Moves blueprint workflow artifacts into
namespaced subdirectories: `specs/` → `blueprint/specs/` and
`plans/` → `blueprint/plans/`. Design docs remain under
`docs/designs/` (humans look in `docs/` for RFCs/ADRs; specs and
plans are tooling artifacts that earn the tool-named root).

### Why

`specs/` and `plans/` at the repo root collide with other tools'
conventions and read as "what is this?" to a new engineer. Putting
them under `blueprint/` makes ownership obvious and groups the
tooling artifacts that share IDs and feed `/run`. Designs stay in
`docs/designs/` because they're human-facing arguments that should
be discoverable to anyone who looks in `docs/` for design
proposals — not just blueprint users.

### Changed

- **`/spec` output:** `blueprint/specs/{yymm.xxxx}_{feature}.md`
- **`/plan` output:** `blueprint/plans/{yymm.xxxx}_{feature}_graph.md`
- **All evaluator agents** (`spec-evaluator`, `plan-evaluator`,
  `run-evaluator`, `test-batch-evaluator`) look in the new paths
  with a fallback to the old paths for pre-migration repos.
- **`/review`** auto-detection table updated; adds a `design` row.
- **`/design`** spec back-link path updated from `../../specs/` to
  `../../blueprint/specs/`.

### Migration

New **`/migrate-paths` command** (and underlying
`scripts/migrate_paths.sh`) move existing `specs/` and `plans/`
directories into `blueprint/specs/` and `blueprint/plans/` with
`git mv` (history-preserving). Dry-run by default; pass `--apply`
to actually move. Updates cross-references in moved files so design
back-links keep resolving.

### Backwards compatibility

Skills and evaluators fall back to root-level `specs/`/`plans/`
when the new paths don't exist, so v3.5 specs/plans continue to
work without migration. Run `/migrate-paths` when you're ready to
move; nothing is forced.

## [3.5.0] — 2026-05-18

Adds a **`/design` skill** for decision-making docs (RFCs, ADRs,
design docs, PR/FAQs) — an optional upstream stage before `/spec`. The
pipeline becomes `[/design] → /spec → /plan → /run → /refactor → /commit`.

### Why

`/spec`'s description previously claimed "design doc, RFC, ADR" as
triggers, but `/spec`'s job is to define a *testable behavioral
contract*, not to argue for one approach over alternatives. Folding
both into one skill muddied the pipeline: a decision argument and an
acceptance-scenario contract are different artifacts with different
review criteria. `/plan` expects scenarios, not alternatives.

Splitting cleanly lets each skill stay sharp: `/design` handles the
*why this approach*, `/spec` handles the *what done looks like*. When
no decision is in question, `/design` is skipped; when a decision is
in question, `/design` runs first and `/spec` translates the chosen
approach into scenarios.

### Added

- **`/design` skill** at `skills/design/SKILL.md`. Two modes: write
  with named `[ASSUMPTION: …]` markers (default) or critique mode
  when the user pastes a draft. Switches to interview-mode only for
  solution-disguised-as-problem prompts or already-decided prompts.
- **`design-evaluator` subagent** (`agents/design-evaluator.md`)
  mirrors the `spec-evaluator` pattern. Fresh-context fix-loop against
  a 6-phase methodology: decision clarity, alternative quality,
  trade-off honesty, load-bearing assumption, success criteria, and
  ambiguity/scope. Verdict: "Ready for /spec" / "Yes, after resolving"
  / "No — fundamental rework needed."
- **Reference files:** `references/review-design.md`,
  `references/design-templates.md` (Mini RFC, RFC, ADR, Feature Doc,
  SDD, PR/FAQ), `references/design-failure-modes.md` (10 common
  failure modes with before/after fixes), and
  `references/design-company-practices.md` (Google, Uber, Amazon,
  Stripe approaches).
- **`docs/designs/` output path** for design docs. IDs are shared
  across `docs/designs/`, `specs/`, and `plans/` (arXiv-style
  `yymm.xxxx`), so a feature's artifacts can be matched by ID.

### Changed

- **`/spec` description narrowed** to focus on testable behavioral
  contracts. Removed "design doc / RFC / ADR / architecture document /
  technical proposal" triggers — those now route to `/design`.
- **`/spec` ID assignment** now scans `docs/designs/` in addition to
  `specs/` and `plans/`. When an upstream design doc exists with the
  same ID, `/spec` reuses the ID and adds a back-link to the design.
- **`/tdd` orchestrator** adds Step 0 (`/design`, optional). The
  workflow map, size-detection heuristics, and step-to-skill mapping
  all updated. New heuristic: if the user can't answer "why this
  approach over the alternatives" with a one-sentence trade-off,
  `/design` is worth running.
- **Marketplace + plugin description** updated to mention design docs.

### Not changed

- `/plan`, `/run`, `/refactor`, `/commit` — unchanged. `/spec` still
  produces the same acceptance-scenario format `/plan` expects.
- Existing specs/plans in `specs/` and `plans/` continue to work; the
  new `docs/designs/` directory is additive.

## [3.4.0] — 2026-05-17

A redesign of the planning/execution unit: **sliced batching replaces the
RED/GREEN/REFACTOR triplet model**. Each slice is a small batched cycle
(1–6 acceptance scenarios) with a failing-test commit checkpoint between
test writing and implementation. The sub-agent harness from 3.3.x stays
intact and gains a new evaluator for the batched-test risk surface.

### Why

The per-test ceremony of strict RED → GREEN → REFACTOR carried two costs
without proportional benefit on modern reasoning models: ~3 suite runs
per triplet (multiplicative with feature size) and N plan-file edits
per N triplets. But fully dropping the discipline and letting the agent
"write all tests, then all code, then declare victory" reintroduces real
failure modes documented in 2024–2026 research:

- **Fail-to-pass discipline collapses without a failing-test gate.** IBM's
  TDD-Bench Verified (2024) shows frontier models produce *properly
  failing-then-passing* tests only ~24% of the time when there is no
  enforced fail step. The other 76% are syntactically fine yet vacuous.
- **Coverage is a liar without mutation testing.** Meta's FSE '25
  production data shows test suites hitting 100% line coverage with 4%
  mutation score. The fix Meta deployed was an iterative loop, not
  single-shot batch generation.
- **Context rot starts well before the window fills.** Chroma's 2025
  study across 18 frontier models showed >30% accuracy drops with
  "lost in the middle" effects from ~50K tokens. "All tests + all code
  + all fixes in one context" is the regime that rots fastest.
- **Anthropic's own Claude Code guidance** still says commit the failing
  tests first — otherwise Claude will quietly rewrite tests to fit a
  broken implementation.

v3.4 takes the middle path: **per-slice batching with a failing-test
commit checkpoint**. The slice is small enough that a single writing
pass can stay coherent, and the git checkpoint structurally prevents
silent test rewriting during the implementation pass.

### Added

- **`agents/test-batch-evaluator.md`** — Fresh-context, Haiku-backed
  evaluator dispatched after `/run` writes the batch of tests for a
  slice, before the failing-test commit. Checks slice scenario coverage,
  intra-batch contradictions, hallucinated APIs, and AP-1 / AP-4 quick
  scans. Report-only (no auto-edit) so the batch stays stable across
  the check.
- **`references/review-test-batch.md`** — Methodology that the new
  evaluator reads.
- **Failing-test commit checkpoint** inside `/run` Step 2 (sub-step 5).
  Format: `test: add failing tests for {slice description} ({S-IDs})`.
- **CHANGELOG.md** (this file).
- **"What's new in v3.4"** section in `commands/tdd.md`.

### Changed

- **Plan graph format (BREAKING).** `/plan` Phase 3 now emits *slices*
  with `Depends:` / `Scenarios:` / `Tests:` / `Implementation:` /
  `Done when:` / `Scope:` payload. Slice IDs are `A1`, `A2`, `B1`, …
  (no more A1=RED, A2=GREEN, A3=REFACTOR offsets). Soft cap of 6
  scenarios per slice; hard cap of 8.
- **`/run` Step 2** rebuilt as an 8-substep **Slice Loop**: read codebase
  → write batched tests as active → dispatch `test-batch-evaluator`
  → verify all-fail → commit failing batch → implement → bounded fix
  loop (≤5 attempts, production code only, never edit tests) → mark
  slice complete. ~3 suite runs per slice instead of ~3 per triplet.
- **`agents/plan-evaluator.md`** — Phase 2 renamed *Slice Completeness*;
  Phase 3 *Scenario Coverage* downgraded to a binary upstream check
  (no full matrix); Phase 5 renamed *Test Description Quality*.
- **`agents/run-evaluator.md`** — Step 3 explicitly marked as the
  authoritative scenario coverage matrix for the whole run (deduping
  the duplicate check that existed in 3.3.x).
- **`references/review-plan.md`** — Methodology rewritten for slice
  schema; matches `plan-evaluator`'s new phases.
- **`references/review-impl.md`** Phase 2 — Rewritten in slice
  terminology; added a "missing failing-test commits" diagnostic.
- **`commands/tdd.md`** — Workflow diagram and step descriptions
  updated for the slice flow.
- **`commands/proto.md`** — Aligned with `/run`: active tests only,
  no `@pytest.mark.skip` markers, batch write + bounded fix loop.
- **`skills/spec/SKILL.md`** Next-Step text — "TDD triplets" →
  "behavioral slices".
- **`skills/review/SKILL.md`** — "RED node quality checks" → "test
  description quality checks".
- **`.claude-plugin/plugin.json`** — Version 3.3.1 → 3.4.0; description
  reflects sliced behavioral milestones and the failing-test commit
  checkpoint.

### Removed

- **REFACTOR nodes in the plan graph.** The standalone `/refactor`
  skill remains the only place refactoring happens, run once at the
  end of a feature. Per-slice "pressure-relief" refactor nodes were
  dropped — they added bookkeeping without clear ROI, and the
  failing-test commit checkpoint provides a cleaner safety net for the
  structure-vs-behavior discipline.
- **Skip/unskip machinery.** Tests are written as active in both
  `/run` and `/proto`. The `@pytest.mark.skip` convention from 3.3.x
  is gone.
- **`references/tdd-workflow.md`.** Content was duplicating
  `commands/tdd.md`; the unique parts (Who-decides framing, human
  decision-points list) are absorbed into the orchestrator doc.

### Breaking changes

- **Plan graph schema.** Plans written by `/plan` in 3.3.x cannot be
  executed by `/run` in 3.4 — the parser contract changed from
  RED/GREEN/REFACTOR triplets to slices. Re-run `/plan` to regenerate
  any in-flight plan files.
- **`/proto` skip-marker convention.** Existing prototype tests
  decorated with `@pytest.mark.skip` will not be automatically picked
  up by the new `/proto`. Strip the markers manually if you want the
  new flow.

### Migration from 3.3.x

For users with in-flight work:

- **In-flight specs and code** — Unaffected. Specs follow the same
  format, and already-written tests/implementation are not touched by
  the redesign.
- **In-flight plan files** — Regenerate with `/plan {spec_path}`. The
  spec → slice transformation is automatic.
- **Custom callers of `plan-evaluator` Phase 3** — Phase 3 no longer
  emits a coverage matrix; use `run-evaluator` Step 3 for the
  authoritative matrix after `/run` completes.

### Commits

- `a470108` `feat(blueprint): Add test-batch-evaluator subagent`
- `13be869` `feat(blueprint): Convert /plan and /run from triplets to slices`
- `895e0dd` `docs(blueprint): Align peripheral docs with v3.4 slice flow`
- `d813ce4` `chore(blueprint): Bump to 3.4.0`

### Open follow-ups (not in 3.4)

- **Mutation-test gate** as an opt-in for `/refactor` (Meta-style
  iterative loop) — deferred; independent of the triplet redesign.
- **Adversarial / pre-mortem evaluator pass** as an opt-in for `/plan`
  — deferred. The current `plan-evaluator` already mixes structural,
  cross-artifact, and feasibility lenses in a single pass and was
  catching real issues in production specs; the adversarial lens is
  worth adding only after observing failures the current pass misses.
- **Empirical comparison** of v3.4 vs 3.3.1 on the same feature with
  the same spec — recommended before merge for confidence beyond the
  literature evidence cited under "Why". **Done (2026-05-18):** ran
  8 tasks side-by-side across the two versions — LCD, Poker Hands,
  Bowling, Tennis, Roman Numerals, Markdown→HTML, Bank-Account bug fix,
  vague-spec Undo. Findings: v3.4 reliably wins on process discipline
  (per-slice commit trail) and plan compactness (1.6×–3.2× shorter
  plans, comparable scenario coverage). Correctness essentially tied
  (1 task each direction, both at spec-stage edges the kata didn't
  pin). v3.4's per-slice impl-commit pattern degrades on structurally
  complex features (markdown task: tests committed per slice, impl
  batched at end). The methodology document this entry pointed at was
  removed in [Unreleased]; it survives in `git log`. Per-task evidence
  was archived locally outside the repo.

## Earlier versions

Earlier versions are documented only in `git log` — this changelog
starts at the v3.4 redesign.

- `3.3.1` and earlier — see `git log --oneline plugins/blueprint/`.
