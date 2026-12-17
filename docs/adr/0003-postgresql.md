# ADR-0003: PostgreSQL as database

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

The data is strongly relational: recipes ↔ ingredients, characters ↔ jobs, quests ↔ NPCs ↔ locations. Later, other players run their own instance, so licensing and resource limits matter.

## ✅ Decision

We use PostgreSQL, accessed through Prisma.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: PostgreSQL | Relational, mature, free, no size limits, great Prisma support | Needs a running server (handled by Docker) |
| B: MongoDB | Flexible schema | Relational data becomes awkward to query and keep consistent |
| C: MS SQL | Strong tooling | Licensing and size/resource caps for self-hosters |

## 🔀 Consequences

**🟢 Good**

- Relational queries (e.g. recursive crafting trees) are natural
- No licensing questions for self-hosting

**🔴 Bad / trade-offs**

- One more container to run locally

## 🔗 References

- docs/overview.md → Architecture
