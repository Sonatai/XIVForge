# XIVForge — Project Overview

XIVForge is a companion app for Final Fantasy XIV that reduces the planning overhead of the game: tracking crafting/gathering goals, daily and weekly tasks, and finding quests, NPCs and locations — all from one place, across desktop, an in-game overlay, and mobile.

Built first for personal use, with a later public release to other players in mind.

This document is the single source of truth for the project — requirements, architecture, feature scope and open questions all live here. It's maintained alongside the code and updated as decisions are made or revisited.

**Related documents**

- 📋 [`features.md`](./features.md): full feature list
- 🧭 [`roadmap.md`](./roadmap.md): roadmap and prioritization
- ⚒️ [`mvp.md`](./mvp.md): MVP scope
- 🧱 [`tech-stack.md`](./tech-stack.md): tools, rationale and docs links
- 🗂️ [`workflow.md`](./workflow.md): how work is planned and tracked on the board
- ✅ [`definition-of-done.md`](./definition-of-done.md): general Definition of Done for every ticket
- 📜 [`adr/`](./adr/README.md): architecture decision records
- 📖 [`glossary.md`](./glossary.md): game, domain, technical and workflow terms

## Goals

- Be the single place to plan a FFXIV play session: "open the app and know what to do."
- Start small (the biggest personal pain point) and grow iteratively, feature by feature.
- Stay fully compliant with Square Enix's Terms of Service — this constraint shapes the architecture more than almost anything else (see below).

## Platforms & priority

| Priority | Platform | Notes |
|---|---|---|
| 1 | Desktop | Windows and Linux (no macOS) |
| 2 | In-game overlay | Second window of the desktop app, runs alongside the game window |
| 3 | Mobile | Installable web app (PWA), Android first |

Build order follows this priority. Each platform is built iteratively, feature by feature, starting with Crafting & Gathering on desktop.

## Target audience & distribution

Built first as a local, single-user tool for personal use. The distribution model for later public release is **self-hosted, not centralized**: every user — including future adopters — runs their own backend instance (own PC, NAS, or VPS) via Docker, rather than a central server operated by this project. This keeps the "local, single-user app" character even once sync across a user's own devices is in play, and avoids taking on hosting/ops responsibility for other people's data. Mobile access away from home will likely go through a VPN (e.g. Tailscale) to the user's own instance rather than opening ports — an implementation detail to finalize later, not a blocker.

## Guiding principle: ToS compliance

**No live game-memory reading, anywhere in the app.** This is a hard constraint, not just an overlay concern — it applies to every feature.

Square Enix's User Agreement prohibits unauthorized third-party software that intercepts, mines or modifies game data. The relevant clauses:

- **Cheating / unauthorized software:** "You may not create or use any unauthorized cheats, bots, automation software, hacks, mods or any other unauthorized software or hardware designed to modify the Game and gameplay."
- **Data mining:** "You may not intercept, mine or otherwise collect information from the Game using unauthorized third-party software."
- **Hacking / circumvention:** "You may not hack, disassemble, decompile, or otherwise modify the Game or server computer code... except as expressly permitted by Square Enix."

Square Enix defines no official whitelist or blacklist of specific tools, and enforcement has visibly tightened since 2025 (bans, and legal action against plugin developers — see Sources). Given the intent to eventually distribute this app to other players, avoiding memory-reading entirely is effectively the only safe path.

This leads to a recurring distinction used throughout the project's feature design:

- **Static world data** — quest/NPC/gathering-node coordinates, item and recipe data, maps. Identical for every player, not tied to any account. Sourced from long-established community data-extraction projects (XIVAPI and similar), which pull from the game's installed client files rather than its running process. This has been the tolerated backbone of the FFXIV third-party ecosystem (Teamcraft, Garland Tools, community wikis) for over a decade, and was not the target of the 2025/2026 enforcement wave. Lower risk than live memory-reading, but not zero — so the app builds on established sources rather than scraping on its own.
- **Player-specific, dynamic state** — completed quests, exact quest progress, daily/weekly task status. Lives only in the player's own game/save state and is not exposed by any ToS-safe public source (confirmed against XIVAPI's Character endpoint, which returns job levels, achievements, current gear, minions/mounts and FC info, but no quest data). This has to be entered manually, or approximated loosely via public achievement data (e.g. MSQ milestone achievements).

*(This is the project's own reading of the published Terms of Service, not legal advice. Worth a proper legal review before a wider public release.)*

## Feature roadmap

- **Feature list:** [`features.md`](./features.md) — core areas, cross-cutting areas (goals & open items, Comfort & Focus) and the backlog.
- **Roadmap:** the GitHub Project "XIVForge Development", tab 🧭 Roadmap. Every roadmap package is a parent issue, grouped by milestone: **M001 🟦 Now** (foundation & MVP), **M002 🟪 Next** (biggest pain points), **M003 ⬜ Later**.
- **Prioritization & rationale:** [`roadmap.md`](./roadmap.md).
- **MVP:** [`mvp.md`](./mvp.md).

In short: **M001** builds the foundation (project setup, reusable design library) and the crafting-tree MVP. **M002** tackles the three biggest pain points — comparisons, "where / from whom", and one overview of everything still open — plus the overlay foundation and Comfort & Focus. **M003** adds more automation, mobile, raid/duty prep and the public release.

## Data sources

- **Item / recipe / gathering / quest-location data:** Official/ToS-safe static sources, XIVAPI preferred — still to verify in detail: full coverage (especially coordinates for quest givers, NPCs, nodes), rate limits, and how current it stays across patches.
- **Character / job progress:** Public Lodestone profile as an automatic baseline, plus manual correction in the app. The XIVAPI Character endpoint returns only job levels, achievements, current gear, minions/mounts and FC info — **no** quest-progress data, and how the automatic Lodestone scrape itself will work (scraping vs. an official interface, refresh frequency, private profiles) is still open.
- **Market prices (Universalis or similar):** Deliberately out of the first build; a later addition, called by the API like any other upstream system (never by a client directly).

## Architecture

Backend and frontend used to be split across a C#/TypeScript boundary; once it became clear there was no hard technical reason to keep the backend in a different language from the three clients, the whole stack moved to TypeScript. One language, one Nx monorepo, no code-generation step to keep backend and frontend types in sync — they just import the same package.

**Backend**
- NestJS + Prisma, as `apps/api` inside the same Nx workspace as the three client apps.
- PostgreSQL (chosen over MongoDB because the data — recipes↔ingredients, characters↔jobs, quests↔NPCs↔locations — is strongly relational; chosen over MS SQL because Postgres has no licensing cost or size/resource caps, which matters once other players self-host their own instance).
- Self-hosted via Docker (Docker Compose) — every user (including future adopters) runs their own instance rather than relying on a central server operated by the project.
- **Single source of truth for all data.** The backend fetches and caches static reference data from XIVAPI and the public Lodestone profile, and stores and serves everything else (crafting goals, task status, player-entered data) as well. No client keeps its own persistent copy — every client always reads from and writes through the API.
- **API design principle: UI-agnostic resources.** The API doesn't know or care how the UI composes a view. Concretely: open items across features (quest objectives, crafting goals, dailies/weeklies) are exposed through one generic resource (e.g. a `type`/`feature`-tagged "open items" endpoint), not through per-screen endpoints. Whether the UI shows everything in one combined overview or as separate per-feature lists is a presentation-layer decision made independently on top of the same data — it never has to be designed into the API shape.

**Frontend**
- **One UI codebase for all three clients:** React + Vite + TypeScript everywhere; only the outer shell differs. Reuses existing deep React/TS experience rather than adopting an unfamiliar native UI stack.
- Desktop: Tauri 2 app (`apps/desktop`).
- Overlay: a **second window of the same Tauri app**, not a separate app — Tauri provides the native window features the overlay needs (transparent, always-on-top, click-through). One install and one app process — but each window is its own webview with its own JavaScript memory, so the windows do **not** share runtime state automatically (see "Client state & window sync" below).
- Mobile: an installable web app (PWA, `apps/web`) instead of React Native, so it reuses the same components and design. Needs HTTPS on the self-hosted instance. If a native capability is ever needed that a PWA can't provide, the same web app can be wrapped with Tauri 2 Android.
- Nx monorepo for the client apps and the API, plus shared packages: `packages/shared` (DTOs, Zod schemas, shared error format and pure business logic with no UI dependency — imported directly by every client and the API, no separate codegen step) and `packages/ui` (components, styling, themes).
- Full tool list with rationale: [`tech-stack.md`](./tech-stack.md).
- **No local database on any client** — no SQLite, no offline cache that survives a restart. All three clients are thin: there is no second persistent copy of anything outside the API/database. Desktop and Overlay (same machine) and Mobile (a different device) all talk to the same backend the same way, just over `localhost`/LAN instead of further away.
- This is strictly about *persistence*, not about runtime memory. Holding fetched data in memory while the app is running — React state, an in-memory cache for the current session so the same reference data isn't re-fetched on every render or re-requested every second for something like a gathering-node timer — is normal and expected in any client. The rule is just that nothing gets written to disk or treated as a second source of truth; on the next app start, the client asks the API again.
- **Multi-language from the start, English first.** UI text comes from translation files (i18next), game data is requested per language, and the chosen language is a user setting. See [ADR-0016](./adr/0016-i18n-ready-english-first.md) and [`tech-stack.md`](./tech-stack.md) → Internationalization.
- **User settings live in the API, too.** Theme, overlay position and similar preferences are stored server-side like any other user data — no `localStorage` exception. Side effect: settings follow the user to every device, including mobile.

**Client state & window sync**
- **Server state** (anything that comes from the API) is handled by TanStack Query only. It's the in-memory cache for API data.
- **Client state** (pure UI state: selected character, open panels, filters, overlay visibility) goes into Zustand once a feature actually needs it. Rule: **API data is never copied into a Zustand store** — otherwise there are two sources for the same data.
- **No persistence middleware** (e.g. Zustand `persist`): it would write to disk and break the no-persistence rule. Anything worth keeping is a setting and goes to the API.
- **Desktop ↔ overlay sync** via Tauri events: after a change, one window emits an event and the other invalidates/refetches its TanStack Query data; the few pieces of UI state that both windows need are passed along the same way.

- DTOs are shared, not forked per client — a mobile-specific aggregated endpoint or a slimmer overlay payload gets added only if a measured, real need shows up, rather than designing three parallel shapes up front.

**Consequence for build order:** since there's no client-side persistence, the backend is required from day one — even for Desktop + Overlay alone, with no mobile client in the picture yet. Running it is still cheap (one `docker compose up` on the same PC), but it's no longer something to defer until the mobile phase; it gets built alongside the first Crafting & Gathering slice, not after it.

**Overlay risk:** resource footprint of a Tauri/WebView overlay running next to a demanding game needs validating early (technical spike). An overlay window can only be drawn over the game when FFXIV runs in borderless windowed mode, not exclusive fullscreen — true for any overlay technology. Overlay behavior on Linux (X11/Wayland, often via Wine/Proton since that's how most Linux players run FFXIV) is a bigger unknown than on Windows.

### Service diagram

```mermaid
flowchart TD
    mobile["mobile (PWA)"] -----> api["api"]
    api -----> xivapi["xivapi"]
    api -----> lodestone["lodestone"]
    desktop["desktop (Tauri)"] -----> api
    overlay["overlay (Tauri window)"] -----> api
    api -----> postgres["postgresSqlDB"]
    mobile -----> shared["shared-lib"]
    api -----> shared
    desktop -----> shared
    overlay -----> shared
    mobile -----> ui["ui-lib"]
    desktop -----> ui
    overlay -----> ui
```

The minimal version: three thin clients (desktop, overlay, mobile), one API that is the single source of truth (holds, fetches and serves everything — no client keeps its own copy of anything), one database, one shared-lib package (= `packages/shared`: shared DTOs, Zod schemas and pure domain logic) imported by all four, and one ui-lib package (= `packages/ui`: a reusable design library with tokens, themes, comfort settings and components, free of XIVForge domain logic) imported by the three clients. The API talks to XIVAPI and Lodestone today; further upstream systems (e.g. Universalis for market prices) would be added the same way, as another node the API alone calls — never a client directly. The FFXIV game client itself has no connection anywhere in this diagram, by design (see ToS compliance above).

## Architecture principle: shell first, not feature islands

Crafting & Gathering is being built as the first feature *inside* a deliberately thin application shell (navigation, global search, character switcher, notification area) rather than as a standalone screen that would need retrofitting later. The full visual design is worked out feature by feature, not all at once up front.

## Status & next steps

- ✅ Requirements & pain points gathered; feature set and priorities agreed.
- ✅ Tech stack decided (see Architecture above and [`tech-stack.md`](./tech-stack.md)).
- ✅ Ticket system set up: issue types, issue fields, issue forms, Kanban board with views, milestones M001–M003.
- ✅ Roadmap created as parent issues; sub-issues created for Project Setup, Design & Component Library and the MVP.
- 🔜 Next up: Project Setup and the XIVAPI spike (in parallel), then the design library, then the MVP.

Open technical questions are tracked as tickets, not here:

| Question | Ticket |
|---|---|
| XIVAPI coverage for crafting data, cache strategy | 🟣 Spike in the MVP package |
| Overlay footprint next to FFXIV, borderless window, Linux | 🟣 Spike in 🧱 Overlay Foundation |
| Lodestone pull (approach, refresh, private profiles) | 🟣 Spike in ⚒️ Cross-character & job goals |
| Raid/duty scope | 🟣 Spike in ⚔️ Raid & duty preparation |
| Content unlock data | 🟣 Spike in 🗺️ Content unlock finder |
| Interactive map & map graphics (copyright) | Open question in 🗺️ Location & NPC search |
| Shape of the generic "open items" resource | 🎯 Save goals |
| Manual-tracking UX (checkboxes, resets) | Decided per feature when it's up next |

Loose ideas and open questions that don't have a ticket yet are parked in [`open-points.md`](./open-points.md).

## Sources

- [FINAL FANTASY XIV User Agreement](https://support.na.square-enix.com/rule.php?id=5382&la=1&tag=users_en)
- [Regarding Third-party Tools — FINAL FANTASY XIV, The Lodestone](https://na.finalfantasyxiv.com/lodestone/topics/detail/36c4d699763603fadd2e61482b0c5d56cb2e4547)
- [Final Fantasy 14 killed one plugin that enabled player stalking... — GamesRadar+](https://www.gamesradar.com/games/final-fantasy/final-fantasy-14-killed-one-plugin-that-enabled-player-stalking-and-now-square-enix-is-making-sure-prohibited-third-party-tools-stay-broken-as-mmo-boss-yoshi-p-says-he-would-appreciate-your-patience-as-we-resolve-this-issue/)
- [A 'legal inquiry' has resulted in one of Final Fantasy 14's most popular mods being shut down — TechRadar](https://www.techradar.com/gaming/a-legal-inquiry-has-resulted-in-one-of-final-fantasy-14s-most-popular-mods-being-shut-down-and-players-are-not-happy)
- [Character — XIVAPI](https://xivapi.com/docs/Character)
