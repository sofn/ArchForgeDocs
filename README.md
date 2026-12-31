# ArchForgeDocs

[![Deploy](https://github.com/sofn/ArchForgeDocs/actions/workflows/deploy.yml/badge.svg)](https://github.com/sofn/ArchForgeDocs/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

VitePress documentation for the **ArchForge platform**: four core repositories and a separate demo deployment repository. Site: [https://archforge.lesofn.com](https://archforge.lesofn.com). [中文](./README.zh-CN.md)

Sibling repositories (clone side by side, no submodules):

| Repo | Role |
|------|------|
| [ArchForge](https://github.com/sofn/ArchForge) | Backend — `archforge-server-admin` `:8080`, `archforge-server-web` `:8081` |
| [ArchForgeAdmin](https://github.com/sofn/ArchForgeAdmin) | Admin UI (vue-pure-admin) `:8848` → `:8080` |
| [ArchForgeWeb](https://github.com/sofn/ArchForgeWeb) | C-end (React SPA + Node BFF) `:3000` → `:8081` |
| **ArchForgeDocs** | This site |
| [ArchForgeDemo](https://github.com/sofn/ArchForgeDemo) | Public demo deployment and daily rebuild |

Backend developer CLI: `./archforge` from the ArchForge repo root.

Auth is **sa-token** (not JWT). Admin success envelope is `{code,message,data}`; C-end errors are RFC 9457 ProblemDetail. The backend owns the generated contract at `ArchForge/spec/openapi.yaml`; the former ArchForgeSpec repository is retired.

## Site map

```
docs/
├── index.md                 # homepage
├── guide/                   # intro, contract-first, AI workflow, CLI, …
├── reference/adr/           # architecture decisions
├── modules/                 # feature pages
├── deploy/
└── zh/                      # Chinese mirrors
```

Config: `docs/.vitepress/config.mts`.

Diagrams are written as ```mermaid blocks and rendered at runtime via `vitepress-plugin-mermaid`. The canonical architecture walkthrough lives at [`docs/guide/architecture.md`](./docs/guide/architecture.md).

## Commands

```bash
npm install

npm run docs:dev      # VitePress dev server
npm run docs:build    # Production static site
npm run docs:preview  # Preview the production build
```

## Deployment

The site is automatically deployed to GitHub Pages when `main` is updated via GitHub Actions.

Try the [web demo](https://demo.lesofn.com) and [admin demo](https://admin-demo.lesofn.com). Accounts: `demo`, `demo.lead`, `demo.dev`, and `demo.market`; password: `demo123`. Demo data resets daily, with restricted shared-account settings and uploads.

See the [roadmap](./docs/guide/roadmap.md) and [send feedback through GitHub issues](https://github.com/sofn/ArchForge/issues/new/choose).

## License

[MIT](./LICENSE)
