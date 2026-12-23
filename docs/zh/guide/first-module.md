# 写第一个模块

`archforge-module-task` 是新业务模块照着抄的样板。它故意很小：只放每个业务模块都需要的东西。只有部分模块才需要的能力——定时任务、幂等 Token、缓存、从库——放在 [CMS 示例](/zh/modules/cms)里。

## 加一个模块的三条路

| 需求 | 走哪条路 |
|------|----------|
| 只有增删改查 | 写一份[元表格](/zh/modules/meta-table)定义，不写代码 |
| 增删改查加业务规则 | 用 `archforge meta generate` 生成骨架，再把规则写成实体上的方法 |
| 没有自己的表，或者规则是主体 | 照抄 `archforge-module-task` |

## task 模块里有什么

```
archforge-module-task/src/main/java/com/lesofn/archforge/task/
├── api/
│   ├── domain/Task.java            # 实体；状态只能通过 start() / complete() / cancel() 改
│   ├── dto/                        # 请求和响应类型，也就是 HTTP 契约
│   ├── errors/TaskErrorCode.java   # 每条会拒绝请求的规则一个错误码
│   └── service/TaskStats.java      # 其他模块唯一可以调用的东西（给仪表盘的计数）
└── internal/
    ├── dao/TaskQuery.java          # 列表的查询条件，用 @Query 声明
    ├── dao/TaskRepository.java
    ├── service/TaskService.java    # 事务、数据权限、版本检查
    └── web/TaskController.java     # 权限、操作日志、防重复提交
```

`internal` 对其他模块关闭；有架构测试守着，越界访问会让构建失败。

## 每项能力在哪里

| 能力 | 怎么做 | 文件 | 说明 |
|------|--------|------|------|
| 列表查询 | `TaskQuery` 的字段加 `@Query`，交给 `QueryHelp.getPredicate` | `internal/dao/TaskQuery.java`、`TaskService.searchTasks` | `QueryHelp` 负责转义 `%` 和 `_`。它在运行时按名字找属性，所以 `TaskQueryTest` 在构建时检查每个名字 |
| 数据权限 | 服务方法上加 `@DataPermission`，每个查询过一遍 `DataScopeSpecification.apply` | `TaskService` | 读**和**写都过：范围外的任务等同"不存在" |
| 操作日志 | `@Log` | `TaskController` | 模块名取自 `@Tag`，摘要取自 `@Operation` |
| 防重复提交 | 新建接口加 `@RepeatSubmit` | `TaskController.create` | 同一用户在间隔内提交相同内容会被拒绝 |
| 并发修改 | 修改请求带 `version`，不一致时返回 `TASK_VERSION_CONFLICT` | `TaskService.updateTask` | 真正并发的保存也会转成同一个错误码 |
| 取别的模块的用户 | `UserDirectory.findByIds` | `TaskService` | 业务模块不依赖用户模块 |
| 状态机 | 实体上的方法；状态字段没有 setter | `api/domain/Task.java` | 非法的状态变化返回 `TASK_STATUS_TRANSITION_INVALID` |
| 一个走 HTTP 的测试 | 权限、校验、每条规则的错误码、数据权限、版本 | `TaskApiIntegrationTest`（在 `archforge-server-admin`） | 需要 Docker |

## 接口写法

管理端的每个资源都用同样的五种写法：

| 操作 | 方法和路径 |
|------|------------|
| 列表 | `POST /admin/task` |
| 新建 | `POST /admin/task/create` |
| 修改 | `PUT /admin/task/update`（请求体带 `id` 和 `version`） |
| 删除 | `POST /admin/task/delete` |
| 状态变化 | `POST /admin/task/start`、`/complete`、`/cancel` |

业务规则拒绝请求时，返回 HTTP 200、不为 0 的 `code`，原因在 `detail` 里。

## 试一试

`dev` 环境的数据库带三个演示账号（密码和 `admin` 相同）：

| 账号 | 部门 | 数据范围 | 看到的 |
|------|------|----------|--------|
| `demo.lead` | 研发部门 | 本部门及以下 | 研发部门的 6 条任务 |
| `demo.dev` | 研发部门 | 仅本人 | 自己的 4 条 |
| `demo.market` | 市场部门 | 仅本人 | 自己的 4 条 |

分别登录后打开**任务管理**对比。这三个账号的密码只在安装演示数据时从 `admin` 复制一次，之后修改 `admin` 密码
不会同步给它们；共享机器上请设 `ARCH_FORGE_DEMO_DATA=false` 或停用这些账号。

## 相关页面

- [CMS 示例](/zh/modules/cms)
- [元表格](/zh/modules/meta-table)
- [ORM 查询策略](/zh/guide/orm-query)
