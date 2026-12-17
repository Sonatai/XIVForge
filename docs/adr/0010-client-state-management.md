# ADR-0010: Client state: TanStack Query + Zustand, window sync via Tauri events

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

Clients hold API data in memory and some pure UI state. Mixing both in one store creates duplicate sources. Desktop and overlay windows have separate JavaScript memory.

## ✅ Decision

TanStack Query handles all server state. Zustand handles pure UI state, added once a feature needs it. API data is never copied into Zustand. Desktop and overlay sync via Tauri events: after a change, the other window refetches or updates its UI state.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: TanStack Query + Zustand | Clear split, small and readable | Two libraries |
| B: Redux Toolkit | One store for everything | More structure than needed; tempts duplicating server data |
| C: React Context only | No dependency | Gets messy with growing UI state |

## 🔀 Consequences

**🟢 Good**

- One source per piece of data
- Loading and error states come for free

**🔴 Bad / trade-offs**

- Cross-window sync must be implemented explicitly

## 🔗 References

- docs/tech-stack.md → Client state rules
