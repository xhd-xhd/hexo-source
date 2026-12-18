# XHD 博客

[访问博客](https://blog.alyxhd.xyz/) · [查看部署记录](https://github.com/xhd-xhd/hexo-source/actions/workflows/deploy.yml) · [工作流配置](.github/workflows/deploy.yml) · [服务器搭建与排错](DEPLOY.md)

**发布博客只需把源码推到 `main`。** GitHub Actions 用 Hexo 和 Fluid 生成网页，再通过 SSH 同步到阿里云。访客直接从服务器上的 Nginx 读取网页。电脑关机后，构建和访问都可以继续。

## 写完文章怎么发布

在 Windows PowerShell 中进入仓库。新电脑首次使用时先装 Node.js 24，再运行 `npm ci` 安装锁文件指定的依赖。

```powershell
Set-Location D:\blog\hexo-source
git status -sb
npm run server
```

打开 [本地预览](http://localhost:4000/)，确认文章和图片正常后按 `Ctrl+C` 停止预览。只想生成静态文件时用 `npm run build`。这两条 npm 命令都不会发布上线。

确认当前分支是 `main`。下面以只改了文章和配图为例，提交前检查暂存清单。若还改了主题或站点设置，一并用 `git add -- _config.fluid.yml _config.yml` 暂存。

```powershell
git add -- source/_posts source/img
git diff --cached --stat
git commit -m "更新博客文章和配图"
git push origin main
```

1. 在 [Deploy Hexo](https://github.com/xhd-xhd/hexo-source/actions/workflows/deploy.yml) 找到这次提交，查看构建和同步两步是否成功。推送成功只代表 GitHub 收到了提交。
2. 打开 [首页](https://blog.alyxhd.xyz/) 和刚更新的文章，确认标题、正文和图片。无需执行 `hexo deploy`，也无需重启 Nginx。
3. 如果只想重新发布当前版本，在上述页面点 **Run workflow**，选择 `main`。如果发布失败，先看[故障排查](DEPLOY.md#故障排查)。

## 一篇文章如何到达浏览器

```mermaid
flowchart TD
    local["Windows · Markdown、图片和配置"] -->|git push| repo["GitHub · hexo-source / main"]
    repo -->|触发 Deploy Hexo| runner["Actions · Ubuntu 24.04 / Node.js 24"]
    runner -->|npm ci + npm run build| output["临时构建目录 public/"]
    output -->|检查首页、归档和 404 页面| sync["rsync over SSH · blog-deploy"]
    sync -->|只同步网页文件| disk["阿里云 · /home/xhd/blog/public/"]
    reader["访客浏览器"] -->|查询 blog.alyxhd.xyz| dns["DNS"]
    dns -->|返回服务器 IP| reader
    reader -->|HTTPS 443| nginx["Nginx · 按域名选择站点"]
    nginx -->|读取静态文件| disk
    nginx -->|返回 HTML、CSS、JS 和图片| reader
```

以 [i.MX6ULL 通过 TFTP + NFS 启动](source/_posts/imx6ull-tftp-nfs-boot.md) 为例，文章头部的日期是 `2026-07-12`，文件名决定了网址的最后一段。

| 位置 | 文章在哪里 |
| --- | --- |
| Git 仓库 | `source/_posts/imx6ull-tftp-nfs-boot.md` |
| Actions 构建结果 | `public/2026/07/12/imx6ull-tftp-nfs-boot/index.html` |
| Ubuntu 磁盘 | `/home/xhd/blog/public/2026/07/12/imx6ull-tftp-nfs-boot/index.html` |
| 浏览器 | [https://blog.alyxhd.xyz/2026/07/12/imx6ull-tftp-nfs-boot/](https://blog.alyxhd.xyz/2026/07/12/imx6ull-tftp-nfs-boot/) |

Nginx 把请求路径接在站点根目录后，目录请求默认读取 `index.html`。文章封面也走同一条路径，仓库中的 [source/img/linux_alpha/alpha-nfs-boot-cover.jpg](source/img/linux_alpha/alpha-nfs-boot-cover.jpg) 对应线上 [这张图片](https://blog.alyxhd.xyz/img/linux_alpha/alpha-nfs-boot-cover.jpg)。

## 发布时后台做了什么

- **触发**　每次推送到 `main` 都会触发，包括只改 README 的提交。工作流也允许手动启动，部署任务仅在 `main` 上运行。同一时间只有一个任务向正式站点同步。
- **构建**　运行器取出本次提交，按 [package-lock.json](package-lock.json) 安装依赖，执行 [package.json](package.json) 中的 `npm run build`，即 `hexo generate`。本地 `public/` 已被 [Git 忽略](.gitignore)，本机预览文件不会上传。
- **检查**　`public/index.html`、`public/archives/index.html`、`public/404.html` 都必须存在且非空。构建或检查失败时会停在上传之前，线上仍是旧版本。
- **同步**　Actions 把生成的 `public/` **里面的内容**同步到服务器。服务器用 `rrsync` 把远端路径 `public/` 限定在 `/home/xhd/blog` 下。[密钥和路径如何对应](DEPLOY.md#部署身份与路径)。
- **访问**　Nginx 持续提供静态文件。访客打开文章时，服务器无需拉取 GitHub 源码或运行 Hexo。证书由服务器上的 Certbot 管理，与发文分开。

> **服务器的 `public/` 会跟随构建结果更新。** 工作流启用了 `--delete-delay`。删除文章并推送后，旧页面也会被清理。手动放到该目录的文件可能消失。需要长期保留的配图和下载文件应放在仓库的 `source/` 下。

## 要改什么，去哪里找

| 需求 | 入口 |
| --- | --- |
| 写文章、放图片、改关于页 | [文章](source/_posts/) · [图片](source/img/) · [关于页](source/about/index.md) |
| 修改域名、时区、文章路径 | [_config.yml](_config.yml) 中的 `url`、`timezone` 和 `permalink` |
| 修改首页打字文字、导航、主题样式 | [_config.fluid.yml](_config.fluid.yml)，首页文字在 `index.slogan.text` |
| 修改触发分支、Node.js 版本或同步参数 | [deploy.yml](.github/workflows/deploy.yml) |
| 换服务器、重新配置 SSH 或证书 | [首次部署手册](DEPLOY.md) |
| 发布失败、恢复旧版、切换域名 | [排查](DEPLOY.md#故障排查) · [恢复](DEPLOY.md#恢复上一版) · [换域名](DEPLOY.md#更换域名) |
