# CLAUDE.md

> Onboarding for Claude when working in this repository. Keep it short — link to the docs instead of copying them.

## 🎯 Project in 3 lines

XIVForge is a companion app for Final Fantasy XIV that takes planning overhead off the player: crafting trees, comparisons, where to find things, one overview of everything still open. Desktop (Tauri) first, then an in-game overlay (second Tauri window) and mobile (PWA). Self-hosted per user, never reads game memory.

| Need to know … | Read |
|---|---|
| Vision, architecture, ToS principle | [`docs/overview.md`](docs/overview.md) |
| What exists and what's planned | [`docs/features.md`](docs/features.md) · [`docs/roadmap.md`](docs/roadmap.md) · [`docs/mvp.md`](docs/mvp.md) |
| Tools and their rules | [`docs/tech-stack.md`](docs/tech-stack.md) |
| Why things are the way they are | [`docs/adr/`](docs/adr/README.md) |
| How work is tracked | [`docs/workflow.md`](docs/workflow.md) |
| When a ticket is done | [`docs/definition-of-done.md`](docs/definition-of-done.md) |
| What a term means | [`docs/glossary.md`](docs/glossary.md) |
| Ideas and open questions without a ticket | [`docs/open-points.md`](docs/open-points.md) |

## 🚫 Hard rules — never break

1. **No game-memory or network reading, ever.** Only static data sources (XIVAPI) and public data (Lodestone). New data source → ToS check first. ([ADR-0007](docs/adr/0007-no-game-memory-reading.md))
2. **The API is the single source of truth.** Clients persist nothing to disk — no SQLite, no `localStorage`, no Zustand `persist`. Settings live in the API. ([ADR-0005](docs/adr/0005-api-single-source-of-truth.md))
3. **Clients never call XIVAPI or other upstream services directly.** Only the API does.
4. **`packages/ui` is project-agnostic.** No XIVForge domain names or logic, no API calls, no i18n dependency; text comes in via props. ([ADR-0012](docs/adr/0012-reusable-design-library.md))
5. **No hard-coded user-facing text.** UI strings go through `t('key')`; numbers and dates through `Intl`. ([ADR-0016](docs/adr/0016-i18n-ready-english-first.md))
6. **English** for code, comments, docs and game data.
7. **Contract ≠ persistence model.** Prisma models and XIVAPI shapes never appear in DTOs; mappers inside the API convert XIVAPI → domain → contract.
8. **No new dependency** without checking [`docs/tech-stack.md`](docs/tech-stack.md) and the ADRs. If it's not there, ask first.

## 📁 Repo structure

```
apps/                thin shells: bootstrapping, routing, wiring
  api/               NestJS + Prisma (PostgreSQL), XIVAPI adapter, mappers
  desktop/           Tauri 2 + React (main window + overlay window)
  web/               PWA for mobile (later)
packages/
  shared/            scope: small libraries used by more than one app
    domain/          pure domain model & logic, no I/O
    contracts/       API contract: DTO schemas (Zod), error format
    i18n/            translation files (locales/<lang>/<namespace>.json)
  ui/                reusable design library: tokens, themes, comfort settings, components
docs/                project documentation (English)
```

- Nx TypeScript workspace with pnpm workspaces (`packages/`, not `libs/`).
- **"Shared" is a scope**, not one package: several small, focused libraries.
- The exact split (e.g. a scope for client feature code, dependency rules between scopes) is **still being worked out** — ask before introducing new scopes.
- *The workspace doesn't exist yet — it is created in the Project Setup package.*

## ⌨️ Commands

*To be filled in once the Nx workspace exists (Project Setup).* Expected: install, dev (API + desktop), test, lint, format, Storybook.

## 🧑‍💻 Code conventions

- **TypeScript strict.** No `any` without a comment explaining why.
- **Schemas first:** DTOs are Zod schemas in `shared/contracts`; types are inferred from them. In the API they are planned to become Nest DTO classes via `nestjs-zod` (`createZodDto`) for validation and Swagger — *tentative, verified when implementing the API skeleton*. External data (XIVAPI) is always validated.
- **Domain logic is pure:** code in `shared/domain` has no I/O and no framework imports (no Prisma, Nest, React, HTTP).
- **Names come from the [glossary](docs/glossary.md)** (e.g. `CraftingTree`, `OpenItem`, `MaterialTotals`).
- **State:** server state with TanStack Query; UI state with Zustand; API data is never copied into Zustand.
- **Styling:** CSS Modules in SCSS (`*.module.scss`), only semantic tokens via CSS variables, nesting max. 2 levels, never color alone.
- **Tests:** Vitest everywhere; React Testing Library for components; Supertest for API; MSW to mock XIVAPI. New domain logic and every bug fix come with tests.
- **Components in `packages/ui`:** story + test + keyboard support + comfort settings respected.
- **Errors:** the API returns the shared error format with error codes; the UI translates codes.
- **Code docs:** exported functions, components, hooks and services get TSDoc (what and why, params, return, example if not obvious); inline comments explain *why*, not *what*.

## 🎫 Working with tickets

- **Before starting:** read the ticket (Goal, Definition of Done, Context, Open questions) and the [general DoD](docs/definition-of-done.md).
- **Branch:** `<issue-nr>/<short-name>`, e.g. `52/crafting-tree-resolver`.
- **Commits:** Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:` …).
- **Pull request:** reference the ticket with `Closes #<number>`.
- **Docs:** follow the 📝 rows of the [DoD](docs/definition-of-done.md): research → ticket + `docs/research/`; user-facing feature → `docs/user-guide/`; affected docs updated; new terms → glossary.
- **New architecture or tooling decision:** write an ADR from [`docs/adr/template.md`](docs/adr/template.md).
- **New tickets:** follow the issue templates — only 🎯 Goal and ✅ Definition of Done are required; sub-issues max. 🐶 M; unknowns become a 🟣 Spike.

## 💬 Working with the maintainer

- **Every reply starts with the goal list and a progress indicator:** ✅ done · 🔄 in progress · ⏸️ paused · ⬜ open.
- **Short chunks, consistent structure:** tables, lists, icons. Never use color as the only signal.
- **Flexible structure:** offer a frame and options, not rigid procedures.
- **Works in bursts; energy varies.** Offer ⚡ low-energy options. No deadlines, no time pressure, no "you should have".
- **"Ich starte" / "I'm starting"** → check ⏸️ Parked, then suggest tickets from 🎯 Ready matching the energy level.
- **"Ich höre auf" / "I'm stopping"** → finish or park the ticket and write the park note (📍 where I stopped · ➡️ next step · 🧠 what I had in mind).
- **Decisions stay with the maintainer.** Present options with a clear recommendation and the reason.

## ✋ Ask first

Never without asking: push, merge, delete files or branches, add dependencies, change CI or repository settings, close tickets.
