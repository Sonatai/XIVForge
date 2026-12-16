# XIVForge — Project Overview

XIVForge is a companion app for Final Fantasy XIV that reduces the planning overhead of the game: tracking crafting/gathering goals, daily and weekly tasks, and finding quests, NPCs and locations — all from one place, across desktop, an in-game overlay, and Android.

Built first for personal use, with a later public release to other players in mind.

## Goals

- Be the single place to plan a FFXIV play session: "open the app and know what to do."
- Start small (the biggest personal pain point) and grow iteratively, feature by feature.
- Stay fully compliant with Square Enix's Terms of Service — this constraint shapes the architecture more than almost anything else (see below).

## Platforms & priority

| Priority | Platform | Notes |
|---|---|---|
| 1 | Desktop | Windows and Linux (no macOS) |
| 2 | In-game overlay | Runs alongside the game window |
| 3 | Android | Mobile companion |

Build order follows this priority. Each platform is built iteratively, feature by feature, starting with Crafting & Gathering on desktop.

## Guiding principle: ToS compliance

**No live game-memory reading, anywhere in the app.** This is a hard constraint, not just an overlay concern — it applies to every feature.

Square Enix's User Agreement prohibits unauthorized third-party software that intercepts, mines or modifies game data (cheat/bot clauses, data-mining clause, anti-decompilation clause). Square Enix has stepped up enforcement since 2025 (bans and legal action against plugin developers), and defines no official whitelist — so there is no "approved" way to read live game state from outside the client. Given the intent to eventually distribute this app to other players, avoiding memory-reading entirely is the only safe path.

This leads to a recurring distinction used throughout the project's feature design:

- **Static world data** — quest/NPC/gathering-node coordinates, item and recipe data, maps. Identical for every player, not tied to any account. Sourced from long-established community data-extraction projects (XIVAPI and similar), which pull from the game's installed client files rather than its running process. This has been the tolerated backbone of the FFXIV third-party ecosystem (Teamcraft, Garland Tools, community wikis) for over a decade, and was not the target of the 2025/2026 enforcement wave. Lower risk than live memory-reading, but not zero — so the app builds on established sources rather than scraping on its own.
- **Player-specific, dynamic state** — completed quests, exact quest progress, daily/weekly task status. Lives only in the player's own game/save state and is not exposed by any ToS-safe public source (confirmed against XIVAPI's Character endpoint, which returns job levels, achievements, current gear, minions/mounts and FC info, but no quest data). This has to be entered manually, or approximated loosely via public achievement data (e.g. MSQ milestone achievements).

*(This is the project's own reading of the published Terms of Service, not legal advice. Worth a proper legal review before a wider public release.)*

## Feature roadmap

### Core areas (priority order)

1. **Crafting & Gathering** — first feature to be built.
   - Shopping-list / material sourcing: for a target recipe, what's needed and where to get it (gathering, vendor). Market-price comparison is intentionally deferred.
   - Gathering routes & spawn timers (node locations — static data).
   - Cross-character/job goal tracking (Lodestone profile as an automatic baseline, manual correction on top).
2. **Quest / location finder** — for both the main scenario and side/collection quests.
   - Location/coordinate lookup (quest givers, NPCs, gathering nodes), with search and an optional interactive map — this is static world data, same category as what fan wikis already show.
   - "Where am I in the story" is only loosely inferable (via achievements); the precise answer is player-specific and needs manual input.
3. **Raid/duty preparation** — chosen as a focus area, but not yet scoped in detail (mechanics notes? timers? party/static coordination? loot planning?). Not a blocker for starting with Crafting & Gathering.
4. **Daily/weekly tasks** — starting with duty roulettes and beast tribe dailies; retainer ventures and weekly raid lockouts follow later. Task completion status is player-specific and must be tracked by the app itself (manual confirmation or a self-managed timer), since it isn't exposed anywhere publicly.

### Backlog (not yet prioritized or detailed)

Character builder / gear planning, event tracker, patch notes overview, desynthesis/collectible tracker, achievement & title hunting, mount/minion collection checklist, relic weapon progress, Wondrous Tails helper, hunt-mark tracker, currency cap warnings, housing planner, Gold Saucer tools (Triple Triad, MGP, Chocobo racing), travel/teleport optimization, group/static coordination, server status display, multi-character dashboard, deep dungeon / field operations tracker.

Each of these splits into data that's automatically available (static/public) versus data that stays manual (player-specific) — the same pattern as the core areas above.

## Architecture

Backend and frontend used to be split across a C#/TypeScript boundary; once it became clear there was no hard technical reason to keep the backend in a different language from the three clients, the whole stack moved to TypeScript. One language, one Nx monorepo, no code-generation step to keep backend and frontend types in sync — they just import the same package.

**Backend**
- NestJS + Prisma, as `apps/api` inside the same Nx workspace as the three client apps.
- PostgreSQL (chosen over MongoDB because the data — recipes↔ingredients, characters↔jobs, quests↔NPCs↔locations — is strongly relational; chosen over MS SQL because Postgres has no licensing cost or size/resource caps, which matters once other players self-host their own instance).
- Self-hosted via Docker (Docker Compose) — every user (including future adopters) runs their own instance rather than relying on a central server operated by the project.
- **Single source of truth for all data.** The backend fetches and caches static reference data from XIVAPI and the public Lodestone profile, and stores and serves everything else (crafting goals, task status, player-entered data) as well. No client keeps its own persistent copy — every client always reads from and writes through the API.

**Frontend**
- Desktop + overlay: React/TypeScript via Tauri — reuses existing deep React/TS experience rather than adopting an unfamiliar native UI stack; Tauri provides the native window features the overlay needs (transparent, always-on-top, click-through).
- Android: React Native/TypeScript.
- Nx monorepo for all three client apps plus shared packages: domain types/DTOs (`packages/types`, imported directly by every client and the API — no separate codegen step) and pure business logic with no UI dependency.
- **No local database on any client** — no SQLite, no offline cache that survives a restart. All three clients are thin: there is no second persistent copy of anything outside the API/database. Desktop and Overlay (same machine) and Mobile (a different device) all talk to the same backend the same way, just over `localhost`/LAN instead of further away.
- This is strictly about *persistence*, not about runtime memory. Holding fetched data in memory while the app is running — React state, an in-memory cache for the current session so the same reference data isn't re-fetched on every render or re-requested every second for something like a gathering-node timer — is normal and expected in any client. The rule is just that nothing gets written to disk or treated as a second source of truth; on the next app start, the client asks the API again.
- DTOs are shared, not forked per client — a mobile-specific aggregated endpoint or a slimmer overlay payload gets added only if a measured, real need shows up, rather than designing three parallel shapes up front.

**Consequence for build order:** since there's no client-side persistence, the backend is required from day one — even for Desktop + Overlay alone, with no Android in the picture yet. Running it is still cheap (one `docker compose up` on the same PC), but it's no longer something to defer until the Android phase; it gets built alongside the first Crafting & Gathering slice, not after it.

**Overlay risk:** resource footprint of a Tauri/WebView overlay running next to a demanding game needs validating early (technical spike), and overlay behavior on Linux (X11/Wayland, often via Wine/Proton since that's how most Linux players run FFXIV) is a bigger unknown than on Windows.

### Service diagram

```mermaid
flowchart TD
    mobile["mobile"] -----> api["api"]
    api -----> xivapi["xivapi"]
    api -----> lodestone["lodestone"]
    desktop["desktop"] -----> api
    overlay["overlay"] -----> api
    api -----> postgres["postgresSqlDB"]
    mobile -----> shared["shared-lib"]
    api -----> shared
    desktop -----> shared
    overlay -----> shared
```

The minimal version: three thin clients (desktop, overlay, mobile), one API that is the single source of truth (holds, fetches and serves everything — no client keeps its own copy of anything), one database, one shared-lib package (= `packages/types`: shared DTOs and pure domain logic) imported by all four. The API talks to XIVAPI and Lodestone today; further upstream systems (e.g. Universalis for market prices) would be added the same way, as another node the API alone calls — never a client directly. The FFXIV game client itself has no connection anywhere in this diagram, by design (see ToS compliance above).

## Architecture principle: shell first, not feature islands

Crafting & Gathering is being built as the first feature *inside* a deliberately thin application shell (navigation, global search, character switcher, notification area) rather than as a standalone screen that would need retrofitting later. The full visual design is worked out feature by feature, not all at once up front.

## Status & next steps

- ✅ Requirements & pain points gathered; initial feature set and priorities agreed.
- ✅ Tech stack decided (see Architecture above).
- ⏳ In progress: technical planning —
  - Technical spike: Tauri overlay footprint next to FFXIV (Windows first, Linux as secondary validation).
  - Nx workspace scaffold (desktop/overlay/mobile apps + the NestJS API, all as apps in one workspace, plus shared packages).
  - Shared domain types/DTOs package (`packages/types`) designed first, so every client and the API build against the same shapes from day one.
  - Docker Compose setup for the backend — needed early now (no client-side persistence to fall back on), plus a remote-access approach (e.g. VPN/Tailscale) for Android use away from home later.
  - Scoping raid/duty preparation in more detail.
  - Checking XIVAPI's actual coverage for crafting/gathering data and quest/NPC/node coordinates.
- 🔜 Next up after planning: start building Crafting & Gathering on desktop.
