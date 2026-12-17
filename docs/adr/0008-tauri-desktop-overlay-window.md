# ADR-0008: Tauri 2 for desktop; overlay as second window

| | |
|---|---|
| **Status** | ✅ Accepted |
| **Date** | 2026-12-17 |
| **Ticket** | #16 |

## 🧭 Context

The desktop app and the in-game overlay both need a native shell around the React UI. The overlay needs a transparent, always-on-top, click-through window next to a demanding game.

## ✅ Decision

We use Tauri 2 for the desktop app. The overlay is a second window of the same Tauri app, not a separate app.

## ⚖️ Options considered

| Option | 🟢 Pro | 🔴 Con |
|---|---|---|
| A: Tauri 2, overlay as second window | Small footprint, native window features, one install | Each window is its own webview — state must be synced via events |
| B: Electron | Mature ecosystem | Much larger memory footprint next to a game |
| C: Separate overlay app | Full isolation | Two installs, two release pipelines |

## 🔀 Consequences

**🟢 Good**

- One install, one process, shared code
- Native overlay features (transparent, always on top, click-through)

**🔴 Bad / trade-offs**

- Windows don't share memory; sync needs Tauri events (see ADR-0010)
- Overlay only works with FFXIV in borderless window mode

## 🔗 References

- docs/tech-stack.md → Clients
- https://v2.tauri.app
