# Architecture Decision Records (ADRs)

One short file per architecture or tooling decision: **why** it was needed, **what** was decided, and **what follows** from it. ADRs keep decisions from being silently reversed later and give context to anyone (human or Claude) reading the code.

The current state of the stack lives in [`../tech-stack.md`](../tech-stack.md) and [`../overview.md`](../overview.md). ADRs are the history behind it.

## When to write one

Write an ADR when a decision …

- is hard or expensive to reverse (framework, database, platform, data model), or
- rules out an obvious alternative (e.g. "PWA instead of React Native"), or
- affects more than one app or package.

Small, easily reversible choices don't need one.

## How

1. Copy [`template.md`](./template.md) to `NNNN-short-title.md` (next free number, kebab-case).
2. Fill in **🧭 Context**, **✅ Decision** and **🔀 Consequences**. Everything else is optional.
3. Add a row to the index below.
4. Never rewrite an accepted ADR. If a decision changes, write a new ADR and set the old one to 🔁 Superseded.

**Status icons:** 🟡 Proposed · ✅ Accepted · ⛔ Rejected · 🗄️ Deprecated · 🔁 Superseded

## Index

### 🏗️ Architecture

| # | Decision | Status | Date |
|---|---|---|---|
| [0001](./0001-typescript-across-the-stack.md) | TypeScript across the whole stack | ✅ Accepted | 2026-12-17 |
| [0002](./0002-nx-monorepo-with-pnpm.md) | Nx monorepo with pnpm | ✅ Accepted | 2026-12-17 |
| [0003](./0003-postgresql.md) | PostgreSQL as database | ✅ Accepted | 2026-12-17 |
| [0004](./0004-self-hosted-per-user.md) | Self-hosted per user via Docker | ✅ Accepted | 2026-12-17 |
| [0005](./0005-api-single-source-of-truth.md) | API as single source of truth, no client-side persistence | ✅ Accepted | 2026-12-17 |
| [0006](./0006-ui-agnostic-api-shared-dtos.md) | UI-agnostic API resources and shared DTOs | ✅ Accepted | 2026-12-17 |
| [0007](./0007-no-game-memory-reading.md) | No game-memory reading; static data sources only | ✅ Accepted | 2026-12-17 |

### 🖥️ Clients

| # | Decision | Status | Date |
|---|---|---|---|
| [0008](./0008-tauri-desktop-overlay-window.md) | Tauri 2 for desktop; overlay as second window | ✅ Accepted | 2026-12-17 |
| [0009](./0009-mobile-as-pwa.md) | Mobile as PWA instead of React Native | ✅ Accepted | 2026-12-17 |
| [0010](./0010-client-state-management.md) | Client state: TanStack Query + Zustand, window sync via Tauri events | ✅ Accepted | 2026-12-17 |

### 🎨 Design

| # | Decision | Status | Date |
|---|---|---|---|
| [0011](./0011-styling-css-modules-scss.md) | Styling: CSS Modules + SCSS + CSS variables + Radix Primitives | ✅ Accepted | 2026-12-17 |
| [0012](./0012-reusable-design-library.md) | `packages/ui` as reusable design library; Storybook as design source of truth | ✅ Accepted | 2026-12-17 |

### 🧪 Quality

| # | Decision | Status | Date |
|---|---|---|---|
| [0013](./0013-vitest-single-test-runner.md) | Vitest as the single test runner | ✅ Accepted | 2026-12-17 |

### 🗂️ Process

| # | Decision | Status | Date |
|---|---|---|---|
| [0014](./0014-kanban-triggers-not-schedules.md) | Kanban without sprints; triggers instead of schedules | ✅ Accepted | 2026-12-17 |
| [0015](./0015-english-for-code-docs-data.md) | English for code, documentation and game data | ✅ Accepted | 2026-12-17 |
| [0016](./0016-i18n-ready-english-first.md) | Multi-language ready from day one, English first | ✅ Accepted | 2026-12-17 |
