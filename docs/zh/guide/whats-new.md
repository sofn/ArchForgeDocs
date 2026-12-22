# 更新说明

文档站手工变更记录。数据截止 **2026-12**。

## 2026-12 — ArchForgeWeb：Node BFF 后的 React SPA

- **架构（ADR-0018）**：ArchForgeWeb 是 React Router SPA，由自己的 Node 22 BFF 托管。服务器为每个公开页面写入 `<head>`（标题、描述、canonical、hreflang、Open Graph、JSON-LD），对缺失文章/未知路径返回真实 404 状态，并生成完整 sitemap；文章正文仍由浏览器渲染。
- **加固**：修复 dev CSP nonce 不一致；补充 404、预压缩、`/healthz` 与优雅退出；客户端地址不可伪造（`TRUSTED_PROXY_HOPS=0` 只信任 socket），所有后端调用带超时与 `X-Forwarded-For`，登录/注册请求体上限 64 KB，删除 `/api/revalidate`，服务端加载 `.env.local`，代码生成不再改写已应用迁移（ArchForge）。
- **门禁与上下文**：`pnpm verify [--e2e] [--contract] [--audit] [--json]` 成为唯一入口；ESLint 强制类型感知 promise/安全/导入边界规则；Vitest 覆盖率下限；Playwright 针对生产服务器运行；CODEOWNERS + `change-tier.mjs` + `repo-context.test.ts` 守卫上下文；Prettier 成为门禁；CI 运行 verify、构建并冒烟镜像，Actions 按 SHA 钉选。
- **跨仓**：ArchForge 的 `repos.yaml`、`frontend-page-dev`、`archforge build --allinone`（装配 `dist` + `dist-server` + `package.json`，s6 服务 `web`）、部署变量（`API_BASE_URL`、`SITE_URL`、`WEB_PUBLIC_URL=<site>/api/proxy`）与 ADR-0018。

## 2026-12 — Spring Boot 4.2、全仓审计清零、Next.js 16.5 与管理端修复

- **底座升级**：后端升级至 **Spring Boot 4.2.0**、Gradle 9.9.3、Sa-Token 1.46.0、Flyway 12.11.0、OpenTelemetry 1.68.0、JUnit 6.1.3、Spock 2.5、Testcontainers 2.0.5；Spring Boot 版本号收敛至 `gradle.properties` 单一来源；Error Prone 2.53.0 重新开启 `UnusedVariable`。
- **认证与账号加固**：
  - 管理端与 C 端对不存在的账号返回与密码错误一致的响应（不再报 500 或泄露账号存在性）；找回密码不再泄露邮箱是否已注册。
  - 验证码连续猜错 5 次自动作废且日志不再打印明文验证码，四个 C 端认证/发码接口全部加上按 IP 限流；Flyway V29 为 `username` / `email` 建立唯一索引（含已软删除行）。
  - 修改或重置密码同步吊销该用户在管理端与 C 端的全部会话与 refresh token；C 端 refresh token 使用独立 30 天有效期与原子 `GETDEL` 一次性轮换。
  - `staging` 与 `prod` 一并拒绝管理端登录明文密码回退。
- **权限、调度与安全**：
  - 移除 20 个管理端控制器的类级 `@SaCheckRole("ADMIN")`，改由各方法 `@SaCheckPermission` 与 `@DataPermission` 真正生效；登录过滤目录空白权限；删除角色同步清理 `sys_role_menu`。
  - 定时任务 `allowed-job-beans` 为空时失败关闭并在执行前复核；`DemoSchedulerJobBean` 限定 `dev` / `test` profile；`PinnedLoaderJavaDeserializer` 增加 `ObjectInputFilter` 与严格类白名单。
  - 元表格 JSON 过滤参数名改用计数器（消除 SQL 注入）；JSON 请求体限制 2 MiB（超限 413）；`TRUSTED_PROXIES` 支持 CIDR；`@RepeatSubmit` 改为单条原子 `SET NX PX` 并按客户端 IP 隔离匿名请求；`ApiSignInterceptor` 先验签再占位 nonce 并绑定 HTTP 方法与目标路径；`/admin/idempotent/token` 与 `/web/idempotent/token` 要求登录并限流；`XssRequestWrapper` 补齐 `getHeaders` 转义。
- **ChatAI、文件与运维**：
  - ChatAI 会话迁入 Redis（每用户 20 会话、每会话 100 消息、闲置 7 天过期）；C 端文件下载公开路径可选填充 `LoginContext` 使私有文件上传者可正常下载；后台删文件改为先删 DB 再删存储，S3 建桶仅响应 404；后端 Dockerfile 默认设置 `TZ=Asia/Shanghai`。
- **ArchForgeWeb 全面重构与美化（`React Router 7` + `Vite 8` + `shadcn/ui`）**：
  - 将 `ArchForgeWeb` 重新设计并迁移至 **React Router v7**、**shadcn/ui（Radix UI）+ Tailwind CSS v4**、**Zustand**、**TanStack Query**、**TanStack Table**（通用 `<DataTable />` 驱动我的文章、操作日志与文章表格视图切换）以及 **React Hook Form + Zod**（分栏认证表单、实时密码强度条与分栏实时预览 Markdown 写作工作台）。
  - 内置统一的 **Node 22 HttpOnly BFF + Nonce CSP 服务**（同时驱动 Vite 开发态中间件与生产容器 `dist-server/server/index.js`），完整保留零令牌浏览器存储、同源 CSRF 校验、按会话隔离刷新与 AI 爬虫拦截，客户端 gzip 体积降至 **351.1 kB JS / 10.4 kB CSS**，5/5 Playwright E2E 与 CSP 测试全绿。
- **AI 原生 L4 平台落地（`ArchForge#16`）**：
  - 合并 WP-0…WP-5：可信 `.agents/` 上下文与 `AgentAssetsConsistencyTest`、可失败契约（`oasdiff`）与覆盖率门禁、`./archforge verify --json` 与 MCP `tools/call`、离线定义驱动代码生成（`archforge meta generate` + 黄金模块 `archforge-codegen-golden`）以及基于 CODEOWNERS 的自治分级（`scripts/change-tier.py` + `scripts/ai-metrics.py`）。
- **ArchForgeWeb（2026-12 前序加固）**：
  - `[locale]/layout.tsx` 将 CSP `x-nonce` 透传给 `ThemeProvider`，彻底修复深色模式首屏闪白与控制台 CSP 拦截（新增 `csp.spec.ts` 回归守护）。
  - 升级 Next.js 至 `16.5.1`、Vitest 至 `4.1.12`，补齐 `cross-spawn`/`vite`/`ws`/`fast-uri`/`semver` 安全钉选，恢复主干 CI 绿色。
  - 将 `apps/web/middleware.ts` 迁至 `apps/web/src/proxy.ts`，修复 `next dev` 与 Playwright `webServer` 忽略中间件的问题。
- **ArchForgeAdmin**：
  - Flyway V30 修正服务监控菜单路径（`/monitor/server/index`）消除白屏；退出登录调 `POST /admin/auth/logout` 吊销服务端会话；首页仪表盘与用户管理页辅助查询按权限守卫（无权限角色 0 个 403 弹窗）；默认隐藏模板演示菜单与静态 `chatai`；`.prettierignore` 忽略自动生成的 SDK 类型文件，消除 CI SDK 同步格式漂移。
  - 原始 SVG 图标接入 `DOMParser` 严格白名单净化，移除 4 处 `ElMessageBox.confirm` 的 `dangerouslyUseHTMLString` 改用 Vue VNode，加固 `frameSrc` 协议校验与 `<iframe sandbox>`，补齐 Axios 401 单飞刷新与 `/admin/...` 上传路径，未勾选免登录时 `user-info` 存入 `sessionStorage`，登出彻底清理缓存路由并净化打印/滚动 DOM。
- **扩展专项审计清零（CLI、Meta-Designer、Starters、CMS 与 BFF）**：
  - **CLI 与 Meta-Designer**：修复 `MetaTableValidator` 32 位小数位数溢出、代码生成目录防误删/符号链接逃逸与模板注入、`RedisUtil.setCacheList` 可变参错绑、Jackson 3 `JsonUtil` 回归及 CLI 删卷二次确认。
  - **Starters**：Redisson 默认 Codec 钉死为 `StringCodec.INSTANCE` 并为缓存同步绑定非多态 JSON Codec、对齐 `spring.data.redis.ssl.enabled` 与 ACL 用户名、消除 `server-web` 原生 JDK 序列化、请求/响应日志有界捕获 + 全字段防 CRLF/TSV 注入 + CIDR 代理识别、多级缓存事务 `afterCommit` 同步、`DistributedLockAspect` 切换 `SimpleEvaluationContext` + fail-fast SpEL + `@Order` 优先于事务、`@Async` 与 `StructuredTaskScope` 透传 OTel+MDC。
  - **CMS**：新增保护 Markdown 语法的 `CmsContentSanitizer`、C 端投稿默认 `DRAFT`（`arch-forge.cms.web-auto-publish=false`）配 `@RateLimit` 与作者自预览、状态变更收口至 `/publish`/`/offline`、图片上传统一走 `FileUploadValidator`（禁 SVG）、消除管理端 N+1/2N+1 查询，并新增 Flyway `cms/V2`（软删部分唯一索引、`@Version` 乐观锁与二级索引）。
  - **ArchForgeWeb BFF**：代理刷新按 `refreshToken` 哈希隔离彻底杜绝跨用户串号、`/api/proxy/*` 强制归一化 `web/` 白名单与 `tokenName` 头白名单、BFF 写接口加同源 CSRF 校验、新增 `GET /api/auth/refresh` 保活 SSR 会话、`/api/revalidate` 改用请求头与常量时间比较、生产启用 HSTS。
  - **CI**：`ArchForge` GitHub Actions 全面升级至原生 Node 24 主版本（`checkout@v7`、`setup-java@v6`、`setup-node@v7`、`setup-gradle@v6`、`upload-artifact@v7`、`download-artifact@v8`）。

## 2026-10 — 安全与运维加固

- **元表格**：所有会进入 DDL 的值都既校验、又严格渲染——默认值按类型处理，REFERENCE 显示表达式改为白名单文法（`ref.<列名>`、`'字符串'`、`||`），`前缀 + 编码` 整体校验；同名物理表已存在时拒绝创建（请用导入）。每个接口都有自己的 `meta-table:*` 权限。`meta check` 会报告登记了但物理表不存在的表。
- **运维**：`staging` / `prod` 把 actuator 放到独立管理端口（admin `8089`、web `8091`），探针是业务端口上的 `/livez` 与 `/readyz`。日志行带 `[traceId,requestId]`。Prometheus 通过 DNS 发现后端。
- **密钥**：prod 的 Redis 必须设置 `REDIS_PASSWORD`；Redis 值按类型白名单反序列化；`AESEncrypter` 不再有内置密钥（改用 AES-GCM）；请求日志能盖住各种凭据键名变体（`accessToken`、`refresh_token` 等），staging/prod 不再记录请求/响应体。
- **CLI**：`db init` / `db update` / `init` / `up` 改用按模块迁移的 `flywayMigrateAll`，传入数据库凭据，迁移失败即报错；`doctor` 输出 ASCII 的 `[ OK ]` / `[FAIL]`。
- **C 端 API**：客户端错误返回 `404` / `405` / `400` 问题详情，不再是 `500`。
- **权限**：每个管理端处理器都有自己的权限，并且每个被校验的权限码都能通过菜单或按钮授予（定时任务、文件上传/删除、CMS 图片上传以前校验的权限码谁都拿不到）。元表格生成代码需要 `meta-table:generate`；`copy` 返回新的 `tableCode`。
- **加固**：dev/test 之外 `500` 不再泄露异常细节；staging 必须配置明确的 CORS 来源；API 签名覆盖请求体；移除 `JWT_SECRET`（sa-token，不用 JWT）。
- **告警**：按应用并带流量门槛的错误率、整堆内存、两级磁盘、数据库连接池耗尽；Alertmanager 投递到 `ALERT_WEBHOOK_URL`；prod/staging 链路采样 10%。
- **CLI**：`init` 不加 `--write` 时是纯演练，也不再生成没人读取的 `AES_KEY`。
- **复审修复**：prod/staging 部署脚本从正确的目录导入种子数据；`docker-compose.prod.yml` 补齐管理端必需的变量；REFERENCE 字段只能关联本表或已登记的元表格；数据范围失败关闭；生成的控制器校验权限；告警新增 `ApplicationMissing`；带点的页面路径也有 CSP；元表格编辑页显示加载到的定义。
- **prod 管理端登录**：服务端下发 RSA 公钥（`getConfig` → `rsaPublicKey`），登录页用 RSA-OAEP / SHA-256（WebCrypto）加密——此前任何客户端都登不进 prod 部署。解不开的密码按密码错误处理。
- **审计 IP**：每个请求只按可信代理解析一次；请求日志、操作日志、登录日志不再采信任何人发来的 `X-Forwarded-For`。清空审计日志需要 `remove` 权限。
- **请求日志**：脱敏改为线性扫描——在记录载荷的 profile（dev/test）里，超长值（base64 验证码图片、大量转义字符的请求体）会撑爆栈，让 `GET /admin/auth/captchaImage` 返回 500；每个请求只记录一次。
- **元表格取值**：JSON/GEO 列接受对象和数组；不在字典里的 ENUM 值——或字典根本不存在——都会被拒绝；唯一字段上的重复值返回 `10408` 而不是 500。
- **CLI**：`meta check/export/import` 不再启动任务调度器（`arch-forge.scheduler.enabled=false`）。
- **结构**：Repository 属于模块内部，其他模块通过 api 服务读取（[ADR-0010](https://github.com/sofn/ArchForge/blob/main/docs/adr/0010-repositories-are-internal.md)）。删除未使用的 `common.constant.Constants`。module-task、admin-user 补了测试并提高覆盖率地板。
- **运维**：staging 的 Redis 与 prod 一样必须设置 `REDIS_PASSWORD`；server-web 的链路按比例采样、服务名为 `server-web`；请求日志 IP 只信任可信代理；CI 额外按 prod 拓扑启动（管理端口、探针）。
- **元表格**：字段长度 / 精度 / 小数位与 ARRAY 元素类型在执行 DDL 前校验。
- **管理端**：删除 xlsx / mqtt 演示页及两个依赖（已知漏洞且无修复版本）。
- **流程**：只保留一套 ADR（[ArchForge/docs/adr](https://github.com/sofn/ArchForge/tree/main/docs/adr)），每个仓库都有 `CONTRIBUTING.md`，CI 统一为 trunk-based。
- **请求日志**：`mask-fields` 现在按键名片段匹配（`token` 也会遮住 `accessToken`），见[配置](./configuration.md)。

## 2026-04

- 新增契约先行、AI 协作指南，以及首批 4 篇 ADR。
- 首页改成五仓 + AI Agent 叙事，不再堆 14 个无分组 feature。
- 对比表谈架构，不再用过时的「RuoYi = Spring Boot 2.x」。芋道 / RuoYi-Vue-Pro 已在 `master-jdk25` 提供 Spring Boot 4.1 + JDK 25（见 [2026-06 changelog](https://doc.iocoder.cn/changelog/2026-06/)）。
- ArchForgeSpec 增加 GitHub Actions（OpenAPI lint + 路径/枚举检查）。
- C 端上传拒绝 SVG/HTML；菜单类型与后端 1/2/3/4 对齐。

仍 **没有** 托管公开 Demo，请本地运行。
