# XIVForge — Feature List

Full feature list for XIVForge: the prioritized core areas first, then the unprioritized backlog. Each entry notes how much of it can be automatic (static/public data) versus manual (player-specific data) — see `overview.md` for why that split exists and why it runs through almost every feature here.

This is the single place this breakdown lives; `overview.md` only summarizes and links here, `mvp.md` defines what from this list is actually being built first.

## Core areas (priority order)

### 1. Crafting & Gathering

First feature area to be built. The dominant pain point isn't just "what do I need for recipe X" — it's the full decision overhead: comparing options before committing to a target, then working out the (often multi-level) material requirement once something is chosen.

| Feature | Description | Automation |
|---|---|---|
| Crafting-tree resolver | For a target item, recursively resolves the full bill of materials, including intermediate components that must themselves be crafted first (flagged as their own step). Reports the total quantity needed per material — not a diff against current inventory. | Automatic (recipe/item data); no inventory diff |
| Armor/weapon & housing comparison | Side-by-side display of the relevant values (stats for gear, price/materials for housing items) so options can be compared without manually gathering the numbers first. Deliberately no recommendation or scoring — the app lays the data out clearly, the decision stays with the player. Distinct from the bigger "Character builder / gear planning" and "Housing planner" backlog ideas below, which go further (full build/room planning) — this is just the comparison view. | Combination (stats/prices automatic where available, comparison manual) |
| Gathering routes & spawn timers | Shows node locations for a target material and the spawn-window timing, derived from the game's deterministic Eorzea clock — a pure client-side calculation, not stored or synced data. | Automatic (node locations are static data) |
| Cross-character/job goal tracking | Tracks crafting goals and progress across multiple characters/jobs. Lodestone profile as an automatic baseline, manual correction on top. | Combination (Lodestone baseline automatic, rest manual) |

Market-price comparison (e.g. via Universalis) is intentionally deferred — not part of this area for now.

### 2. Quest / location finder

For both the main scenario and side/collection quests.

| Feature | Description | Automation |
|---|---|---|
| Location/NPC database & search | Searchable database of quest givers, NPCs, gathering nodes etc., with an optional interactive map — this is static world data, the same category fan wikis already show. Map graphics themselves are Square Enix assets — common practice in the fan-tool scene, but worth a quick look as a copyright (not ToS) consideration before release. | Automatic |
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

## Backlog (not yet prioritized or detailed)

Ideas gathered during brainstorming, not yet pulled into the roadmap above.

| Feature | Description | Automation |
|---|---|---|
| Character builder / gear planning | Full build planning tool — target BiS, loadouts across jobs. Broader than the Core Area 1 comparison view above. | Combination (gear stats automatic, BiS target manual) |
| Event tracker | Overview of in-game events, seasonal events. | Automatic (official announcements) |
| Patch notes overview | Summary/overview of current patch notes. | Automatic (official patch notes) |
| Desynthesis / collectible tracker | Tracking desynthesis or collectible turn-ins. | Manual (inventory isn't public) |
| Achievement & title hunting list | Tracking achievement/title progress and goals. | Automatic (public via Lodestone) |
| Mount/minion collection checklist | Tracking which mounts/minions are still missing. | Automatic (public via Lodestone) |
| Relic weapon progress | Tracking relic weapon questline progress. | Manual |
| Wondrous Tails helper | Helper for the weekly Wondrous Tails minigame — own numbers/duties entered manually, odds calculated automatically. | Manual input, odds calculation automatic |
| Hunt-mark tracker | Tracking hunt marks/trains. | Combination (spawn info often community-shared, "done" manual) |
| Currency cap warnings | Warning before a capped currency overflows. | Manual |
| Housing planner | Full room/layout planning tool. Broader than the Core Area 1 comparison view above. | Manual |
| Gold Saucer tools | Triple Triad, MGP tracking, Chocobo racing helpers. | Mostly manual; track/card info automatic |
| Travel / teleport optimization | Suggesting the cheapest/fastest aetheryte route. | Automatic (aetheryte data is static) |
| Group/static coordination | Coordinating schedules/signups with a static or group. | Manual |
| Server status display | Showing official world/data-center status. | Automatic (official status page) |
| Multi-character dashboard | Overview across all of a player's characters. | Combination |
| Deep dungeon / field operations tracker | Tracking progress in deep dungeons or field operations. | Manual |
