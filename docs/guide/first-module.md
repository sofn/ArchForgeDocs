# Your First Module

`archforge-module-task` is the reference a new business module is copied from. It is small on purpose: it carries what every business module needs and nothing else. Capabilities only some modules need — a scheduled job, an idempotency token, a cache, a read replica — are shown by the [CMS example](/modules/cms) instead.

## Three ways to add a module

| The requirement | Take this road |
|-----------------|----------------|
| Create, read, update, delete only | A [meta table](/modules/meta-table) definition — no code |
| CRUD plus business rules | Generate a skeleton with `archforge meta generate`, then write the rules as methods on the entity |
| No table of its own, or rules first | Copy `archforge-module-task` |

## What is in the task module

```
archforge-module-task/src/main/java/com/lesofn/archforge/task/
├── api/
│   ├── domain/Task.java            # the entity; state changes only through start() / complete() / cancel()
│   ├── dto/                        # request and response types — the HTTP contract
│   ├── errors/TaskErrorCode.java   # one code per rule that can refuse a request
│   └── service/TaskStats.java      # the only thing other modules may call (counts for the dashboard)
└── internal/
    ├── dao/TaskQuery.java          # the list filter, declared with @Query
    ├── dao/TaskRepository.java
    ├── service/TaskService.java    # transactions, data scope, version check
    └── web/TaskController.java     # permissions, operation log, double-submit guard
```

`internal` is closed to every other module; an architecture test fails the build if anything reaches into it.

## Where each capability lives

| Capability | How | File | Note |
|------------|-----|------|------|
| List filter | `TaskQuery` fields with `@Query`, passed to `QueryHelp.getPredicate` | `internal/dao/TaskQuery.java`, `TaskService.searchTasks` | `QueryHelp` escapes `%` and `_`. It finds attributes by name at run time, so `TaskQueryTest` checks every name at build time |
| Data scope | `@DataPermission` on the service method, `DataScopeSpecification.apply` on every query | `TaskService` | Reads **and** commands: a task outside the caller's scope reads as "not found" |
| Operation log | `@Log` | `TaskController` | The module name comes from `@Tag`, the summary from `@Operation` |
| Double submit | `@RepeatSubmit` on create | `TaskController.create` | The same body from the same user within the interval is refused |
| Stale editor | The update request carries `version`; a mismatch answers `TASK_VERSION_CONFLICT` | `TaskService.updateTask` | A truly concurrent save is turned into the same code |
| Users of another module | `UserDirectory.findByIds` | `TaskService` | A business module never depends on the user module |
| State machine | Methods on the entity; the status has no setter | `api/domain/Task.java` | An illegal move answers `TASK_STATUS_TRANSITION_INVALID` |
| One test over HTTP | Permission, validation, every rule's code, data scope, version | `TaskApiIntegrationTest` (in `archforge-server-admin`) | Needs Docker |

## The HTTP shape

Every admin resource uses the same five shapes:

| Operation | Method and path |
|-----------|-----------------|
| List | `POST /admin/task` |
| Create | `POST /admin/task/create` |
| Update | `PUT /admin/task/update` (the body carries `id` and `version`) |
| Delete | `POST /admin/task/delete` |
| State change | `POST /admin/task/start`, `/complete`, `/cancel` |

A business rule that refuses a request answers HTTP 200 with a `code` other than 0 and the reason in `detail`.

## Try it

With the `dev` profile the database comes with three demo accounts (password: the same as `admin`):

| Account | Department | Data scope | Sees |
|---------|------------|------------|------|
| `demo.lead` | R&D | Department and below | The 6 tasks of R&D |
| `demo.dev` | R&D | Only self | Their own 4 tasks |
| `demo.market` | Marketing | Only self | Their own 4 tasks |

Log in as each and open **Task Management**. Their passwords are copied from `admin` once when demo data is
installed and do **not** follow later `admin` password changes; set `ARCH_FORGE_DEMO_DATA=false` on shared hosts
or disable these accounts.

## Related Pages

- [CMS example](/modules/cms)
- [Meta Table](/modules/meta-table)
- [ORM Query Strategy](/guide/orm-query)
