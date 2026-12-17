# ADR-0015: English for code, documentation and game data

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

Code is written in English. Mixing languages across code, docs and data makes naming inconsistent and harder to search. XIVAPI provides item names in several languages.

## ✅ Decision

Code, project documentation and game data (e.g. item names) are in English. Ticket comments and chat can be in any language.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: English everywhere | Consistent naming, searchable, ready for a public release | Not the native language |
| B: German data/docs | Native language | Mixed naming between code and data |

## 🔀 Consequences

**🟢 Good**

- Names match between code, data and docs
- Ready for other contributors

**🔴 Bad / trade-offs**

- Localization of the UI is a separate topic for later

## 🔗 References

- docs/overview.md
- docs/mvp.md
