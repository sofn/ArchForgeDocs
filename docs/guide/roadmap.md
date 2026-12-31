# Roadmap

Updated **2026-12-31**. This page distinguishes what is merged and available now from work implemented in **open pull requests awaiting owner review and merge**, and from later plans. Items listed under open pull requests are not merged into `main` and are not yet deployed to the public demo sites.

## Available now

ArchForge provides the admin and web applications, a generated OpenAPI contract, data permissions, rate limiting, idempotency, caching, scheduling, offline module generation, and an agent workflow with enforced checks.

Try the [web demo](https://demo.lesofn.com) and [admin demo](https://admin-demo.lesofn.com). Public accounts are `demo`, `demo.lead`, `demo.dev`, and `demo.market`, with password `demo123`. Demo data resets daily. Shared accounts have limited permissions; account security settings and uploads are restricted.

## First: fix the everyday experience (in review PRs)

Implemented in the open delivery and account PR series ([ArchForge #22](https://github.com/sofn/ArchForge/pull/22), [#23](https://github.com/sofn/ArchForge/pull/23), [ArchForgeAdmin #6](https://github.com/sofn/ArchForgeAdmin/pull/6), [ArchForgeWeb #24](https://github.com/sofn/ArchForgeWeb/pull/24)); still awaiting owner merge:

- Admin profile page and self-service password changes that verify the old password and revoke active sessions.
- Enabled meta tables readable in production with per-table runtime permissions; design operations stay behind the designer configuration switch and designer permission ([ArchForge #25](https://github.com/sofn/ArchForge/pull/25)).
- Write controls hidden when the current role lacks permission; dashboard charts use actual dates and user/article labels.
- Registration parameter connected to the registration policy; web users' nicknames and avatars persisted.
- Configurable scheduler log retention and corrected all-in-one log paths and tracing defaults.
- Product pull-request checks that build and start the all-in-one image, current/incoming secret scanning (historical audit reported separately), and scheduler concurrency regression tests.

## Next: a usable 0.1.0 distribution

Publish the platform BOM and reusable modules to Maven Central, provide versioned CLI downloads and container images for amd64 and arm64, and test generated applications in a clean environment. Define versioning, a changelog, and upgrade instructions. Release preparation (BOM/release packaging dry-run closure, CLI/installer scripts and multi-architecture image pipeline) is in [ArchForge #24](https://github.com/sofn/ArchForge/pull/24), based on the delivery-gates branch. **0.1.0 has not been published**: Maven Central namespace/token/signing setup and any tag or public release remain owner actions.

## Then: measurable agent work and production meta tables (in review PRs)

Implemented in [ArchForge #25](https://github.com/sofn/ArchForge/pull/25) and [ArchForgeAdmin #7](https://github.com/sofn/ArchForgeAdmin/pull/7); awaiting owner merge:

- Generated modules aligned with the task reference (query helpers and shared pagination contract); MCP and CLI generation/migration preview by default and require explicit apply; manifest fingerprints protect edited files on refresh.
- Three fixed agent benchmark tasks ran in isolated worktrees with the collector script. Recorded results preserve each first-gate and final-gate verdict and measured elapsed time verbatim (including failures and provider interruptions); unmeasured human-edit and model fields are left unmeasured rather than estimated. Scratch benchmark commits are not published.
- Meta definitions kept in Git with explicit CLI import and per-table runtime permissions.

In the Demo PR series ([ArchForgeDemo #1](https://github.com/sofn/ArchForgeDemo/pull/1), [#2](https://github.com/sofn/ArchForgeDemo/pull/2)):

- Gateway and seed guards for shared accounts, project-scoped image labels, and branch-protection preview scripts.
- Scheduled HTTPS/API checks of both public demo sites with deduplicated issue reporting and bot-marker ownership.
- An example `demo_inventory` table in Git with one-shot Flyway DDL, one-shot metadata CLI import with scheduler disabled, visitor role/menu seed grants, and gateway restrictions so only the example table's runtime CRUD is reachable (isolated rebuild, migrations, import, real CRUD and gateway checks passed; awaiting owner merge).

## Account safety and AI chat

Implemented in open review PRs: [ArchForge #26](https://github.com/sofn/ArchForge/pull/26), [#27](https://github.com/sofn/ArchForge/pull/27), [#28](https://github.com/sofn/ArchForge/pull/28), [ArchForgeAdmin #7](https://github.com/sofn/ArchForgeAdmin/pull/7), and [ArchForgeWeb #25](https://github.com/sofn/ArchForgeWeb/pull/25). These changes await owner merge:

- Password changes required on first login or after an administrator reset (plus opt-in password expiry), enforced server-side on both realms; successful change revokes all sessions. A one-time password change itself is rejected when the new password equals the current password.
- Optional admin TOTP with encrypted secret storage, rate-limited challenge verification, one-time recovery codes, replay protection, and session revocation on binding/unbinding/recovery-code changes. Admin UI guides restricted sessions to password change and supports TOTP login and account settings. Shared accounts on public demos stay blocked from TOTP/security writes at the gateway.
- Incremental upstream SSE streaming with client cancellation (`AbortSignal` in Admin) and saving only explicitly completed model turns.
- Unused API-signing and generic AES helpers removed by capability decision (ADR-0025); the department scope field is named `departmentColumn` (legacy `tenantColumn` input accepted as write-only, conflicting values rejected, physical column unchanged).

The admin product supports Chinese initialization; the web client and documentation retain English and Chinese.

ChatAI remains a platform example with streaming and cancellation. Retrieval and permission-aware tool calling need a concrete product use case before further expansion. Read/write routing has been checked with primary fallback; a real replicated database, replication lag, or failover has not been validated.

## Scope choices

Keep PostgreSQL and the two-process deployment model. Multi-tenancy, workflow engines, message queues, additional databases, comments, likes, tags, Page Agent, and A2A are outside this roadmap. OIDC, change history, personal notifications, and other integrations depend on user demand.

## Feedback

Report a reproducible problem or a use case through [GitHub issues](https://github.com/sofn/ArchForge/issues/new/choose). Include the relevant repository and version, expected behavior, and steps to reproduce. Do not include passwords or private keys.
