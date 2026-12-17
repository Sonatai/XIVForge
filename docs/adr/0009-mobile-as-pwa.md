# ADR-0009: Mobile as PWA instead of React Native

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

Mobile is the third platform. React Native would mean a second UI technology without CSS, so components and design could not be shared with desktop and overlay.

## ✅ Decision

The mobile client is an installable web app (PWA, `apps/web`) built from the same React code and `packages/ui`. If a native capability is ever needed, the web app can be wrapped with Tauri 2 Android.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: PWA | Same components and design everywhere, no app store | Needs HTTPS; fewer native capabilities |
| B: React Native | Native UI and APIs | Second UI technology, no shared CSS/components |
| C: Tauri 2 Android | Native wrapper around the same web code | More build setup — kept as fallback |

## 🔀 Consequences

**🟢 Good**

- One UI codebase for all three clients
- Design library works unchanged on mobile

**🔴 Bad / trade-offs**

- Self-hosted instances need HTTPS for installation and service workers

## 🔗 References

- docs/tech-stack.md → Mobile notes
