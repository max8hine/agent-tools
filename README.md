# Agent Tools

A personal collection of **Agent Skills** and **MCP (Model Context Protocol) servers** for AI coding assistants.

## Repository Structure

```text
agent-tools/
├── README.md
└── skills/
    ├── github-cli/      # 2 official skills from cli/cli (gh, gh-skill)
    └── pstack/          # 59 skills from the pstack collection
└── mcp/                 # (Planned) MCP server configs, notes, and integrations
```

---

## Skills

### `github-cli` (`skills/github-cli/`)

Official skills from [`cli/cli`](https://github.com/cli/cli) (`v2.106.0`) installed with `gh skill`:

| Skill | Description |
| --- | --- |
| [`gh`](skills/github-cli/gh/SKILL.md) | Patterns for invoking the GitHub CLI (`gh`) from agents (structured output, pagination, repo targeting, search vs list, `gh api` fallback). |
| [`gh-skill`](skills/github-cli/gh-skill/SKILL.md) | Manage Agent Skills with `gh skill` (search, preview, install, update, and publish). |

### `pstack` (`skills/pstack/`)

A collection of 59 skills in the [Agent Skills](https://agentskills.io) (`SKILL.md`) format, organized below by role.

#### Workflow & Orchestration

| Skill | Description |
| --- | --- |
| [`architect`](skills/pstack/architect/SKILL.md) | Sketch types, signatures, and module structure before writing code, staying in the loop as implementation fills in. |
| [`arena`](skills/pstack/arena/SKILL.md) | Spawn N parallel candidates on the same task, pick a base, and graft the strongest parts of the others into it. |
| [`figure-it-out`](skills/pstack/figure-it-out/SKILL.md) | Design an auditable playbook for large migrations, multi-part changes, or unattended work. |
| [`poteto-help`](skills/pstack/poteto-help/SKILL.md) | Interactive guide for pstack setup, `/poteto-mode`, and choosing the right skill or principle. |
| [`poteto-mode`](skills/pstack/poteto-mode/SKILL.md) | Agent style for concise responses, deliberate subagents, unslopped prose, simple code, and verified work. |
| [`recall`](skills/pstack/recall/SKILL.md) | Reconstruct recent working context from chat history, live state, and shared records into a tight brief. |
| [`setup-pstack`](skills/pstack/setup-pstack/SKILL.md) | Configure per-role models and reasoning budgets for pstack. |
| [`show-me-your-work`](skills/pstack/show-me-your-work/SKILL.md) | Maintain a reviewable TSV decision trail (what, why, evidence, result) for long-running or unattended work. |
| [`swarm`](skills/pstack/swarm/SKILL.md) | Fan out N parallel workers, drain them, and return a single consolidated report. |

#### Code Understanding & Communication

| Skill | Description |
| --- | --- |
| [`bro`](skills/pstack/bro/SKILL.md) | Restate the last message in plain human language with no jargon. |
| [`how`](skills/pstack/how/SKILL.md) | Explain subsystem architecture, runtime flow, and code placement/ownership questions. |
| [`in-your-own-words`](skills/pstack/in-your-own-words/SKILL.md) | Restate the user's goals and problem statement in your own words. |
| [`ketchup`](skills/pstack/ketchup/SKILL.md) | Catch up on what changed since the user's last message, listing items waiting on user decisions. |
| [`ketchup-video`](skills/pstack/ketchup-video/SKILL.md) | Catch up like `/ketchup`, rendered as a short subtitled slide video plus waiting items. |
| [`reframe`](skills/pstack/reframe/SKILL.md) | Introduce expert terminology from neighboring fields and rewrite the problem description with it. |
| [`sharpen`](skills/pstack/sharpen/SKILL.md) | Make a task deeper rather than bigger, then rewrite the prompt. |
| [`teach`](skills/pstack/teach/SKILL.md) | Combine `how` and `why` to explain a change or subsystem plainly. |
| [`why`](skills/pstack/why/SKILL.md) | Return a cited read on design rationale, tradeoffs, regressions, and data-backed thresholds. |

#### Verification, Review & Testing

| Skill | Description |
| --- | --- |
| [`benchmark-checklist`](skills/pstack/benchmark-checklist/SKILL.md) | Vet a performance measurement (limiters, tuning, repeatability, relevance) before reporting or acting on it. |
| [`blast-radius`](skills/pstack/blast-radius/SKILL.md) | Identify what a change could break outside the diff and prove safety by running real code. |
| [`correct`](skills/pstack/correct/SKILL.md) | Turn recurring agent mistakes into structural checks (architecture, types, lints, tests, then docs). |
| [`create-formal-verification-skill`](skills/pstack/create-formal-verification-skill/SKILL.md) | Generate a project-local formal verification skill for high-cost bugs (races, invariants, state machines). |
| [`create-verification-skill`](skills/pstack/create-verification-skill/SKILL.md) | Generate a project-local verification skill that drives the app end-to-end like a user. |
| [`interrogate`](skills/pstack/interrogate/SKILL.md) | Adversarial multi-model review where only findings proven by a run survive. |
| [`maintain-formal-verification-skill`](skills/pstack/maintain-formal-verification-skill/SKILL.md) | Sync a project's formal verification model and harness with recent code changes. |
| [`maintain-verification-skill`](skills/pstack/maintain-verification-skill/SKILL.md) | Audit and update a project's verification skill and feature map against the live app. |
| [`no-comments`](skills/pstack/no-comments/SKILL.md) | Audit and clean up unnecessary comments, and encode claimed constraints in checks. |
| [`statechart`](skills/pstack/statechart/SKILL.md) | Model-check a TLA+ state machine and render counterexamples as Mermaid statecharts. |
| [`tdd`](skills/pstack/tdd/SKILL.md) | Write a failing regression test first when requested or when a cheap local test target exists. |

#### Writing, Customization & Stack

| Skill | Description |
| --- | --- |
| [`automate-me`](skills/pstack/automate-me/SKILL.md) | Draft or revise a personal `-mode` skill capturing your working preferences. |
| [`make-bot-ui`](skills/pstack/make-bot-ui/SKILL.md) | Build a custom UI that triggers a bot over a webhook without exposing the sender key. |
| [`reflect`](skills/pstack/reflect/SKILL.md) | Mine the active transcript for durable learnings and turn them into edits on existing skills. |
| [`technical-writing`](skills/pstack/technical-writing/SKILL.md) | Layered writing standard combining Diátaxis, Google developer style, STE rules, and Global English. |
| [`typescript-best-practices`](skills/pstack/typescript-best-practices/SKILL.md) | TypeScript best practices for reading and editing `.ts` and `.tsx` files. |
| [`unslop`](skills/pstack/unslop/SKILL.md) | Strip AI writing tells from prose. |

#### Engineering Principles (`principle-*`)

24 focused principle skills applied situationally during design, coding, debugging, and review:

- [`principle-attack-the-premise`](skills/pstack/principle-attack-the-premise/SKILL.md) — Test the shared premise directly after two failed fixes.
- [`principle-boundary-discipline`](skills/pstack/principle-boundary-discipline/SKILL.md) — Validate at system boundaries; keep internal logic pure.
- [`principle-build-the-lever`](skills/pstack/principle-build-the-lever/SKILL.md) — Build reusable scripts, codemods, or generators instead of doing non-trivial work by hand.
- [`principle-encode-lessons-in-structure`](skills/pstack/principle-encode-lessons-in-structure/SKILL.md) — Encode repeated instructions as lints, flags, or runtime checks.
- [`principle-exhaust-the-design-space`](skills/pstack/principle-exhaust-the-design-space/SKILL.md) — Compare 2–3 competing prototypes for novel UI or architectural decisions.
- [`principle-experience-first`](skills/pstack/principle-experience-first/SKILL.md) — Favor user delight and polished essentials over rough feature count.
- [`principle-explain-the-number`](skills/pstack/principle-explain-the-number/SKILL.md) — Identify what limits a measured metric before trusting or reporting it.
- [`principle-fix-root-causes`](skills/pstack/principle-fix-root-causes/SKILL.md) — Trace symptoms back to the first failure point rather than guarding invalid states.
- [`principle-foundational-thinking`](skills/pstack/principle-foundational-thinking/SKILL.md) — Nail core types and data structures before writing logic.
- [`principle-guard-the-context-window`](skills/pstack/principle-guard-the-context-window/SKILL.md) — Offload bulk reads and fan-out work to subagents; keep summaries in the main thread.
- [`principle-laziness-protocol`](skills/pstack/principle-laziness-protocol/SKILL.md) — Bias toward deletion and the smallest change that solves the problem.
- [`principle-make-operations-idempotent`](skills/pstack/principle-make-operations-idempotent/SKILL.md) — Ensure lifecycle steps and loops converge to the same state across retries.
- [`principle-migrate-callers-then-delete-legacy-apis`](skills/pstack/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) — Migrate all callers and remove the legacy API in the same wave.
- [`principle-minimize-reader-load`](skills/pstack/principle-minimize-reader-load/SKILL.md) — Collapse single-caller wrappers and shrink mutable scope.
- [`principle-model-the-domain`](skills/pstack/principle-model-the-domain/SKILL.md) — Model stateful domains explicitly instead of scattering branch assumptions.
- [`principle-never-block-on-the-human`](skills/pstack/principle-never-block-on-the-human/SKILL.md) — Proceed without asking on reversible work.
- [`principle-outcome-oriented-execution`](skills/pstack/principle-outcome-oriented-execution/SKILL.md) — Converge directly on the target architecture during planned rewrites.
- [`principle-prove-it-works`](skills/pstack/principle-prove-it-works/SKILL.md) — Verify against the real artifact before declaring done.
- [`principle-redesign-from-first-principles`](skills/pstack/principle-redesign-from-first-principles/SKILL.md) — Re-evaluate the design from first principles when integrating new requirements.
- [`principle-separate-before-serializing-shared-state`](skills/pstack/principle-separate-before-serializing-shared-state/SKILL.md) — Eliminate shared mutable state between concurrent actors before serializing.
- [`principle-sequence-verifiable-units`](skills/pstack/principle-sequence-verifiable-units/SKILL.md) — Break multi-step work into small, independently verifiable units.
- [`principle-subtract-before-you-add`](skills/pstack/principle-subtract-before-you-add/SKILL.md) — Remove dead code and redundant checks before building on top.
- [`principle-test-behavior-not-implementation`](skills/pstack/principle-test-behavior-not-implementation/SKILL.md) — Assert observable behavior rather than internal implementation details.
- [`principle-type-system-discipline`](skills/pstack/principle-type-system-discipline/SKILL.md) — Make illegal states unrepresentable and parse external data at boundaries.

---

## MCP Servers

> No MCP server configurations are checked in yet. Add server configs, setup notes, and links here as you collect them.

<!-- Example entry:
| Server | Purpose | Config / Source |
| --- | --- | --- |
| `example-mcp` | Short description | `mcp/example-mcp/` |
-->
