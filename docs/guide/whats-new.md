# What's New

Manual changelog for the documentation site. Data as of **2026-12**.

## 2026-12 — ArchForgeWeb: React SPA behind a Node BFF

- **Architecture (ADR-0018)**: ArchForgeWeb is a React Router SPA served by its own Node 22 BFF. The server writes each public page's `<head>` (title, description, canonical, hreflang, Open Graph, JSON-LD), returns real 404 statuses for missing articles/unknown paths, and builds a full sitemap; article bodies remain client-rendered.
- **Hardening**: fixed the dev CSP nonce mismatch; added 404/compression/`/healthz`/graceful shutdown; made the client address unforgeable (`TRUSTED_PROXY_HOPS=0` trusts only the socket), bounded every upstream call with a timeout and `X-Forwarded-For`, capped login/register bodies at 64 KB, removed `/api/revalidate`, loaded `.env.local` on the server, and stopped rewriting applied migrations (codegen, ArchForge).
- **Gates & context**: `pnpm verify [--e2e] [--contract] [--audit] [--json]` is the single gate; ESLint enforces typed promise/security/import rules; Vitest coverage floors; Playwright runs against the production server; CODEOWNERS + `change-tier.mjs` + `repo-context.test.ts` guard the context; Prettier is a gate; CI runs verify, builds/tests the image and pins Actions by SHA.
- **Cross-repo**: `repos.yaml`, `frontend-page-dev`, `archforge build --allinone` (stages `dist` + `dist-server` + `package.json`, s6 service `web`), deployment variables (`API_BASE_URL`, `SITE_URL`, `WEB_PUBLIC_URL=<site>/api/proxy`), and ADR-0018 in ArchForge.

## 2026-12 — Spring Boot 4.2, full-repo audit remediation, Next.js 16.5 & admin fixes

- **Platform upgrades**: backend upgraded to **Spring Boot 4.2.0**, Gradle 9.9.3, Sa-Token 1.46.0, Flyway 12.11.0, OpenTelemetry 1.68.0, JUnit 6.1.3, Spock 2.5, Testcontainers 2.0.5; Boot version converged into a single `gradle.properties` entry. Error Prone 2.53.0 re-enabled `UnusedVariable` across the workspace.
- **Auth & account hardening**:
  - Unknown accounts answer identically to wrong passwords on both admin and web (no more HTTP 500 or account oracle); `forgot-password` no longer reveals whether an email is registered.
  - Verification codes invalidate after 5 failed guesses, are never logged in plaintext, and all four web auth/code endpoints are rate-limited; Flyway V29 enforces unique `username` / `email` (including soft-deleted rows).
  - Changing or resetting a password revokes all admin + web sessions and refresh tokens; web refresh tokens get an independent 30-day TTL and atomic `GETDEL` single-use rotation.
  - `staging` now rejects plaintext admin login password fallback just like `prod`.
- **RBAC, scheduler & security**:
  - Removed class-level `@SaCheckRole("ADMIN")` across 20 admin controllers so method `@SaCheckPermission` and `@DataPermission` take real effect; blank directory permissions are filtered on login and deleting a role cleans `sys_role_menu`.
  - Scheduler `allowed-job-beans` fails closed when empty and is re-checked at execution time; `DemoSchedulerJobBean` is restricted to `dev`/`test`; `PinnedLoaderJavaDeserializer` enforces an `ObjectInputFilter` + strict class allowlist.
  - Meta-table JSON filter parameter naming uses counters (eliminating SQL injection); JSON request bodies are capped at 2 MiB (413); `TRUSTED_PROXIES` supports CIDR; `@RepeatSubmit` uses atomic `SET NX PX` with client-IP isolation; `ApiSignInterceptor` verifies HMAC before claiming nonce and binds HTTP method + target; `/admin/idempotent/token` and `/web/idempotent/token` require auth + rate limit; `XssRequestWrapper` also sanitizes `getHeaders`.
- **ChatAI, files & ops**:
  - ChatAI sessions moved to Redis (20 sessions/user, 100 messages/session, 7-day idle TTL); web file downloads populate optional `LoginContext` so private uploaders can download their own files; admin file delete removes DB row first and S3 bucket creation only triggers on 404; backend Dockerfiles set `TZ=Asia/Shanghai`.
- **ArchForgeWeb Redesign (`React Router 7` + `Vite 8` + `shadcn/ui`)**:
  - Redesigned and migrated `ArchForgeWeb` from Next.js to **React Router v7**, **shadcn/ui (Radix UI) + Tailwind CSS v4**, **Zustand**, **TanStack Query**, **TanStack Table** (`<DataTable />` across My Articles, Operation Logs, and Articles table view), and **React Hook Form + Zod** (split-panel auth forms, password strength meter, and live split Markdown studio).
  - Replaced framework middleware with a unified **Node 22 HttpOnly BFF + Nonce CSP server** shared by Vite dev middleware and the production container (`dist-server/server/index.js`), cutting client gzip bundle size to **351.1 kB JS / 10.4 kB CSS** and keeping 5/5 Playwright E2E + CSP tests green.
- **AI-Native L4 Platform (`ArchForge#16`)**:
  - Shipped WP-0…WP-5: trusted `.agents/` context & `AgentAssetsConsistencyTest`, fail-closed CI contract (`oasdiff`) & coverage gates, `./archforge verify --json` & MCP `tools/call`, offline definition-driven codegen (`archforge meta generate` + committed `archforge-codegen-golden`), and CODEOWNERS-based Autonomy Tiers (`scripts/change-tier.py` + `scripts/ai-metrics.py`).
- **ArchForgeWeb (earlier 2026-12 hardening)**:
  - Passed CSP `x-nonce` through `[locale]/layout.tsx` to `ThemeProvider` (no dark-mode flash, zero CSP errors, guarded by `csp.spec.ts`).
  - Upgraded Next.js to `16.5.1` + Vitest `4.1.12` and pinned transitive security overrides (`cross-spawn`, `vite`, `ws`, `fast-uri`, `semver`), restoring green CI.
  - Migrated `apps/web/middleware.ts` to `apps/web/src/proxy.ts` so `next dev` and Playwright `webServer` execute locale redirects, nonce CSP, and guards properly.
- **ArchForgeAdmin**:
  - Flyway V30 fixed the Server Monitor menu path (`/monitor/server/index`); admin logout now revokes the server session via `POST /admin/auth/logout`; Dashboard and User page auxiliary queries are guarded by permissions (zero 403 toasts for limited roles); template demo menus and static `chatai` are hidden by default; generated SDK types are ignored by Prettier so CI SDK sync stays clean.
  - Sanitized raw SVG icons (`DOMParser` allowlist), replaced `ElMessageBox.confirm` `dangerouslyUseHTMLString` with Vue VNodes, added `frameSrc` scheme validation + `<iframe sandbox>`, hardened Axios 401 single-flight refresh & `/admin/...` upload endpoints, scoped non-remembered `user-info` to `sessionStorage`, cleared cached routes on logout, and sanitized print/scroll DOM sinks.
- **Extended Backend Audits (CLI, Meta-Designer, Starters, CMS & BFF)**:
  - **CLI & Meta-Designer**: fixed `MetaTableValidator` 32-bit decimal overflow, codegen workspace deletion/symlink escape and template injection, `RedisUtil.setCacheList` varargs bug, Jackson 3 `JsonUtil` regressions, and CLI interactive volume-wipe confirmation.
  - **Starters**: pinned Redisson codec to `StringCodec.INSTANCE` + non-polymorphic JSON cache-sync codec, synced `spring.data.redis.ssl.enabled` / ACL username, eliminated `JdkSerializationRedisSerializer` on `server-web`, bounded request/response log capture with full-field CRLF/TSV sanitization & CIDR `realIp`, added transactional `afterCommit` L1 coherence, hardened `DistributedLockAspect` (`SimpleEvaluationContext`, fail-fast SpEL, `@Order` before `@Transactional`), and propagated OTel+MDC across `@Async` & `StructuredTaskScope`.
  - **CMS**: added server-side Markdown-safe `CmsContentSanitizer`, defaulted C-end submissions to `DRAFT` (`arch-forge.cms.web-auto-publish=false`) with `@RateLimit` and author draft preview, enforced `/publish` & `/offline` RBAC separation, routed `CmsFileController` through `FileUploadValidator` (blocking SVG), eliminated admin N+1/2N+1 queries, and shipped Flyway `cms/V2` (soft-delete partial unique slug indexes, `@Version`, and secondary indexes).
  - **ArchForgeWeb BFF**: isolated token refresh per `refreshToken` hash (eliminating cross-user token leak), locked `/api/proxy/*` to normalized `web/` paths with allowlisted `tokenName` headers, added same-origin CSRF checks, `GET /api/auth/refresh` SSR trampoline, header-only `/api/revalidate` with constant-time compare, and production HSTS.
  - **CI**: upgraded `ArchForge` GitHub Actions workflows to native Node 24 major versions (`checkout@v7`, `setup-java@v6`, `setup-node@v7`, `setup-gradle@v6`, `upload-artifact@v7`, `download-artifact@v8`).

## 2026-10 — security and operations hardening

- **Meta table**: every value that reaches DDL is validated *and* rendered strictly — typed default values, a whitelist grammar for REFERENCE display expressions (`ref.<column>`, `'text'`, `||`), `prefix + code` checked as a whole; creating a table whose physical name already exists is refused (use Import). Every endpoint carries its own `meta-table:*` permission. `meta check` also reports registered tables without a physical table.
- **Operations**: `staging` / `prod` serve the actuator on a separate management port (admin `8089`, web `8091`); probes are `/livez` and `/readyz` on the business port. Log lines carry `[traceId,requestId]`. Prometheus discovers the backends by DNS.
- **Secrets**: prod Redis requires `REDIS_PASSWORD`; Redis values are deserialized through a type allow-list; `AESEncrypter` has no built-in key any more (AES-GCM); request logs mask credential key variants (`accessToken`, `refresh_token`, …) and staging/prod do not log bodies.
- **CLI**: `db init` / `db update` / `init` / `up` run the module-aware `flywayMigrateAll`, pass the DB credentials and fail on migration errors; `doctor` prints ASCII `[ OK ]` / `[FAIL]`.
- **C-end API**: client mistakes return `404` / `405` / `400` problem details instead of `500`.
- **Permissions**: every admin handler has its own permission, and every checked permission is grantable through a menu or button (the scheduler, file upload/delete and CMS image upload used to check codes nobody could be given). Meta-table code generation needs `meta-table:generate`; `copy` returns the new `tableCode`.
- **Hardening**: `500` responses no longer reveal exception details outside dev/test; staging needs explicit CORS origins; API signatures cover the request body; `JWT_SECRET` is gone (sa-token, no JWT).
- **Alerts**: per-application error rate with a traffic floor, whole-heap memory, two disk tiers, DB pool exhaustion; Alertmanager delivers to `ALERT_WEBHOOK_URL`; prod/staging sample 10% of traces.
- **CLI**: `init` without `--write` is a pure dry-run, and it no longer generates an `AES_KEY` nothing reads.
- **Re-review fixes**: the prod/staging deploy scripts seed from the right directory; `docker-compose.prod.yml` passes every variable the admin requires; REFERENCE columns can only join the table itself or a registered meta table; data scope fails closed; generated controllers check permissions; the alert set gains `ApplicationMissing`; dotted page paths get their CSP; the meta-table edit page shows the loaded definition.
- **Admin login in prod**: the server publishes its RSA public key (`getConfig` → `rsaPublicKey`) and the login page encrypts with RSA-OAEP / SHA-256 (WebCrypto) — before, no client could log in to a prod deployment. Undecryptable passwords are answered as wrong passwords.
- **Audit IPs**: one trusted resolution per request; the request, operation and login logs no longer take `X-Forwarded-For` from anyone. Clearing an audit log needs the `remove` permission.
- **Request log**: masking is a linear scan — long values (a base64 captcha image, escape-heavy bodies) used to overflow the stack in profiles that log payloads (dev/test), turning `GET /admin/auth/captchaImage` into a 500; each request is recorded once.
- **Meta-table values**: JSON/GEO columns accept objects and arrays; ENUM values outside the dictionary — or with no dictionary at all — are rejected; duplicates on unique columns are `10408` instead of a 500.
- **CLI**: `meta check/export/import` no longer start the job scheduler (`arch-forge.scheduler.enabled=false`).
- **Structure**: repositories are module-internal; other modules read through api services ([ADR-0010](https://github.com/sofn/ArchForge/blob/main/docs/adr/0010-repositories-are-internal.md)). `common.constant.Constants` was removed (unused). module-task and admin-user got real tests and higher coverage floors.
- **Ops**: staging Redis requires `REDIS_PASSWORD` like prod; server-web traces are sampled and named `server-web`; the request-log IP honours trusted proxies; CI also boots the prod topology (management port, probes).
- **Meta-table**: column length / precision / scale and ARRAY element types are validated before any DDL runs.
- **Admin**: the xlsx / mqtt demo pages and both dependencies are gone (known vulnerabilities, no fixed release).
- **Process**: one ADR series ([ArchForge/docs/adr](https://github.com/sofn/ArchForge/tree/main/docs/adr)), `CONTRIBUTING.md` in every repository, trunk-based CI everywhere.
- **Request log**: `mask-fields` entries are key fragments now (`token` also masks `accessToken`), see [Configuration](./configuration.md).

## 2026-04

- Contract-first and AI workflow guides; first four ADRs.
- Homepage restated around five-repo + AI agents (not a 14-feature dump).
- Comparison table talks architecture, not stale Spring Boot 2.x claims. yudao / RuoYi-Vue-Pro now ships Spring Boot 4.1 + JDK 25 on `master-jdk25` (see [their 2026-06 notes](https://doc.iocoder.cn/changelog/2026-06/)).
- ArchForgeSpec gained GitHub Actions (OpenAPI lint + path/enum checks).
- C-end uploads reject SVG/HTML; menu types aligned to backend 1/2/3/4.
- RSA default removed; Compose passwords required; OpenAPI write paths and extra enums documented.

Hosted public demo is still **not** provided. Run locally.
