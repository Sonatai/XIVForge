# XIVForge — Tech Stack

Which tools XIVForge is built with, why, and where to read more. The architecture behind these choices (API as single source of truth, no client-side persistence, ToS constraints) lives in [`overview.md`](./overview.md).

**Status legend:** ✅ in use from the start · 🧪 tentative, verified during implementation · 🔜 added when the related feature comes up · 🚫 deliberately not used

## At a glance

- **One language:** TypeScript everywhere (API, all clients, shared packages).
- **One UI codebase:** Desktop, overlay and mobile are all React + Vite. Only the outer shell differs.
- **One monorepo:** Nx, with thin apps and most code in shared packages.
- **One test tool:** Vitest across the whole repo.

| Client | Shell | Shared core |
|---|---|---|
| 🖥️ Desktop | Tauri 2, main window | React, Vite, `packages/ui`, `packages/shared`, TanStack Query, Zod |
| 🎮 Overlay | Tauri 2, **second window of the desktop app** | same |
| 📱 Mobile | PWA in the browser (Tauri 2 Android as fallback) | same |

## Repository structure

```
apps/
  api/         NestJS API
  desktop/     Tauri 2 app (main window + overlay window)
  web/         PWA for mobile
packages/
  ui/          Components, CSS Modules, SCSS themes/mixins, Radix
  shared/      DTOs, Zod schemas, shared error format, pure domain logic
```

Apps stay thin. Anything that more than one app needs lives in `packages/`.

## 🧱 Foundation

| Status | Tool | Purpose | Why | Docs |
|---|---|---|---|---|
| ✅ | TypeScript (strict) | Language | One language for API and clients; shared types without a codegen step. | [typescriptlang.org](https://www.typescriptlang.org/docs/) |
| ✅ | Node.js 26 LTS | Runtime | Current LTS line with long support. | [Node.js releases](https://nodejs.org/en/about/previous-releases) |
| ✅ | pnpm | Package manager | Fast, disk-efficient, works well with Nx workspaces. | [pnpm.io](https://pnpm.io/motivation) |
| ✅ | Nx | Monorepo tooling | API, clients and shared packages in one workspace; caching and affected-only builds/tests. | [nx.dev](https://nx.dev/docs) |

## 🖥️🎮📱 Clients

| Status | Tool | Purpose | Why | Docs |
|---|---|---|---|---|
| ✅ | React | UI library | Existing deep experience; the same code runs in every client. | [react.dev](https://react.dev) |
| ✅ | Vite | Dev server and bundler | Default bundler for Tauri; CSS Modules and SCSS work with almost no setup. | [vite.dev](https://vite.dev/guide/) |
| ✅ | Tauri 2 | Desktop shell | Small native shell around React. Supports multiple windows, so the overlay is a second window (always on top, transparent, no frame) of the same app: one install, one process. Each window is its own webview, so state is synced via Tauri events (see Client state below). | [v2.tauri.app](https://v2.tauri.app) · [Window customization](https://v2.tauri.app/learn/window-customization/) |
| 🔜 | Tauri global shortcut plugin | Overlay hotkeys | Show/hide the overlay without leaving the game. | [Global shortcut](https://v2.tauri.app/plugin/global-shortcut/) |
| ✅ | TanStack Query | Server state in the client | In-memory runtime cache for API data, plus loading/error states out of the box. Matches the "no persistence, runtime cache is fine" rule and the DoD's loading/error/empty states. | [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview) |
| ✅ | i18next + react-i18next | Translations | Multi-language from day one: no hard-coded UI text, English as source language, more languages later without refactoring. Mature, framework-agnostic core, plurals and interpolation built in. | [i18next](https://www.i18next.com/) · [react-i18next](https://react.i18next.com/) |
| ✅ | `Intl` (built into JS) | Number, date & list formatting | Locale-aware formatting without extra dependencies. | [MDN: Intl](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl) |
| 🔜 | Zustand | Client (UI) state | Tiny store without a provider, readable, also usable outside React (e.g. in Tauri event listeners). Added when the first feature needs real UI state. | [Zustand](https://zustand.docs.pmnd.rs/) |
| 🔜 | PWA via vite-plugin-pwa | Mobile client | Installable web app; reuses the full UI code, no app store, no second UI technology. Added when mobile work starts. | [vite-plugin-pwa](https://vite-pwa-org.netlify.app/guide/) · [MDN: PWAs](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps) |

**Client state rules**

| | 🔵 Server state | 🟣 Client state |
|---|---|---|
| What | Data from the API: recipes, goals, open items, settings | Pure UI state: selected character, open panels, filters, overlay visible |
| Tool | TanStack Query | Zustand |
| Lives | In memory, refetched from the API | In memory, per window |

1. **API data is never copied into a Zustand store.** One source per piece of data.
2. **No persistence middleware** (Zustand `persist`, `localStorage`). User settings such as the theme are stored in the API.
3. **Desktop ↔ overlay sync via Tauri events.** Each Tauri window has its own JavaScript memory. After a change, one window emits an event; the other refetches via TanStack Query or updates its UI state.

See also: [TanStack Query: server vs. client state](https://tanstack.com/query/latest/docs/framework/react/guides/does-this-replace-client-state) · [Tauri events](https://v2.tauri.app/develop/calling-frontend/)

**Mobile notes**

- A PWA needs **HTTPS** to be installable and to use a service worker. For self-hosted instances this means a reverse proxy with automatic certificates or a VPN with HTTPS (see Infra).
- Push notifications work for installed PWAs on Android; the API has to send them.
- Fallback: if a native capability is ever needed that a PWA can't provide, the same web app can be wrapped with **Tauri 2 Android**. React Native is not needed for that.

## 🌍 Internationalization (i18n)

**English first, multi-language from the start.** Only English ships at first, but everything is built so new languages are just new translation files.

| | Rule |
|---|---|
| 🔤 | **No hard-coded UI text.** Every user-facing string in the apps goes through `t('key')`. |
| 📁 | **Translations live in `packages/i18n`** (`locales/<lang>/<namespace>.json`), shared by desktop, overlay and web. English (`en`) is the source language; missing keys fall back to English. |
| 🏷️ | **Keys are namespaced by feature**, e.g. `crafting.tree.title`, `common.actions.retry`. |
| 🎨 | **`packages/ui` has no i18n dependency.** Library components get their text via props (with English defaults), so the library stays reusable. |
| 🔢 | **Numbers, dates, lists via `Intl`**, plurals via i18next — never string concatenation. |
| ❗ | **The API returns error codes, not user-facing text.** The UI translates codes (shared error format). |
| 🎮 | **Game data per language.** API endpoints take a `lang` parameter (default `en`); cached game data is stored per language. Available languages depend on XIVAPI. |
| ⚙️ | **The chosen language is a user setting** stored in the API (like the comfort profile). Default: system language if supported, else English. |

## 🎨 Design & styling (`packages/ui`)

| Status | Tool | Purpose | Why | Docs |
|---|---|---|---|---|
| ✅ | CSS Modules | Component-scoped styles | Class names never collide; JSX stays short and readable. | [Vite: CSS Modules](https://vite.dev/guide/features#css-modules) |
| ✅ | SCSS (`sass`) | Authoring helper | Theme maps, breakpoint mixins, derived colors. Combined with CSS Modules as `*.module.scss`. | [Sass docs](https://sass-lang.com/documentation/) · [Vite: pre-processors](https://vite.dev/guide/features#css-pre-processors) |
| ✅ | CSS custom properties | Design tokens and themes at runtime | Colors, spacing, typography defined once; themes switch at runtime. | [MDN: custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) |
| ✅ | Radix Primitives | Accessible building blocks | Dialogs, dropdowns, tabs etc. with keyboard, focus and screen-reader support, but no styling of their own. | [Radix Primitives](https://www.radix-ui.com/primitives/docs/overview/introduction) |
| ✅ | Storybook | Component catalog & design source of truth | Every component in all variants, themes and comfort settings, viewable without starting an app; a11y add-on checks contrast and keyboard. | [Storybook](https://storybook.js.org/docs) · [Nx Storybook](https://nx.dev/docs/technologies/test-tools/storybook/introduction) |
| 🔜 | Lucide (proposal) | Icon set | Large, consistent, React-friendly icon set. Final choice in the visual direction ticket. | [lucide.dev](https://lucide.dev/) |

### Reusable design library

`packages/ui` is built so it can be reused in other projects later:

- **No domain names or logic.** Components are generic (`Tree`, not `CraftingTree`); XIVForge-specific composition lives in the apps.
- **Two token layers.** Primitive tokens (palette, scale) and semantic tokens (surface, text, success, danger …). Another project brings its own palette; project-specific meaning (e.g. priority high → danger) is mapped in the app.
- **Comfort settings built in.** Readable font option, font scale, spacing, reduced motion and calm mode come with the library.
- **Built on demand.** Base building blocks go in right away; larger components only when a feature needs them.
- **Presentation only.** No API calls inside the library; data comes in via props.
- **Packaged independently.** Own package name, library build, React as peer dependency; an Nx module boundary rule keeps it from importing app code.

**Design workflow:** rough sketches in Excalidraw or on paper; the real design lives in code (tokens, components), with Storybook as the single source of truth. No separate design tool to keep in sync.

### Styling rules

1. **SCSS logic only in `packages/ui`.** Themes, mixins and functions live there; components import them.
2. **Components use CSS variables for colors** (`var(--color-bg)`), never SCSS variables. Only CSS variables can switch at runtime.
3. **Nesting at most 2 levels deep.**
4. **No loops or complex functions inside component styles.** That logic stays central.
5. **Never color alone** (from the Definition of Done): every color signal also has an icon, shape or text.

### Themes

Themes are defined once as an SCSS map and compiled into CSS variable blocks per theme. The client switches themes by setting `data-theme` on the root element.

```scss
// packages/ui/src/themes.scss
$themes: (
  light: (bg: #ffffff, text: #1a1a1a, priority-high: #d32f2f),
  dark:  (bg: #16161d, text: #eaeaea, priority-high: #ff6b6b),
);

@each $name, $colors in $themes {
  [data-theme='#{$name}'] {
    @each $key, $value in $colors {
      --color-#{$key}: #{$value};
    }
  }
}
```

```ts
document.documentElement.dataset.theme = 'dark';
```

Planned themes: ☀️ Light and 🌙 Dark (default follows `prefers-color-scheme`), ⬛ High contrast, 🎮 Overlay (semi-transparent, high contrast over the game). A semantic token like `--color-priority-high` keeps its meaning in every theme; only the exact shade adapts to the background.

## 🔌 API (`apps/api`)

| Status | Tool | Purpose | Why | Docs |
|---|---|---|---|---|
| ✅ | NestJS | API framework | Structured modules, DI, good testing support; TypeScript like the rest. | [docs.nestjs.com](https://docs.nestjs.com) |
| ✅ | Prisma | Database access | Typed queries and migrations. | [prisma.io](https://www.prisma.io/docs) |
| ✅ | PostgreSQL | Database | Strongly relational data, no licensing cost (see overview). | [postgresql.org](https://www.postgresql.org/docs/) |
| ✅ | @nestjs/swagger | API docs | Generated OpenAPI docs with a browser UI to try endpoints. | [NestJS OpenAPI](https://docs.nestjs.com/openapi/introduction) |
| 🧪 | nestjs-zod *(tentative)* | Zod schemas as Nest DTOs | `createZodDto(schema)` turns a Zod contract into a DTO class for request validation and Swagger; `.meta({ description, examples })` shows up in the OpenAPI docs. **To be verified when implementing the API skeleton** — if it doesn't hold up in practice, an alternative is chosen and documented. | [nestjs-zod](https://github.com/BenLorantfy/nestjs-zod) |

## 📦 Shared (`packages/shared`)

| Status | Tool | Purpose | Why | Docs |
|---|---|---|---|---|
| ✅ | Zod | Schemas and validation | One definition gives a TypeScript type **and** runtime validation, usable in API and clients. Especially important for external data from XIVAPI. | [zod.dev](https://zod.dev) |

## 🧪 Testing

| Status | Tool | Purpose | Why | Docs |
|---|---|---|---|---|
| ✅ | Vitest | Test runner for the whole repo | Native to Vite, fast, Jest-compatible API. Supported for NestJS (via SWC) and by Nx (`@nx/vitest`). | [vitest.dev](https://vitest.dev/guide/) · [NestJS + SWC/Vitest](https://docs.nestjs.com/recipes/swc) · [Nx Vitest](https://nx.dev/docs/technologies/test-tools/vitest/introduction) |
| ✅ | React Testing Library | Component tests | Tests components the way people use them (text, roles), which also checks basic accessibility. | [Testing Library](https://testing-library.com/docs/react-testing-library/intro/) |
| ✅ | Supertest | API tests over HTTP | Built into the NestJS testing setup. | [NestJS testing](https://docs.nestjs.com/fundamentals/testing) |
| ✅ | MSW (Mock Service Worker) | Mock XIVAPI | Tests run without internet and rate limits; XIVAPI error cases become testable. | [mswjs.io](https://mswjs.io/docs/) |
| 🔜 | Playwright | End-to-end tests | Once there are real UI flows to cover. | [playwright.dev](https://playwright.dev/docs/intro) |
| 🔜 | Testcontainers | API tests against a real PostgreSQL | Once Prisma queries get complex enough to need it. | [Testcontainers for Node](https://node.testcontainers.org) |

## 🧹 Code quality & workflow

| Status | Tool | Purpose | Why | Docs |
|---|---|---|---|---|
| ✅ | ESLint | Linting | Catches bugs and enforces conventions. | [eslint.org](https://eslint.org/docs/latest/) |
| ✅ | Prettier | Formatting | No formatting discussions, consistent diffs. | [prettier.io](https://prettier.io/docs/) |
| ✅ | Husky + lint-staged | Pre-commit checks | Lint and format run on staged files before each commit, so problems show up before CI. | [Husky](https://typicode.github.io/husky/) · [lint-staged](https://github.com/lint-staged/lint-staged) |
| ✅ | Conventional Commits | Commit message format | Consistent, scannable history (`feat:`, `fix:`, `docs:` …); enables changelogs later. | [conventionalcommits.org](https://www.conventionalcommits.org/en/v1.0.0/) |

## 🐳 Infra & CI

| Status | Tool | Purpose | Why | Docs |
|---|---|---|---|---|
| ✅ | Docker Compose | Self-hosted runtime | API, database and (later) the PWA as one `docker compose up`. | [Docker Compose](https://docs.docker.com/compose/) |
| ✅ | GitHub Actions | CI | Lint, type-check, test and build on every PR; lives next to the code and tickets. | [GitHub Actions](https://docs.github.com/en/actions) |
| ✅ | Dependabot | Dependency updates | Built into GitHub; opens PRs for outdated or vulnerable packages. | [Dependabot](https://docs.github.com/en/code-security/dependabot) |
| 🔜 | Caddy or Tailscale | HTTPS for the PWA | Caddy issues certificates automatically; Tailscale provides HTTPS inside a private VPN. Decided when mobile work starts. | [Caddy HTTPS](https://caddyserver.com/docs/automatic-https) · [Tailscale HTTPS](https://tailscale.com/kb/1153/enabling-https) |

## 🚫 Deliberately not used

| Tool | Reason |
|---|---|
| React Native | Mobile is a PWA that reuses the web UI. Tauri 2 Android is the fallback if native features are ever needed. |
| Tailwind CSS / shadcn/ui | Plain CSS skills are already there; long utility class strings in the markup are hard to read. Accessibility comes from Radix Primitives instead. |
| Jest | Vitest covers the whole repo; two test runners would add complexity. |
| Local database (SQLite etc.) | No client-side persistence by design; the API is the single source of truth. |
| Zustand `persist` / `localStorage` for settings | Same rule: settings are stored in the API, which also makes them available on every device. |
| Figma (for now) | Solo project: a separate design file would need constant syncing with the code. Sketches + Storybook instead; can be revisited if someone joins for design. |
| Redux / Redux Toolkit | Too much structure for the small amount of client state; Zustand covers it. |
| Anything that reads game memory | Hard ToS constraint (see overview). |

## Decision log

Short log of stack decisions. The full reasoning for the important ones is in the [ADRs](./adr/README.md).

| Date | Decision |
|---|---|
| 2026-12 | Test stack: Vitest + React Testing Library + Supertest + MSW instead of Jest. |
| 2026-12 | Styling: CSS Modules + SCSS + CSS variables + Radix Primitives instead of Tailwind + shadcn/ui. |
| 2026-12 | Mobile: PWA instead of React Native, so all clients share one UI codebase. |
| 2026-12 | Overlay: second window of the Tauri desktop app instead of a separate app. |
| 2026-12 | State: TanStack Query for server state, Zustand (later) for UI state, no client persistence; user settings stored in the API; windows sync via Tauri events. |
| 2026-12 | Design: `packages/ui` as a reusable design library; Storybook as design source of truth; sketches in Excalidraw/paper instead of Figma. |
| 2026-12 | Data: item names in English (code and docs are English too). |
| 2026-12 | i18n: multi-language ready from day one with i18next + `Intl`; English first; game data requested per language. |
