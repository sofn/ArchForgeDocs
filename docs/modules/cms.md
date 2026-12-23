# CMS (example)

The CMS example is one story told across both applications: an author submits an article on the C-end, a reviewer approves it or sends it back, a draft can publish itself at a set time, and readers get it from a cache. It is where the capabilities that only some modules need are shown; for the ones every module needs, see [Your First Module](/guide/first-module).

## The life of an article

```
            reject (with a reason)            author edits
  DRAFT ─────────────────────────▶ REJECTED ───────────────▶ DRAFT
    │
    │ publish, or the scheduled time arrives
    ▼
PUBLISHED ──── offline ───▶ OFFLINE ──── publish ───▶ PUBLISHED
```

The status changes only through methods on `CmsArticle` (`publish()`, `offline()`, `reject()`, `schedule()`); it has no setter.

## 1. Submit — `server-web`

| Step | Endpoint | Capability |
|------|----------|------------|
| Ask for a one-time token | `GET /web/idempotent/token` | — |
| Submit | `POST /web/articles` with `X-Idempotent-Token` | `@Idempotent(type = TOKEN)`: the token is spent once, so a retry cannot post twice. `@RateLimit` caps a user at 5 a minute |
| Change or delete what is not published yet | `PUT /web/user/articles/{id}`, `DELETE /web/user/articles/{id}` | The body carries `version`. Someone else's article reads as "not found"; the address (slug) never changes |

Article HTML is sanitised on the server before it is stored.

## 2. Review — `server-admin`

| Action | Endpoint | Note |
|--------|----------|------|
| Publish | `POST /admin/cms/article/{id}/publish` | Carries `version`; a stale one answers `ARTICLE_VERSION_CONFLICT` |
| Send back | `POST /admin/cms/article/{id}/reject` | The reason is required and is shown to the author. Editing a rejected article returns it to draft |
| Take offline | `POST /admin/cms/article/{id}/offline` | |
| Edit | `PUT /admin/cms/article/update` | Carries `version`; a stale one answers `ARTICLE_VERSION_CONFLICT` |

Reject and schedule use the `cms:article:publish` permission: whoever may publish is the reviewer. Every write is recorded by `@Log`.

## 3. Publish at a set time

`POST /admin/cms/article/{id}/schedule` with `{ "publishAt": "2026-12-24 09:00:00" }` (server time `Asia/Shanghai`; a time in the future; `null` cancels). A draft with a planned time is still a draft — there is no extra status. If the author edits it, the planned time is cleared and it must be reviewed again.

The job `cms-publish-due` runs every five minutes and publishes what is due (a log-retention policy for `sys_job_log` is still a TODO). It calls the bean `cmsScheduledPublishJob`, which is on the scheduler allowlist by default (`arch-forge.scheduler.allowed-job-beans`). db-scheduler runs one execution on one node, so no lock is needed. See [Scheduled Jobs](/modules/scheduler).

## 4. Read — `server-web`

| Endpoint | Reads from | Why |
|----------|-----------|-----|
| `GET /web/articles`, `GET /web/categories` | The replica (`@DS("slave")`), or the primary when none is configured | Public lists tolerate replication lag |
| `GET /web/articles/{slug}` | The two-level cache, then the primary | An author who just saved must read back the new content and version |

A published article is cached under `cms:article:published` in Caffeine (in each process) and Redis (shared). Any write that can change what an address shows — on either server — evicts it on every node. For that to work both servers must use the same `arch-forge.cache.composite.key-prefix` (they ship with `archforge`).

## Why the controllers are not in the module

`archforge-module-cms` holds the entity, the rules and the service. Its controllers live in the two servers because the same module is exposed twice with different audiences and paths: `/admin/cms/*` for reviewers, `/web/*` for readers and authors.

## Demo content

With the `dev` profile the database comes with two categories and seven articles, one in every state (four published, one waiting for review, one sent back, one scheduled for tomorrow). Set `ARCH_FORGE_DEMO_DATA=false` to start without them. They are never installed in staging or production.

## Related Pages

- [Your First Module](/guide/first-module)
- [C-end Web](/guide/c-end-web)
- [Scheduled Jobs](/modules/scheduler)
