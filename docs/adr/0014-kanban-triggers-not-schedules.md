# ADR-0014: Kanban without sprints; triggers instead of schedules

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

Work happens in bursts and energy varies a lot. Time-based routines and deadlines quickly start to feel oppressive and lead to abandoned systems.

## ✅ Decision

We use a Kanban board without sprints, WIP limits (Ready 5, In progress 3 — raised from 2 on 2026-12-17), milestones without due dates, and rituals tied to triggers (a burst starts or ends, Ready is empty, a package is finished) instead of schedules. Every ritual can be skipped. Tickets carry an Energy field.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: Kanban + triggers | Fits burst-based work, nothing is ever overdue | Less external pressure |
| B: Scrum with sprints | Regular rhythm | Time-boxed commitments clash with variable energy |
| C: No process | No overhead | Easy to lose track after a pause |

## 🔀 Consequences

**🟢 Good**

- Easy re-entry after any pause (park notes)
- Always something doable, even on low-energy days

**🔴 Bad / trade-offs**

- No forecasting of dates

## 🔗 References

- docs/workflow.md
