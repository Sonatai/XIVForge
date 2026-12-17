# ADR-0002: Nx monorepo with pnpm

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

API, desktop app (incl. overlay window), web app and shared packages share types, UI components and tooling. Separate repositories would need versioned packages and synchronized releases for every shared change.

## ✅ Decision

We use one Nx monorepo (`apps/`, `packages/`) with pnpm as package manager.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: Nx monorepo + pnpm | Shared code without publishing, caching, affected-only builds/tests, module boundary rules | Nx itself has a learning curve and configuration |
| B: Multiple repositories | Clear separation | Shared changes need versioning and coordinated releases |
| C: Plain pnpm workspaces | Simpler | No task caching, no affected logic, no boundary rules |

## 🔀 Consequences

**🟢 Good**

- A change to a shared package is visible in all apps immediately
- CI only runs what's affected
- Module boundaries can be enforced (e.g. `packages/ui` must not import app code)

**🔴 Bad / trade-offs**

- Nx configuration and upgrades need some care

## 🔗 References

- docs/tech-stack.md → Foundation
- https://nx.dev/docs
