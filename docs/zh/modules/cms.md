# CMS（示例）

CMS 示例是一条贯穿两个应用的业务线：作者在 C 端投稿，审核人通过或者退回，草稿可以定时自动发布，读者读到的内容来自缓存。只有部分模块才需要的能力都放在这里展示；每个模块都需要的那些，见[写第一个模块](/zh/guide/first-module)。

## 一篇文章的一生

```
           退回（写明原因）               作者修改
  草稿 ─────────────────────▶ 已退回 ───────────────▶ 草稿
    │
    │ 发布，或者到了定时发布的时间
    ▼
 已发布 ──── 下线 ───▶ 已下线 ──── 发布 ───▶ 已发布
```

状态只能通过 `CmsArticle` 上的方法改（`publish()`、`offline()`、`reject()`、`schedule()`），没有 setter。

## 一、投稿（`server-web`）

| 步骤 | 接口 | 用到的能力 |
|------|------|------------|
| 申请一次性 Token | `GET /web/idempotent/token` | — |
| 投稿 | `POST /web/articles`，带请求头 `X-Idempotent-Token` | `@Idempotent(type = TOKEN)`：Token 只能用一次，重试不会产生第二篇。`@RateLimit` 限制每人每分钟 5 次 |
| 修改或删除还没发布的文章 | `PUT /web/user/articles/{id}`、`DELETE /web/user/articles/{id}` | 请求体带 `version`。别人的文章等同"不存在"；地址（slug）不会变 |

文章的 HTML 在入库前由服务端清理。

## 二、审核（`server-admin`）

| 操作 | 接口 | 说明 |
|------|------|------|
| 发布 | `POST /admin/cms/article/{id}/publish` | 请求体带 `version`；版本过期返回 `ARTICLE_VERSION_CONFLICT` |
| 退回 | `POST /admin/cms/article/{id}/reject` | 原因必填，会显示给作者。被退回的文章一经修改就回到草稿 |
| 下线 | `POST /admin/cms/article/{id}/offline` | |
| 修改 | `PUT /admin/cms/article/update` | 带 `version`；过期的版本返回 `ARTICLE_VERSION_CONFLICT` |

退回和定时发布用的是 `cms:article:publish` 权限：能发布的人就是审核人。每个写操作都由 `@Log` 记录。

## 三、定时发布

`POST /admin/cms/article/{id}/schedule`，请求体 `{ "publishAt": "2026-12-24 09:00:00" }`（按服务器时间 `Asia/Shanghai`，必须晚于现在；`null` 表示取消）。设了时间的草稿仍然是草稿，没有额外的状态；作者一改，定时就取消，需要重新审核。

定时任务 `cms-publish-due` 每五分钟执行一次，把到点的草稿发布出去（`sys_job_log` 的保留期仍是待办）。它调用的 bean 是 `cmsScheduledPublishJob`，默认就在调度白名单里（`arch-forge.scheduler.allowed-job-beans`）。db-scheduler 保证一次触发只在一个节点执行，所以不需要加锁。见[定时任务](/zh/modules/scheduler)。

## 四、被读到（`server-web`）

| 接口 | 从哪里读 | 原因 |
|------|----------|------|
| `GET /web/articles`、`GET /web/categories` | 从库（`@DS("slave")`）；没有配置从库时读主库 | 公开列表可以容忍复制延迟 |
| `GET /web/articles/{slug}` | 两级缓存，然后是主库 | 作者刚保存完，必须立刻读到新的内容和版本号 |

已发布的文章缓存在 `cms:article:published` 里：每个进程里一份 Caffeine，Redis 里共享一份。任何一边的服务只要做了会改变"某个地址读到什么"的写操作，所有节点上的缓存都会失效。前提是两个服务用同一个 `arch-forge.cache.composite.key-prefix`（默认都是 `archforge`）。

## 为什么控制器不在模块里

`archforge-module-cms` 放的是实体、规则和服务。控制器在两个服务里，因为同一个模块要对两类人、用两套路径暴露：审核人用 `/admin/cms/*`，读者和作者用 `/web/*`。

## 演示内容

`dev` 环境的数据库带两个分类和七篇文章，每种状态都有（四篇已发布、一篇待审核、一篇被退回、一篇定时到明天）。设置 `ARCH_FORGE_DEMO_DATA=false` 可以不带它们启动。预发布和生产环境永远不会安装这些数据。

## 相关页面

- [写第一个模块](/zh/guide/first-module)
- [C 端 Web](/zh/guide/c-end-web)
- [定时任务](/zh/modules/scheduler)
