# C-end Web (ArchForgeWeb)

ArchForgeWeb is the consumer-facing **React Router + shadcn/ui** single-page application for ArchForge. A small Node 22 server serves the SPA and runs the same-origin **HttpOnly BFF**; it talks only to `server-web` (`:8081`). The rendering model — a client-rendered SPA whose server writes each public page's `<head>` and HTTP status — is recorded in [ADR-0018](https://github.com/sofn/ArchForge/blob/main/docs/adr/0018-web-client-spa-behind-node-bff.md).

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
| Server & BFF | Node 22 `node:http` + Sa-Token (`StpWebUtil`) | 1.46.0 | Static/SPA serving, pre-compressed assets, `/api/auth/*` + `/api/proxy/*`, Nonce CSP, per-request `<head>` |
| Markdown | react-markdown + remark-gfm + rehype-highlight | 10.1.0 | Editorial Markdown rendering with syntax highlighting & copy-code button |
| Build & Test | Vite 8 + Turborepo + ESLint 10 + Prettier + Vitest + Playwright | Vite 8.2.6 | ~1 s builds, typed lint, coverage floors, production-server E2E |

## Project Structure

```
apps/web/
├── index.html                  # SPA shell with __CSP_NONCE__ theme bootstrap and head markers
├── vite.config.ts              # Vite 8 + React + Tailwind v4 + dev BFF/CSP/head plugin
├── src/
│   ├── main.tsx                # App root (QueryProvider + TooltipProvider + RouterProvider + Toaster)
│   ├── router.tsx              # React Router v7 routes (/:locale, AuthLayout, AppLayout, ProtectedRoute)
│   ├── server/                 # Node 22 BFF: app.ts, bff.ts, head.ts, security.ts, load-env.ts, index.ts
│   ├── stores/                 # Zustand stores: authStore.ts, preferencesStore.ts
│   ├── pages/                  # Home, Articles, ArticleDetail, MyArticles, Write, Notifications, Profile, ChangePassword, Auth
│   ├── components/             # ui/ (shadcn/ui Radix atoms), shared/ (DataTable, ArticleCard, Markdown…), layout/, providers/, theme/, boundaries/
│   ├── lib/                    # i18n/, http/, api/, query/, validation/, bots.ts, routes.ts, site-meta.ts, use-document-title.ts
│   ├── styles/globals.css      # Tailwind v4 design tokens & Markdown typography
│   └── types/                  # GENERATED schema.d.ts + enums.generated.ts
├── messages/en.json, zh.json   # Translation catalogs
├── e2e/                        # Playwright specs against the production server (BFF-boundary stubs)
├── scripts/                    # verify.mjs, change-tier.mjs, check-bundle-size.mjs
└── .env.example                # Every variable the code reads, with defaults
```

## Features

### Authentication, BFF & CSP Security

- **HttpOnly BFF cookies**: Node BFF routes (`/api/auth/login`, `/api/auth/register`, `/api/auth/logout`, `/api/auth/refresh`) run inside both the Vite dev middleware and the production Node 22 server (`dist-server/server/index.js`). Tokens are exchanged for `HttpOnly; SameSite=Lax` (and HTTPS `Secure`) cookies and are **never** stored in `localStorage` or Zustand (`hasSession` is the only readable indicator).
- **Same-origin API proxy**: browser calls go through `/api/proxy/*`, which normalizes paths to the `web/` prefix allowlist (blocking auth endpoints and upstream redirects), allowlists the upstream auth header (`Authorization` / `satoken`), performs per-`refreshToken`-digest single-flight refresh (never shared across users), enforces same-origin `Origin` / `Sec-Fetch-Site` CSRF checks on mutations, and applies memory-bounded rate limits.
- **Unforgeable client address & bounded upstream**: rate limits use the socket address; `X-Forwarded-For` is trusted only for the number of hops declared in `TRUSTED_PROXY_HOPS` (default `0` trusts no forwarding header). Every backend call goes through one helper with a timeout (`UPSTREAM_TIMEOUT_MS`), sends `X-Forwarded-For`, never follows redirects, and logs method and path only. Login/register bodies are capped at 64 KB.
- **Nonce CSP & HSTS**: the Vite dev plugin and production Node server share one HTML stamping function, inject the same per-request cryptographic nonce into the CSP header and every script (including JSON-LD), enforce `script-src 'self' 'nonce-…' 'strict-dynamic'` and `connect-src 'self'` (zero `unsafe-inline`/`unsafe-eval` in production), and add production `Strict-Transport-Security`.
- **AI training bot fence**: blocks training crawlers at the Node edge with 403 (`src/lib/bots.ts`) while keeping search/referral bots allowed.
- **Route guards**: the Node server redirects anonymous requests for known private pages (`/{locale}/articles/me`, `/write`, `/profile`, `/notifications`, `/change-password`) to login; React Router `<ProtectedRoute />` covers client navigation.
- **Server hygiene**: `/healthz` is public, missing built files return 404 `text/plain`, text assets are served pre-compressed (`br` / `gzip`), and `SIGTERM`/`SIGINT` drain open requests and exit cleanly. The `/api/revalidate` endpoint no longer exists.

### Crawlers and Link Previews

Pages render in the browser, but the server computes each response's status and `<head>` before sending the shell:

- Public pages get their localized title and description, canonical URL and `hreflang` alternates (`en`, `zh`, `x-default`).
- Article pages get the article title and summary (escaped), canonical/hreflang, Open Graph tags, a Twitter card and JSON-LD `Article` structured data.
- A missing article, an unknown path and auth/private pages return real `404` / `noindex` responses; article bodies are still not present in the HTML.
- `sitemap.xml` lists the four static pages plus every published article in both locales (100 per page, at most 50 pages, cached 10 minutes; falls back to static links when the backend is unreachable). Article head lookups are cached for 60 seconds (up to 500 entries) and limited to 60 uncached queries per client per minute.
- `robots.txt`, `sitemap.xml` and `rss.xml` build links from `SITE_URL` when it is set (otherwise the request origin), so a forged `Host` header cannot poison them.

### Internationalization

- Default locale: **English (`en`)**; supported locales: `en`, `zh`.
- Locale-prefixed URLs (`/en/...`, `/zh/...`); `GET /` redirects to `/en` (or `/zh` per `Accept-Language`).
- Translation catalogs live in `apps/web/messages/{en,zh}.json` via `src/lib/i18n/index.ts`. Links are built with `localePath(...)` (enforced by lint).

### Workspace, Articles & Data Tables

- **Dashboard** (`/:locale`): Hero banner with time-based greeting, live TanStack Query metrics, quick actions, featured articles, system notices, and signed-in user's recent activity.
- **Articles Discovery** (`/:locale/articles`): Category filter pills, keyword search, pagination, and a Zustand-persisted **Grid / TanStack Table** view toggle.
- **Article Reader** (`/:locale/articles/:slug`): Reading progress bar, estimated reading time, Markdown rendering with syntax highlighting and copy-code buttons, and share/copy-link actions.
- **My Articles Studio** (`/:locale/articles/me`): TanStack Table management (sorting, search filter, column visibility, draft vs published badges) + Grid view toggle.
- **Write Article Studio** (`/:locale/write`): React Hook Form + Zod validated Markdown studio with **Split / Write / Preview** modes (persisted in Zustand), formatting toolbar, cover drag/drop upload (blocking SVG), and inline image insertion.
- **Notifications & Operation Logs** (`/:locale/notifications`): Tabbed view combining system notices and a filterable, sortable TanStack Table of personal operation logs.
- **Profile & Security** (`/:locale/profile`, `/:locale/change-password`): Account hub, avatar upload demo, and change-password form with live 4-level strength meter.

### Configuration

The Node BFF loads `apps/web/.env.local` then `.env` from the same directory; real environment variables win.

| Variable | Default | Purpose |
|----------|---------|---------|
| `API_BASE_URL` | `http://localhost:8081` | Backend origin the Node BFF calls |
| `TRUSTED_PROXY_HOPS` | `0` | Trusted hops from the right in `X-Forwarded-For`; `0` trusts only the socket address |
| `UPSTREAM_TIMEOUT_MS` | `15000` | Timeout for backend calls (minimum 1000) |
| `SITE_URL` | request origin | Public origin for robots.txt, sitemap.xml and rss.xml links |
| `HOSTNAME` / `PORT` | `0.0.0.0` / `3000` | Listen address and port |
| `VITE_API_BASE_URL` | `http://localhost:8081` | Build-time browser fallback origin |
| `VITE_ALLOWED_IMAGE_DOMAINS` | (empty) | Extra hosts allowed for cover images (site's own origin is always allowed) |
| `E2E_PORT` / `E2E_USERNAME` / `E2E_PASSWORD` | `3000` / empty | Playwright server port and optional login credentials |

C-end (`:8081`) errors use RFC 9457 `ProblemDetail`; success responses wrap `{code, message, data}`.

## Available Scripts

`pnpm verify` is the single gate: format, lint, typecheck, tests with coverage floors, build and bundle-size budget.

```bash
pnpm verify                             # format, lint, typecheck, test+coverage, build, size
pnpm verify --e2e                       # + Playwright against the production server
pnpm verify --contract --audit          # + API-type sync and pnpm audit (high/critical)
node apps/web/scripts/verify.mjs --json # machine-readable summary on the last stdout line
pnpm dev                                # Vite 8 dev server + HttpOnly BFF (port 3000)
pnpm build                              # client bundle (dist/) + Node BFF server (dist-server/)
pnpm --filter @archforge/web start      # production Node server (port 3000)
pnpm typecheck                          # TypeScript check (client + server)
pnpm lint                               # ESLint (typed rules, --max-warnings=0)
pnpm test                               # Vitest + coverage floors
pnpm --filter @archforge/web size:check # gzip JS/CSS bundle budgets
pnpm --filter @archforge/web test:e2e   # Playwright E2E tests
pnpm --filter @archforge/web gen:api    # regenerate schema.d.ts from the contract
```

## Testing

- **Vitest** (`apps/web/src/**/*.test.ts`): BFF routes, rate limiting, client address, upstream timeout, head resolution, sitemap caching, dev-server nonce, environment loading, route helpers, image allowlist, validation and stores. Coverage floors: lines 72 / statements 70 / branches 66 / functions 45; `src/server/**` lines 85 / branches 70.
- **Playwright** (`apps/web/e2e/`): starts the **production** server on `E2E_PORT` (default 3000) with `pnpm build && pnpm start`, stubs the API at the BFF boundary, and checks article navigation, missing chunks (404), CSP nonces, locales and home; the login spec runs when `E2E_USERNAME` / `E2E_PASSWORD` are set. CI runs `pnpm verify --e2e --contract --audit` and a container smoke test (`/healthz`, nonce CSP, 404, brotli, graceful `docker stop`).
- **Context guard**: `src/repo-context.test.ts` fails when `.env.example`, rule-file paths/scripts, CODEOWNERS, route tables or the sibling ArchForge description drift from the code.

## Quick Start

```bash
pnpm install
# In ArchForge: ./gradlew :archforge-server-web:bootRun
pnpm dev
```

Open [http://localhost:3000/en](http://localhost:3000/en).

## Deployment

```bash
docker build -t archforge-web-ui .
docker run -p 3000:3000 \
  -e API_BASE_URL=http://server-web:8081 \
  -e SITE_URL=https://www.example.com \
  archforge-web-ui
```

- The container listens on `PORT` (default 3000), serves `/healthz`, and stops cleanly on `SIGTERM`.
- Behind a reverse proxy, set `X-Forwarded-Proto` and overwrite `X-Forwarded-Host` (the BFF derives its public origin from it), and set `TRUSTED_PROXY_HOPS` to the number of proxy hops.
- On the backend, set `WEB_PUBLIC_URL` to `<site>/api/proxy` so file downloads go through the BFF (it shares the per-client API limit; a future nginx route for `/web/file/` can bypass it). Setting it to the site origin instead only works if the edge proxy also forwards `/web/file/` to the backend. Include the BFF address in `TRUSTED_PROXIES` so per-IP backend limits see real visitors.
- **All-in-one**: `./archforge build --allinone` stages `apps/web/dist`, `dist-server` and `package.json`; the `web` s6 service runs the BFF behind nginx with `TRUSTED_PROXY_HOPS` defaulting to `1` (set `2` when another proxy terminates TLS in front of the container). The standalone Web image is tagged `archforge-web-ui:<profile>`.

## Related Pages

- [Tech Stack](./tech-stack.md) — full technology choices
- [Project Structure](./project-structure.md) — how the repositories are organized
- [Authentication](../modules/authentication.md) — Sa-Token authentication details
- [Local Setup](./local-setup.md) — IDE and environment setup
