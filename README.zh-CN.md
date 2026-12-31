# ArchForgeDocs

[English](./README.md) | 中文

[![Deploy](https://github.com/sofn/ArchForgeDocs/actions/workflows/deploy.yml/badge.svg)](https://github.com/sofn/ArchForgeDocs/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

ArchForge 平台的 VitePress 文档：四个核心仓库及独立的演示部署仓库。站点：[https://archforge.lesofn.com](https://archforge.lesofn.com)。

并列克隆、无 submodule。认证是 **sa-token**。管理端成功信封 `{code,message,data}`；C 端错误为 RFC 9457 ProblemDetail。后端拥有生成的契约 `ArchForge/spec/openapi.yaml`，原 ArchForgeSpec 仓库已退役。C 端采用 React SPA + Node BFF。

## 站点结构

```
docs/
├── index.md                 # 首页
├── guide/                   # 介绍、契约先行、AI 协作、CLI…
├── reference/adr/           # 架构决策
├── modules/
├── deploy/
└── zh/                      # 中文镜像
```

配置：`docs/.vitepress/config.mts`。

## 命令

```bash
npm install
npm run docs:dev
npm run docs:build
npm run docs:preview
```

`main` 更新后 GitHub Actions 部署到 GitHub Pages。

体验 [C 端演示站](https://demo.lesofn.com) 和 [管理台演示站](https://admin-demo.lesofn.com)。公开账号：`demo`、`demo.lead`、`demo.dev`、`demo.market`，密码均为 `demo123`。数据每天重置，共享账号的账号设置和上传受到限制。

查看[路线图](./docs/zh/guide/roadmap.md)，通过 [GitHub issue](https://github.com/sofn/ArchForge/issues/new/choose) 反馈问题。

## License

[MIT](./LICENSE)
