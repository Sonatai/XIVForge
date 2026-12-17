# ADR-0006: UI-agnostic API resources and shared DTOs

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

Three clients compose views differently. Designing endpoints per screen would tie the API to one UI and multiply endpoints per client.

## ✅ Decision

API resources describe data, not screens. Cross-feature open items use one generic, type/feature-tagged resource. DTOs are Zod schemas in `packages/shared`, shared by all clients — client-specific endpoints only when a measured need shows up.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: UI-agnostic resources + shared DTOs | One API for all clients, UI can change without API changes | Clients may compose data themselves |
| B: Endpoints per screen/client | Exactly tailored payloads | API grows with every UI change, three parallel shapes |

## 🔀 Consequences

**🟢 Good**

- UI layout decisions (e.g. one combined overview vs. separate lists) never require API changes
- One contract, validated at runtime with Zod

**🔴 Bad / trade-offs**

- Some payloads may be larger than strictly needed for one view

## 🔗 References

- docs/overview.md → API design principle
