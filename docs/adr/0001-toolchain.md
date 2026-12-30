# ADR 0001 — Toolchain: Volta for version management, pnpm for packages

- **Status:** Accepted
- **Date:** 2026-12-30
- **Deciders:** Nazar (solo)
- **Supersedes / Superseded by:** —

## Context

Phase 0 of the Family Budget roadmap requires choosing how the Node version and the
package manager are pinned and installed, *before* any feature code. The goals:

- **Reproducibility** — the same toolchain on my machine, in CI, and (later) for any
  collaborator. "Works on my machine" must be structurally impossible.
- **Low-friction correctness** — I should not be able to accidentally use the wrong
  Node or package-manager version.
- **Future monorepo** — Phase 8 adds an Expo (React Native) client and extracts shared
  Zod schemas / types / API client into a shared package. The toolchain must support a
  workspace/monorepo well.

Candidates considered:

- **Node version:** nvm vs Volta.
- **Package manager:** npm vs pnpm.

## Decision

Use **Volta** to manage the Node version and use **pnpm** as the package manager.

- Volta pins Node in `package.json` (its `volta` field) and switches it **automatically**
  per project — no manual `nvm use` step to forget.
- pnpm's version is pinned via the standard `packageManager` field in `package.json`.
  (Volta 2.x pins only `node`/`yarn` in its own `volta` block and defers to
  `packageManager` for pnpm; this field is honored by both Volta and Corepack, so the
  reproducibility guarantee is the same.)
- The pinned versions for this project: **Node 24 LTS** (`24.24.0`) and
  **pnpm 10** (`10.34.10`).

## Alternatives considered

### Node version manager — nvm vs Volta

| | nvm | **Volta (chosen)** |
|---|---|---|
| Switching | Manual `nvm use` (or shell hook) | Automatic, reads `package.json` |
| Speed | Shell script; slows terminal startup | Rust; near-zero overhead |
| Pins package manager too? | No (Node only) | Yes (Node + yarn directly; pnpm via `packageManager`) |
| Pin file | `.nvmrc` | `volta` field in `package.json` |
| Cross-platform | macOS/Linux (Windows = separate tool) | One tool on all OSes |
| Ubiquity | De-facto standard | Newer, smaller community |

**Why not nvm:** it's more conventional, but switching is manual (easy to forget → version
drift) and it doesn't pin the package-manager version. Volta's automatic, whole-toolchain
pinning is the stronger guarantee for reproducibility.

### Package manager — npm vs pnpm

| | npm | **pnpm (chosen)** |
|---|---|---|
| Install | Ships with Node | Separate (via Volta/corepack) |
| Disk | Copies deps per project | Content-addressed store, hard-linked |
| Speed | Slower | Faster |
| Strictness | Flat `node_modules`, phantom deps allowed | Strict — only declared deps importable |
| Workspaces | Weaker | Best-in-class |

**Why not npm:** zero-install and maximally conventional, but slower, wastes disk, hides
phantom-dependency bugs, and has weaker monorepo support. pnpm's strictness catches real
bugs and its workspaces are exactly what Phase 8 needs — choosing it now avoids a later
migration (the roadmap already assumes `pnpm create next-app`).

## Consequences

**Positive**
- Node + pnpm versions are pinned and auto-selected; wrong-version mistakes are prevented.
- pnpm workspaces are ready for the Phase 8 web/mobile monorepo with no retooling.
- Faster installs, less disk use, phantom-dependency bugs surface early.
- Good interview talking point: "I pin the whole toolchain with Volta and use pnpm
  workspaces for a web + mobile monorepo."

**Negative / risks**
- Volta + pnpm is less conventional than nvm + npm; some tutorials/CI snippets assume npm
  and need minor translation.
- A small number of tools occasionally misbehave with pnpm's symlinked `node_modules`;
  mitigate with pnpm's `node-linker` setting if it ever bites.
- CI must install Volta (or use `corepack` to pin pnpm) so it matches local exactly.

**Follow-ups**
- [x] Commit the `volta` field (Node) and `packageManager` field (pnpm) in `package.json`.
- [x] Add a `.nvmrc` as a courtesy for anyone on nvm.
- [ ] Ensure the GitHub Actions workflow (Phase 5) installs the same Node/pnpm versions.
