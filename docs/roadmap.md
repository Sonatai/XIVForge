# 🧭 XIVForge — Roadmap

> Why the roadmap looks the way it does. The live roadmap — packages, progress, sub-issues — is the GitHub Project "XIVForge Development", tab 🧭 **Roadmap**.

**Related:** [Features](./features.md) · [MVP](./mvp.md) · [Workflow](./workflow.md)

**Legend:** 🟣 = starts with a spike · package = parent issue with sub-issues

---

## 🧭 Principles

- **Features solve pain points. Foundations make platforms possible.** Platform work (overlay, mobile) is its own foundation package; feature-specific overlay and mobile views are sub-issues of each feature, added once the foundation exists.
- **Shell first, not feature islands.** Features are built inside a thin app shell, not as standalone screens (see [overview](./overview.md)).
- **No due dates.** Milestones describe order, not deadlines.
- **Sub-issues are created when a package is up next.** Until then, the parent issue lists the planned steps.

## 📏 Prioritization rules

1. **Pain points first:** crafting planning & comparisons → "where / from whom" → one overview of everything still open.
2. **Automatic before manual:** features that work without input take decisions off your plate; manual tracking costs energy.
3. **Dependencies:** what enables other features comes earlier.
4. **Reuse counts double:** features that bring building blocks (comparison table, map, goals) are worth more.

---

## M001 🟦 Now — Foundation & MVP

Order: **Project Setup → Design & Component Library → MVP**. The XIVAPI spike can run in parallel to the setup.

| Prio | Package | Issue | Why here |
|---|---|---|---|
| 1 | 🏗️ Project Setup | #3 | Monorepo, tooling, API and desktop skeletons, CI, Storybook |
| 2 | 🎨 Design & Component Library | #18 | Reusable design library incl. 🧠 comfort foundation — needed by every UI |
| 3 | ⚒️ MVP: Crafting-tree resolver | #19 | Pain point 1, fully automatic, proves the whole architecture end to end |

## M002 🟪 Next — Biggest pain points

| Prio | Package | Issue | Why here |
|---|---|---|---|
| 4 | ⚒️ Gear & housing comparison | #20 | Pain point 1 (comparisons). Brings the comparison table component. |
| 5 | 🗺️ Location & NPC search | #21 | Pain point 2. Fully automatic (static data). |
| 6 | 🗺️ Content unlock finder 🟣 | #22 | Pain point 2: which quest unlocks content X. |
| 7 | 🎯 Save goals | #23 | Data source for the overview; start of the generic "open items" resource. |
| 8 | 🧱 Overlay Foundation 🟣 | #24 | Second Tauri window, hotkey, window sync, overlay theme. |
| 9 | 📋 Open items overview | #25 | Pain point 3. Incl. overlay view as first real overlay content. |
| 10 | 🧠 Comfort & Focus | #26 | Energy filter, focus mode, re-entry summary, decision helpers … Needs saved goals. |

⚙️ **Settings & comfort profile in the API** is not a package of its own: it comes with the first package that needs it.

## M003 ⬜ Later

| Prio | Package | Issue | Why here |
|---|---|---|---|
| 11 | ⚒️ Gathering routes & spawn timers | #27 | Automatic, ideal for the overlay |
| 12 | 📅 Daily & weekly tasks | #28 | Manual, but fills the open items overview |
| 13 | 🗺️ Where am I in the story | #29 | Only a rough approximation via achievements |
| 14 | ⚒️ Cross-character & job goals + Lodestone 🟣 | #30 | Opens the door for automatic backlog features |
| 15 | 💡 Quick wins: collections & warnings | #31 | Small and automatic, after Lodestone |
| 16 | 🧱 Mobile Foundation | #32 | PWA, HTTPS, 🔐 auth — worth it once there's enough content |
| 17 | ⚔️ Raid & duty preparation 🟣 | #33 | Needs scoping first |
| 18 | 🚀 Public release | #34 | Self-hosting docs, installers, legal check |

💡 **Backlog:** everything else in [`features.md`](./features.md) stays there until it becomes important on its own.

🆕 **Not yet placed:** ⚒️ Sourcing preference #64 (with 🟣 farm-time spike #65) — builds on the MVP in stages; see [`sourcing-preference.md`](./sourcing-preference.md).

---

## 🔄 Keeping this up to date

- **Order or packages change** → update the tables here and the milestone of the parent issue.
- **A package is finished** → no change needed here; the Roadmap tab shows the progress.
- **A new idea** → into the backlog in `features.md` first, onto the roadmap only when it's prioritized.

## ❓ Open questions

| Question | Where |
|---|---|
| Gear comparison (4) before or after the content unlock finder (6)? | here |
| Which Comfort & Focus features first? | #26 |
| Merge strategy: squash or merge commit? | #5 |
| Breakpoints, CSS variable prefix | #37 |
| Design library package name | #47 |
| Where does the sourcing preference (#64) go on the roadmap? | here |

Loose ideas and questions without a ticket: [`open-points.md`](./open-points.md).

**Decided:** item names in English · design via sketches + code/Storybook (no Figma) · milestones named M001 / M002 / M003.
