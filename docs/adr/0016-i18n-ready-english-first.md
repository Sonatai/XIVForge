# ADR-0016: Multi-language ready from day one, English first

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

XIVForge should be usable in several languages, but the first version only needs English. Retrofitting i18n later means pulling every hard-coded string out of the code and reworking the game-data cache and data model. FFXIV and XIVAPI already provide game data in several languages. Refines [ADR-0015](./0015-english-for-code-docs-data.md), which keeps code and docs in English.

## ✅ Decision

The apps are i18n-ready from the start, with English as the only language at first:

- All user-facing UI text goes through i18next (`t('key')`); translations live in `packages/i18n`, English is the source language.
- Numbers, dates and lists are formatted with `Intl`.
- The API returns error codes, not user-facing text; the UI translates them.
- API endpoints for game data take a `lang` parameter (default `en`); cached game data is stored per language.
- The chosen language is a user setting stored in the API.
- `packages/ui` has no i18n dependency; components receive text via props, so the library stays reusable.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: i18n-ready from day one | New languages = new translation files; no refactoring later | Slightly more effort per string (keys instead of literals) |
| B: English only, add i18n later | Fastest start | Large refactoring of UI text, cache and data model later |

## 🔀 Consequences

**🟢 Good**

- Adding a language later needs no code changes, only translations
- Game data and UI can switch language together
- Fits Comfort & Focus: everyone can use the app in their own language

**🔴 Bad / trade-offs**

- Every UI string needs a key, also in early prototypes
- Translation files need to be kept complete once more languages exist

**🔜 Follow-up**

- i18n setup ticket in Project Setup
- Language parameter in the XIVAPI client & cache and the MVP endpoints

## 🔗 References

- docs/tech-stack.md → Internationalization
- https://www.i18next.com/
- https://react.i18next.com/
