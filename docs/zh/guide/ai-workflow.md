# AI 协作开发

ArchForge 按「Agent 无需口口相传」来写。人和 Agent 读同一批文件。

## 从这里开始

1. **并列克隆** 四个仓库，不要 submodule。
2. 读 `ArchForge/repos.yaml`（机器地图）。
3. 读 `ArchForge/docs/architecture.md`（端口与信封）。
4. 打开当前仓的 `AGENTS.md` / `CLAUDE.md`。
5. 只加载 `ArchForge/.agents/skills/index.yaml` 里匹配任务的 **一条** skill。

不要一次加载全部 skill。渐进披露是为了控制上下文。

## 各仓要点

| 仓库 | Agent 应知道 |
|------|----------------|
| ArchForge | Java 25、Gradle、sa-token、双服务、Spotless。拥有契约：`spec/openapi.yaml` 由 `./gradlew generateOpenApi` 生成。 |
| ArchForgeAdmin | Vue 3 管理端 `:8848`，`/api` → `:8080`。`{code,message,data}`。 |
| ArchForgeWeb | React Router SPA + Node HttpOnly BFF `:3000` → `:8081`；门禁是 `pnpm verify`，分级用 `node apps/web/scripts/change-tier.mjs`。ProblemDetail。语言前缀 `/en` `/zh`。 |
| ArchForgeDocs | 只有 VitePress。只描述，不发明 API。 |

## CLI 与 MCP

在后端仓：

```bash
./archforge --help
./archforge skills install claude
./archforge mcp
```

`skills install claude` 把 `.agents/` 里的 skill、评审人设和命令镜像到 `.claude/`。`./archforge mcp`（已在 `.mcp.json` 注册）是 stdio MCP 服务，提供 `project_info`、`skill_list`、`doctor`、`status`、`verify`、`meta_check`——只有只读与验证类命令。

## 跨仓变更

枚举、路径、OpenAPI 形状变化时：先改后端并重新生成 `spec/`，再改客户端（`pnpm gen:api`）。见 [契约先行](./contract-first.md) 与各仓 `CONTRIBUTING.md`。

## 启动

```bash
cd ArchForge
./archforge init --write
./archforge infra up
FILE_STORAGE_TYPE=local ./gradlew :archforge-server-admin:bootRun
```

然后在各自仓库启动 Admin（8848）或 Web（3000）。
