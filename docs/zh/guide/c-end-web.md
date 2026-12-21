# C 端 Web（ArchForgeWeb）

ArchForgeWeb 是 ArchForge 的 C 端 Next.js 客户端。只对接 `server-web`（`:8081`），覆盖国际化、Sa-Token 认证、文章、仪表盘与 Playwright E2E 测试。

## 技术栈

| 类别 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 框架 | Next.js | 16.5.1 | React 框架，App Router |
| UI | React | 19.2.8 | 组件库 |
| 语言 | TypeScript | 5.8.3 | 类型安全的 JavaScript |
| 样式 | Tailwind CSS | 4.3.3 | 原子化 CSS |
| 组件 | shadcn/ui + lucide-react | — | 无头 UI 原语与图标 |
| 国际化 | next-intl | 4.13.4 | 英文 / 中文多语言（`/en`、`/zh`） |
| 认证 | Sa-Token（`StpWebUtil`） | 1.46.0 | HttpOnly BFF Cookie 认证（`/api/auth/*` + `/api/proxy/*`） |
| Markdown | react-markdown + remark-gfm + rehype-highlight | — | 文章内容渲染 |
| E2E 测试 | Playwright | 1.61.1 | 端到端测试 |
| 构建 | Turborepo + pnpm workspaces | — | monorepo 编排 |

## 项目结构

```
apps/web/
├── src/
│   ├── proxy.ts                # 多语言前缀 + nonce CSP + AI 训练爬虫拦截 + 登录守卫
│   ├── app/
│   │   ├── [locale]/           # 带语言前缀的路由（/en、/zh）
│   │   │   ├── (marketing)/    # 公开页面：首页、文章列表与详情
│   │   │   ├── (auth)/         # 登录、注册、找回密码
│   │   │   └── (user)/         # 受保护页面：我的文章、写文章、个人中心、修改密码、通知
│   │   ├── api/                # BFF 路由：auth/login|register|logout|refresh、proxy/[...path]、og、revalidate
│   │   └── rss.xml/ sitemap.ts robots.ts
│   ├── components/             # ui/、shared/、layout/、providers/、theme/、boundaries/
│   ├── i18n/                   # next-intl 导航 / 路由 / 请求配置
│   ├── lib/                    # http/（client、server、auth-cookies、origin-check、proxy-path、rate-limit）、api/、query/、bots.ts
│   └── types/                  # 自动生成的 schema.d.ts + enums.generated.ts
├── messages/
│   ├── en.json                 # 英文翻译
│   └── zh.json                 # 中文翻译
├── e2e/                        # Playwright E2E 测试（home、articles、auth、locale、csp）
├── next.config.ts
└── package.json
```

## 功能特性

### 认证与 CSP 安全

- **HttpOnly BFF Cookie**：BFF 路由（`/api/auth/login`、`/api/auth/register`、`/api/auth/logout`、`/api/auth/refresh`）将后端令牌转为 `HttpOnly; Secure; SameSite=Lax` Cookie。全部 BFF 写接口校验同源 `Origin` / `Sec-Fetch-Site`，`GET /api/auth/logout` 仅清理本地 Cookie 并严格校验同源重定向防 Logout CSRF 与开放重定向。
- **同源 API 代理**：浏览器请求经 `/api/proxy/[...path]` 转发，强制路径归一化并限定 `web/` 前缀白名单（阻断认证端点与上游 3xx 重定向）、白名单限制认证头名（`Authorization` / `satoken`）、按 `refreshToken` 哈希隔离单飞刷新（绝不跨用户共享），并按代理追加的真实客户端 IP（`TRUSTED_PROXY_HOPS`）执行内存有界限流。
- **Nonce CSP 与 HSTS**：`src/proxy.ts` 为每个请求生成一次性 nonce（通过 `x-nonce` 请求头 → `[locale]/layout.tsx` → `ThemeProvider nonce`），生产环境启用 `script-src 'self' 'nonce-…' 'strict-dynamic'` 与 `connect-src 'self'`，`next.config.ts` 生产环境附带 `Strict-Transport-Security`。
- **按需缓存刷新（`/api/revalidate`）**：仅接受 `Authorization: Bearer <REVALIDATE_SECRET>` 或 `X-Revalidate-Secret` 请求头并通过常量时间比较校验（拒绝 URL query 传密钥）。
- **路由守卫**：`src/proxy.ts` 将未登录访问受保护页面（`/{locale}/articles/me`、`/write`、`/profile`、`/notifications`、`/change-password`）重定向至 `/{locale}/login`；`(user)` 布局在 AccessToken 过期但仍持有有效 `refreshToken` 时经 `/api/auth/refresh` 无感续期。
- **修改/重置密码**：同时吊销该用户在管理端与 C 端的全部会话和 refresh token。

### 国际化

- 默认语言：**英文（`en`）**；支持语言：`en`、`zh`。
- URL 带语言前缀（`/en/...`、`/zh/...`）；`GET /` 由 `src/proxy.ts` 重定向至 `/en`。
- 翻译文件位于 `apps/web/messages/`。

### 仪表盘

首页（`/en` 或 `/zh`）展示：

- 基于时间的问候语（早上好/下午好/晚上好）。
- 运营指标：用户总数、当前在线（带缓存）、今日登录、今日操作。
- 快捷入口：文章、写文章、个人中心、通知。
- 最新通知与当前登录用户本人的操作日志（绝不返回后台管理员日志）。

### 文章

- **公开文章列表**（`/articles`）：支持分类筛选与分页。
- **文章详情**（`/articles/{slug}`）：Markdown 渲染，支持封面图。
- **我的文章**（`/articles/me`）：登录后查看。
- **写文章**（`/write`）：填写标题、摘要、分类、上传封面图、Markdown 正文。

### 个人中心与设置

- `/profile` — 展示当前用户信息。
- `/change-password` — 修改密码（旧密码、新密码、确认密码）。
- `/notifications` — 系统通知列表。

### 响应式布局

- 桌面端：顶部 Header 导航 + 语言切换。
- 移动端：底部 Tab 导航。
- 使用 Tailwind CSS 工具类实现间距与网格自适应。

## API 基础地址

前端连接 `server-web`（默认 `http://localhost:8081`）。

```text
# apps/web/.env.local
NEXT_PUBLIC_API_BASE_URL=http://localhost:8081
```

管理端（`:8080`）成功响应包装为 `{code, message, data}`。C 端（`:8081`）错误使用 RFC 9457 `ProblemDetail`。

客户端的错误保留各自的状态码——路径不存在 `404`、方法不对 `405`、参数缺失或类型不对、请求体无法解析 `400`——响应体的 `code` 属性等于状态码。`500` 只表示真正的服务端故障。

## 主要 API 接口

| 接口 | 方法 | 说明 |
|------|------|------|
| `/web/login` | POST | 用户名密码登录 |
| `/web/logout` | POST | 退出登录 |
| `/web/user/profile` | GET | 当前用户信息 |
| `/web/user/change-password` | POST | 修改密码 |
| `/web/user/articles` | GET | 我的文章（分页） |
| `/web/dashboard/metrics` | GET | 仪表盘指标 |
| `/web/notices` | GET | 最新通知 |
| `/web/operation-logs` | GET | 最近操作日志 |
| `/web/categories` | GET | 文章分类 |
| `/web/articles` | GET | 公开文章（分页） |
| `/web/articles/{slug}` | GET | 文章详情 |
| `/web/articles` | POST | 创建文章 |
| `/web/file/upload` | POST | 上传封面图 |

## 可用脚本

```bash
pnpm dev              # 启动 Next.js 开发服务器（端口 3000）
pnpm build            # 生产构建
pnpm start            # 启动生产服务器
pnpm typecheck        # TypeScript 类型检查
pnpm lint             # Next.js 代码检查
pnpm test:e2e         # 运行 Playwright E2E 测试
pnpm test:e2e:ui      # Playwright UI 模式
pnpm test:e2e:debug   # Playwright 调试模式
```

## 测试

### Playwright E2E

`e2e/` 目录覆盖核心用户路径：

- `home.spec.ts` — 首页问候语与导航到文章列表。
- `locale.spec.ts` — 中英文切换。
- `articles.spec.ts` — 文章列表与详情页。
- `auth.spec.ts` — 登录、访问受保护页面、登出。
- `csp.spec.ts` — 校验生产构建中每个内联脚本均带 CSP nonce 且控制台无 CSP 违规。

Playwright 配置通过 `webServer` 自动启动 `pnpm dev`，目标浏览器为 Chromium（`csp.spec.ts` 面向 `pnpm build && pnpm start` 生产构建）。

## 快速开始

1. 配置 API 基础地址：

```bash
cp .env.example .env.local
# 编辑 apps/web/.env.local
```

2. 安装依赖：

```bash
pnpm install
```

3. 启动后端（`server-web` 端口 8081）：

```bash
# 在 ArchForge 仓库中
./gradlew :archforge-server-web:bootRun
```

4. 启动开发服务器：

```bash
pnpm dev
```

打开 [http://localhost:3000](http://localhost:3000)。

## 说明

- C 端与管理端是两套 sa-token 登录类型（`StpWebUtil` / `StpAdminUtil`），不是 JWT vs sa-token。
- 文章详情页结合 `next-intl` 与 `react-markdown` 做服务端渲染。
- 认证 Cookie（`token`、`tokenName`、`refreshToken`）为 `HttpOnly`，仅由 Next.js BFF 路由读写，不会镜像到 `localStorage`。`server-web` 错误为 RFC 9457 ProblemDetail。

## 相关页面

- [技术栈](/zh/guide/tech-stack.md) — 完整技术选型
- [项目结构](/zh/guide/project-structure.md) — monorepo 组织方式
- [认证鉴权](/zh/modules/authentication.md) — Sa-Token（`StpAdminUtil` / `StpWebUtil`）
- [本地开发环境](/zh/guide/local-setup.md) — IDE 与环境配置
