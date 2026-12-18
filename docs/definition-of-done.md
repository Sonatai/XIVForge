# XIVForge — Definition of Done

These criteria apply to **every ticket automatically**. They are not copied into tickets. A ticket's own ✅ Definition of Done field only lists what is specific to that ticket.

Criteria marked with an "applies from" milestone only become active once that foundation exists — a rule that can't be met yet shouldn't block anything.

## General criteria

| | Category | Criterion | Applies from |
|---|---|---|---|
| 🧹 | Code quality | Lint and format pass (ESLint/Prettier), TypeScript strict with no errors | Nx workspace setup |
| 🧪 | Tests | New domain logic (e.g. the crafting-tree resolver in the API) and logic in `packages/shared` has unit tests | First feature |
| 🧪 | Tests | A bug fix comes with a test that covers the bug, so it can't silently come back | First bug |
| 🔌 | API | Endpoints use the shared DTOs from `packages/shared`; errors follow the shared error format | Backend setup |
| 🎨 | UI/UX | Loading, error and empty states exist — not only the "everything works" case | First UI |
| 🎨 | UI/UX | Information is never conveyed by color alone (always color + text or icon), readable contrast, keyboard-operable | First UI |
| 🧠 | Comfort | Respects reduced motion (`prefers-reduced-motion` and the app setting); no auto-playing animations | First UI |
| 🧠 | Comfort | Layout is stable and predictable: elements don't jump, the same things stay in the same place | First UI |
| 🧠 | Comfort | Text is short and literal: clear button labels, no vague wording, no all-caps or italic body text | First UI |
| 🌍 | i18n | No hard-coded user-facing text: all UI strings via translation keys (English source); numbers and dates via `Intl` | i18n setup |
| 🧠 | Comfort | Fonts, sizes and spacing only via design tokens, so comfort settings apply everywhere | Component library |
| 🎨 | UI/UX | New or changed components in `packages/ui` have a Storybook story and contain no XIVForge domain logic | Storybook setup |
| 🎨 | UI/UX | The overlay never blocks game input | Overlay phase |
| 📜 | ToS | No new data source without a ToS check; no memory reading, ever | Always |
| 📝 | Docs | Research is documented: findings in the ticket; anything with lasting value in `docs/research/<topic>.md` (or a topic doc such as `docs/xivapi.md`), linked from the ticket | Always |
| 📝 | Docs | New or changed user-facing features have a user guide page in `docs/user-guide/<feature>.md` (what it does, how to use it) | First user-facing feature |
| 📝 | Docs | Exported functions, components, hooks and services have TSDoc: what and why, parameters, return value, an example if not obvious. Inline comments explain *why*, not *what* | First code |
| 📝 | Docs | API endpoints and every contract property have a description in Swagger | Backend setup |
| 📝 | Docs | Affected docs are updated (overview, features, mvp, tech-stack, roadmap, workflow); new decisions → ADR; new terms → glossary | Always |
| 🔀 | Git | Merged into `main` via pull request; the PR is linked to the ticket | First code |

Background for the 🧠 rows: [`features.md`](./features.md), section Comfort & Focus.

## 📝 Where documentation goes

| What happened | Document it in … |
|---|---|
| 🔍 Researched something (spike, how an API works, a library comparison) | The ticket; lasting knowledge in `docs/research/<topic>.md` or a topic doc |
| ✨ Built or changed a user-facing feature | `docs/user-guide/<feature>.md` |
| 🧑‍💻 Wrote code | TSDoc in the code |
| 🔌 Added or changed an endpoint | Swagger descriptions (contract `.meta()`) |
| 🧭 Made an architecture or tooling decision | A new ADR in `docs/adr/` |
| 📖 Introduced a new term | `docs/glossary.md` |
| 💡 Had an idea or found an open question without a ticket | `docs/open-points.md` |

**Short is fine.** A few bullet points count as documentation. The goal is that future-you (and Claude) can pick things up without re-researching.

## Exceptions by ticket type

- **🟣 Spike:** exempt from the code criteria (🧹 🧪 🔌 🎨 🔀). Only 📜 and 📝 apply, plus the spike's own DoD: the guiding question is answered (a "no, that doesn't work" counts) and the result is documented in the ticket.

## Why there's no coverage percentage

A fixed coverage target (e.g. "80 %") tends to produce tests written for the number instead of for the parts that matter, and on low-energy days it turns into a hurdle that keeps otherwise finished work from being closed. The two test rules above cover what's actually important. A coverage threshold can be added later — e.g. only for the crafting-tree resolver and `packages/shared` — once there's enough code there for it to mean something.
