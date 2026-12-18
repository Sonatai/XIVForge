# ♻️ XIVForge — Sourcing preference

> How the player chooses how materials are sourced: one default goal, marker goals and constraints. Builds on the MVP in stages; tracked in #64.

**Related:** [MVP](./mvp.md) · [Features](./features.md) · [Research: gil per hour](./research/gil-per-hour.md) · [Glossary](./glossary.md)

Every player has their own way of getting things done — some save gil, some save time. The **sourcing preference** describes that way. The player picks it once as their default in the settings; the app then uses it for every crafting tree. The MVP only uses a fixed default — see [`mvp.md` → Recipe pre-selection](./mvp.md#recipe-pre-selection) and [Stages](#stages).

The preference works on two levels:

| Level | Question | Example |
|---|---|---|
| 1️⃣ Recipe choice | Which recipe do I use for an item? | Steel Ingot via the Blacksmith or the Armorer recipe |
| 2️⃣ Acquisition | Do I craft, buy or gather a material? | Craft 6 Walnut Lumber myself or buy them for 219 gil each |

## Structure: default goal + marker goals + constraints

| Part | How many | Effect | Example |
|---|---|---|---|
| 🎯 **Default goal** — what to minimize | exactly **one** | Decides the pre-selection | "Best gil/time value, my gil per hour: 1.2M" |
| 🏆 **Marker goals** | **any number**, on/off | Only mark which option wins them — never change the pre-selection | "Fewest gil" + "fewest materials" |
| 🚧 **Constraints** — what to avoid | **any number**, on/off | Mark (or filter) options that break them | "No timed nodes" + "only my jobs" |
| ⚖️ Tie-break | fixed, not configurable | So the result is always the same for the same input | Fewest materials, then lowest recipe ID |

**Why marking instead of weighting:** weighting several goals into one score (e.g. 70 % gil, 30 % time) makes the result hard to explain. Instead, one goal decides the pre-selection — so "chosen because …" stays one sentence — and every other selected goal only adds a marker. The player sees side by side which option is best for what, and the decision stays with them.

Example (made up — the Steel Ingot recipes are too similar to show it) — default goal "fewest crafting steps", marker goals "fewest gil" and "fewest materials":

```
Recipes for: Example item
● A  Carpenter   3 steps   🏆 fewest steps      ← pre-selected (default goal)
○ B  Carpenter   4 steps   🏆 fewest gil
○ C  Blacksmith  4 steps   🏆 fewest materials
```

Markers only show where there are alternatives to choose from: when switching recipes (stage 1) and when choosing between buying and crafting (stage 2).

## Goals

| Goal | Measured by | Data | Stage |
|---|---|---|---|
| 🔢 Fewest crafting steps | Number of crafts | Recipes | MVP (fixed default) |
| 📦 Fewest materials | Total amount of materials | Recipes | 1 |
| 🧑‍🔧 Fewest different crafters | Number of crafter jobs involved | Recipes | 1 |
| 📉 Lowest required level | Highest crafter level in the tree | Recipes | 1 |
| ♻️ Fewest leftovers | Surplus from yields > 1 | Recipes | 1 |
| 💰 Fewest gil | Sum of purchase prices | Vendor prices (to verify in the XIVAPI spike), later market board | 2 |
| ⏱️ Least time | Estimated time to obtain all materials | Farm-time estimate (see below) | 3 |
| ⚖️ Best gil/time value | Gil spent + time × own gil per hour | Both of the above + own gil per hour | 3 |
| 🗺️ Fewest locations | Number of zones / teleports | Location data (🗺️ Location & NPC search) | later |

## Gil, time and the gil/time value

"Time" means: **how long it takes to obtain the materials** — gathering, waiting for timed nodes, travelling.

The gil/time value converts time into gil with the player's own rate:

> *Cost = gil spent + time × my gil per hour*

Example with 200k gil per hour: if farming a material takes 1 hour (worth 200k), farming is better than buying for more than 200k. If it takes 10 hours (worth 2M), buying is better for anything below 2M. With a rate of 0 this is the same as "fewest gil"; with a very high rate it is the same as "least time".

| Part | Source |
|---|---|
| 💰 **My gil per hour** | A number field in the settings (stored in the API). **Default: 1.2M** — the middle of the range for mid-game players and gatherers; the player overrides it with their own rate. Help text with a typical range, e.g. "200k – 5M, depending on activity". No per-activity presets — community values differ by a factor of 20 between activities and change with every patch. |
| ⏱️ **Farm time per material** | No ready-made data source. Estimated from static data (yield per gathering attempt, node type, spawn windows) plus default assumptions → 🟣 spike #65 before stage 3. |
| ✏️ Own estimate | Idea: the player can override the estimated farm time per material. |

## Constraints

| Constraint | Data | Stage |
|---|---|---|
| 🏪 No market board, vendors only | Vendor data | 2 |
| 🪙 No special currencies (scrips, tomestones) | Vendor/exchange data | 2 |
| ⚒️ Craft intermediates myself — never buy them | Recipes + vendor data | 2 |
| ⛏️ Gather base materials myself — never buy them | Gathering + vendor data | 2 |
| ⏳ No timed nodes | Node data (⚒️ Gathering routes & spawn timers) | 3 |
| 🎮 Only jobs and levels I have | Player-specific state (Lodestone) | 4 |
| 🎒 Use what I already have first | Inventory | 4 |

**Filter + indicator:**

| Part | How it works |
|---|---|
| 🔎 **Filter field** | The player selects any number of constraints (multi-select). Options that break a selected constraint are excluded from the result. |
| 🏷️ **Indicator per material** | Every material and crafting step shows why it was chosen this way — which goal and which constraints decided it (e.g. "🪙 buy — fewest gil" or "⛏️ gather — no market board"). |
| 🏆 **Markers on alternatives** | Where alternatives are shown (recipes, buy vs. craft), marker goals show which option wins them. |

All indicators share one badge language: 🏆 "wins goal X" · 🔎 "chosen because of constraint Y" — always icon + text, never color alone.

If the selected constraints exclude every option for a material, the player sees that no option fits and which constraint caused it.

## Stages

| Stage | Goals | Constraints | Settings | Needs |
|---|---|---|---|---|
| **MVP** | Fixed: fewest crafting steps (tie-break: fewest materials, then lowest recipe ID), level 1 only | — | — | Recipes |
| **1** | + fewest materials · crafters · level · leftovers | — | Settings menu: pick the default goal and marker goals; switch the recipe per item | Recipes |
| **2** | + fewest gil (level 2: buy vs. craft) | + no market board · no special currencies · craft myself · gather myself | — | Vendor prices, later market board |
| **3** | + least time · best gil/time value | + no timed nodes | + my gil per hour | 🟣 Farm-time spike #65, node data |
| **4** | — | + only my jobs · use what I have | — | Lodestone, inventory |
