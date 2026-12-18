# XIVForge — MVP Definition

The smallest end-to-end slice that (a) delivers real value against a confirmed pain point and (b) proves the whole architecture chain — Desktop ↔ API ↔ DB ↔ XIVAPI — before more time goes into it. See `features.md` for the full feature list this is cut from, and `overview.md` for the architecture it validates.

## Pain point

> *When I want to craft something, I want to see which materials I need, how much of each, and which of them I have to buy, gather or craft. Knowing which recipes exist and where to find the materials would help too — but that can come later.*

The MVP answers **what** (materials and amounts) and **how** (buy, gather or craft). **Where** (NPCs, locations, gathering nodes) is a separate data domain and the first extension after the MVP.

| Question | Example | MVP |
|---|---|---|
| 📦 What do I need, and how much? | 18 Walnut Log, 4 Iron Ore, 6 Walnut Lumber … | ✅ |
| 🔀 How do I get it? | ⚒️ craft · 🪙 buy · ⛏️ gather · ❓ other | ✅ (MVP shows it; choosing buy vs. craft comes later) |
| 📍 Where do I get it? | NPC, zone, gathering node | 🔜 |

## Scope

**Platform:** Desktop only. The overlay (second Tauri window) and mobile (PWA) add build complexity without adding MVP-relevant value, and are lower priority anyway.

**Tracking:** parent issue "⚒️ MVP: Crafting-tree resolver" in milestone M001, with its sub-issues. Builds on "🧱 Project Setup" and "🎨 Design & Component Library".

**Feature:** Crafting & Gathering, and only its first slice — the **crafting-tree resolver**. Everything else in that area (armor/weapon & housing comparison, gathering routes & spawn timers, cross-character/job tracking) follows as later slices, in that order, once this one works end to end.

## User flow

What a player does to craft one item, walked through with the [example scenario](#example-scenario). ✅ covered by the MVP · 🔜 later (with the package that brings it).

| # | Step | MVP | Use / error cases |
|---|---|---|---|
| 1 | Decide which item to craft | 🔜 ⚒️ Gear & housing comparison | — |
| 2 | Open the app, search "Walnut Dining Table" and select it | ✅ | F1, F2, F3 |
| 3 | Enter the quantity, e.g. 1 | ✅ | J6, F6 |
| 4 | See the result: how much of what (18 Walnut Log …), what is made from what, how to get each material, crafter and level — Steel Ingot is pre-selected with "chosen because …" | ✅ | J1–J5, J7, E1–E5 |
| 5 | Choose another recipe, or buy instead of craft | 🔜 Sourcing preference (#64) | J12 |
| 6 | Get the materials in the game — where? | 🔜 🗺️ Location & NPC search · ⚒️ Gathering routes & spawn timers | J8 |
| 7 | Keep track while gathering | 🔜 🎯 Save goals · 🧱 Overlay Foundation | J10, J11 |
| 8 | Craft in order: 6× Walnut Lumber, 2× Steel Ingot, then the table | ✅ | J4 |

## Use cases

Written as job stories: *When … I want to … so that …* Each use case answers one question of the player. IDs are referenced from design, API and test tickets. The examples use the [example scenario](#example-scenario) (Walnut Dining Table); its data is verified in the XIVAPI spike.

### ✅ Core (in the MVP)

| ID | When I … | I want to … | so that … | Example |
|---|---|---|---|---|
| J1 📦 | want to craft an item | see **how much of what** I need — base materials and intermediates, summed across the whole tree | I know my shopping and gathering list at a glance | 1 Walnut Dining Table → 18 Walnut Log · 4 Iron Ore · 2 Bomb Ash · 14 Wind Shard · 4 Fire Shard · 2 Ice Shard, plus 6 Walnut Lumber · 2 Steel Ingot |
| J2 🔗 | want to craft an item | see **what is made from what** | I understand why I need a material and where it goes | 3 Walnut Log + 2 Wind Shard → 1 Walnut Lumber; 6 Walnut Lumber + 2 Steel Ingot + 2 Wind Shard + 2 Ice Shard → 1 Walnut Dining Table |
| J3 🔀 | look at a material | see whether I **craft, buy or gather** it | I know what to do next for each material | Walnut Lumber ⚒️ craft (🪙 also sold by a vendor) · Walnut Log ⛏️ gather · Bomb Ash ❓ to verify |
| J4 🔢 | start crafting | know **what to craft first** | every step only needs what I already crafted | 6× Walnut Lumber and 2× Steel Ingot first, then the Walnut Dining Table |
| J5 🧑‍🔧 | look at a crafting step | see the **crafter and level** it needs | I know whether I can craft it myself | Walnut Lumber: Carpenter 25 · Steel Ingot: Blacksmith 26 · Walnut Dining Table: Carpenter 26 |
| J6 ✖️ | need several of an item | enter a **quantity** | all amounts are calculated for that quantity | 4 tables → 72 Walnut Log · 16 Iron Ore · 8 Bomb Ash · 24 Walnut Lumber · 8 Steel Ingot … |
| J7 ♻️ | pick an item with several recipes | get a **sensible pre-selection** and see that alternatives exist | I don't have to compare recipes myself, but the choice stays visible | Steel Ingot: Blacksmith (recipe 87) is pre-selected — "chosen because: fewest crafting steps, then lowest recipe ID" — Armorer (225) is shown as an alternative |

### 🧯 Error cases (in the MVP)

| ID | When … | I want to … | MVP | Example |
|---|---|---|---|---|
| F1 🔍 | my search finds nothing (typo, wrong name) | see "nothing found" and a hint what to try | ✅ — confirmed: XIVAPI returns 0 results for a typo, there is no fuzzy search | Search for "Walnut Dinning Table" (typo) |
| F2 🔍 | my search returns many similar results | tell them apart (e.g. icon, level, crafter) | ✅ — confirmed: XIVAPI returns 53 results for "Walnut", incl. gear, food and legacy items; needs filtering and sorting. How the search works is still open (item search ticket) | Search for "Walnut" → Walnut Log, Walnut Lumber, Walnut Dining Table, Walnut Interior Wall … |
| F3 🚫 | I select an item that can't be crafted | learn that it isn't craftable and how to get it instead (J3) | ✅ | Select Walnut Log (gathered, not crafted) |
| F4 ❓ | no acquisition type is known for a material | see "unknown" instead of a guess | ✅ | Bomb Ash, if XIVAPI has no acquisition data for it (to verify in the XIVAPI spike) |
| F6 🔢 | I enter an invalid quantity (0, negative, very large) | get a friendly hint instead of an error | ✅ | 0, −1 or 99999 Walnut Dining Tables |
| F7 🔌 | my API isn't running | know what's wrong and be able to retry | ✅ | — (no item needed: API stopped) |
| F8 🔌 | the API runs but XIVAPI is unreachable | still see cached results where possible — **always with a timestamp** ("as of …") | ✅ ❓ open: when cached data may be shown (stale data, partial trees) — details in #51 | — (no item needed: XIVAPI blocked, Walnut Dining Table cached from an earlier request) |
| F9 ⏳ | a large tree takes a while to load the first time | see placeholders (skeletons / loading bars) where the content will appear | ✅ — loading per branch (React Suspense / streaming) only if measurements show it's needed (#56) | A deep high-level recipe — to be picked in the XIVAPI spike |

### 🧩 Edge cases

Unusual data — nothing breaks, but the app could calculate wrongly or confuse. Only the edge cases the MVP handles are listed here; the others (E6–E11, E13) are collected in [`open-points.md`](./open-points.md).

| ID | Edge case | Example | Rule |
|---|---|---|---|
| E1 🔢 | Yield > 1 needed in several branches | Two branches each need 1 Maple Syrup (yield 3): summed → 2 needed → **1 craft**. Per branch → 1 + 1 = 2 crafts, 4 left over ❌ | **Sum first, then round up** — not per branch |
| E2 🔁 | The same intermediate in several branches | Walnut Lumber needed in two parts of a tree | Summed in the totals, shown at each place in the structure |
| E3 📦 | Yield > 1 produces more than needed | 1 Maple Syrup wanted → 1 craft gives 3 | **Show the surplus** (2 left over) |
| E4 ♻️ | Several recipes deep in the tree, not only for the target item | Steel Ingot as an ingredient of the table | Pre-selection (J7) applies **at every level** |
| E5 ⚖️ | All rules tie | Steel Ingot: recipe 87 vs. 225 | Lowest recipe ID wins (→ Blacksmith, 87) |
| E12 🔀 | Ingredient is craftable **and** buyable / gatherable | Walnut Lumber (vendor, 219 gil) | The MVP always crafts it; the choice comes with #64 |
| E14 🌳 | Very deep or wide tree | High-level recipe | Placeholders while loading (F9) |

### 🔜 Later (out of the MVP)

| ID | When I … | I want to … | Comes with | Example |
|---|---|---|---|---|
| J8 📍 | have to buy or gather something | know **where** (NPC, zone, node) | 🗺️ Location & NPC search · ⚒️ Gathering routes & spawn timers | Walnut Lumber: Ixali Vendor, North Shroud · Walnut Log: which gathering node? |
| J9 💰 | decide whether to buy or craft | see what it costs | [Sourcing preference](./sourcing-preference.md), stage 2 (#64) | Walnut Lumber: buy for 219 gil or craft from 3 Walnut Log? |
| J10 ☑️ | am gathering or crafting | tick off what I already have | 🎯 Save goals · 🧱 Overlay Foundation | "14 of 18 Walnut Log gathered" |
| J11 ⏸️ | come back after a break | continue exactly where I stopped | 🎯 Save goals | Reopen the app and still see the Walnut Dining Table with my progress |
| J12 ♻️ | want the app to source things my way | set my sourcing preference (goal, constraints, my gil per hour) as default, and switch the recipe per item | [Sourcing preference](./sourcing-preference.md), stages 1–4 | Always pick the Armorer recipe for Steel Ingot, or buy Walnut Lumber instead of crafting it |
| F5 🧩 | an item from a fresh patch is missing | understand that the data isn't up to date yet | Backlog | — (any item added in the newest patch) |

### 🛠️ Technical cases (not use cases)

The player should never see these; they are covered by tests in the respective tickets, not by the user flow.

| Case | Covered by |
|---|---|
| 🔁 Recipe cycle (A needs B needs A) | API: crafting-tree resolver |
| 🧾 Unexpected XIVAPI response shape | XIVAPI data model & Zod schemas |
| ⏱️ XIVAPI timeout or rate limit | XIVAPI client & cache |

## What the result shows

This section defines **what** the result tells the player, not **how** it is displayed. Layout, views (e.g. list or tree), the default view and switching are decided in the MVP screen sketch and the desktop tickets.

| Information | Use case | Rule |
|---|---|---|
| Total amount per material | J1 | Summed across the whole tree for the chosen quantity — base materials, crystals and intermediates |
| What is made from what | J2 | The recipe structure from the target item down to base materials; a material used in several places appears at each place |
| How a material is obtained | J3 | craft · buy · gather · other · unknown (F4) |
| What to craft first | J4 | Crafting order: every intermediate only needs what was crafted before |
| Crafter and level per crafting step | J5 | From the selected recipe |
| Yield and surplus | J2, J4 | Shown when > 1; number of crafts rounded up **after summing the whole tree** (E1); surplus shown (E3) |
| Why something was chosen | J7 | "chosen because …" — see [Recipe pre-selection](#recipe-pre-selection) |
| Groups | J1 | Base materials · crystals · intermediates |

Example — the Walnut Dining Table, the same result seen from both angles:

```
What is made from what (J2)                       How much of what (J1, J3, J4)
                                                  Base materials
18 Walnut Log + 12 Wind Shard → 6 Walnut Lumber ─┐   18 Walnut Log   ⛏️ gather
4 Iron Ore + 2 Bomb Ash                          │    4 Iron Ore     ⛏️ gather
  + 4 Fire Shard              → 2 Steel Ingot   ─┼→   2 Bomb Ash     ❓ unknown
2 Wind Shard + 2 Ice Shard ──────────────────────┘ 1 Walnut Dining Table
                                                  Crystals: 14 Wind · 4 Fire · 2 Ice Shard
                                                  Intermediates (crafting order)
                                                     6 Walnut Lumber  ⚒️ Carpenter
                                                     2 Steel Ingot    ⚒️ Blacksmith
```

Acquisition types in this example are placeholders until the XIVAPI spike has verified them.

## Example scenario

A real recipe from the game, used to walk through the use cases. Recipe data from the community wiki.

✅ **Checked against XIVAPI (v2, December 2026):** item IDs, recipe IDs, crafter per recipe, yields, and that Steel Ingot has two recipes. ⬜ **Still to verify in the XIVAPI spike:** crafter levels, vendors and prices, acquisition types.

| Item | Item ID | Recipe ID(s) |
|---|---|---|
| Walnut Dining Table | 6613 | 1838 (Carpenter) |
| Walnut Lumber | 5371 | 1056 (Carpenter) |
| Steel Ingot | 5058 | 87 (Blacksmith) · 225 (Armorer) |
| Walnut Log | 5388 | — |
| Iron Ore | 5111 | — |
| Bomb Ash | 5528 | — |
| Maple Syrup | — | 902 (Culinarian, yield 3) |

**Walnut Dining Table** (Carpenter, level 26, yield 1) — 6 Walnut Lumber · 2 Steel Ingot · 2 Wind Shard · 2 Ice Shard

| Intermediate | Recipe(s) | Can also be bought |
|---|---|---|
| Walnut Lumber | Carpenter 25: 3 Walnut Log · 2 Wind Shard | Ixali Vendor, North Shroud — 219 gil (needs Ixali reputation) |
| Steel Ingot | **Two recipes:** Blacksmith 26: 1 Bomb Ash · 2 Iron Ore · 2 Fire Shard — *or* Armorer 26: 1 Bomb Ash · 2 Iron Ore · 2 Ice Shard | Amalj'aa Vendor, Southern Thanalan — 258 gil, or 1 Steel Amalj'ok (special currency) |

Result for 1 table, with the Blacksmith recipe for Steel Ingot:

| Group | Material | Amount |
|---|---|---|
| ⛏️ Base materials | Walnut Log | 18 |
| | Iron Ore | 4 |
| | Bomb Ash | 2 |
| 💎 Crystals | Wind Shard | 14 |
| | Fire Shard | 4 (Armorer recipe: 0) |
| | Ice Shard | 2 (Armorer recipe: 6) |
| ⚒️ Intermediates (crafting order) | Walnut Lumber | 6 crafts |
| | Steel Ingot | 2 crafts |
| 🎯 Target item | Walnut Dining Table | 1 craft — 9 crafts in total |

**What this example covers:**

| Scenario from the ticket | Covered by |
|---|---|
| Simple item (base materials only) | ✅ Walnut Lumber |
| Item with intermediate crafts | ✅ Walnut Dining Table |
| Item with several recipes | ✅ Steel Ingot (Blacksmith or Armorer) |
| Item with yield > 1 | ✅ **Maple Syrup** (Culinarian 1): 1 Maple Sap · 1 Fire Shard → **3** Maple Syrup. Need 4 → 2 crafts, 2 left over |
| Buy vs. craft, special currency (sourcing preference, stage 2) | ✅ Walnut Lumber, Steel Ingot |

💡 **Finding:** both Steel Ingot recipes need the same number of crafting steps *and* the same number of materials — the default goal and the tie-break both end in a tie. The resolver needs a final, deterministic tie-break (proposed: the lowest recipe ID — here **Blacksmith, recipe 87**).

## Recipe pre-selection

The MVP pre-selects one recipe per item — at every level of the tree (E4) — by **fewest crafting steps**, says why ("chosen because: fewest crafting steps"), and shows that alternatives exist. Ties are broken by fewest materials, then the lowest recipe ID (E5). It only chooses between recipes: intermediates are always crafted, never bought.

**Why "fewest crafting steps":** it is the easiest rule to understand and needs nothing but recipe data.

Everything configurable — other goals, marker goals, constraints, buy vs. craft, my gil per hour — is the **sourcing preference** and comes after the MVP: [`sourcing-preference.md`](./sourcing-preference.md) (#64).

## In scope

- Item names in English (code and docs are English too).
- Follow the [user flow](#user-flow) steps marked ✅.
- Pick a target item and a **quantity**; recursively resolve the full bill of materials, including intermediate components that must be crafted first (flagged as their own step).
- Show the result as defined in [What the result shows](#what-the-result-shows); how it is displayed is decided in the MVP screen sketch.
- Report the total quantity per material, for base materials **and** intermediates — no inventory diff (see `overview.md`, Data sources / Architecture, for why that's deferred).
- Show the **acquisition type** per material (craft · buy · gather · other · unknown) and the **crafter and level** per crafting step.
- Pre-select one recipe per item by the fixed default goal, and show that alternatives exist — see [Sourcing preference](./sourcing-preference.md).
- Handle the error cases F1–F4 and F6–F9 and the edge cases E1–E5, E12, E14 — see [Use cases](#use-cases).
- Show the surplus when a yield > 1 produces more than needed (E3).
- Minimal API (NestJS + Prisma + PostgreSQL) serving recipe/item data fetched from XIVAPI.
- Minimal Nx workspace: just the desktop app, the API app and the shared packages this slice needs (`packages/shared`, `packages/ui`) — no `apps/web` and no overlay window yet.
- Minimal app shell: one screen to pick a target item and see the result. No global search, no character switcher, no notification area yet — those earn their place once a feature actually needs them.

## Explicitly out of scope for MVP

- **Where to get materials** (NPCs, zones, gathering nodes) — 🗺️ Location & NPC search, ⚒️ Gathering routes & spawn timers.
- **Choosing a sourcing preference, switching recipes, buy vs. craft** — [Sourcing preference](./sourcing-preference.md), stages 1–4 (J12, #64).
- **Prices** — stage 2 of the [sourcing preference](./sourcing-preference.md) (vendor prices first, market board later).
- **Ticking off materials, resuming after a break** — 🎯 Save goals.
- **Auth** — Desktop-only, purely `localhost`, no remote/mobile access yet. There's no threat model that justifies it until mobile access is actually in the picture (🧱 Mobile Foundation).
- **Overlay, mobile** — platforms 2 and 3; come after Desktop proves out (🧱 Overlay Foundation, 🧱 Mobile Foundation).
- **Cross-character/job tracking** — a later slice within the same feature area.
- **Armor/weapon & housing comparison** — confirmed as a top pain point, but a distinct data domain (gear stats, housing prices) from the crafting-tree resolver; built as the next slice right after, not bundled into the MVP itself.
- **Quest/location finder, raid/duty preparation, daily/weekly tasks** — later core areas.
- **Unified "open items" overview UI** — the underlying data-model shape is designed early (see `overview.md`, API design principle), but the aggregated dashboard view itself waits until there's more than one feature to aggregate.
- **Edge cases E6–E11, E13** — collected in [`open-points.md`](./open-points.md).
- **Anything from the backlog.**

## Prerequisite spike (before writing MVP code)

Verify XIVAPI's actual coverage and shape for recipe/item crafting-tree data (🟣 spike ticket in the MVP package; it also covers multiple recipes per item, yields > 1, crystals and the cache strategy). Because of J3 and J5, the spike also checks whether XIVAPI tells us **how an item is obtained** (vendor, gathering, crafting) and **which crafter and level** a recipe needs. The MVP's entire value proposition depends on getting clean, complete recipe-tree data from there — if coverage turns out to be insufficient, that changes the MVP's feasibility before any code is written, not after. If the acquisition type turns out to be incomplete, the MVP still works: missing values show as "unknown" (F4). The spike also verifies the rest of the [example scenario](#example-scenario) (levels, vendors, acquisition types); item IDs and a yield > 1 example are already found.

## Definition of done

The desktop app can select any craftable end item and a quantity, and show:

- how much of each base material, crystal and intermediate is needed (incl. surplus), and in which order the intermediates are crafted;
- what is made from what;
- for every material, how it is obtained, and for every crafting step, the crafter and level —

fetched live from a locally running backend (Docker Compose: NestJS + Prisma + PostgreSQL), which in turn fetched the underlying recipe data from XIVAPI. This validates the full architecture chain end to end, on real data, before any further feature work builds on top of it.
