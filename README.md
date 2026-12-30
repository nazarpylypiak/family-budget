# family-budget

Fullstack **family budget** app — multiple household members share a budget: add
income/expenses, categorize transactions, set monthly budgets per category, and view
reports. Built as a production-grade portfolio project (architecture, testing, CI/CD,
observability), TypeScript end-to-end so a mobile client can be added later.

## Status

**Phase 0 — Foundations & environment.** No feature code yet; see the roadmap for phases.

## Tech stack (target)

- **Web:** Next.js (App Router) + React + TypeScript + Tailwind CSS
- **API:** Next.js Route Handlers / server actions (extract to a standalone service later)
- **Validation:** Zod
- **Database:** PostgreSQL + Prisma
- **Auth:** Auth.js (NextAuth) or Clerk
- **Testing:** Vitest (unit), Testcontainers/Docker Postgres (integration), Playwright (e2e)
- **Deploy:** Vercel + managed Postgres; Docker for local parity
- **Mobile (later):** React Native + Expo, sharing types/Zod/API client

## Toolchain

Pinned for reproducibility (see [ADR 0001](./docs/adr/0001-toolchain.md)):

- **Node 24 LTS** and **pnpm 10**, both pinned in `package.json` and managed by
  [Volta](https://volta.sh).
- A `.nvmrc` (Node `24`) is included as a courtesy for nvm users.

### Prerequisites

- [Volta](https://volta.sh) (`brew install volta && volta setup`) — auto-selects the
  correct Node/pnpm versions when you `cd` into the repo.
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) — for local Postgres
  parity (used from Phase 4).

### How to run

```bash
# Volta auto-selects Node 24 + pnpm 10 from package.json on cd into the repo.
node --version   # v24.x
pnpm --version   # 10.x
```

> Application scaffolding (`pnpm create next-app`) and real dev/build/test commands arrive
> in **Phase 1**. This section will be updated to a single `docker compose up` + one
> command.

## Project docs

- [Architecture Decision Records](./docs/adr/) — significant decisions, recorded.
- [Git workflow](./docs/git-workflow.md) — trunk-based branches + Conventional Commits.

## License

MIT — see [LICENSE](./LICENSE).
