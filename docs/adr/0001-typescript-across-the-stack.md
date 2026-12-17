# ADR-0001: TypeScript across the whole stack

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

XIVForge has an API plus three clients (desktop, overlay, mobile). The backend was first planned in C#, the clients in TypeScript. That split means two languages, two toolchains and a code-generation step to keep API and client types in sync. There was no hard technical reason for a different backend language.

## ✅ Decision

We use TypeScript (strict) for the API, all clients and all shared packages.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: TypeScript everywhere | One language, shared types without codegen, existing deep React/TS experience | Node backend performance below .NET for heavy workloads (not relevant here) |
| B: C# backend + TS clients | Strong backend ecosystem | Two languages, type sync via codegen, more context switching |

## 🔀 Consequences

**🟢 Good**

- API and clients import the same types and schemas directly
- One toolchain for lint, format, test and build
- Lower mental load when switching between API and UI

**🔴 Bad / trade-offs**

- Backend is bound to the Node ecosystem

## 🔗 References

- docs/overview.md → Architecture
- docs/tech-stack.md
