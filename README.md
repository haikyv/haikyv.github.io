# Hugo + GitHub Pages 博客

本仓库使用 Hugo（Extended）+ Hugo Modules（PaperMod 主题）构建，并通过 GitHub Actions 自动发布到 GitHub Pages。

## 本地运行

1. 安装 Hugo Extended（建议）
2. 启动本地预览：

```bash
hugo server -D
```

## 写文章

```bash
hugo new posts/my-first-post.md
```

把文章中的 `draft: true` 改为 `false`，或本地预览时使用 `-D` 显示草稿。

## 构建

```bash
hugo --minify
```

构建产物在 `public/`。

## 部署到 GitHub Pages

1. 推送到 GitHub，并确保默认分支是 `main`
2. 仓库设置：Settings → Pages → Source 选择 GitHub Actions
3. 每次 push 到 `main` 会自动构建并发布

## 常用配置入口

- 站点配置：[hugo.yaml](./hugo.yaml)
- 示例文章：content/posts/hello-world.md

