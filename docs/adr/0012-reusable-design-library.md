# ADR-0012: `packages/ui` as reusable design library; Storybook as design source of truth

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

XIVForge needs a consistent UI across three clients, and a good component library is valuable beyond this project. As a solo project, a separate design tool (Figma) would need constant syncing with the code.

## ✅ Decision

`packages/ui` is a project-agnostic design library: no XIVForge domain names or logic, primitive + semantic tokens, built-in comfort settings, packaged independently. Storybook is the single source of truth for the design. Layouts are sketched roughly in Excalidraw or on paper.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: Reusable library + Storybook + sketches | One source of truth, reusable, no sync effort | Visual exploration happens in code |
| B: App-specific components + Figma | Rich visual design tool | Double maintenance, components tied to XIVForge |

## 🔀 Consequences

**🟢 Good**

- Library can be reused in other projects
- Design always matches the code
- Comfort features available everywhere

**🔴 Bad / trade-offs**

- Requires discipline to keep domain logic out of the library

## 🔗 References

- docs/tech-stack.md → Reusable design library
- docs/features.md → Comfort & Focus
