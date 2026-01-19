## 目标
- 在当前工作目录创建一个可用的 Hugo 博博客仓库骨架：本地可预览、推到 GitHub 后可用 GitHub Actions 自动发布到 GitHub Pages。
- 技术选型：Hugo Modules 引入 PaperMod 主题 + GitHub Pages 官方 Actions 工作流。

## 生成的目录与文件（最小可用）
- hugo.yaml：站点配置（baseURL、语言、菜单、主题参数、taxonomies、markup 高亮）
- content/
  - posts/hello-world.md：示例文章
  - about.md：关于页
- assets/（可选但预留，便于后续自定义样式/资源）
- static/
  - favicon.ico（占位或留空）
- .gitignore：忽略 public/、resources/、OS/编辑器文件
- README.md：本地运行、写作、发布、常见修改说明
- .github/workflows/deploy.yml：构建并发布到 GitHub Pages 的工作流（安装 Hugo Extended，启用 pages、上传 artifact、deploy）

## 关键配置策略
- 主题：用 Hugo Modules 引入 PaperMod（hugo.yaml 配置 module.imports 指向主题仓库）。
- baseURL：默认先填占位（https://<username>.github.io/<repo>/），并在 README 说明两种场景（用户站/项目站）如何修改。
- 文章路由：/posts/:slug/（默认即可），并启用 tags/categories。
- Markdown/代码高亮：启用 Goldmark + Chroma 常用设置，确保代码块观感良好。

## GitHub Pages 部署流程（Actions）
- 工作流触发：push 到 main、手动触发。
- 构建：checkout（含 submodules=false），setup-hugo（指定版本 & extended=true），hugo --minify。
- 发布：configure-pages → upload-pages-artifact（public）→ deploy-pages。
- Pages 设置要求：仓库 Settings → Pages → Source 选择 GitHub Actions。

## 本地验证（执行时会做）
- 运行 hugo version（确认 Extended）
- 运行 hugo server（本地启动并确认可访问首页/文章/关于页）
- 运行 hugo --minify（确认 public 产物可生成且无错误）

## 交付完成标准
- 本地启动后能看到 PaperMod 风格页面，示例文章可访问。
- 推到 GitHub 后 Actions workflow 能成功运行并发布到 Pages。

确认后我将：在该目录直接生成上述文件与目录结构，并做一次本地构建/预览验证（不做 git commit，除非你明确要求）。