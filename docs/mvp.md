# XIVForge — MVP Definition

The smallest end-to-end slice that (a) delivers real value against a confirmed pain point and (b) proves the whole architecture chain — Desktop ↔ API ↔ DB ↔ XIVAPI — before more time goes into it. See `features.md` for the full feature list this is cut from, and `overview.md` for the architecture it validates.

## Scope

**Platform:** Desktop only. The overlay (second Tauri window) and mobile (PWA) add build complexity without adding MVP-relevant value, and are lower priority anyway.

**Tracking:** parent issue "⚒️ MVP: Crafting-tree resolver" in milestone M001, with its sub-issues. Builds on "🧱 Project Setup" and "🎨 Design & Component Library".

**Feature:** Crafting & Gathering, and only its first slice — the **crafting-tree resolver**. Everything else in that area (armor/weapon & housing comparison, gathering routes & spawn timers, cross-character/job tracking) follows as later slices, in that order, once this one works end to end.

## In scope

- Item names in English (code and docs are English too).
- Pick a target item; recursively resolve the full bill of materials, including intermediate components that must be crafted first (flagged as their own step).
- Show the **crafting order** (intermediates first, then the item), **switchable between a list view and a tree view**. Details — what each view shows, the default view — are worked out together with the user flow (ticket "MVP: define user flow & scenarios").
- Report the total quantity needed per material — no inventory diff (see `overview.md`, Data sources / Architecture, for why that's deferred).
- Minimal API (NestJS + Prisma + PostgreSQL) serving recipe/item data fetched from XIVAPI.
- Minimal Nx workspace: just the desktop app, the API app and the shared packages this slice needs (`packages/shared`, `packages/ui`) — no `apps/web` and no overlay window yet.
- Minimal app shell: one screen to pick a target item and see the resolved material list. No global search, no character switcher, no notification area yet — those earn their place once a feature actually needs them.
- Baseline error handling: a generic fallback when the API is unreachable, so the app degrades instead of crashing. Not the full per-error-type UX.

## Explicitly out of scope for MVP

- **Auth** — Desktop-only, purely `localhost`, no remote/mobile access yet. There's no threat model that justifies it until mobile access is actually in the picture (🧱 Mobile Foundation).
- **Overlay, mobile** — platforms 2 and 3; come after Desktop proves out (🧱 Overlay Foundation, 🧱 Mobile Foundation).
- **Gathering routes & spawn timers, cross-character/job tracking** — later slices within the same feature area.
- **Armor/weapon & housing comparison** — confirmed as a top pain point, but a distinct data domain (gear stats, housing prices) from the crafting-tree resolver; built as the next slice right after, not bundled into the MVP itself.
- **Quest/location finder, raid/duty preparation, daily/weekly tasks** — later core areas.
- **Unified "open items" overview UI** — the underlying data-model shape is designed early (see `overview.md`, API design principle), but the aggregated dashboard view itself waits until there's more than one feature to aggregate.
- **Anything from the backlog.**

## Prerequisite spike (before writing MVP code)

Verify XIVAPI's actual coverage and shape for recipe/item crafting-tree data (🟣 spike ticket in the MVP package; it also covers multiple recipes per item, yields > 1, crystals and the cache strategy). The MVP's entire value proposition depends on getting clean, complete recipe-tree data from there — if coverage turns out to be insufficient, that changes the MVP's feasibility before any code is written, not after.

## Definition of done

The desktop app can select any craftable end item and show the complete, recursively-resolved list of base materials and intermediate crafting steps required for it — fetched live from a locally running backend (Docker Compose: NestJS + Prisma + PostgreSQL), which in turn fetched the underlying recipe data from XIVAPI. This validates the full architecture chain end to end, on real data, before any further feature work builds on top of it.
