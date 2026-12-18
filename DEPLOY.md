# 将 Hexo 发布到 blog.alyxhd.xyz

在 Windows 上维护源码，推送到 `xhd-xhd/hexo-source` 的 `main` 后，由 GitHub Actions 构建博客。Ubuntu 上的 Nginx 直接读取 `/home/xhd/blog/public/`。服务器无需安装 Node.js 或克隆仓库。

**首次部署请按顺序执行，最后再推送代码。** 同步会删除 `public/` 下构建结果中不存在的文件。不要把证书、手动上传的文件或其他项目放进去。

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
sudo -u www-data test -x /home/xhd/blog/public && echo 'nginx OK'
```

应看到两个 OK。家目录只给这两个账号穿过目录的权限，不授予列出家目录的权限。不要递归修改 `/home/xhd` 的权限。Nginx 的站点根目录仅指向 `public/`。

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

确认第 1 步未发现同名配置。运行 `sudo nano /etc/nginx/sites-available/blog.alyxhd.xyz`，粘贴以下内容，用 Ctrl+O、回车、Ctrl+X 保存退出。

```nginx
server {
    listen 80;
    server_name blog.alyxhd.xyz;
    root /home/xhd/blog/public;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    error_page 404 /404.html;
}
```

启用这个站点，保留其他站点配置。

```bash
sudo ln -s /etc/nginx/sites-available/blog.alyxhd.xyz /etc/nginx/sites-enabled/blog.alyxhd.xyz
sudo nginx -t && sudo systemctl reload nginx
```

目录现在是空的，首次部署成功前可能返回 403。若 Nginx 报配置错误或提示域名冲突，先处理冲突。

## 8. 在 Windows 推送并检查首次部署

确认源码仓库已启用 Actions，然后在 PowerShell 中执行以下命令。若改动已提交，直接推送即可。

```powershell
Set-Location D:\blog\hexo-source
git status --short
git add -- _config.yml _config.fluid.yml package.json package-lock.json source/.nojekyll .github/workflows/deploy.yml DEPLOY.md
git diff --cached --stat
git commit -m "Deploy Hexo to blog.alyxhd.xyz via GitHub Actions"
git push origin main
```

打开 [Deploy Hexo 运行记录](https://github.com/xhd-xhd/hexo-source/actions/workflows/deploy.yml)，确认构建与同步都打勾。若之前已推送，修好配置后用 Run workflow 选择 `main` 重新执行。此工作流只允许部署 `main`。

在 Ubuntu 检查 Nginx 能否读取产物。

```bash
sudo -u www-data test -r /home/xhd/blog/public/index.html && echo 'index OK'
curl -I -H 'Host: blog.alyxhd.xyz' http://127.0.0.1/
```

在 Windows 执行 `curl.exe -I http://blog.alyxhd.xyz/`。两个 HTTP 测试都应返回 200，之后再申请证书。

## 9. 在 Ubuntu 开启 HTTPS

如果已有证书管理工具，沿用原有方式为 `blog.alyxhd.xyz` 配置证书。若尚未安装 Certbot 且使用 Ubuntu 的 apt 包，运行以下命令，按提示输入邮箱并确认服务条款。

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx --redirect -d blog.alyxhd.xyz
sudo nginx -t
sudo certbot renew --dry-run
```

在浏览器打开 [博客](https://blog.alyxhd.xyz/)，检查首页、归档、中文文章和图片。HTTP 应自动跳到 HTTPS。确认新站可用后，若希望旧站停止访问，可到旧的 `xhd-xhd.github.io` 仓库的 Settings → Pages 取消发布。无需删除源码仓库。

## 以后发文与更换域名

- 本地预览用 `npm run server`，本地构建用 `npm run build`。正常提交并推送到 `main` 就会发布，无需再运行 `hexo deploy`。
- 切换到 `xhd.life` 时，先确认备案、解析和新域名 HTTPS，配置新站点指向同一目录，修改 `_config.yml` 中的 `url` 再推送。确认新站正常后，旧域名可保留有效证书并做 301 跳转。服务器和端口不变时，无需更换部署密钥。

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| `Connection timed out` | 检查公网 IP、SSH 公网端口、安全组、防火墙和 SSH 来源限制 |
| `Host key verification failed` | 通过可信的服务器终端核对主机公钥和 IP，确认后更新 `SSH_HOST_KEY`，保留严格校验 |
| `Permission denied (publickey)` | 检查专用密钥是否匹配、账号能否使用 SSH、授权文件权限和 `sudo journalctl -u ssh -n 30` |
| `rrsync` 报错 | 检查命令路径和支持的选项，确认 `blog-deploy` 能写入 `public/` |
| Nginx 返回 403 | 执行 `namei -l /home/xhd/blog/public/index.html` 和 `sudo tail -n 30 /var/log/nginx/error.log`，检查文件是否存在及目录权限 |

参考 [GitHub Actions Secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)、[rrsync](https://download.samba.org/pub/rsync/rrsync.1)、[OpenSSH 授权选项](https://man.openbsd.org/sshd.8)、[Certbot](https://eff-certbot.readthedocs.io/en/stable/using.html)。
