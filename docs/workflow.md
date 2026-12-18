# 🗂️ XIVForge — Workflow

> How work is planned and tracked in XIVForge. A reference to look things up in, not a rulebook.

**Where:** GitHub Project "XIVForge Development" (Kanban board, no sprints).
**Related:** [Definition of Done](./definition-of-done.md) · [Roadmap](./roadmap.md) · Git conventions (coming with the git conventions ticket)

---

## 🛟 Ground rules

- **Triggers, not schedules.** Nothing here is tied to a day or a time. No deadlines, no streaks, nothing is ever "overdue".
- **Everything can be skipped.** The rituals below are offers, not duties. A forgotten ritual is not a mistake.
- **Work happens in bursts.** A pause is just a pause, however long it is.
- **Parked is not failed.** Stopping halfway is normal; the park note makes coming back easy.
- **The park note is the one habit worth keeping.** Even a single word helps.

---

## ▶️ Start a burst (~2 min)

1. **Check ⏸️ Parked first.** Anything with a park note? Pick it up there.
2. **Otherwise: how much energy do I have?**
   - Low → open the 🪫 **Low Energy** view
   - Normal or high → open the 🗂️ **Board**
3. **Take one ticket from 🎯 Ready** and move it to 🔨 In progress.

## ⏹️ End a burst (~1 min)

- **Done?** → move to ✅ Done and set **Actual Effort**.
- **Not done?** → move to ⏸️ Parked and leave a park note (template below).

The same applies when a burst ends abruptly: the park note can be added later.

### ⏸️ Park note template

Copy into a ticket comment:

```markdown
📍 Where I stopped:
➡️ Next step:
🧠 What I had in mind:
```

Only 📍 or ➡️ is really needed. One line is enough.

---

## 🎯 Triggers, not schedules

| Trigger | Mini-ritual | Time |
|---|---|---|
| ▶️ A burst starts | See "Start a burst" | ~2 min |
| ⏹️ A burst ends | See "End a burst" | ~1 min |
| 🎯 Ready is (almost) empty | Pull 2–3 tickets from 📥 Backlog into 🎯 Ready — include at least one ⚡ ticket | ~3 min |
| 🏁 A package is finished (parent issue closed) | Open the 🏆 **Done** view and look at what got done 🎉 | as long as you like |
| 😵 The board feels chaotic | Tidy up: go through Parked, trim Ready to max. 5, close what's no longer needed | only when needed |

**Working with Claude:** saying "I'm starting" or "I'm stopping" is enough — Claude takes over the ritual (check Parked, suggest Ready tickets, write the park note).

---

## 🏷️ Ticket types

| Type | Use when … | Template |
|---|---|---|
| 🟢 **Feature** | Something a player can see or use | `feature.yml` |
| 🔵 **Task** | Technical or organizational work without direct player value (setup, refactoring, docs) | `task.yml` (+ 🧱 Dependencies) |
| 🔴 **Bug** | Something doesn't work as intended | `bug.yml` (+ 🐞 Reproduction) |
| 🟣 **Spike** | An open question that needs time-boxed investigation; the outcome can be "no" | `spike.yml` (+ 📄 Result) |

**Every template:** only 🎯 **Goal** and ✅ **Definition of Done** are required. 📋 Steps (checklist), 🧠 Context, ❓ Open questions and 🔗 References are optional. The [general Definition of Done](./definition-of-done.md) always applies on top and is never copied into tickets.

**Color rule:** only Type and Priority carry color. All other fields use gray chips with a colored emoji, so color keeps its meaning.

---

## 🧩 Fields

Set in the sidebar of an issue (or directly on the board).

| Field | Options | When |
|---|---|---|
| **Priority** | 🔴 High — important now, blocks other work · 🟡 Medium — normal, gets done when there's room · 🟢 Low — can wait, nice to have | When creating |
| **Estimated Effort** | 🐭 XS < 1 h · 🐰 S 1–2 h · 🐶 M about half a day · 🐴 L several days · 🐘 XL too big, split into sub-issues | When creating |
| **Actual Effort** | Same animals | Optional, when closing — compare with the estimate |
| **Energy** | ⚡ low — fine on tired days · ⚡⚡ medium — needs normal focus · ⚡⚡⚡ high — needs full focus | When creating |
| **Area** | 🖥️ Desktop · 🎮 Overlay · 📱 Mobile · 🔌 API · 📦 Shared · 🧱 Infra · 📝 Docs · 🎨 Design | Where the work lands |
| **Roadmap Area** | ⚒️ Crafting & Gathering · 🗺️ Quest & Location · ⚔️ Raid & Duty · 📅 Daily & Weekly · 🏗️ Foundation · 🎯 Goals & Open Items · 🧠 Comfort & Focus · 💡 Extras | Which part of the roadmap it belongs to |

---

## 🪜 Structure

```
Milestone        M001 🟦 Now  ·  M002 🟪 Next  ·  M003 ⬜ Later
 └─ Package      parent issue (🐘 XL), e.g. "⚒️ MVP: Crafting-tree resolver"
     └─ Ticket   sub-issue, max. 🐶 M
```

**Slicing rules**

1. **A package is a parent issue** with its sub-issues. Its progress bar shows how far it is.
2. **A sub-issue is max. 🐶 M.** Anything bigger gets split.
3. **Every sub-issue has a visible result** (a file, a screen, a passing test, a written answer).
4. **Every package has ⚡ tickets**, so there's always something for low-energy days.
5. **Unknowns become a 🟣 Spike** with a time box, before the work that depends on them.
6. **Sub-issues are created when a package is up next**, not far in advance. Until then the parent lists the planned steps.

Milestones have **no due dates** on purpose.

---

## 🗂️ Board columns

| Column | Meaning | Limit |
|---|---|---|
| 📥 **Backlog** | Everything that comes at some point. New tickets land here automatically. | — |
| 🎯 **Ready** | Up next. Small and chosen on purpose. | max. 5 |
| 🔨 **In progress** | Actively being worked on. | max. 3 |
| ⏸️ **Parked** | Paused, with a park note. | — |
| ✅ **Done** | Finished. Well done! | — |

**Why limits?** Few open things at once means less to keep in your head and less to decide when starting. Ready is the shortlist so you never have to choose from the whole backlog.

---

## 👀 Views

| View | Shows | Use it when … |
|---|---|---|
| 🗂️ **Board** | Kanban by status | Normal work |
| 🪫 **Low Energy** | Open ⚡ low tickets, grouped by status | Energy is low but you want to do something |
| 🧭 **Roadmap** | Packages grouped by milestone | Looking at the big picture |
| 🗺️ **Overview** | All open tickets grouped by Roadmap Area | Looking at one area |
| 🏆 **Done** | Finished tickets grouped by Roadmap Area, with estimated vs. actual effort | Seeing what you've achieved |

---

## 🤖 What happens automatically

| When … | GitHub … |
|---|---|
| An issue is created in the repo | adds it to the board in 📥 Backlog |
| A sub-issue is added to a parent | adds it to the board |
| A pull request is linked to a ticket | moves the ticket to 🔨 In progress |
| A pull request is merged | moves the ticket to ✅ Done |
| A ticket is closed | moves it to ✅ Done |
| A ticket is moved to ✅ Done | closes it |

---

## 🔄 Life of a ticket

1. **Create** via an issue template → lands in 📥 Backlog. Set Priority, Estimated Effort, Energy, Area, Roadmap Area.
2. **Plan:** move to 🎯 Ready when it's up soon.
3. **Start:** move to 🔨 In progress, create a branch (naming follows the git conventions).
4. **Work:** open a pull request that references the ticket (`Closes #<number>`).
5. **Pause?** → ⏸️ Parked with a park note.
6. **Document:** what you found or built goes where the [DoD](./definition-of-done.md#-where-documentation-goes) says — short is fine.
7. **Finish:** merge → ✅ Done. Set **Actual Effort** if you like.

---

## 🤝 Tickets that work for humans and Claude

- **Goal in one sentence.** What should be true afterwards?
- **Definition of Done as checkboxes.** Concrete and checkable.
- **Reference other tickets with `#number`** and files with their path (e.g. `docs/mvp.md`).
- **Decisions go into the ticket**, not only into chat: a short comment or an updated description.
- **Project documentation is in English**; ticket comments can be in any language.
