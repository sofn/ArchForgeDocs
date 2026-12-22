# C 端 Web（ArchForgeWeb）

ArchForgeWeb 是 ArchForge 的现代化 C 端 **React Router + shadcn/ui** 单页应用。由一个小型 Node 22 服务托管 SPA 并运行同源 **HttpOnly BFF**，仅对接 `server-web`（`:8081`）。渲染模型——客户端渲染 SPA，由服务器写入每个公开页面的 `<head>` 与 HTTP 状态码——记录在 [ADR-0018](https://github.com/sofn/ArchForge/blob/main/docs/adr/0018-web-client-spa-behind-node-bff.md)。

## 技术栈

| 类别 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 路由 | React Router | 7.18.8 | `/en`、`/zh` 多语言路由、懒加载分包与受保护路由守卫 |
| UI | React + shadcn/ui（Radix UI） | React 19.2.8 | 无障碍 UI 原语、Lucide 图标、Sonner 通知 |
| 样式 | Tailwind CSS | 4.3.5 | 原子化 CSS 与浅/深色主题变量 |
| 状态管理 | Zustand | 5.1.0 | 客户端登录态指示（`useAuthStore`）与持久化偏好（`usePreferencesStore`） |
| 服务端数据 | TanStack Query + `openapi-fetch` | 5.101.4 | 缓存、变更失效与 OpenAPI 类型安全请求 |
| 数据表格 | TanStack Table | 8.21.3 | 通用 `<DataTable />`（排序、检索、列显隐、分页） |
| 表单校验 | React Hook Form + Zod | RHF 7.85 / Zod 4.6 | 登录/注册/改密/写作全量表单校验 |
| 服务器与 BFF | Node 22 `node:http` + Sa-Token（`StpWebUtil`） | 1.46.0 | 静态/SPA 服务、预压缩资源、`/api/auth/*` + `/api/proxy/*`、Nonce CSP、每页 `<head>` |
| Markdown | react-markdown + remark-gfm + rehype-highlight | 10.1.0 | 现代排版渲染、代码高亮与一键复制代码块 |
| 构建与测试 | Vite 8 + Turborepo + ESLint 10 + Prettier + Vitest + Playwright | Vite 8.2.6 | 秒级构建、类型感知 lint、覆盖率下限、生产服务器 E2E |

## 项目结构

```
apps/web/
├── index.html                  # SPA 入口模板（__CSP_NONCE__ 主题引导与 head 标记）
├── vite.config.ts              # Vite 8 + React + Tailwind v4 + 开发态 BFF/CSP/head 插件
├── src/
│   ├── main.tsx                # 应用入口（QueryProvider + TooltipProvider + RouterProvider + Toaster）
│   ├── router.tsx              # React Router v7 路由定义（/:locale、AuthLayout、AppLayout、ProtectedRoute）
│   ├── server/                 # Node 22 BFF：app.ts、bff.ts、head.ts、security.ts、load-env.ts、index.ts
│   ├── stores/                 # Zustand 状态：authStore.ts、preferencesStore.ts
│   ├── pages/                  # 首页、文章、详情、我的文章、写作、通知与日志、个人中心、改密、认证页
│   ├── components/             # ui/（shadcn/ui）、shared/（DataTable、ArticleCard、Markdown…）、layout/、providers/、theme/、boundaries/
│   ├── lib/                    # i18n/、http/、api/、query/、validation/、bots.ts、routes.ts、site-meta.ts、use-document-title.ts
│   ├── styles/globals.css      # Tailwind v4 主题变量与 Markdown 排版
│   └── types/                  # 自动生成的 schema.d.ts + enums.generated.ts
├── messages/en.json, zh.json   # 翻译目录
├── e2e/                        # 针对生产服务器的 Playwright 测试（在 BFF 边界打桩）
├── scripts/                    # verify.mjs、change-tier.mjs、check-bundle-size.mjs
└── .env.example                # 代码读取的全部变量与默认值
```

## 功能特性

### 认证、BFF 与 CSP 安全

- **HttpOnly BFF Cookie**：Node BFF 路由（`/api/auth/login`、`/api/auth/register`、`/api/auth/logout`、`/api/auth/refresh`）统一运行于 Vite 开发中间件与生产 Node 22 服务（`dist-server/server/index.js`）。后端令牌交换为 `HttpOnly; SameSite=Lax`（HTTPS 下 `Secure`）Cookie，**绝不**写入 `localStorage` 或 Zustand（仅保留 `hasSession` 标记）。
- **同源 API 代理**：浏览器请求经 `/api/proxy/*` 转发，强制路径归一化并限定 `web/` 前缀白名单（阻断认证端点与上游 3xx）、白名单限制认证头名（`Authorization` / `satoken`）、按 `refreshToken` 哈希隔离单飞刷新、对写请求执行同源 `Origin` / `Sec-Fetch-Site` CSRF 校验，并执行内存有界限流。
- **不可伪造的客户端地址与受控上游调用**：限流使用 socket 地址；只有 `TRUSTED_PROXY_HOPS` 声明的跳数才信任 `X-Forwarded-For`（默认 `0` 不信任任何转发头）。所有后端调用走统一入口，带超时（`UPSTREAM_TIMEOUT_MS`）、发送 `X-Forwarded-For`、不跟随重定向，日志只记录方法与路径。登录/注册请求体上限 64 KB。
- **Nonce CSP 与 HSTS**：Vite 开发插件与生产 Node 服务共用同一 HTML 标记函数，把每个请求的随机 nonce 写入 CSP 响应头与全部脚本（含 JSON-LD），启用 `script-src 'self' 'nonce-…' 'strict-dynamic'` 与 `connect-src 'self'`（生产零 `unsafe-inline`/`unsafe-eval`），并附带生产 `Strict-Transport-Security`。
- **AI 训练爬虫拦截**：在 Node 边缘层对训练爬虫返回 403（`src/lib/bots.ts`），搜索/引用爬虫保持放行。
- **路由守卫**：Node 服务对匿名访问已知私有页面（`/{locale}/articles/me`、`/write`、`/profile`、`/notifications`、`/change-password`）重定向到登录页；客户端导航由 React Router `<ProtectedRoute />` 守护。
- **服务器基础行为**：`/healthz` 公开；缺失的构建文件返回 404 `text/plain`；文本资源预压缩（`br` / `gzip`）；`SIGTERM`/`SIGINT` 处理完在途请求后优雅退出。`/api/revalidate` 端点已不存在。

### 爬虫与链接预览能看到什么

页面正文在浏览器渲染，但服务器在输出外壳前会算出响应的状态码与 `<head>`：

- 公开页面输出本地化标题与描述、canonical 与 `hreflang`（`en`、`zh`、`x-default`）。
- 文章页输出（转义后的）标题与摘要、canonical/hreflang、Open Graph、Twitter card 与 JSON-LD `Article` 结构化数据。
- 不存在的文章、未知路径与认证/私有页面返回真实 `404` / `noindex`；文章正文仍不在 HTML 中。
- `sitemap.xml` 列出 4 个静态页面与全部已发布文章的两种语言版本（每页 100 篇、最多 50 页、缓存 10 分钟；后端不可达时回退为静态链接）。文章 `<head>` 查询缓存 60 秒（最多 500 条），每个客户端每分钟最多触发 60 次未缓存查询。
- 设置 `SITE_URL` 时，`robots.txt`、`sitemap.xml`、`rss.xml` 的链接基于它生成（否则用请求 origin），伪造的 `Host` 头无法投毒。

### 国际化

- 默认语言：**英文（`en`）**；支持语言：`en`、`zh`。
- URL 带语言前缀（`/en/...`、`/zh/...`）；`GET /` 按语言偏好自动跳转。
- 翻译目录位于 `apps/web/messages/{en,zh}.json`，由 `src/lib/i18n/index.ts` 提供 `useI18n` Hook；链接统一用 `localePath(...)` 生成（由 lint 强制）。

### 工作台、文章与数据表格

- **个人工作台（`/:locale`）**：渐变 Hero 与时段问候、TanStack Query 实时指标、快捷操作、精选文章、系统通知与个人近期动态。
- **文章发现页（`/:locale/articles`）**：分类胶囊筛选、关键词检索、分页，以及持久化到 Zustand 的 **卡片 / TanStack Table 表格视图切换**。
- **文章阅读页（`/:locale/articles/:slug`）**：顶部阅读进度条、预计阅读时长、代码高亮与一键复制代码块、分享与复制链接。
- **我的文章工作台（`/:locale/articles/me`）**：基于 TanStack Table 的排序/搜索/列显隐表格管理（草稿与已发布状态徽章）+ 卡片视图切换。
- **写作工作台（`/:locale/write`）**：React Hook Form + Zod 校验的 Markdown 编辑器，支持 **分栏 / 编辑 / 预览** 模式（Zustand 持久化）、快捷格式工具栏、封面图拖拽上传（拦截 SVG）与正文插图。
- **通知与操作日志（`/:locale/notifications`）**：标签页切换系统公告与支持模块筛选/排序/检索的个人操作日志 TanStack Table。
- **个人中心与改密（`/:locale/profile`、`/:locale/change-password`）**：账号概览、头像上传演示、实时四段强度条改密表单。

### 配置

Node BFF 依次加载 `apps/web/.env.local` 与同目录下的 `.env`，真实环境变量优先。

| 变量 | 默认值 | 作用 |
|------|--------|------|
| `API_BASE_URL` | `http://localhost:8081` | Node BFF 调用后端的基础地址 |
| `TRUSTED_PROXY_HOPS` | `0` | 从右信任的 `X-Forwarded-For` 跳数；`0` 只信任 socket 地址 |
| `UPSTREAM_TIMEOUT_MS` | `15000` | 后端调用超时（最小 1000） |
| `SITE_URL` | 请求 origin | robots.txt、sitemap.xml、rss.xml 链接使用的公开源 |
| `HOSTNAME` / `PORT` | `0.0.0.0` / `3000` | 监听地址与端口 |
| `VITE_API_BASE_URL` | `http://localhost:8081` | 构建期浏览器兜底地址 |
| `VITE_ALLOWED_IMAGE_DOMAINS` | （空） | 封面图额外允许的主机（站点自身 origin 始终放行） |
| `E2E_PORT` / `E2E_USERNAME` / `E2E_PASSWORD` | `3000` / 空 | Playwright 服务端口与可选登录凭据 |

C 端（`:8081`）错误遵循 RFC 9457 `ProblemDetail`，成功响应包装为 `{code, message, data}`。

## 可用脚本

`pnpm verify` 是唯一门禁：一次运行 format、lint、typecheck、带覆盖率下限的测试、构建与包体积预算。

```bash
pnpm verify                             # format、lint、typecheck、test+coverage、build、size
pnpm verify --e2e                       # + 针对生产服务器的 Playwright
pnpm verify --contract --audit          # + 接口类型同步与 pnpm audit（high/critical）
node apps/web/scripts/verify.mjs --json # 标准输出最后一行为机器可读结果
pnpm dev                                # 启动 Vite 8 开发服务器 + HttpOnly BFF（端口 3000）
pnpm build                              # 构建前端产物（dist/）+ Node BFF 服务（dist-server/）
pnpm --filter @archforge/web start      # 启动生产 Node 服务（端口 3000）
pnpm typecheck                          # TypeScript 类型检查（客户端 + 服务端）
pnpm lint                               # ESLint（类型感知规则，--max-warnings=0）
pnpm test                               # Vitest + 覆盖率下限
pnpm --filter @archforge/web size:check # 校验 JS/CSS gzip 体积预算
pnpm --filter @archforge/web test:e2e   # 运行 Playwright E2E 测试
pnpm --filter @archforge/web gen:api    # 从契约重新生成 schema.d.ts
```

## 测试

- **Vitest**（`apps/web/src/**/*.test.ts`）：BFF 路由、限流、客户端地址、上游超时、`<head>` 解析、sitemap 缓存、dev nonce、环境加载、路由辅助、图片白名单、表单校验与 Zustand store。覆盖率下限：lines 72 / statements 70 / branches 66 / functions 45；`src/server/**` lines 85 / branches 70。
- **Playwright**（`apps/web/e2e/`）：在 `E2E_PORT`（默认 3000）用 `pnpm build && pnpm start` 启动**生产**服务器，在 BFF 边界打桩接口，覆盖文章跳转、缺失 chunk 404、CSP nonce、语言切换与首页；设置 `E2E_USERNAME` / `E2E_PASSWORD` 时运行登录用例。CI 运行 `pnpm verify --e2e --contract --audit` 以及镜像冒烟（`/healthz`、nonce CSP、404、brotli、`docker stop` 优雅退出）。
- **上下文门禁**：`src/repo-context.test.ts` 在 `.env.example`、规则文件路径/脚本、CODEOWNERS、路由表或兄弟仓 ArchForge 描述与代码漂移时报错。

## 快速开始

```bash
pnpm install
# 在 ArchForge 仓库启动后端：./gradlew :archforge-server-web:bootRun
pnpm dev
```

打开 [http://localhost:3000/en](http://localhost:3000/en)。

## 部署

```bash
docker build -t archforge-web-ui .
docker run -p 3000:3000 \
  -e API_BASE_URL=http://server-web:8081 \
  -e SITE_URL=https://www.example.com \
  archforge-web-ui
```

- 容器监听 `PORT`（默认 3000），提供 `/healthz`，收到 `SIGTERM` 时优雅退出。
- 前面有反向代理时：设置 `X-Forwarded-Proto` 并覆盖 `X-Forwarded-Host`（BFF 据此推导公开源），并把 `TRUSTED_PROXY_HOPS` 设为代理跳数。
- 后端侧把 `WEB_PUBLIC_URL` 设为 `<site>/api/proxy`，让文件下载经 BFF 提供（与 API 共用每客户端限流；后续可在 nginx 直连 `/web/file/` 绕开）。设为站点源仅在边缘代理同时把 `/web/file/` 请求转发给后端时才可行。并把 BFF 地址加入 `TRUSTED_PROXIES`，后端按 IP 的限流才能看到真实访客。
- **一体化镜像**：`./archforge build --allinone` 装配 `apps/web/dist`、`dist-server` 与 `package.json`；s6 服务 `web` 在 nginx 后运行 BFF，`TRUSTED_PROXY_HOPS` 默认为 `1`（容器外还有一层代理终止 TLS 时设为 `2`）。独立的 Web 镜像标签为 `archforge-web-ui:<profile>`。

## 相关页面

- [技术栈](./tech-stack.md) — 完整技术选型
- [项目结构](./project-structure.md) — 仓库组织方式
- [认证鉴权](../modules/authentication.md) — Sa-Token（`StpAdminUtil` / `StpWebUtil`）
- [本地开发环境](./local-setup.md) — IDE 与环境配置
