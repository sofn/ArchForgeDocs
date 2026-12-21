# C-end Web (ArchForgeWeb)

ArchForgeWeb is the consumer-facing **React Router + shadcn/ui** client for ArchForge. It talks only to `server-web` (`:8081`) through a built-in same-origin Node 22 HttpOnly BFF and covers i18n, Sa-Token authentication, articles, interactive data tables, Markdown authoring, dashboards, and Playwright E2E tests.

## Tech Stack

| Category | Technology | Version | Purpose |
|----------|------------|---------|---------|
| Routing | React Router | 7.18.8 | Locale-prefixed routes (`/en`, `/zh`), lazy route code-splitting & guards |
| UI | React + shadcn/ui (Radix UI) | React 19.2.8 | Accessible UI primitives, Lucide icons, Sonner toasts |
| Styling | Tailwind CSS | 4.3.5 | Utility-first CSS with light/dark theme tokens |
| State | Zustand | 5.1.0 | Client auth indicator (`useAuthStore`) & persisted UI preferences (`usePreferencesStore`) |
| Server Data | TanStack Query + `openapi-fetch` | 5.101.4 | Caching, mutations & OpenAPI schema-typed requests |
| Tables | TanStack Table | 8.21.3 | Reusable `<DataTable />` (sorting, search filter, column visibility, pagination) |
| Forms | React Hook Form + Zod | RHF 7.85 / Zod 4.6 | Schema-validated forms (auth, change password, Markdown studio) |
| Auth & BFF | Node 22 BFF + Sa-Token (`StpWebUtil`) | 1.46.0 | HttpOnly cookie auth (`/api/auth/*` + `/api/proxy/*`) + per-request Nonce CSP |
| Markdown | react-markdown + remark-gfm + rehype-highlight | 10.1.0 | Editorial Markdown rendering with syntax highlighting & copy-code button |
| Build & Test | Vite 8 + Turborepo + Vitest + Playwright | Vite 8.2.6 | Fast builds (~1s), unit tests & E2E verification |

## Project Structure

```
apps/web/
├── index.html                  # SPA shell with __CSP_NONCE__ theme bootstrap (zero FOUC)
├── vite.config.ts              # Vite 8 + React + Tailwind v4 + dev BFF/CSP middleware plugin
├── src/
│   ├── main.tsx                # App root (QueryProvider + TooltipProvider + RouterProvider + Toaster)
│   ├── router.tsx              # React Router v7 routes (/:locale, AuthLayout, AppLayout, ProtectedRoute)
│   ├── server/                 # Node 22 HttpOnly BFF + Nonce CSP + static/SPA server (dev & prod)
│   ├── stores/                 # Zustand stores: authStore.ts, preferencesStore.ts
│   ├── pages/                  # Home, Articles, ArticleDetail, MyArticles, Write, Notifications, Profile, ChangePassword, Auth
│   ├── components/             # ui/ (shadcn/ui Radix atoms), shared/ (DataTable, ArticleCard, Markdown…), layout/, providers/, theme/, boundaries/
│   ├── lib/                    # i18n/, http/, api/, query/, validation/, bots.ts, routes.ts
│   ├── styles/globals.css      # Tailwind v4 design tokens & Markdown typography
│   └── types/                  # GENERATED schema.d.ts + enums.generated.ts
├── messages/
│   ├── en.json                 # English translations
│   └── zh.json                 # Chinese translations
├── e2e/                        # Playwright E2E tests (home, articles, auth, locale, csp)
└── package.json
```

## Features

### Authentication, BFF & CSP Security

- **HttpOnly BFF cookies**: Node BFF routes (`/api/auth/login`, `/api/auth/register`, `/api/auth/logout`, `/api/auth/refresh`) run inside both Vite dev middleware and the production Node 22 server (`dist-server/server/index.js`). Tokens are exchanged for `HttpOnly; SameSite=Lax` (and HTTPS `Secure`) cookies and are **never** stored in `localStorage` or Zustand (`hasSession` is the only readable indicator).
- **Same-origin API proxy**: browser calls go through `/api/proxy/[...path]`, which strictly normalizes paths to the `web/` prefix allowlist (blocking auth endpoints and upstream redirects), allowlists the upstream auth header (`Authorization` / `satoken`), performs per-`refreshToken`-digest single-flight refresh (never shared across users), enforces same-origin `Origin` / `Sec-Fetch-Site` CSRF checks on mutations, and applies memory-bounded rate limits (`TRUSTED_PROXY_HOPS`).
- **Nonce CSP & HSTS**: both the Vite dev plugin and production Node server generate a per-request cryptographic nonce injected into `index.html`, enforcing `script-src 'self' 'nonce-…' 'strict-dynamic'` and `connect-src 'self'` (zero `unsafe-inline`/`unsafe-eval` in production), plus production `Strict-Transport-Security`.
- **On-demand revalidation (`/api/revalidate`)**: authenticates via `Authorization: Bearer <REVALIDATE_SECRET>` or `X-Revalidate-Secret` header using constant-time comparison (query-string secrets are rejected).
- **AI training bot fence**: blocks training crawlers at the Node edge with 403 (`src/lib/bots.ts`) while keeping search/referral bots allowed.
- **Route guards**: both the Node server and React Router `<ProtectedRoute />` redirect unauthenticated access on private pages (`/{locale}/articles/me`, `/write`, `/profile`, `/notifications`, `/change-password`) to `/{locale}/login`.

### Internationalization

- Default locale: **English (`en`)**; supported locales: `en`, `zh`.
- Locale-prefixed URLs (`/en/...`, `/zh/...`); `GET /` redirects to `/en` (or `/zh` per `Accept-Language`).
- Translation catalogs live in `apps/web/messages/{en,zh}.json` via `src/lib/i18n/index.ts`.

### Workspace, Articles & Data Tables

- **Dashboard** (`/:locale`): Hero banner with time-based greeting, live TanStack Query metrics, quick actions, featured articles, system notices, and signed-in user's recent activity.
- **Articles Discovery** (`/:locale/articles`): Category filter pills, keyword search, pagination, and a Zustand-persisted **Grid / TanStack Table** view toggle.
- **Article Reader** (`/:locale/articles/:slug`): Reading progress bar, estimated reading time, Markdown rendering with syntax highlighting and copy-code buttons, and share/copy-link actions.
- **My Articles Studio** (`/:locale/articles/me`): TanStack Table management (sorting, search filter, column visibility, draft vs published badges) + Grid view toggle.
- **Write Article Studio** (`/:locale/write`): React Hook Form + Zod validated Markdown studio with **Split / Write / Preview** modes (persisted in Zustand), formatting toolbar, cover drag/drop upload (blocking SVG), and inline image insertion.
- **Notifications & Operation Logs** (`/:locale/notifications`): Tabbed view combining system notices and a filterable, sortable TanStack Table of personal operation logs.
- **Profile & Security** (`/:locale/profile`, `/:locale/change-password`): Account hub, avatar upload demo, and change-password form with live 4-level strength meter.

## API Base

The Node BFF talks to `server-web` (default `http://localhost:8081`).

```text
# apps/web/.env.local
API_BASE_URL=http://localhost:8081
```

C-end (`:8081`) errors use RFC 9457 `ProblemDetail`; success responses wrap `{code, message, data}`.

## Available Scripts

```bash
pnpm dev                          # Start Vite 8 dev server + HttpOnly BFF (port 3000)
pnpm build                        # Build client bundle (dist/) + Node BFF server (dist-server/)
pnpm --filter @archforge/web start # Start production Node server (port 3000)
pnpm typecheck                    # TypeScript check (client + server)
pnpm lint                         # ESLint (--max-warnings=0)
pnpm test                         # Vitest unit tests
pnpm --filter @archforge/web size:check # Enforce gzip JS/CSS bundle budgets
pnpm --filter @archforge/web test:e2e   # Run Playwright E2E tests
```

## Quick Start

```bash
pnpm install
# In ArchForge: ./gradlew :archforge-server-web:bootRun
pnpm dev
```

Open [http://localhost:3000/en](http://localhost:3000/en).

## Related Pages

- [Tech Stack](./tech-stack.md) — full technology choices
- [Project Structure](./project-structure.md) — how the monorepo is organized
- [Authentication](../modules/authentication.md) — Sa-Token authentication details
- [Local Setup](./local-setup.md) — IDE and environment setup
