# 路线图

更新于 **2027-01-01**。本页区分已合入可用的能力、**已在开放 PR 中实现但仍在等待 owner 审阅与合入**的能力，以及后续计划。后端路线图 #22–#28 已汇总为 [ArchForge #30](https://github.com/sofn/ArchForge/pull/30)。开放 PR 中的内容尚未合入 `main`，也尚未部署到公开演示站。

## 现在可用

ArchForge 已提供管理端和 C 端、生成的 OpenAPI 契约、数据权限、限流、幂等、缓存、调度、离线代码生成，以及带门禁的 Agent 协作流程。

可以直接体验 [C 端演示站](https://demo.lesofn.com) 和 [管理台演示站](https://admin-demo.lesofn.com)。公开账号为 `demo`、`demo.lead`、`demo.dev`、`demo.market`，密码均为 `demo123`。演示数据每天重置；共享账号只有有限权限，账号安全设置和上传受到限制。

## 先修日常使用的问题（PR 审阅中）

已在合并后的后端路线图 [ArchForge #30](https://github.com/sofn/ArchForge/pull/30) 与客户端 PR（[ArchForgeAdmin #6](https://github.com/sofn/ArchForgeAdmin/pull/6)、[ArchForgeWeb #24](https://github.com/sofn/ArchForgeWeb/pull/24)），仍等待 owner 合入：

- 管理台个人资料页，以及验证旧密码并撤销现有会话的本人改密。
- 生产环境按每表运行期权限读取已启用元表格；设计操作继续受设计器配置开关和设计器权限双重控制（[ArchForge #30](https://github.com/sofn/ArchForge/pull/30)）。
- 按角色权限隐藏写操作按钮和状态控件；仪表盘使用真实日期和用户、文章图例。
- 把注册参数接入注册策略，保存 C 端用户的昵称和头像。
- 调度日志可配置保留期，修正一体化日志路径和追踪默认值。
- 产品 PR 一体化镜像构建与启动检查、当前/新提交密钥扫描（历史审计单独如实报告），以及调度并发回归测试。

## 再准备可用的 0.1.0 发行

把平台 BOM 和可复用模块发布到 Maven Central，提供带版本的 CLI 下载和 amd64、arm64 镜像，在干净环境中构建并启动生成的项目。明确版本规则、变更日志和升级说明。发行准备（BOM 与发布打包 dry-run 闭包、CLI/安装脚本、多架构镜像流水线）在 [ArchForge #30](https://github.com/sofn/ArchForge/pull/30) 中，与交付门禁一起审阅。**0.1.0 尚未发布**：Maven Central namespace/token/签名配置以及任何 tag 或公开 Release 都仍是 owner 后续操作。

## 然后推进可度量的 Agent 协作与生产元表格（PR 审阅中）

已在 [ArchForge #30](https://github.com/sofn/ArchForge/pull/30) 及 [ArchForgeAdmin #7](https://github.com/sofn/ArchForgeAdmin/pull/7) 中实现，等待 owner 合入：

- 生成模块与 task 样板的查询工具和公共分页契约对齐；MCP 与 CLI 的生成/迁移默认预览，明确 apply 才执行；清单指纹保护刷新时已修改文件不被覆盖。
- 三个固定 Agent 基准任务已在隔离工作树中用采集脚本实际运行。记录结果逐字保留首次门禁与最终门禁结论及实测耗时（包括失败与模型服务中断）；未测得的人工修改行数和模型字段保持未测量，不做估算。基准临时提交不对外发布。
- 元表格定义进入 Git，显式 CLI 导入，运行期按每表权限提供增删改查。

在 Demo PR 系列（[ArchForgeDemo #1](https://github.com/sofn/ArchForgeDemo/pull/1)、[#2](https://github.com/sofn/ArchForgeDemo/pull/2)）中：

- 共享账号网关与种子保护、按项目隔离的镜像标签，以及分支保护预览脚本。
- 定时探测两站的 HTTPS 和真实接口，故障报告去重且只更新本监控创建的 issue。
- Git 中的 `demo_inventory` 示例表：独立一次性 Flyway DDL、禁用调度的一次性元数据 CLI 导入、访客角色/菜单种子授权，以及网关仅放行示例表运行期 CRUD 的限制（隔离重建、迁移、导入、真实 CRUD 与网关检查均已通过，等待 owner 合入）。

## 账号安全与 AI 对话

已在开放的 [ArchForge #30](https://github.com/sofn/ArchForge/pull/30)、[ArchForgeAdmin #7](https://github.com/sofn/ArchForgeAdmin/pull/7) 和 [ArchForgeWeb #25](https://github.com/sofn/ArchForgeWeb/pull/25) 中实现，等待 owner 合入：

- 管理员创建的账号和管理员重置后的账号强制改密（另支持可选密码过期），两个 realm 服务端同时强制；邮箱验证后的自助注册直接建立本人选择的密码。改密成功撤销全部会话，新密码与当前密码相同会被拒绝。
- 可选管理台 TOTP：独立密钥加密存储、限流挑战验证、一次性恢复码、防重放，以及绑定/解绑/恢复码轮换时撤销会话。Admin 界面将受限会话引导至改密页，并提供 TOTP 登录和账号安全设置页；公开演示站共享账号在网关层继续禁止 TOTP/安全写操作。
- 错误的第二步验证码跨挑战和 IP 计入账号锁定；有权限的管理员可通过恢复接口清除丢失的 TOTP 因子并撤销两个 realm 的会话，公开演示站共享账号不能调用该接口。
- 增量转发上游 SSE 模型输出并支持取消（Admin 端 `AbortSignal`），只保存明确完成的完整回复。
- 按能力决策移除未使用的接口签名与通用 AES 工具（ADR-0025）；部门范围字段正名为 `departmentColumn`（旧 `tenantColumn` 输入按只写兼容保留，同时给出不同值会被拒绝，物理列名不变）。

管理台产品支持中文初始化；C 端和文档继续支持中英文。

ChatAI 保持带流式与取消能力的平台示例定位，检索和按权限调用工具需要具体使用场景再扩展。读写分离已验证路由与主库回退，尚未验证真实主库复制、复制延迟或故障切换。

## 范围取舍

保留 PostgreSQL 和两个进程的部署模型。本路线图不增加多租户、工作流引擎、消息队列、其他数据库、评论、点赞、标签、Page Agent 或 A2A。OIDC、数据变更历史、个人消息等集成按真实需求决定。

## 反馈

通过 [GitHub issue](https://github.com/sofn/ArchForge/issues/new/choose) 提交可复现的问题或使用场景，注明仓库、版本、预期行为和复现步骤。不要附上密码或私钥。
