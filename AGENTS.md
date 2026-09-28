# AGENTS.md — build-workbench.github.io

Build Workbench 组织门户站点：纯静态单页（`index.html`），由 GitHub Pages 托管于 https://build-workbench.github.io，无任何构建流程。

## 常用命令

- 本地预览：在仓库根目录运行 `python3 -m http.server 8000`，然后访问 http://localhost:8000。
- 无构建、无依赖、无测试：不要引入 `package.json` 或打包工具。

## 代码结构

- `index.html`：站点全部内容——单页、内联 CSS（暗色主题、zh-CN）、按分类排列的项目卡片，链接指向组织各 GitHub 仓库。
- `.github/workflows/pages.yml`：GitHub Actions 部署工作流（build + deploy 两个 job，支持 `workflow_dispatch` 手动触发）。
- `README.md`：项目简介与本地预览说明。
- `CHANGELOG.md`：面向用户的变更日志。

## 关键约束

- 部署完全由 `.github/workflows/pages.yml` 负责：仅当 push 到 `main` 且改动涉及 `index.html` 或该 workflow 自身时才触发；只改 README/CHANGELOG 不会触发部署。
- 构建产物 `_site` 只包含 `index.html`，其余文件（README、CHANGELOG、LICENSE 等）不会被发布到 Pages。
- Pages 采用 Actions artifact（`deploy-pages`）方式部署，不走分支部署；不要提交 `_site/`。
- 保持单文件零依赖：不引入外部 JS/CSS 框架。新增或重命名项目后同步更新 `index.html` 卡片；项目介绍与分类以组织 `.github/profile/README.md` 为准，保持两者一致。

## 文档约定

- CHANGELOG.md：面向用户的变更在合入时写入 [Unreleased]（Keep a Changelog zh-CN 格式）。
- 文档全中文。
