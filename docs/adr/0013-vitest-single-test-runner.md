# ADR-0013: Vitest as the single test runner

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

The monorepo contains React apps, a NestJS API and shared packages. Two test runners would mean two configurations and two APIs.

## ✅ Decision

We use Vitest everywhere, with React Testing Library for components, Supertest for API tests and MSW to mock XIVAPI.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: Vitest everywhere | Fast, Vite-native, Jest-compatible API, supported by NestJS and Nx | NestJS needs SWC for decorators |
| B: Jest | Long-time NestJS default | Slower, friction with ES modules |
| C: Jest for API, Vitest for UI | Each tool's default | Two runners, two configs |

## 🔀 Consequences

**🟢 Good**

- One test setup across the repo
- Tests run without internet thanks to MSW

**🔴 Bad / trade-offs**

- NestJS setup needs the SWC plugin

## 🔗 References

- docs/tech-stack.md → Testing
