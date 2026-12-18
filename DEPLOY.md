# 博客服务器部署与维护

[日常发文和数据流](README.md) · [部署身份与路径](#部署身份与路径) · [故障排查](#故障排查) · [恢复上一版](#恢复上一版) · [更换域名](#更换域名)

当前站点为 [blog.alyxhd.xyz](https://blog.alyxhd.xyz/)。下面的 1–9 步用于首次搭建或迁移到新服务器。现有站点日常发文直接推送 `main` 即可。迁移时先完成服务器配置，再更新 GitHub 的部署目标，避免在切换过程中推送。

## 部署身份与路径

| 谁在操作 | 通过什么方式 | 能做什么 |
| --- | --- | --- |
| 维护者 `xhd` | 个人 SSH 登录 | 管理 Nginx、证书和目录权限 |
| GitHub Actions | 专用私钥 → `blog-deploy` 的 `authorized_keys` | 通过受限的 rsync 更新网站文件，不能用这把密钥打开交互式终端 |
| Nginx 工作进程 `www-data` | Linux 文件权限 | 穿过上级目录，读取 `public/` 下的页面和资源 |
| 浏览器 | DNS 和 HTTPS | 访问网站，通过 TLS 证书验证站点身份 |

**SSH 如何双向确认身份？** 第 4 步生成的部署私钥保存在 GitHub 的 `SSH_PRIVATE_KEY` 中，对应公钥在服务器上。反过来，工作流通过 `SSH_HOST_KEY` 核对服务器提供的主机公钥。同步步骤将两者写到运行器的临时目录，退出时清理。Windows 上的密钥文件不会被工作流远程读取。HTTPS 证书和私钥则留在服务器，由 Nginx 使用。

**为什么工作流里只有 `public/`？** [工作流](.github/workflows/deploy.yml) 的源路径 `public/` 带有末尾斜杠，表示复制目录内容。目标 `blog-deploy@主机:public/` 中的路径相对于第 5 步指定的 `/home/xhd/blog`，最终写入 `/home/xhd/blog/public/`。该路径必须和 Nginx 的 `root` 一致。

同步会清理目标中多出的文件。请将证书、备份和其他项目保存在 `public/` 之外。服务器无需安装 Node.js 或克隆仓库。

## 1. 在 Ubuntu 确认环境

用原来的 `xhd` 用户登录服务器，执行以下只读检查。

```bash
whoami
echo "$HOME"
grep PRETTY_NAME /etc/os-release
ls -ld /home/xhd /home/xhd/blog
id blog-deploy
sudo nginx -t
sudo nginx -T 2>&1 | grep -E '^user |sites-enabled|server_name .*blog\.alyxhd\.xyz'
sudo sshd -T | grep -E '^(port|pubkeyauthentication|allowusers|allowgroups) '
```

以下步骤假设是 Ubuntu 24.04 或兼容环境，用户为 `xhd`，家目录是 `/home/xhd`，Nginx 使用 `www-data` 且包含 `sites-enabled/*`。第一次看到 `blog` 目录不存在、`blog-deploy` 用户不存在是正常的。若目录、用户或同名站点已存在，先检查用途，避免覆盖。记下 SSH 端口，确认允许公钥登录。如 SSH 使用用户或组白名单，需要让新账号也能通过。

## 2. 在阿里云配置域名和端口

- 在 ECS 控制台核对这台服务器的公网 IPv4。在云解析 DNS 里选择 `alyxhd.xyz`，添加主机记录 `blog`、记录类型 `A`，记录值填该 IPv4。保留现有主域名记录。
- 中国内地节点请先确认域名的 ICP 备案及接入状态。检查安全组和服务器防火墙允许网站的 TCP 80 和 443。
- GitHub 托管的运行器也要能连到服务器的 SSH 端口。若 SSH 只允许家里或公司的 IP，工作流会超时。保留原有访问限制，可改用有固定出口的运行器并放行其 IP。切勿为部署关闭防火墙。
- 在 Windows 用 `Resolve-DnsName blog.alyxhd.xyz -Type A` 确认解析。若代理返回 `198.18.*` 一类虚拟地址，用阿里云 DNS 检测工具核实公网结果。若有 AAAA 记录，也要保证 IPv6 能到达此站点。

## 3. 在 Ubuntu 创建专用目录和部署用户

```bash
sudo apt update
sudo apt install -y rsync acl
command -v rrsync
rrsync -h 2>&1 | head
```

确认有 `/usr/bin/rrsync` 且支持 `-wo` 和 `-munge` 再继续。以下命令仅需执行一次。

```bash
sudo adduser --disabled-password --gecos "" --shell /bin/dash blog-deploy
mkdir -m 750 /home/xhd/blog
sudo install -d -o blog-deploy -g blog-deploy -m 755 /home/xhd/blog/public
sudo setfacl -m u:www-data:--x,u:blog-deploy:--x /home/xhd
setfacl -m u:www-data:--x,u:blog-deploy:r-x /home/xhd/blog
sudo -u blog-deploy test -w /home/xhd/blog/public && echo 'deploy OK'
sudo -u blog-deploy test ! -w /home/xhd/blog && echo 'parent protected'
sudo -u www-data test -x /home/xhd/blog/public && echo 'nginx OK'
```

应看到 `deploy OK`、`parent protected` 和 `nginx OK`。家目录只给这两个账号穿过目录的权限，不授予列出家目录的权限。不要递归修改 `/home/xhd` 的权限。Nginx 的站点根目录仅指向 `public/`。

## 4. 在 Windows 生成部署专用密钥

在本机 PowerShell 运行。密钥放在用户目录，不能提交到 Git。若提示文件已存在，取消并确认旧文件用途。新建时连续按两次回车，将口令留空，供工作流无人值守使用。

```powershell
$key = Join-Path $HOME 'hexo_blog_deploy'
ssh-keygen.exe -t ed25519 -C "hexo-actions" -f $key
Get-Content "$key.pub"
```

复制最后输出的整行公钥，从 `ssh-ed25519` 开始。**不要复制私钥到服务器、聊天框或代码里。**

## 5. 在 Ubuntu 授权公钥

将以下命令中引号内的中文替换成上一步整行公钥。保留 `restrict` 和强制命令。此密钥只能通过 rrsync 向博客目录上传，不能用于普通 SSH 终端登录。

```bash
pubkey='替换为整行 ssh-ed25519 公钥'
sudo install -d -m 700 -o blog-deploy -g blog-deploy /home/blog-deploy/.ssh
printf 'restrict,command="/usr/bin/rrsync -wo -munge /home/xhd/blog" %s\n' "$pubkey" | sudo tee -a /home/blog-deploy/.ssh/authorized_keys >/dev/null
sudo chown blog-deploy:blog-deploy /home/blog-deploy/.ssh/authorized_keys
sudo chmod 600 /home/blog-deploy/.ssh/authorized_keys
sudo cat /etc/ssh/ssh_host_ed25519_key.pub
```

最后一行输出的是**服务器主机公钥**，用来让 Actions 识别服务器。它和 Windows 生成的公钥不同。复制这行到下一步的 `SSH_HOST_KEY`，不要读取没有 `.pub` 后缀的服务器私钥。

## 6. 在 GitHub 保存部署参数

打开 [源码仓库的 Actions Secrets](https://github.com/xhd-xhd/hexo-source/settings/secrets/actions)。在 Settings → Secrets and variables → Actions → New repository secret 逐一添加。使用 Repository secrets，名称须与表格一致。

| 名称 | 填入的值 |
| --- | --- |
| `SSH_HOST` | 服务器公网 IPv4，不带协议、端口或路径 |
| `SSH_PRIVATE_KEY` | 第 4 步 Windows 生成的专用私钥全文，含首尾两行 |
| `SSH_HOST_KEY` | 第 5 步最后输出的服务器主机公钥整行，以 `ssh-ed25519` 开头，无需在前面加 IP |
| `SSH_PORT` | 可选，SSH 公网端口为 22 时省略 |

在本机 PowerShell 中用下面命令把私钥复制到剪贴板。直接粘贴到 GitHub 的 `SSH_PRIVATE_KEY` 值框，保存后用 `Set-Clipboard -Value ' '` 清空当前剪贴板。不要使用个人登录服务器的私钥。请限制能修改此仓库工作流的人员。

```powershell
Get-Content -Raw (Join-Path $HOME 'hexo_blog_deploy') | Set-Clipboard
```

## 7. 在 Ubuntu 新增 Nginx 站点

确认第 1 步未发现同名配置。运行 `sudo nano /etc/nginx/sites-available/blog.alyxhd.xyz`，粘贴以下内容，用 Ctrl+O、回车、Ctrl+X 保存退出。这是申请证书前的 HTTP 配置。已启用 HTTPS 的站点请保留 Certbot 添加的证书和重定向配置。

```nginx
server {
    listen 80;
    server_name blog.alyxhd.xyz;
    root /home/xhd/blog/public;
    index index.html;
    charset utf-8;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~* \.(jpg|jpeg|png|gif|webp|svg|ico|woff|woff2|ttf)$ {
        expires 7d;
        access_log off;
    }

    error_page 404 /404.html;
    access_log /var/log/nginx/blog_access.log;
    error_log /var/log/nginx/blog_error.log;
}
```

启用这个站点，保留其他站点配置。

```bash
sudo ln -s /etc/nginx/sites-available/blog.alyxhd.xyz /etc/nginx/sites-enabled/blog.alyxhd.xyz
sudo nginx -t && sudo systemctl reload nginx
```

若有配置错误或域名冲突，先处理再继续。在新站点创建临时首页，验证部署账号能写入、Nginx 能读取。已有首页时跳过写入。

```bash
if [ ! -e /home/xhd/blog/public/index.html ]; then
    echo '<h1>Welcome to XHD Blog!</h1>' | sudo -u blog-deploy tee /home/xhd/blog/public/index.html
fi
curl -fsS -H 'Host: blog.alyxhd.xyz' http://127.0.0.1/
```

在 Windows 执行 `curl.exe -fsS http://blog.alyxhd.xyz/`。两次都应看到同一份页面，确认公网能访问后再申请证书。

## 8. 在 Ubuntu 开启 HTTPS

如果已有证书管理工具，沿用原有方式为 `blog.alyxhd.xyz` 配置证书。若尚未安装 Certbot 且使用 Ubuntu 的 apt 包，运行以下命令，按提示输入邮箱并确认服务条款。

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx --redirect -d blog.alyxhd.xyz
sudo nginx -t
systemctl status certbot.timer --no-pager
sudo certbot renew --cert-name blog.alyxhd.xyz --dry-run
```

检查定时器处于 `active` 状态且模拟续期成功。已有证书的名称可用 `sudo certbot certificates` 查询。如果名称带数字后缀，请用实际名称替换 `--cert-name` 的值。保留 80 端口，供 HTTP 跳转和 HTTP-01 验证使用。

## 9. 发布并验证

确认 GitHub Actions 已启用。当前仓库已包含工作流，重建服务器时打开 [Deploy Hexo](https://github.com/xhd-xhd/hexo-source/actions/workflows/deploy.yml)，点击 **Run workflow** 并选择 `main`，无需创建空提交。若本地还有新文章，按 [README](README.md) 提交并推送即可。

在运行记录中确认 `Build and check the site` 和 `Sync public/ over SSH` 都成功。工作流未执行线上访问测试，发布后还需检查：

```bash
# Ubuntu 上检查真实产物和 Nginx 读取权限
sudo -u www-data test -r /home/xhd/blog/public/index.html && echo 'index OK'
sudo -u www-data test -s /home/xhd/blog/public/archives/index.html && echo 'archives OK'
```

```powershell
# Windows 上检查公网响应
curl.exe -I http://blog.alyxhd.xyz/
curl.exe -I https://blog.alyxhd.xyz/
curl.exe -I https://blog.alyxhd.xyz/archives/
```

HTTP 应跳转到 HTTPS，两个 HTTPS 请求都应返回 200。打开 [博客](https://blog.alyxhd.xyz/)，确认临时欢迎页已被正式首页替换，再点开文章和图片。若仍保留旧 GitHub Pages 站点，可在旧站仓库的 Settings → Pages 单独取消发布。

## 故障排查

先在 [Actions](https://github.com/xhd-xhd/hexo-source/actions/workflows/deploy.yml) 核对提交编号，展开第一个失败的步骤。构建失败时尚未上传。同步中断时可能只更新了部分文件，修复后应重新发布当前 `main`。

| 现象 | 排查方法 |
| --- | --- |
| 推送后没有部署 | 检查 `git status -sb`、`git remote -v` 和 `git log -1 --oneline`，确认提交已推到源码仓库的 `main`，且 Actions 已启用 |
| 构建失败 | 在本机用 Node.js 24 依次执行 `npm ci`、`npm run build`，检查锁文件和 YAML 缩进。若仅 Linux 失败，核对文件名大小写及资源是否已提交 |
| `Missing SSH_…` | 检查第 6 步的仓库和 Secret 名称，确认值不为空 |
| `Connection timed out` | 检查公网 IP、SSH 公网端口、安全组、防火墙和 SSH 来源限制 |
| `Host key verification failed` | 通过可信的服务器终端核对主机公钥和 IP，确认后更新 `SSH_HOST_KEY`，保留严格校验 |
| `Permission denied (publickey)` | 检查专用密钥是否匹配、账号能否使用 SSH、授权文件权限和 `sudo journalctl -u ssh -n 30` |
| `rrsync` 报错 | 检查命令路径和支持的选项，确认 `blog-deploy` 能写入 `public/` |
| Nginx 返回 403 | 执行 `namei -l /home/xhd/blog/public/index.html` 和 `sudo tail -n 30 /var/log/nginx/blog_error.log`，检查文件是否存在及目录权限 |
| 部署成功仍显示欢迎页 | 检查第 9 步的归档文件是否存在，核对 DNS、`SSH_HOST`、Nginx 的 `server_name` 和 `root` 是否指向同一台机器的博客目录 |
| 图片仍是旧的 | 上面的 Nginx 配置让浏览器缓存图片 7 天。先强制刷新，必要时换图片文件名并更新文章引用 |

## 恢复上一版

如果只有服务器文件损坏，直接在 Actions 手动发布当前 `main`。如果错误内容已经提交，先在仓库根目录检查工作区和最近的提交。

```powershell
git status -sb
git log -5 --oneline
```

仅当工作区干净、当前分支是最新的 `main`，且最后一次普通提交就是需要撤销的改动时，才执行下面两条命令。Git 会新建一条反向提交，保留历史并触发重新部署。

```powershell
git revert --no-edit HEAD
git push origin main
```

如果只需恢复某篇文章，或出错后已有其他更新，单独修正相关文件并正常提交。不要直接编辑服务器上的 HTML，下次同步会覆盖手工改动。

## 更换域名

计划切换到 `xhd.life` 时，先确定使用根域名还是 `blog.xhd.life`，并确认备案与接入状态。

1. 给新域名添加解析，按第 7–8 步新增站点和证书。沿用 `/home/xhd/blog/public/`，跳过临时首页。保留旧站，确认新域名能通过 HTTPS 访问。
2. 修改 [站点配置](_config.yml) 中的 `url`，保持 `permalink` 不变，提交并推送到 `main`。服务器 IP、端口和密钥未变时，GitHub Secrets 可以沿用。
3. 核对新首页、文章的完整链接和图片。确认后让旧域名的 HTTP 与 HTTPS 请求都做 301 跳转，保留原始路径与查询参数。若选用根域名，Nginx 跳转语句为 `return 301 https://xhd.life$request_uri;`。旧域名仍需有效证书。修改后运行 `sudo nginx -t && sudo systemctl reload nginx`。

参考 [GitHub Actions Secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)、[rrsync](https://download.samba.org/pub/rsync/rrsync.1)、[OpenSSH 授权选项](https://man.openbsd.org/sshd.8)、[Certbot](https://eff-certbot.readthedocs.io/en/stable/using.html)。
