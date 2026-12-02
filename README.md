# 幼小衔接练习册 · YouXiaoXianJie

中国宝宝幼小衔接练习册（精编导引版），面向幼儿园大班 5–6 岁孩子。

- **内容**：36 周三阶段（筑基期 / 进阶期 / 模拟期）路线图、8 大模块样题、40 项入学准备自查清单、36 周进度表、小学作息全真模拟表、毕业证书。
- **体量**：16 页（网页版 16 个 A4 页面），含末页「家长核对答案页」（练习页上不印答案）。
- **打印**：A4、无边距、勾选背景图形；支持整册下载、单页下载、按模块打印。
- **依据**：教育部 2021《幼儿园入学准备教育指导要点》（身心 / 生活 / 社会 / 学习四个准备）、《3–6 岁儿童学习与发展指南》。定位是「导引与样题」，不是 180 页题库。

## 技术说明

纯静态、无后端、无数据库（不需要 D1）。

- `index.html`：从 Muse 空间版导出的单文件 HTML（图片已内联），与 `dist/index.html` 内容完全一致。
- `dist/index.html`：部署用的静态产物，两个 workflow 都以它为准。
- `wrangler.toml`：Cloudflare Workers Static Assets，Worker 名 `youxiaoxianjie`，静态目录 `./dist`，无 D1 绑定、无 Worker 入口代码。
- `.github/workflows/deploy.yml`：推送到 `main` 分支后部署到 Cloudflare Workers。
- `.github/workflows/pages.yml`：推送到 `main` 分支后部署到 GitHub Pages。

单文件内除 Google Fonts 外链外没有任何绝对路径（`/` 开头）的资源引用，因此同一份 `dist/index.html` 在 Cloudflare 根域名下和 GitHub Pages 项目子路径（`gradient30.github.io/YouXiaoXianJie/`）下都能直接打开，无需改 base 路径。

## 本地查看

直接用浏览器打开 `index.html` 即可；或在项目根目录运行：

```bash
npx serve dist
```

## 更新内容

内容在 Muse 空间版（artifact `you-xiao-xian-jie-lian-xi-ce`）里改好后，重新导出单文件 HTML，同时替换根目录 `index.html` 和 `dist/index.html`（两者保持一致），提交并推送到 `main` 即可自动部署。

## 部署（首次）

1. 在 github.com/new 手动新建公开空仓库 `YouXiaoXianJie`（不要勾选 README，不要加 .gitignore / license）。
2. 把本项目推送到该仓库的 `main` 分支。
3. 在仓库 Settings → Secrets and variables → Actions 里加两个 Secrets：`CLOUDFLARE_API_TOKEN`、`CLOUDFLARE_ACCOUNT_ID`（Account ID 见 Cloudflare 控制台，或向项目维护者索取）。
4. 推送后 `deploy.yml` 自动部署到 Cloudflare Workers，`pages.yml` 自动部署到 GitHub Pages。
