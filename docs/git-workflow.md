# Git Workflow

Solo project, but run like a team — practicing the workflow is part of the goal.

## Branching — trunk-based with short-lived feature branches

- `main` is always releasable and is **protected**: changes land via Pull Request, never a
  direct push.
- Create a short-lived branch per unit of work, branched from an up-to-date `main`:
  - `feat/...` — a new feature (e.g. `feat/add-transaction`)
  - `fix/...` — a bug fix (e.g. `fix/budget-rounding`)
  - `chore/...` — tooling, deps, config (e.g. `chore/phase-0-setup`)
  - `docs/...` — docs-only changes
- Keep branches small and merge quickly to avoid drift. Delete the branch after merge.

## Commits — Conventional Commits

Format: `<type>(optional scope): <description>`

Common types: `feat`, `fix`, `chore`, `docs`, `test`, `refactor`, `ci`, `build`.

Examples:

```
feat(transactions): add createTransaction service with authz check
fix(money): store amounts as integer cents to avoid float drift
chore(toolchain): pin Node 24 + pnpm via Volta
docs(adr): record toolchain decision (0001)
```

Keep commits focused and the message explaining the *why*, not just the *what*.

## Pull Requests

- Open a PR for every branch, even solo.
- Title follows Conventional Commits; body explains the change and links any issue
  (`Closes #12`).
- Before requesting merge: `pnpm lint && pnpm typecheck && pnpm build` pass (and, from
  Phase 4+, tests). From Phase 5, CI enforces this as a required status check.
- Run `/code-review` before merging; review every diff — if you can't explain a line,
  don't merge it.

## Three-layer note system (where things live)

1. **Obsidian** (private) — learning notes, TILs, dev log, working drafts of ADRs.
2. **Repo `docs/`** (this folder, versioned) — the project-of-record: ADRs, architecture,
   how-to-run. Rule: explains the *project* → repo; about *you learning* → Obsidian.
3. **GitHub Issues + Projects** — the task board; link Issues to PRs.
