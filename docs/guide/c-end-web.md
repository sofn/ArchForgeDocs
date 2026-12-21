# C-end Web (ArchForgeWeb)

ArchForgeWeb is the consumer-facing Next.js client for ArchForge. It talks only to `server-web` (`:8081`) and covers i18n, Sa-Token authentication, articles, dashboards, and Playwright E2E tests.

## Tech Stack

| Category | Technology | Version | Purpose |
|----------|------------|---------|---------|
| Framework | Next.js | 16.5.1 | React framework with App Router |
| UI | React | 19.2.8 | Component library |
| Language | TypeScript | 5.8.3 | Type-safe JavaScript |
| Styling | Tailwind CSS | 4.3.3 | Utility-first CSS |
| Components | shadcn/ui + lucide-react | — | Headless UI primitives and icons |
| i18n | next-intl | 4.13.4 | English / Chinese localization (`/en`, `/zh`) |
| Auth | Sa-Token (`StpWebUtil`) | 1.46.0 | HttpOnly BFF cookie auth (`/api/auth/*` + `/api/proxy/*`) |
| Markdown | react-markdown + remark-gfm + rehype-highlight | — | Article content rendering |
| E2E Tests | Playwright | 1.61.1 | End-to-end testing |
| Build | Turborepo + pnpm workspaces | — | Monorepo orchestration |

## Project Structure

```
apps/web/
├── src/
│   ├── proxy.ts                # Locale prefix + nonce CSP + AI training bot fence + auth guard
│   ├── app/
│   │   ├── [locale]/           # Locale-prefixed routes (/en, /zh)
│   │   │   ├── (marketing)/    # Public pages: home, articles, article detail
│   │   │   ├── (auth)/         # Login, register, forgot-password
│   │   │   └── (user)/         # Authenticated pages: articles/me, write, profile, change-password, notifications
│   │   ├── api/                # BFF routes: auth/login|register|logout|refresh, proxy/[...path], og, revalidate
│   │   └── rss.xml/ sitemap.ts robots.ts
│   ├── components/             # ui/, shared/, layout/, providers/, theme/, boundaries/
│   ├── i18n/                   # next-intl navigation / routing / request
│   ├── lib/                    # http/ (client, server, auth-cookies, origin-check, proxy-path, rate-limit), api/, query/, bots.ts
│   └── types/                  # GENERATED schema.d.ts + enums.generated.ts
├── messages/
│   ├── en.json                 # English translations
│   └── zh.json                 # Chinese translations
├── e2e/                        # Playwright E2E tests (home, articles, auth, locale, csp)
├── next.config.ts
└── package.json
```

## Features

### Authentication & CSP Security

- **HttpOnly BFF cookies**: BFF routes (`/api/auth/login`, `/api/auth/register`, `/api/auth/logout`, `/api/auth/refresh`) exchange backend tokens for `HttpOnly; Secure; SameSite=Lax` cookies. Mutating BFF routes verify same-origin `Origin` / `Sec-Fetch-Site`, and `GET /api/auth/logout` only clears local cookies with strict same-origin redirect validation.
- **Same-origin API proxy**: browser calls go through `/api/proxy/[...path]`, which strictly normalizes paths to the `web/` prefix allowlist (blocking auth endpoints and upstream redirects), allowlists the upstream auth header (`Authorization` / `satoken`), performs per-`refreshToken`-scoped single-flight refresh (never shared across users), and enforces memory-bounded rate limits using proxy-appended IPs (`TRUSTED_PROXY_HOPS`).
- **Nonce CSP & HSTS**: `src/proxy.ts` generates a per-request nonce (`x-nonce` header → `[locale]/layout.tsx` → `ThemeProvider nonce`) with `script-src 'self' 'nonce-…' 'strict-dynamic'` and `connect-src 'self'` (no `unsafe-inline` / `unsafe-eval` in production), and `next.config.ts` adds production `Strict-Transport-Security`.
- **On-demand revalidation (`/api/revalidate`)**: authenticates via `Authorization: Bearer <REVALIDATE_SECRET>` or `X-Revalidate-Secret` header using constant-time comparison (query-string secrets are rejected).
- **Route guards**: `src/proxy.ts` redirects unauthenticated requests on protected pages (`/{locale}/articles/me`, `/write`, `/profile`, `/notifications`, `/change-password`) to `/{locale}/login`; the `(user)` layout validates session freshness against `server-web` and bounces expired access tokens with a valid refresh cookie through `/api/auth/refresh`.
- **Password change / reset**: revokes all active sessions and refresh tokens for that user across both realms.

### Internationalization

- Default locale: **English (`en`)**; supported locales: `en`, `zh`.
- Locale-prefixed URLs (`/en/...`, `/zh/...`); `GET /` redirects to `/en` via `src/proxy.ts`.
- Translations live in `apps/web/messages/`.

### Dashboard

The home page (`/en` or `/zh`) shows:

- Time-based greeting (`Good morning/afternoon/evening`).
- Operation metrics: user total, online now (cached), today login, today operation.
- Quick links: articles, write, profile, notifications.
- Latest notices and the signed-in user's own operation logs (never back-office admin logs).

### Articles

- **Public article list** (`/articles`) with category filter and pagination.
- **Article detail** (`/articles/{slug}`) with Markdown rendering and cover image.
- **My articles** (`/articles/me`) for logged-in users.
- **Write article** (`/write`) with title, summary, category, cover image upload, and Markdown content.

### Profile & Settings

- `/profile` — display current user info.
- `/change-password` — change password with old/new/confirm fields.
- `/notifications` — list system notices.

### Responsive Layout

- Desktop: top header with navigation and language switcher.
- Mobile: bottom tab navigation.
- Tailwind CSS utility classes adapt spacing and grids.

## API Base

The frontend talks to `server-web` (default `http://localhost:8081`).

```text
# apps/web/.env.local
NEXT_PUBLIC_API_BASE_URL=http://localhost:8081
```

Admin (`:8080`) wraps success as `{code, message, data}`. C-end (`:8081`) errors use RFC 9457 `ProblemDetail`.

Client mistakes keep their own status — unmapped path `404`, wrong method `405`, missing or mistyped parameter or an unreadable body `400` — and the body's `code` property equals the status. `500` means a real server failure.

## Main API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/web/login` | POST | Login with username/password |
| `/web/logout` | POST | Logout current session |
| `/web/user/profile` | GET | Get current user profile |
| `/web/user/change-password` | POST | Change password |
| `/web/user/articles` | GET | My articles (paginated) |
| `/web/dashboard/metrics` | GET | Dashboard metrics |
| `/web/notices` | GET | Latest notices |
| `/web/operation-logs` | GET | Recent operation logs |
| `/web/categories` | GET | Article categories |
| `/web/articles` | GET | Public articles (paginated) |
| `/web/articles/{slug}` | GET | Article detail |
| `/web/articles` | POST | Create article |
| `/web/file/upload` | POST | Upload cover image |

## Available Scripts

```bash
pnpm dev              # Start Next.js dev server (port 3000)
pnpm build            # Production build
pnpm start            # Start production server
pnpm typecheck        # TypeScript type checking
pnpm lint             # Next.js lint
pnpm test:e2e         # Run Playwright E2E tests
pnpm test:e2e:ui      # Run Playwright in UI mode
pnpm test:e2e:debug   # Run Playwright in debug mode
```

## Testing

### Playwright E2E

The `e2e/` directory covers the core user paths:

- `home.spec.ts` — dashboard greeting and navigation to articles.
- `locale.spec.ts` — switching between English and Chinese.
- `articles.spec.ts` — article list and detail pages.
- `auth.spec.ts` — login, access protected page, logout.
- `csp.spec.ts` — verifies every production inline script carries the CSP nonce and zero CSP violations occur.

Playwright config starts `pnpm dev` automatically via `webServer` and targets Chromium (`csp.spec.ts` is intended for production builds via `pnpm build && pnpm start`).

## Quick Start

1. Configure the API base:

```bash
cp .env.example .env.local
# Edit apps/web/.env.local
```

2. Install dependencies:

```bash
pnpm install
```

3. Start the backend (`server-web` on port 8081):

```bash
# In the ArchForge repo
./gradlew :archforge-server-web:bootRun
```

4. Start the dev server:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

## Notes

- C-end and admin are **two sa-token login types** (`StpWebUtil` vs `StpAdminUtil`), not JWT vs sa-token.
- Article detail pages are server-rendered with `next-intl` and `react-markdown`.
- Auth cookies (`token`, `tokenName`, `refreshToken`) are `HttpOnly` and managed exclusively by the Next.js BFF routes — never mirrored in `localStorage`. Errors from `server-web` are RFC 9457 ProblemDetail.

## Related Pages

- [Tech Stack](./tech-stack.md) — full technology choices
- [Project Structure](./project-structure.md) — how the monorepo is organized
- [Authentication](../modules/authentication.md) — admin sa-token authentication details
- [Local Setup](./local-setup.md) — IDE and environment setup
