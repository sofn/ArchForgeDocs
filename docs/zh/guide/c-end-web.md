# C 端 Web（ArchForgeWeb）

ArchForgeWeb 是 ArchForge 的现代化 C 端 **React Router + shadcn/ui** 客户端。通过内置的同源 Node 22 HttpOnly BFF 仅对接 `server-web`（`:8081`），覆盖中英文国际化、Sa-Token 安全认证、社区文章、交互式数据表格、Markdown 写作工作台、个人工作台与 Playwright E2E 测试。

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
| 认证与 BFF | Node 22 BFF + Sa-Token（`StpWebUtil`） | 1.46.0 | HttpOnly Cookie 认证（`/api/auth/*` + `/api/proxy/*`）与每请求 Nonce CSP |
| Markdown | react-markdown + remark-gfm + rehype-highlight | 10.1.0 | 现代排版渲染、代码高亮与一键复制代码块 |
| 构建与测试 | Vite 8 + Turborepo + Vitest + Playwright | Vite 8.2.6 | 秒级构建、单元测试与真浏览器 E2E 回归 |

## 项目结构

```
apps/web/
├── index.html                  # SPA 入口模板（含 __CSP_NONCE__ 零闪屏主题引导）
├── vite.config.ts              # Vite 8 + React + Tailwind v4 + 开发态 BFF/CSP 插件
├── src/
│   ├── main.tsx                # 应用入口（QueryProvider + TooltipProvider + RouterProvider + Toaster）
│   ├── router.tsx              # React Router v7 路由定义（/:locale、AuthLayout、AppLayout、ProtectedRoute）
│   ├── server/                 # Node 22 HttpOnly BFF + Nonce CSP + 静态/SPA 服务（开发与生产同源）
│   ├── stores/                 # Zustand 状态：authStore.ts、preferencesStore.ts
│   ├── pages/                  # 首页、文章、详情、我的文章、写作、通知与日志、个人中心、改密、认证页
│   ├── components/             # ui/（shadcn/ui）、shared/（DataTable、ArticleCard、Markdown…）、layout/、providers/、theme/、boundaries/
│   ├── lib/                    # i18n/、http/、api/、query/、validation/、bots.ts、routes.ts
│   ├── styles/globals.css      # Tailwind v4 主题变量与 Markdown 排版
│   └── types/                  # 自动生成的 schema.d.ts + enums.generated.ts
├── messages/
│   ├── en.json                 # 英文文案
│   └── zh.json                 # 中文文案
├── e2e/                        # Playwright E2E 测试（home、articles、auth、locale、csp）
└── package.json
```

## 功能特性

### 认证、BFF 与 CSP 安全

- **HttpOnly BFF Cookie**：Node BFF 路由（`/api/auth/login`、`/api/auth/register`、`/api/auth/logout`、`/api/auth/refresh`）统一运行于 Vite 开发中间件与生产 Node 22 服务（`dist-server/server/index.js`）。后端令牌交换为 `HttpOnly; SameSite=Lax`（HTTPS 下 `Secure`）Cookie，**绝不**写入 `localStorage` 或 Zustand（仅保留 `hasSession` 标记）。
- **同源 API 代理**：浏览器请求经 `/api/proxy/[...path]` 转发，强制路径归一化并限定 `web/` 前缀白名单（阻断认证端点与上游 3xx）、白名单限制认证头名（`Authorization` / `satoken`）、按 `refreshToken` 哈希隔离单飞刷新、对写请求执行同源 `Origin` / `Sec-Fetch-Site` CSRF 校验，并按代理跳数（`TRUSTED_PROXY_HOPS`）执行内存有界限流。
- **Nonce CSP 与 HSTS**：开发与生产服务均为每次 HTML 请求生成随机加密 nonce 注入 `index.html`，启用 `script-src 'self' 'nonce-…' 'strict-dynamic'` 与 `connect-src 'self'`（生产零 `unsafe-inline`/`unsafe-eval`），并附带 `Strict-Transport-Security`。
- **按需刷新（`/api/revalidate`）**：仅接受 `Authorization: Bearer <REVALIDATE_SECRET>` 或 `X-Revalidate-Secret` 请求头并通过常量时间比较校验（拒绝 query 传密钥）。
- **AI 训练爬虫拦截**：在 Node 边缘层对训练爬虫返回 403（`src/lib/bots.ts`），搜索/引用爬虫保持放行。
- **路由守卫**：服务端 Cookie 守卫与 React Router `<ProtectedRoute />` 协同保护私有页面（`/{locale}/articles/me`、`/write`、`/profile`、`/notifications`、`/change-password`）。

### 国际化

- 默认语言：**英文（`en`）**；支持语言：`en`、`zh`。
- URL 带语言前缀（`/en/...`、`/zh/...`）；`GET /` 按语言偏好自动跳转。
- 翻译目录位于 `apps/web/messages/{en,zh}.json`，由 `src/lib/i18n/index.ts` 提供 `useI18n` Hook。

### 工作台、文章与数据表格

- **个人工作台（`/:locale`）**：渐变 Hero 与时段问候、TanStack Query 实时指标、快捷操作、精选文章、系统通知与个人近期动态。
- **文章发现页（`/:locale/articles`）**：分类胶囊筛选、关键词检索、分页，以及持久化到 Zustand 的 **卡片 / TanStack Table 表格视图切换**。
- **文章阅读页（`/:locale/articles/:slug`）**：顶部阅读进度条、预计阅读时长、代码高亮与一键复制代码块、分享与复制链接。
- **我的文章工作台（`/:locale/articles/me`）**：基于 TanStack Table 的排序/搜索/列显隐表格管理（草稿与已发布状态徽章）+ 卡片视图切换。
- **写作工作台（`/:locale/write`）**：React Hook Form + Zod 校验的 Markdown 编辑器，支持 **分栏 / 编辑 / 预览** 模式（Zustand 持久化）、快捷格式工具栏、封面图拖拽上传（拦截 SVG）与正文插图。
- **通知与操作日志（`/:locale/notifications`）**：标签页切换系统公告与支持模块筛选/排序/检索的个人操作日志 TanStack Table。
- **个人中心与改密（`/:locale/profile`、`/:locale/change-password`）**：账号概览、头像上传演示、实时四段强度条改密表单。

## API 基础地址

Node BFF 连接 `server-web`（默认 `http://localhost:8081`）。

```text
# apps/web/.env.local
API_BASE_URL=http://localhost:8081
```

C 端（`:8081`）错误遵循 RFC 9457 `ProblemDetail`，成功响应包装为 `{code, message, data}`。

## 可用脚本

```bash
pnpm dev                                # 启动 Vite 8 开发服务器 + HttpOnly BFF（端口 3000）
pnpm build                              # 构建前端产物（dist/）+ Node BFF 服务（dist-server/）
pnpm --filter @archforge/web start      # 启动生产 Node 服务（端口 3000）
pnpm typecheck                          # TypeScript 类型检查（客户端 + 服务端）
pnpm lint                               # ESLint 代码检查（--max-warnings=0）
pnpm test                               # Vitest 单元测试
pnpm --filter @archforge/web size:check # 校验 JS/CSS gzip 体积预算
pnpm --filter @archforge/web test:e2e   # 运行 Playwright E2E 测试
```

## 快速开始

```bash
pnpm install
# 在 ArchForge 仓库启动后端：./gradlew :archforge-server-web:bootRun
pnpm dev
```

打开 [http://localhost:3000/en](http://localhost:3000/en)。

## 相关页面

- [技术栈](/zh/guide/tech-stack.md) — 完整技术选型
- [项目结构](/zh/guide/project-structure.md) — monorepo 组织方式
- [认证鉴权](/zh/modules/authentication.md) — Sa-Token（`StpAdminUtil` / `StpWebUtil`）
- [本地开发环境](/zh/guide/local-setup.md) — IDE 与环境配置
