# Roadmap

Updated **2026-12-31**. This page distinguishes what is available from work planned for upcoming pull requests.

## Available now

ArchForge provides the admin and web applications, a generated OpenAPI contract, data permissions, rate limiting, idempotency, caching, scheduling, offline module generation, and an agent workflow with enforced checks.

Try the [web demo](https://demo.lesofn.com) and [admin demo](https://admin-demo.lesofn.com). Public accounts are `demo`, `demo.lead`, `demo.dev`, and `demo.market`, with password `demo123`. Demo data resets daily. Shared accounts have limited permissions; account security settings and uploads are restricted.

## First: fix the everyday experience

- Add an admin profile page and self-service password changes that verify the old password.
- Make enabled meta tables readable in production while keeping design operations behind their configuration switch.
- Hide write controls when the current role lacks permission; use actual dates and user/article labels in dashboard charts.
- Connect the registration parameter to the registration policy and save web users' nicknames and avatars.
- Retain scheduler logs for a configurable period and correct all-in-one log paths and tracing defaults.
- Add a product pull-request check that builds and starts the all-in-one image, secret scanning, and reliable scheduler tests.

## Next: a usable 0.1.0 distribution

Publish the platform BOM and reusable modules to Maven Central, provide versioned CLI downloads and container images for amd64 and arm64, and test generated applications in a clean environment. Define versioning, a changelog, and upgrade instructions. Release preparation is planned; **0.1.0 has not been published**.

## Then: measurable agent work and production meta tables

Align generated modules with the task reference, including query helpers and a shared pagination contract. Run fixed agent benchmark tasks and record first-check success, human edits, and elapsed time. Add MCP generation and migration tools that preview by default and require an explicit apply operation.

Keep meta definitions in Git, import them with the CLI, and expose runtime CRUD with table-specific permissions. Add a demo table and scheduled checks of both public demo sites, with a deduplicated outage report.

## Account safety and AI chat

Plan password changes required on first login or after an administrator reset, configurable password expiry, and optional admin TOTP. Stream actual model responses incrementally. The admin product will support Chinese; the web client and documentation retain English and Chinese.

ChatAI remains a platform example. Retrieval and permission-aware tool calling need a concrete product use case before further expansion. Read/write routing has been checked; a real replicated database has not been validated.

## Scope choices

Keep PostgreSQL and the two-process deployment model. Multi-tenancy, workflow engines, message queues, additional databases, comments, likes, tags, Page Agent, and A2A are outside this roadmap. OIDC, change history, personal notifications, and other integrations depend on user demand.

## Feedback

Report a reproducible problem or a use case through [GitHub issues](https://github.com/sofn/ArchForge/issues/new/choose). Include the relevant repository and version, expected behavior, and steps to reproduce. Do not include passwords or private keys.
