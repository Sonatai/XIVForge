# ADR-0007: No game-memory reading; static data sources only

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

Square Enix's User Agreement prohibits third-party software that intercepts, mines or modifies game data, and enforcement has tightened since 2025. XIVForge may be released to other players later.

## ✅ Decision

XIVForge never reads the game's memory or network traffic. It only uses static, community-established data sources (e.g. XIVAPI) and public data (Lodestone). Player-specific state is entered manually or approximated from public data. Every new data source gets a ToS check first.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: Static data only | ToS-safe, safe to distribute | Player state must be entered manually |
| B: Memory reading / plugins | Fully automatic tracking | Violates the ToS; risk of bans and legal action |

## 🔀 Consequences

**🟢 Good**

- Safe for the user's account and for a public release

**🔴 Bad / trade-offs**

- Some tracking stays manual (quests, dailies, inventory)

## 🔗 References

- docs/overview.md → Guiding principle: ToS compliance
- docs/definition-of-done.md
