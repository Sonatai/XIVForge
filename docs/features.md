# XIVForge — Feature List

Full feature list for XIVForge: the prioritized core areas first, then the unprioritized backlog. Each entry notes how much of it can be automatic (static/public data) versus manual (player-specific data) — see `overview.md` for why that split exists and why it runs through almost every feature here.

This is the single place this breakdown lives; `overview.md` only summarizes and links here, `mvp.md` defines what from this list is actually being built first, and the order of everything else is set in the roadmap (GitHub Project, tab 🧭 Roadmap; rationale in [`roadmap.md`](./roadmap.md)).

## Core areas (priority order)

### 1. Crafting & Gathering

First feature area to be built. The dominant pain point isn't just "what do I need for recipe X" — it's the full decision overhead: comparing options before committing to a target, then working out the (often multi-level) material requirement once something is chosen.

| Feature | Description | Automation |
|---|---|---|
| Crafting-tree resolver | For a target item and quantity, recursively resolves the full bill of materials, including intermediate components that must themselves be crafted first (flagged as their own step). Tells the player how much of what is needed (base materials, crystals and intermediates), what is made from what, and what to craft first — how this is displayed is a design decision. Shows per material how it is obtained (craft, buy, gather), per crafting step the crafter and level, and the surplus when a yield > 1 produces more than needed. Items with several recipes get a pre-selected recipe by a fixed default goal. No diff against current inventory. Use cases and details in [`mvp.md`](./mvp.md). | Automatic (recipe/item data); no inventory diff |
| Sourcing preference | The player chooses how materials are sourced: one default goal (e.g. fewest crafting steps, fewest gil, least time, best gil/time value with their own gil per hour), marker goals that show which alternative wins them, and constraints as a filter (e.g. no market board, no timed nodes). Every material shows why it was chosen. Built in stages after the MVP — see [`sourcing-preference.md`](./sourcing-preference.md) and #64. | Combination (automatic from recipe/price data, preference set manually) |
| Armor/weapon & housing comparison | Side-by-side display of the relevant values (stats for gear, price/materials for housing items) so options can be compared without manually gathering the numbers first. Deliberately no recommendation or scoring — the app lays the data out clearly, the decision stays with the player. Distinct from the bigger "Character builder / gear planning" and "Housing planner" backlog ideas below, which go further (full build/room planning) — this is just the comparison view. | Combination (stats/prices automatic where available, comparison manual) |
| Gathering routes & spawn timers | Shows node locations for a target material and the spawn-window timing, derived from the game's deterministic Eorzea clock — a pure client-side calculation, not stored or synced data. | Automatic (node locations are static data) |
| Cross-character/job goal tracking | Tracks crafting goals and progress across multiple characters/jobs. Lodestone profile as an automatic baseline, manual correction on top. | Combination (Lodestone baseline automatic, rest manual) |

Market prices (e.g. via Universalis) are deferred; they come with stage 2 of the sourcing preference, after a ToS / data-source check.

### 2. Quest / location finder

For both the main scenario and side/collection quests.

| Feature | Description | Automation |
|---|---|---|
| Location/NPC database & search | Searchable database of quest givers, NPCs, gathering nodes etc., with an optional interactive map — this is static world data, the same category fan wikis already show. Map graphics themselves are Square Enix assets — common practice in the fan-tool scene, but worth a quick look as a copyright (not ToS) consideration before release. | Automatic |
| Content unlock finder | For a piece of content (duty, job, area, feature), shows which quest unlocks it and the quest chain leading there. Exact data availability still to verify (spike). | Automatic (static quest data), if the data supports it |
| "Where am I in the story" | Loose approximation of where the player stands in the main/side scenario, inferred via achievements; the precise answer is player-specific and needs manual correction. | Combination (achievement approximation automatic, correction manual) |

### 3. Raid/duty preparation

Chosen as a focus area, but not yet scoped in detail. Not a blocker for starting with Crafting & Gathering; to be scoped before its own build iteration.

| Feature | Description | Automation |
|---|---|---|
| Raid/duty mechanics & guide info | Mechanics notes, timers, or similar reference info for a duty — exact shape still open. | Likely automatic (community reference data) |
| Own prep status for raid/duty | Tracking personal readiness (gear, consumables, party/static coordination, loot planning) — exact shape still open. | Likely manual |

### 4. Daily/weekly tasks

Starting with duty roulettes and beast tribe dailies; retainer ventures and weekly raid lockouts follow later, with the eventual goal of covering all recurring task types. Task completion status is player-specific and must be tracked by the app itself, since it isn't exposed anywhere publicly.

| Feature | Description | Automation |
|---|---|---|
| Duty roulettes / resets | Tracking whether today's/this week's roulettes are done. | Manual (only the reset time itself is automatically known) |
| Beast tribes / tribal quests | Tracking daily tribal quest completion. | Manual |
| Retainer ventures | Tracking venture status per retainer. | Manual (optional automatic timer once a start time is entered) |
| Weekly raid lockouts | Tracking which savage/ultimate lockouts are used this week. | Manual |

## Cross-cutting areas

These aren't tied to one core area; they connect or support all of them.

### Goals & open items

The data source for the "one overview of everything still open" pain point. Built on the generic, UI-agnostic "open items" resource (see `overview.md`, API design principle).

| Feature | Description | Automation |
|---|---|---|
| Save goals | Save a target from any feature as an open item — e.g. a crafting target, a quest to reach, later dailies/weeklies. | Manual (choosing the goal), progress partly automatic |
| Open items overview | One overview of all open items across features, also as an overlay view. | Combination |

### Comfort & Focus

Support for players who find reading, focus, predictability or decisions hard — e.g. with dyslexia, ADHD or autism. What helps here helps everyone. Two parts: a foundation that is built into the design system and the Definition of Done from the start (expensive to retrofit), and features on top. All comfort settings are stored in the API as a profile, so they apply on desktop, overlay and mobile.

**Foundation (built in from the start)**

| Support | Helps with | Where it lives |
|---|---|---|
| Readable font option (e.g. Atkinson Hyperlegible, Lexend); no all-caps or italic body text | 📖 Reading | Design tokens |
| Adjustable font size, line and letter spacing | 📖 Reading | Design tokens (CSS variables) |
| Never color alone — always icon, shape or text | 📖 Reading, 🧩 Predictability | Definition of Done |
| Stable, predictable layouts | 🧩 Predictability | Definition of Done, component library |
| Reduced motion, no auto-playing animations | 🧩 Sensory | Definition of Done, design tokens |
| Short, literal language; clear button labels | 📖 Reading, 🧩 Predictability | Definition of Done |

**Features**

| Feature | Description | Helps with | Automation |
|---|---|---|---|
| Energy filter | Show only open items that match today's energy level (low / medium / high). | ⚡ Focus & energy | Manual (energy tag), filtering automatic |
| Focus mode | Show only the single next step instead of the whole list (e.g. "Next: gather 12× Iron Ore"). | ⚡ Focus & energy | Automatic (derived from goals) |
| Re-entry summary | On opening the app: last goal and the next step ("You stopped here"). | ⚡ Focus & energy | Automatic |
| Visible small wins | Check-off feedback and a "done today" counter. | ⚡ Focus & energy | Automatic |
| Fewer options | Filter options by your own criteria and hide the rest — no recommendation. | 🤔 Decisions | Manual criteria, filtering automatic |
| Compare two at a time | Comparison mode limited to two options. | 🤔 Decisions | Automatic |
| Park an option | Save an option for later instead of deciding now. | 🤔 Decisions | Manual |
| Calm mode | Low-stimulus theme: softer contrast peaks, no attention-grabbing badges. | 🧩 Sensory | Setting |
| Opt-in notifications | Notifications only on request, batched, never alarm-red unless truly urgent. | 🧩 Sensory | Setting |
| Break reminder | Optional reminder against hyperfocus; off by default. | ⚡ Focus & energy | Setting |
| Read aloud | Read quest and item texts aloud via the browser's built-in speech output (no external service). | 📖 Reading | Automatic |

## Backlog (not yet prioritized or detailed)

Ideas gathered during brainstorming, not yet prioritized. Entries marked **→ roadmap** have been pulled into the roadmap as part of the "💡 Quick wins" package.

| Feature | Description | Automation |
|---|---|---|
| Character builder / gear planning | Full build planning tool — target BiS, loadouts across jobs. Broader than the Core Area 1 comparison view above. | Combination (gear stats automatic, BiS target manual) |
| Event tracker | Overview of in-game events, seasonal events. | Automatic (official announcements) |
| Patch notes overview | Summary/overview of current patch notes. | Automatic (official patch notes) |
| Desynthesis / collectible tracker | Tracking desynthesis or collectible turn-ins. | Manual (inventory isn't public) |
| Achievement & title hunting list **→ roadmap** | Tracking achievement/title progress and goals. | Automatic (public via Lodestone) |
| Mount/minion collection checklist **→ roadmap** | Tracking which mounts/minions are still missing. | Automatic (public via Lodestone) |
| Relic weapon progress | Tracking relic weapon questline progress. | Manual |
| Wondrous Tails helper | Helper for the weekly Wondrous Tails minigame — own numbers/duties entered manually, odds calculated automatically. | Manual input, odds calculation automatic |
| Hunt-mark tracker | Tracking hunt marks/trains. | Combination (spawn info often community-shared, "done" manual) |
| Currency cap warnings **→ roadmap** | Warning before a capped currency overflows. | Manual |
| Housing planner | Full room/layout planning tool. Broader than the Core Area 1 comparison view above. | Manual |
| Gold Saucer tools | Triple Triad, MGP tracking, Chocobo racing helpers. | Mostly manual; track/card info automatic |
| Travel / teleport optimization | Suggesting the cheapest/fastest aetheryte route. | Automatic (aetheryte data is static) |
| Group/static coordination | Coordinating schedules/signups with a static or group. | Manual |
| Server status display | Showing official world/data-center status. | Automatic (official status page) |
| Multi-character dashboard | Overview across all of a player's characters. | Combination |
| Deep dungeon / field operations tracker | Tracking progress in deep dungeons or field operations. | Manual |
