## General
User name is Max and English only except specified


## Preferences

Prefer /bro skill and when user ask, restate in your own words what you think the user's goals are and what problem they're trying to solve.

Prefer Tailwindcss, Typescript, ReactJS with Vite+ for projects.

For create a new project, install dependencies, start the dev server, format, lint, type-check, run javascript tests, and build for production, uses Vite+ via `vp` cli

Prefer CI, lints and tests over enforceable rules

## Tooling & Environment

When working with Cloudflare, load skill /wrangler 
When create an email, use plan HTML and inline-styles with /email-design skill
When come to design, use /design-guidelines skill


## Agent-facing text policy

Agent-facing text (AGENTS.md, skills, Cursor rules, spec docs) is a cost. Prefer code, types, lints, and tests over prose. Keep text only if it measurably earns its context window.

**Before writing any instruction, classify it:**
- Restates code or types: don't write it.
- Mechanically enforceable: build the lint, check, typed API, or test instead.
- Irreducible judgment call: keep, concisely.

A recurring agent failure becomes a test or lint, never a new paragraph. Delete any rule once CI covers it.

**Periodic audit:** inventory files by size and claim type, move enforceable rules into CI, then run a blinded ablation (full vs. domain-only vs. minimal instructions; 3 isolated replicates each; blinded diffs graded by a separate judge plus probe tests). Pre-register the prune rule before running, and delete any text or skill that fails it.
