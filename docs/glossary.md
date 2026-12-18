# 📖 XIVForge — Glossary

> Short, fixed definitions for terms used in code, docs and tickets. If a term is used, it means exactly this. New term? Add it here.

**Language:** XIVForge is English first; more languages come later. Game terms follow the official English client names. This glossary is also the terminology base for later translations.

**Sections:** [🎮 Game terms](#-game-terms) · [🧩 XIVForge domain](#-xivforge-domain) · [🛠️ Technical](#️-technical) · [🗂️ Workflow](#️-workflow)

---

## 🎮 Game terms

### Crafting & gathering

| Term | Meaning |
|---|---|
| **Crafter** (Disciple of the Hand, DoH) | One of the 8 crafting jobs (Carpenter, Blacksmith, Armorer, Goldsmith, Leatherworker, Weaver, Alchemist, Culinarian). |
| **Gatherer** (Disciple of the Land, DoL) | One of the gathering jobs: Miner, Botanist, Fisher. |
| **Recipe** | Instructions to craft an item: which crafter, which ingredients in which amounts, and how many items it yields. |
| **Ingredient** | An item a recipe consumes. Can be a base material or an intermediate. |
| **Base material** | An ingredient that is gathered, bought or dropped — not crafted. The leaves of a crafting tree. |
| **Intermediate** | An ingredient that must itself be crafted first. An inner node of a crafting tree. |
| **Yield** | How many items one craft produces. With a yield > 1, the number of crafts is rounded up. |
| **Crystals, shards, clusters** | Elemental crafting materials needed by almost every recipe. Shown as their own group in totals. |
| **Gathering node** | A spot in the world where a gatherer collects materials. |
| **Timed node** | A gathering node that only appears during certain Eorzea time windows (e.g. unspoiled or legendary nodes). |
| **Eorzea time (ET)** | The in-game clock. One Eorzean day lasts 70 real minutes. Spawn windows of timed nodes are calculated from it. |

### World, progress & content

| Term | Meaning |
|---|---|
| **MSQ** | Main Scenario Quest — the main story line. |
| **Side quest** | Optional quest outside the main story; often unlocks content. |
| **Unlock** | Content (duty, job, area, feature) that becomes available after finishing a specific quest. |
| **Aetheryte** | Teleport crystal; the basis for travel between areas. |
| **Duty** | Instanced content: dungeons, trials, raids. |
| **Duty Roulette** | Daily random duty queue with a bonus reward; resets daily. |
| **Raid** | Larger group content. *Savage* and *Ultimate* are the hardest difficulties. |
| **Lockout** | Weekly limit on loot from certain raids. |
| **Tribal quests** | Daily repeatable quests for a tribe/faction (also called beast tribe or allied society quests). |
| **Retainer** | An NPC helper of the player; can be sent on **ventures** that take real time. |
| **Daily / weekly reset** | Fixed points in time when dailies and weeklies become available again. |
| **BiS** | "Best in slot" — the best gear for a job. |
| **Housing** | Player homes and their furnishing items. |

### Community & data sources

| Term | Meaning |
|---|---|
| **Lodestone** | Square Enix's official community website with public character profiles (jobs, achievements, gear). |
| **XIVAPI** | Community REST API with static game data extracted from the game's client files. Our main data source. |
| **Universalis** | Community API for market board prices. Not used yet. |
| **ToS** | Square Enix's Terms of Service / User Agreement. Rules out reading game memory (see ADR-0007). |

---

## 🧩 XIVForge domain

| Term | Meaning | In code |
|---|---|---|
| **Crafting tree** | The recursively resolved structure of a target item: its recipe, ingredients, intermediates and their recipes, down to base materials. | `CraftingTree` |
| **Bill of materials** | Flat list of everything needed for a target item, derived from the crafting tree. | — |
| **Crafting order** | The sequence in which to craft: intermediates first, so every step only needs what was crafted before; then the target item. Part of the result shown to the player ("what to craft first"). | `CraftingOrder` |
| **Totals** | The summed quantity per material — base materials, crystals and intermediates — across the whole crafting tree, for the chosen quantity. No diff against inventory. | `MaterialTotals` |
| **Acquisition type** | How a material is obtained: craft, buy, gather, other (e.g. drops, exchange) or unknown. Says *how*, not *where*. | `AcquisitionType` |
| **Sourcing preference** | How the player wants materials to be sourced: one default goal, any number of marker goals and constraints. Decides which recipe is pre-selected and (later) whether a material is crafted, bought or gathered. Stored as a setting in the API. | `SourcingPreference` |
| **Default goal** | The one goal of the sourcing preference that decides the pre-selection, e.g. fewest crafting steps. The MVP uses a fixed default goal. Not to be confused with **Goal** (a saved target). | — |
| **Marker goal** | An additional goal that only marks which alternative wins it (🏆) — it never changes the pre-selection. No weighting. | — |
| **Constraint** | A rule of the sourcing preference that excludes options, e.g. "no market board". Selected in a filter field; materials show which constraint decided them. | — |
| **Surplus** | Items left over when a recipe's yield > 1 produces more than needed (e.g. 1 Maple Syrup needed, 1 craft gives 3 → 2 surplus). Crafts are counted after summing the whole tree. | `Surplus` |
| **Target item** | The item the player wants to craft; the root of the crafting tree. | — |
| **Goal** | Something the player saved to work towards (e.g. a crafting target, a quest to reach). | `Goal` |
| **Open item** | Anything still open across features (goals, dailies, weeklies). One generic, type/feature-tagged API resource. | `OpenItem` |
| **Static world data** | Data that is the same for every player (items, recipes, NPC locations). Automatic, from XIVAPI. | — |
| **Player-specific state** | Data that only exists in the player's game (quest progress, dailies done). Entered manually or approximated. | — |
| **Comfort profile** | The user's comfort settings (font, size, spacing, reduced motion, calm mode). Stored in the API. | `ComfortProfile` |
| **Comfort & Focus** | Features and foundations that help with reading, focus, predictability and decisions. | — |
| **Overlay** | Second window of the desktop app, shown on top of the game (transparent, always on top). | — |
| **Self-hosted instance** | One user's own backend (API + database) running via Docker. | — |

---

## 🛠️ Technical

| Term | Meaning |
|---|---|
| **DTO** | Data Transfer Object — the shape of data sent between API and clients. Defined as Zod schemas in `packages/shared`. |
| **Shared package** | `packages/shared`: DTOs, Zod schemas, shared error format, pure domain logic. |
| **Design library** | `packages/ui`: reusable, project-agnostic tokens, themes, comfort settings and components. |
| **Primitive token** | A raw design value (a color in the palette, a step in the spacing scale). Project-specific. |
| **Semantic token** | A design value by meaning (surface, text, success, danger …). Components only use these. |
| **Theme** | A set of semantic token values (☀️ Light, 🌙 Dark, ⬛ High contrast, 🎮 Overlay), switched via `data-theme`. |
| **Server state** | Data that comes from the API. Handled by TanStack Query. |
| **Client state** | Pure UI state (selected character, open panels). Handled by Zustand. |
| **PWA** | Progressive Web App — the installable web app used as the mobile client. |
| **i18n** | Internationalization: building the app so it can show several languages. XIVForge is English first, i18n-ready from day one (ADR-0016). |
| **Translation key** | Identifier for a UI text, e.g. `crafting.tree.title`; the text itself lives in `packages/i18n/locales/<lang>/`. |
| **ADR** | Architecture Decision Record — one short file per important decision, in `docs/adr/`. |

---

## 🗂️ Workflow

| Term | Meaning |
|---|---|
| **Package** | A roadmap unit: a parent issue with sub-issues, e.g. "⚒️ MVP: Crafting-tree resolver". |
| **Sub-issue** | A ticket inside a package. Max. 🐶 M. |
| **Job story** | A use case written as *When … I want to … so that …*. Used in [`mvp.md`](./mvp.md); IDs like J1 (use case) or F1 (error case). |
| **Edge case** | Unusual data where nothing breaks but the app could calculate wrongly or confuse (e.g. yield > 1 in several branches). IDs like E1. MVP ones in `mvp.md`, others in [`open-points.md`](./open-points.md). |
| **Open points** | Loose ideas and open questions without a ticket, collected in [`open-points.md`](./open-points.md). |
| **Spike** | A time-boxed investigation of an open question. The answer may be "no". |
| **Milestone** | Order on the roadmap: M001 🟦 Now, M002 🟪 Next, M003 ⬜ Later. No due dates. |
| **Roadmap Area** | Which part of the roadmap a ticket belongs to (e.g. ⚒️ Crafting & Gathering, 🏗️ Foundation). |
| **Burst** | A stretch of focused work, however long. |
| **Park note** | Short comment on a paused ticket: 📍 where I stopped · ➡️ next step · 🧠 what I had in mind. |
| **Trigger** | A moment that starts a mini-ritual (a burst starts/ends, Ready is empty …) — instead of a schedule. |
| **WIP limit** | Maximum number of tickets in a column (Ready 5, In progress 2). |
| **Definition of Done (DoD)** | The general rules every ticket meets ([`definition-of-done.md`](./definition-of-done.md)) plus the ticket's own checklist. |
