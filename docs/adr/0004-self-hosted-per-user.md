# ADR-0004: Self-hosted per user via Docker

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

XIVForge is built for personal use first and may later be released to other players. A central server would mean hosting costs, operations and responsibility for other people's data.

## ✅ Decision

Every user runs their own backend instance (own PC, NAS or VPS) via Docker Compose. There is no central server operated by this project.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: Self-hosted per user | No hosting costs or ops, users keep their own data | Setup effort for users; remote access needs VPN/HTTPS |
| B: Central server | Zero setup for users | Hosting costs, operations, data protection responsibility |

## 🔀 Consequences

**🟢 Good**

- No servers to operate
- Each user's data stays with them

**🔴 Bad / trade-offs**

- Mobile access away from home needs a VPN or HTTPS setup (Mobile Foundation)
- Self-hosting needs good documentation before a public release

## 🔗 References

- docs/overview.md → Target audience & distribution
