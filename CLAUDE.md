# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

**Family Budget** — a fullstack app where household members share a budget: income/expenses,
categorized transactions, per-category monthly budgets, and reports. It is a deliberately
production-grade **learning/portfolio project**: the goal is to build it the way a senior
engineer would (architecture, tooling, tests, CI/CD, observability), not just "make it work."

TypeScript end-to-end so a mobile (Expo) client can be added later with maximum code reuse.

## Current phase

**Phase 0 — Foundations & environment.** No application/feature code exists yet. The app is
scaffolded in **Phase 1** (`pnpm create next-app`). Until then, this repo contains only
toolchain pinning, docs, and config.

## Toolchain (pinned — do not change casually)

- **Node 24 LTS** and **pnpm 10**, pinned in `package.json` (`volta.node` + `packageManager`)
  and managed by **Volta** (auto-selected on `cd` into the repo).
- Always use **pnpm**, never npm or yarn, for installs and scripts.
- Rationale recorded in [`docs/adr/0001-toolchain.md`](./docs/adr/0001-toolchain.md).

## Conventions

- **Git:** trunk-based with short-lived `feat/…`, `fix/…`, `chore/…`, `docs/…` branches off
  `main`. `main` is protected — land changes via PR, never direct push.
- **Commits:** Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`, …).
  Full workflow in [`docs/git-workflow.md`](./docs/git-workflow.md).
- **Decisions:** significant choices get an ADR in `docs/adr/` (numbered, with context /
  decision / alternatives / consequences). Decisions are recorded, not just made.

## Planned architecture (from Phase 2 onward)

- Thin `app/` (Next routes) → business logic in `server/` or `lib/services/` → `lib/db`
  (Prisma singleton) → `lib/validation` (Zod schemas shared by API, forms, later mobile).
- **Money is stored as integer minor units (cents) or Decimal — never floats.**
- **Authorization is enforced on every query** — a user only ever sees/modifies data for
  families they belong to; never trust the client.

## The roadmap & decisions live partly in a private Obsidian vault

The full build roadmap (phases 0–8) and the working drafts of ADRs are in a **private
Obsidian vault**, intentionally kept out of this repo (personal learning notes stay private;
the repo `docs/` is the project-of-record):

```
~/Library/Mobile Documents/iCloud~md~obsidian/Documents/My brain/Family Budget/
  00 Roadmap.md
  03 Decisions (draft)/   ← ADR drafts, copied into docs/adr/ when finalized
```

When starting a new phase, read `00 Roadmap.md` for the checklist and "senior mindset" notes.
Finalized ADRs are copied into `docs/adr/` (dropping the Obsidian frontmatter).

## Working style for this project

The owner is the tech lead; Claude is the fast junior. Keep changes small and reviewable,
explain the *why*, run verification (lint/typecheck/build, and tests from Phase 4), and
prefer plan mode for non-trivial features. Every diff is reviewed — make lines explainable.
