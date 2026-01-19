## 你现在的场景
- 你已经创建了用户站仓库：github.com/haikyv/haikyv.github.io
- 接下来只需要把当前目录的站点代码推到该仓库的 `main` 分支，然后在 GitHub 上启用 Pages（GitHub Actions）。

## 本地要做什么（按顺序复制执行）
> 在本项目根目录（含 hugo.yaml 的目录）执行。

1) 初始化 Git（如果你还没 init 过）
```bash
git init
```

2) 设置主分支为 main
```bash
git branch -M main
```

3) 添加远程（两种方式二选一）
- HTTPS：
```bash
git remote add origin https://github.com/haikyv/haikyv.github.io.git
```
- SSH（你本地已配置 SSH key 才用）：
```bash
git remote add origin git@github.com:haikyv/haikyv.github.io.git
```

4) 提交当前代码
```bash
git add .
git commit -m "init hugo blog"
```

5) 推送到 GitHub
```bash
git push -u origin main
```

## 推送后你应该看到什么
- GitHub 仓库页面能看到：`hugo.yaml`、`content/`、`.github/workflows/deploy.yml` 等文件。
- Actions 页签会自动跑一个工作流（push 到 main 触发）。

## GitHub 上最后再确认两项（很关键）
1) Settings → Pages → Source 选择 **GitHub Actions**
2) 等 Actions 全绿后，访问：`https://haikyv.github.io/`

## 可选但建议的检查
- 本地先跑一次构建确认无误：
```bash
hugo --minify
```

## 备注（关于 baseURL）
- 你这个是用户站（haikyv.github.io），最终 URL 不带 repo 路径。
- 当前 workflow 会在构建时自动设置 baseURL，所以一般不用你改配置；如果你想本地生成的 canonical 也更贴近线上，再把 hugo.yaml 的 baseURL 改成 `https://haikyv.github.io/` 即可（这是可选项）。