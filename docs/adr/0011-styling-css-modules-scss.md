# ADR-0011: Styling: CSS Modules + SCSS + CSS variables + Radix Primitives

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

Solid CSS skills already exist. Utility class strings (Tailwind) make markup long and hard to scan. Accessible behavior (focus, keyboard, screen readers) for dialogs, menus etc. should not be built by hand.

## ✅ Decision

Components use CSS Modules written in SCSS (`*.module.scss`). Design tokens and themes are CSS variables, generated from SCSS maps. Accessible behavior comes from unstyled Radix Primitives.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: CSS Modules + SCSS + CSS vars + Radix | Readable markup, plain CSS skills, runtime themes, accessible primitives | More CSS files |
| B: Tailwind + shadcn/ui | Fast to write, ready-made components | Long class strings, second styling language |
| C: Plain CSS Modules | No preprocessor | Themes and breakpoints need more boilerplate |

## 🔀 Consequences

**🟢 Good**

- Short, readable JSX
- Themes switch at runtime via `data-theme`
- Accessibility from proven primitives

**🔴 Bad / trade-offs**

- SCSS adds a build dependency

## 🔗 References

- docs/tech-stack.md → Design & styling
