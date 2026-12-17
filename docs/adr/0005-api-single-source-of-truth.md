# ADR-0005: API as single source of truth, no client-side persistence

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

Desktop, overlay and mobile all show the same data. Local databases or caches on each client would create second copies that drift apart and need syncing.

## ✅ Decision

The API is the only place where data is stored. Clients persist nothing to disk — no SQLite, no `localStorage`, no Zustand `persist`. Holding data in memory at runtime (e.g. TanStack Query cache) is fine. User settings (theme, comfort profile, overlay position) are stored in the API as well.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: API only, no client persistence | One source of truth, no sync logic, settings follow the user to every device | App needs the API to be reachable |
| B: Local DB per client + sync | Works offline | Sync conflicts, duplicate logic, more code |

## 🔀 Consequences

**🟢 Good**

- No sync logic, no drifting copies
- Settings automatically apply on desktop, overlay and mobile

**🔴 Bad / trade-offs**

- The backend is required from day one, even for desktop only
- No offline mode

## 🔗 References

- docs/overview.md → Architecture, Client state & window sync
