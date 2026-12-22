# Tech Stack & Architecture Choices

ArchForge adopts modern technologies with clear rationale for each choice.

## Runtime

| Technology | Version | Why |
|-----------|---------|-----|
| JDK | 25 (Azul Zulu) | ScopedValue, Structured Concurrency, Pattern Matching, Stream Gatherers, Virtual Threads |
| Spring Boot | 4.2.0 | Spring Framework 7, Jakarta EE, Observation API, ProblemDetail (RFC 9457) |
| Gradle | 9.9.3 | Configuration cache, Kotlin DSL, java-platform for BOM |

## Database & Storage

| Technology | Version | Why |
|-----------|---------|-----|
| PostgreSQL | 17 | GENERATED ALWAYS AS IDENTITY, advanced JSON, row-level security |
| Flyway | 12.11.0 | Version-controlled schema migration, PostgreSQL dialect module |
| Redis | 7 | Session cache, rate limiting, distributed locks |
| Dynamic Datasource | 4.5.0 | Master/slave routing, `@DS` annotation (single EntityManagerFactory on the routing datasource, no `GroupDataSourceProxy`) |
| AWS S3 SDK | 2.x | File storage abstraction (local files by default; S3 / RustFS opt-in) |

## ORM & Query

| Technology | Version | Why |
|-----------|---------|-----|
| Spring Data JPA | 4.x | Repository abstraction, Specification for dynamic queries |
| Hibernate Static Metamodel | 7.x | Compile-time type-safe field references (`Entity_` classes) |
| SafeExpr / AliasExpr | -- | Type-safe JPQL expression builder using `SingularAttribute` |
| JPA Criteria API | 3.2 | Type-safe query construction with metamodel, no raw JPQL strings |
| QueryHelp | -- | Annotation-driven dynamic predicate builder for list/search endpoints |

## Web & API

| Technology | Version | Why |
|-----------|---------|-----|
| Sa-Token | 1.46.0 | Dual STP types: `StpAdminUtil` (admin) and `StpWebUtil` (web). Not JWT / Spring Security |
| SpringDoc OpenAPI | 3.0.x | Auto-generated Swagger UI, schema validation |
| Jackson | (Boot managed) | JSON serialization, custom converters, sensitive data masking |
| MapStruct | 1.6.3 | Compile-time type-safe DTO mapping, zero reflection |

## Observability

| Technology | Version | Why |
|-----------|---------|-----|
| Micrometer | (Boot managed) | Unified metrics API, Observation for metrics+tracing+logging |
| OpenTelemetry | 1.68.0 | Distributed tracing, OTLP export |
| Log4j2 | (Boot managed) | Async logging, structured output, Spring profile support |
| Spring Actuator | 4.2 | Health checks, Prometheus metrics endpoint |

## Code Quality

| Technology | Version | Why |
|-----------|---------|-----|
| Spotless | 8.4 | Google Java Style (AOSP) enforcement on build |
| Error Prone + NullAway | 2.53.0 / 0.14.4 | Compile-time bug patterns (`-Werror`, incl. `UnusedVariable`) and `@NullMarked` null safety |
| JSpecify | 1.0.1 | Standard null safety annotations (@NullMarked, @Nullable) |
| Lombok | 1.18.48 | Reduce boilerplate (@Data, @Builder, @RequiredArgsConstructor) |

## Testing

| Technology | Version | Why |
|-----------|---------|-----|
| JUnit | 6.1.3 (Jupiter) | Modern assertions, parameterized tests |
| Spock | 2.5 (Groovy 5) | BDD-style specs, data-driven testing, mocking |
| Testcontainers | 2.0.5 | Auto-provisioned PostgreSQL 17 and Redis 7 for integration tests (RustFS opt-in) |
| RestClient | (Spring) | Integration tests against running application |

## Frontend

| Category | Technology | Version | Purpose |
|----------|-----------|---------|---------|
| Framework | Vue | 3.5 | Reactive UI framework |
| Build | Vite | 8 | Next-gen frontend build tool |
| Language | TypeScript | 6 | Type-safe JavaScript |
| UI Library | Element Plus | 2.14 | Enterprise UI components |
| State | Pinia | 4 | Vue 3 state management |
| Router | Vue Router | 5 | SPA routing |
| CSS | TailwindCSS | 4 | Utility-first CSS framework |
| HTTP | Axios | -- | HTTP client with interceptors |
| i18n | vue-i18n | -- | Internationalization |
| Base Template | vue-pure-admin | -- | Enterprise admin template |
| Dev port | 8848 | -- | Proxies to admin API `:8080` |

## Frontend (C-end)

| Category | Technology | Version | Purpose |
|----------|-----------|---------|---------|
| Routing | React Router | 7.18.x | Locale-prefixed routes (`/en`, `/zh`) + lazy code splitting |
| UI | React + shadcn/ui (Radix) | 19.x | Accessible components, Lucide icons, Sonner toasts |
| Language | TypeScript | 5.8.x | Type-safe JavaScript |
| Styling | Tailwind CSS | 4.x | Utility-first CSS + light/dark design tokens |
| State | Zustand | 5.x | Auth indicator (`useAuthStore`) & persisted UI preferences |
| Server Data | TanStack Query + `openapi-fetch` | 5.x | Caching, mutations & contract-typed HTTP client |
| Tables | TanStack Table | 8.x | Reusable `<DataTable />` (sorting, search, column visibility) |
| Forms | React Hook Form + Zod | 7.x / 4.x | Schema-validated forms & live Markdown studio |
| Server | Node 22 `node:http` (zero runtime deps) | 22 | Serves the SPA and pre-compressed assets, `/healthz`, per-request `<head>` / 404 / sitemap, graceful shutdown |
| Auth & BFF | Node BFF + Sa-Token (`StpWebUtil`) | 1.46.0 | HttpOnly cookie auth (`/api/auth/*` + `/api/proxy/*`), bounded upstream calls, Nonce CSP |
| Markdown | react-markdown + remark-gfm + rehype-highlight | 10.x | Article content rendering & syntax highlighting |
| Build & Test | Vite 8 + Turborepo + ESLint + Prettier + Vitest (coverage floors) + Playwright | Vite 8.x | Fast builds, typed lint, format gate, unit tests & production-server E2E |
| Dev port | 3000 | -- | Talks to web API `:8081` via same-origin BFF |

## Deployment

| Technology | Why |
|-----------|-----|
| Docker + jlink | Minimal JRE (~60MB vs ~300MB full JDK) |
| Project Leyden CDS | AOT cache for faster startup |
| Liberica NIK 25 | Native Image option for instant startup |
| Nginx | Reverse proxy, static file serving, SSL termination |
| `./archforge` | Developer CLI for init / infra / db / up |

## JDK 25 Features Used

| Feature | Where | Benefit |
|---------|-------|---------|
| ScopedValue | ScopedValueContext | Replace ThreadLocal, virtual-thread safe, auto-cleanup |
| Structured Concurrency | ServerMonitorService | Parallel system info collection, bounded lifecycle |
| Pattern Matching switch | JsonUtil, ErrorHandler, ResultValueWrapper | Cleaner type dispatch, exhaustive checks |
| Stream Gatherers | CollectionUtils.partition() | Built-in windowing, no external deps |
| Virtual Threads | application.yaml | Scalable concurrency for I/O-bound work |
| JSpecify Null Safety | Package-level @NullMarked | Compile-time null checking |

## Related Pages

- [ORM Query Strategy](./orm-query.md) -- type-safe query patterns with Metamodel + SafeExpr
- [Project Structure](./project-structure.md) -- how the modules are organized
- [CLI](./cli.md) -- `./archforge` developer commands
- [Dependency Management](./dependency-management.md) -- centralized version control with Gradle BOMs
- [Configuration](./configuration.md) -- runtime configuration for each technology
- [Local Development Setup](./local-setup.md) -- getting your IDE ready
