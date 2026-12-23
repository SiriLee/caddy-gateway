# Caddy 网关与前端部署

把一台已有公网 IPv4 的 Linux 主机上的多个 Web 服务，收敛到一台 Caddy：自动 HTTPS、按域名/路径反向代理、站点级 Basic Auth 访问门，以及静态前端的规范部署。

> 实测环境：Ubuntu Server 26.04.1 LTS（x86_64，内核 `7.0.0-48-generic`），Caddy v2.11.9（官方构建服务定制，含 `github.com/caddy-dns/cloudflare`）。数字与路径以 2026-12 为准。
>
> 本机实例取值见 `local/instance.md`（不入库），私有层约定见 [`local/README.md`](local/README.md)。正文一律使用占位符。

**范围**：一个公网 HTTPS 入口、SNI/Host 分流、DNS-01 自动证书、Basic Auth 整站门、静态前端托管、反代到本机服务、验收与干净还原。

**不包含**：账户系统/SSO、WAF/抗 DDoS、任意 TCP/UDP 协议代理、VPN、DNS 服务器；这些由其他层负责。若尚未打通公网 IPv4、域名和端口映射，先看 [web-hosting](https://github.com/SiriLee/web-hosting)。

**前提**：

- 真实公网 IPv4 + 路由器可做端口映射；低位 80/443 进不来也能用（高位端口 + DNS-01）；
- 域名由 Cloudflare 托管（或换成对应 ACME DNS 提供商）；创建 API Token（`Zone:Read` + `DNS:Edit`，只限目标 zone）；
- 一台有 sudo 的 Linux 主机；应用只监听回环或内网端口；
- 先决定访问模型：哪些服务要整站认证，哪些交给应用自己的账户。认证层不替代应用层权限。

---

## 目录

- [0. 先分层：谁负责什么](#0-先分层谁负责什么)
- [1. 准备 DNS、Token 与端口](#1-准备-dnstoken-与端口)
- [2. 安装带 DNS 插件的 Caddy](#2-安装带-dns-插件的-caddy)
- [3. Caddyfile：TLS、站点、反代、认证](#3-caddyfiletls站点反代认证)
- [4. 端口、防火墙与客户端 IP](#4-端口防火墙与客户端-ip)
- [5. 前端资源部署模块](#5-前端资源部署模块)
- [6. 验收](#6-验收)
- [7. 日常操作](#7-日常操作)
- [8. 干净还原](#8-干净还原)
- [9. 边界与陷阱](#9-边界与陷阱)
- [示例文件](#示例文件)

**占位符**（全文通用，替换成自己的值；真实取值放 `local/instance.md`，不入库）：

| 占位符 | 含义 | 示例 |
|---|---|---|
| `<SITE>` | 公网访问用的完整域名 | `app.example.com` |
| `<EXTERNAL_PORT>` | 路由器对外端口 | `18443` |
| `<LAN_IP>` | 主机局域网地址 | `192.168.1.10` |
| `<APP_PORT>` | 应用在本机监听的端口 | `8080` |
| `<APP_NAME>` | 应用/静态目录名 | `roomcrate` |
| `<SITE_USER>` | 站点级 Basic Auth 用户名 | `alice` |
| `<BCRYPT_HASH>` | `caddy hash-password` 输出 | `$2a$14$...` |
| `<DDNS_NAME>` | 跟随动态 IP 的已有域名 | `home.example.com` |

---

## 0. 先分层：谁负责什么

```
公网用户
  │ https://<SITE>:<EXTERNAL_PORT>
  ▼
DNS（<SITE> → 公网 IPv4；家里用 DDNS 更新 A 记录）
  │
路由器端口映射：<EXTERNAL_PORT> → <LAN_IP>:443
  │
Caddy（唯一公网入口，监听 *:443）
  ├─ TLS 终止（SNI 选证书/站点；DNS-01 自动续期）
  ├─ 可选：站点级 basic_auth
  ├─ 按 Host / 路径分流
  ├─ 静态文件、gzip/zstd、缓存与安全响应头
  └─ reverse_proxy → 127.0.0.1:<APP_PORT>
        │
        应用（Docker 或进程，只管业务；不直接暴露公网）
```

四件事不要混：

- **端口映射**只解决“公网能不能到达这台主机”；它不认域名、路径和证书。
- **DNS** 只把名字变成 IP；请求到达服务器后，浏览器会在 TLS SNI 和 HTTP `Host` 里再次给出域名，Caddy 靠这两个信息选站点。
- **Caddy** 解决 HTTP/HTTPS 层：TLS、路由、认证门、静态文件、压缩缓存。
- **应用**继续负责自己的业务权限（邀请码、房间、账户等）。

一台主机只让 Caddy 占用公网端口；应用的端口只发布到 `127.0.0.1`（或受控内网）。这样认证、证书和路由只有一处。

---

## 1. 准备 DNS、Token 与端口

### 1.1 域名记录

- `<SITE>` 用 `CNAME` 指向跟随 DDNS 的 `<DDNS_NAME>`，或直接 `A` 指向稳定公网 IP；
- 记录保持 **DNS only（灰云）**：我们要直连家里的高位端口，不走 Cloudflare 代理；
- 不要动现有的 SSH/管理域名等记录；为 Web 入口单独建子域名。

### 1.2 Cloudflare API Token

在 Cloudflare 创建 API Token，范围限定到目标 zone：

- `Zone → Zone → Read`
- `Zone → DNS → Edit`

Caddy 用它完成 ACME **DNS-01** 验证：在 DNS 里临时加 TXT 记录，不需要公网访问 80/443。Token 只在服务器 root 可读的 `/etc/caddy/cloudflare.env`；值放密码管理器，不进仓库。

### 1.3 端口映射与防火墙

- 路由器：TCP `<EXTERNAL_PORT>` → `<LAN_IP>:443`；
- 主机防火墙：允许 `443/tcp`（UFW 默认拒绝入站时需要显式规则）；
- 只映射 Caddy 这一个端口；不要再把应用的 8080/9000 等发布到局域网或公网。

**现实约束**：家庭宽带常禁用入站 80/443，所以本文用高位外部端口；证书只认域名、不认端口，URL 变成 `https://<SITE>:<EXTERNAL_PORT>`。Caddy 站点地址不写端口（默认监听 443），外部端口只存在于浏览器地址和路由器映射里。Caddy 的 Host 匹配会忽略端口，已验证 `Host: <SITE>:<EXTERNAL_PORT>` 能匹配无端口的站点块。

80 不做映射，因此关闭自动 HTTP→HTTPS 跳转（见下一节），直接使用 `https://<SITE>:<EXTERNAL_PORT>`。在这种非标准端口上，可启用 Caddy 的 `http_redirect` listener wrapper：用户只输入 `<SITE>:<EXTERNAL_PORT>`（省略 `https://`）时，浏览器先向该端口发明文 HTTP，Caddy 在 TLS 握手前识别后返回 308 到 `https://<SITE>:<EXTERNAL_PORT>`，路径和查询串保留。这不监听 80，也不需要额外的 HTTP 映射。如果你有标准 80/443，可恢复自动跳转并让用户访问裸域名。

---

## 2. 安装带 DNS 插件的 Caddy

Ubuntu 源里的 Caddy 包不含 Cloudflare DNS 插件，而 DNS-01 必须用它。使用官方构建服务生成带插件的二进制，或自己用 `xcaddy build --with github.com/caddy-dns/cloudflare` 构建。

```bash
curl -fsSL --compressed \
  'https://caddyserver.com/api/download?os=linux&arch=amd64&p=github.com/caddy-dns/cloudflare' \
  -o /tmp/caddy-custom
chmod +x /tmp/caddy-custom
/tmp/caddy-custom version
/tmp/caddy-custom list-modules | grep dns.providers.cloudflare
sudo install -m 0755 /tmp/caddy-custom /usr/local/bin/caddy
```

如果主机直连外网不稳定（例如本地代理规则把 `caddyserver.com` 放行直连），可在能访问的地方下载同一 URL 的文件，再 `scp` 到主机；安装前仍要验证 `version` 和 `list-modules`。

创建运行用户和目录：

```bash
getent group caddy >/dev/null || sudo groupadd --system caddy
id caddy >/dev/null 2>&1 || sudo useradd --system --gid caddy \
  --home-dir /var/lib/caddy --shell /usr/sbin/nologin --no-create-home caddy
sudo install -d -m 0755 /etc/caddy
sudo install -d -o caddy -g caddy -m 0750 /var/lib/caddy
```

写入 Token 文件（只 root 可读）：

```bash
sudo install -m 0600 -o root -g root /dev/null /etc/caddy/cloudflare.env
sudoedit /etc/caddy/cloudflare.env
# 文件内容：CF_API_TOKEN=<实际 Token>
```

systemd 单元见 [`examples/caddy.service.example`](examples/caddy.service.example)，安装：

```bash
sudo install -m 0644 examples/caddy.service.example /etc/systemd/system/caddy.service
sudo systemctl daemon-reload
sudo systemctl enable --now caddy
```

关键点：

- 以 `caddy` 用户运行，`AmbientCapabilities=CAP_NET_BIND_SERVICE` 允许绑定 443；
- `EnvironmentFile=-/etc/caddy/cloudflare.env` 让 Caddy 用 Token 做 DNS-01；文件必须保持 root-only；
- **不要**在 `ExecStart` 加 `--environ`：它会把进程环境（包括 `CF_API_TOKEN`）打印到 journald；
- ACME 账户和证书默认存放在 `/var/lib/caddy`（由 `HOME=/var/lib/caddy` 决定）；
- 验证/重载命令见下一节。

---

## 3. Caddyfile：TLS、站点、反代、认证

### 3.1 最小站点

完整模板见 [`examples/Caddyfile.example`](examples/Caddyfile.example)。一个带整站认证、静态前端和 API 反代的站点：

```caddyfile
<SITE> {
    tls {
        dns cloudflare {env.CF_API_TOKEN}
    }
    basic_auth {
        <SITE_USER> <BCRYPT_HASH>
    }
    reverse_proxy 127.0.0.1:<APP_PORT>
}
```

全局块关闭自动跳转，并在 443 监听器上识别明文 HTTP 请求：

```caddyfile
{
    auto_https disable_redirects
    servers :443 {
        listener_wrappers {
            http_redirect
            tls
        }
    }
}
```

- `http_redirect` 必须在 `tls` 之前；它让仅输入 `<SITE>:<EXTERNAL_PORT>`（浏览器先发明文 HTTP）的请求得到 308，再以 HTTPS 重连同一端口。目标端口来自请求的 `Host`，所以地址里仍要保留 `:<EXTERNAL_PORT>`；它不会监听 80，也不能让不带端口的裸域名可用；
- `tls { dns cloudflare ... }` 对站点做 DNS-01；Caddy 自动申请、续期，不需要 80/443 入站；
- `reverse_proxy` 处理 HTTP、WebSocket 等 HTTP 层流量；Caddy 自动加 `X-Forwarded-For` / `X-Forwarded-Proto`；
- 证书续期时仍需要 Cloudflare Token；**换 Token 后要 `systemctl restart caddy`**，reload 不会让运行中的进程换环境；
- 只读证书、不改配置：站点添加/改路由后先用 `caddy validate`，再 `systemctl reload caddy`（平滑生效）。

### 3.2 证书与验证方式

本机入站 80/443 不可达，所以不能用 HTTP-01（80）或 TLS-ALPN-01（443）验证；必须 DNS-01。证书只绑定域名，任意服务端口都可使用。添加新站点时：

1. 建 `<NEW_SITE>` 的 DNS 记录（CNAME → `<DDNS_NAME>`，DNS only）；
2. 在 Caddyfile 加站点块；
3. 校验并 reload；
4. 观察 `journalctl -u caddy` 出现证书获取成功。

### 3.3 站点级 Basic Auth

- 生成哈希（要求输入两次，不回显）：

  ```bash
  /usr/local/bin/caddy hash-password
  ```

- 在站点块写 `用户名 哈希`，每个用户一行；
- 新增：生成哈希并加行；改密：替换该用户的哈希行；删除：删行；
- 改完先校验再 reload。浏览器会缓存 Basic Auth 凭据，换用户或改密后使用新标签页/无痕窗口，或清站点缓存；
- 这是站点级共享门禁，**不是账户系统**：没有自助注册、改密、找回，也不给应用提供身份；“谁”仍由应用自己的邀请码/账户决定。若用户很多，考虑 SSO，而不是堆 Basic Auth 用户；
- Basic Auth 必须在 HTTPS 上使用；在 HTTP 明文下密码可被中途窃听。

### 3.4 校验与重载

```bash
sudo bash -c 'set -a; . /etc/caddy/cloudflare.env; set +a; \
  /usr/local/bin/caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile'
sudo systemctl reload caddy
journalctl -u caddy -n 50 --no-pager
```

默认不开启 Caddy 访问日志（只有服务日志进 journald）。如果以后要开访问日志，先对查询串做脱敏/过滤：文件下载可能用 `?code=<邀请码>` 携带令牌，未过滤的访问日志会把令牌记下来。

---

## 4. 端口、防火墙与客户端 IP

- 公网只开放 Caddy 的 `<EXTERNAL_PORT>` → 主机 `443`；应用端口不要做路由器映射；
- 应用容器/进程发布到 `127.0.0.1:<APP_PORT>`，或使用只可达的内网地址；同机 Caddy 通过回环访问；
- UFW：`sudo ufw allow 443/tcp`（Docker 发布的端口会绕过 UFW，必须显式绑定回环/内网地址）；
- **应用要能识别真实客户端 IP**：Caddy 发的 `X-Forwarded-For` 只有在应用信任代理来源时才生效。否则应用的按 IP 限速/日志全都看到代理地址。配置应用的 `trusted_proxies` 为 Caddy 连过来的来源；如果应用在 Docker 中、端口发布到 `127.0.0.1`，容器内看到的来源可能是 Compose 网桥网关（如 `172.x.0.1`），请用请求日志验证后再固定，不要照抄示例网段；
- 如果应用信任 `X-Forwarded-For`，确保它不能被外部直连（只监听回环/内网，且防火墙约束）；Direct LAN 端口应移除；
- Caddy 只处理 HTTP/HTTPS/WebSocket；RTMP、SMTP、任意 TCP/UDP 不走它，需要各自协议层处理；
- 标准版 Caddy **没有内置限流/WAF**；公网防刷、防猜码应配合应用限速、防火墙规则、Cloudflare 或其他边界组件。

---

## 5. 前端资源部署模块

### 5.1 原则

把前端当**静态制品**，与后端 API 解耦：

- Caddy 面向用户：TLS、认证、静态文件、缓存、压缩；
- 应用只做 API 和少量后端端点；
- 浏览器同源访问：页面和 `/api/*` 在同一个 `<SITE>:<EXTERNAL_PORT>` 下，前端用相对路径 `/api/v1`，无需 CORS、无需硬编码主机名；
- 前端更新只替换静态目录，不重启后端，也不 reload Caddy。

目录约定：

```
/srv/<APP_NAME>/web/        ← 前端发布目录（root:root，755/644）
/srv/<APP_NAME>/web/index.html
/srv/<APP_NAME>/web/assets/index-<hash>.js
/srv/<APP_NAME>/web/assets/index-<hash>.css
```

### 5.2 Caddy 路由

完整模板见 [`examples/Caddyfile.example`](examples/Caddyfile.example)。静态 + API 的关键部分：

```caddyfile
    root * /srv/<APP_NAME>/web
    encode zstd gzip

    header {
        X-Content-Type-Options nosniff
        Referrer-Policy no-referrer
    }

    @api path /api/* /healthz
    handle @api {
        reverse_proxy 127.0.0.1:<APP_PORT>
    }

    @assets path /assets/*
    handle @assets {
        header Cache-Control "public, max-age=31536000, immutable"
        file_server
    }

    @has_ext path_regexp \.[^/]+$
    handle @has_ext {
        header Cache-Control "no-cache"
        file_server
    }

    handle {
        header Cache-Control "no-cache"
        try_files {path} /index.html
        file_server
    }
```

为什么这样写：

- `handle` 块互斥、按出现顺序匹配；`/api/*` 和 `/healthz` 必须排在静态回退之前，否则 API 会被回退成 HTML；
- 无扩展名路径 → 尝试真实文件，不存在回退 `index.html`（SPA 路由）；
- 带扩展名但不存在 → 直接 404，不能把缺少的 JS 当 HTML 返回；
- `/assets/*` 是带内容哈希的构建产物，可长缓存 `immutable`；`index.html` 与 SPA 回退使用 `no-cache`，确保新版本及时生效；
- 不配置 `browse`，所以不列目录；静态根目录只由 root 写入，避免符号链接/越权文件。
- 静态响应的安全头要与原应用期望一致；API 响应头由应用自己加（Caddy 透传）。

### 5.3 发布流程（基于构建制品）

1. 在 CI/开发机构建前端并发布包含 `index.html` 的制品（例如 tar.gz + SHA-256 校验和）；
2. 在主机上下载制品、校验校验和、解压到临时目录；
3. 检查 `index.html` 引用的 `/assets/*` 文件都存在；
4. 整目录替换发布目录，避免残留旧构建的 `assets/index-*.js`：

```bash
# 在主机上，以 root 执行；<STAGED_DIST> 是解压后的 dist 目录
sudo rm -rf /srv/<APP_NAME>/web.new
sudo mkdir -p /srv/<APP_NAME>/web.new
sudo cp -a <STAGED_DIST>/. /srv/<APP_NAME>/web.new/
sudo chown -R root:root /srv/<APP_NAME>/web.new
sudo chmod -R u=rwX,go=rX /srv/<APP_NAME>/web.new
sudo mv /srv/<APP_NAME>/web /srv/<APP_NAME>/web.old
sudo mv /srv/<APP_NAME>/web.new /srv/<APP_NAME>/web
# 验证页面/资源后再清理：
sudo rm -rf /srv/<APP_NAME>/web.old
```

若使用 `rsync`，用 `--delete` 同样能清除旧哈希文件；无论哪种方式，不要留下未引用的构建产物。

5. **不需要**重启应用、**不需要**重载 Caddy（`file_server` 每次请求读取当前目录）；
6. 用无痕窗口/强刷验证 `index.html` 和当前 `/assets/<hash>.js`；旧的缓存 hash 文件会被新版本替换；
7. 回滚：把上一个发布制品按同样步骤换回去，或恢复保留的 `web.old` 目录。

后端要配合去掉自己内置的静态托管（例如移除 `static_dir`），并只监听回环；这样前端不会出现“两处都能托管”的不一致。

### 5.4 认证与 `fetch` 的注意事项

如果站点启用了 `basic_auth`，浏览器对页面导航会自动带认证凭据，但前端的 `fetch`/XHR 是否带凭据由 `credentials` 决定：

- 前端所有同源 API 请求使用 `credentials: 'same-origin'`（Fetch 默认值也是它）；
- **不要**设为 `credentials: 'omit'`：页面仍能打开，但 API 会收到 `401`，表现为“服务响应异常”；
- 前端仍不需要 Cookie/Session；同源凭据只用于让浏览器带上反向代理的 HTTP 认证头；
- 如果前端与 API 跨源部署，要显式配置 API origin 和服务端 CORS；同源部署最省事，优先选同源。

真实案例：一个前端使用 `credentials: 'omit'`，在搬到 Caddy Basic Auth 后页面能加载但“创建房间”全部失败；改成 `same-origin` 后恢复正常。部署前请检查前端网络层的默认配置。

### 5.5 上传/下载 URL 与 origin

- 文件链接优先使用相对路径（如 `/uploads/...`），由当前页面 origin 解析；当 Caddy 是唯一入口时，链接永远固定为 `https://<SITE>:<EXTERNAL_PORT>/...`；
- 如果应用配置里有 `baseUrl` 之类的绝对地址，部署前改成相对路径；否则历史消息或配置会把链接钉在旧 IP/旧域名上；
- 不要把旧 LAN 地址写进构建产物或运行时配置；前端 API 基地址保持相对；
- 如果前端由旧入口改到 Caddy 后，旧消息里已保存的绝对 URL 不会自动改写；清理历史或重新上传，或者只保留一个入口避免多 origin。

---

## 6. 验收

```bash
# 配置和运行状态
sudo bash -c 'set -a; . /etc/caddy/cloudflare.env; set +a; \
  /usr/local/bin/caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile'
systemctl is-active caddy
journalctl -u caddy -n 50 --no-pager
ss -tlnH | grep -E ':(443|<APP_PORT>)\b'

# 无认证 → 401；有认证 → 站点内容（如果启用了 basic_auth）
curl -sS -I https://<SITE>:<EXTERNAL_PORT>/
curl -sS -I -u '<SITE_USER>:<站点密码>' https://<SITE>:<EXTERNAL_PORT>/

# 省略协议时，明文 HTTP 打到同一外部端口应返回 308 到 HTTPS（保留端口）
curl -sS -I http://<SITE>:<EXTERNAL_PORT>/

# 证书
echo | openssl s_client -connect <SITE>:<EXTERNAL_PORT> -servername <SITE> 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# 从另一台外网主机验证（不要只看本机回环）
curl -sS -I https://<SITE>:<EXTERNAL_PORT>/
```

清单：

- [ ] `caddy.service` enabled/active，无 error 日志；
- [ ] 来自外网的无认证请求返回 401（若整站认证）；
- [ ] 认证后页面、当前 `/assets/<hash>.js` 返回 200；
- [ ] `index.html`/SPA 回退为 `no-cache`，`/assets/*` 为长缓存；
- [ ] 缺少的带扩展名资源返回 404；无扩展名路径回退 `index.html`；
- [ ] gzip/zstd 生效；安全响应头存在；
- [ ] API 创建/读取/上传/下载等完整流程可用（用临时/真实账号）；
- [ ] `ss` 只看到 Caddy 的 443 必要监听；应用端口不在 LAN/公网监听；
- [ ] 向 `<SITE>:<EXTERNAL_PORT>` 发明文 HTTP 返回 308，`Location` 指向 `https://<SITE>:<EXTERNAL_PORT>/...`；
- [ ] 旧 LAN 直连端口从 LAN 和外网都不可连；
- [ ] 证书 CN/SAN 正确，自动续期时间正常；
- [ ] 认证用户多/少一个、改密码后的行为符合预期；
- [ ] 临时测试凭据、测试房间/文件、备份/暂存文件已清理。

---

## 7. 日常操作

- **加站点**：DNS 记录（CNAME/DNS only）→ 加站点块 → validate → reload → 验证证书与 401/200；
- **改配置/路由**：编辑 `/etc/caddy/Caddyfile` → validate → reload；
- **站点用户**：`caddy hash-password` → 加/替换/删除用户行 → validate → reload；浏览器缓存提示见前文；
- **换 Cloudflare Token**：写 `/etc/caddy/cloudflare.env`（root 600）→ `sudo systemctl restart caddy`；只 reload 不会更新已运行进程的环境；
- **更新 Caddy**：重新构建带 `github.com/caddy-dns/cloudflare` 的版本，验证 `version`、`list-modules`，安装后 `systemctl restart caddy`（或按发布说明 reload）；记录版本；
- **备份**：`/etc/caddy/Caddyfile`、`/etc/systemd/system/caddy.service`、`/var/lib/caddy`（ACME 账户/证书缓存）；Token 单独存密码管理器，不复制进仓库；
- **日志**：`journalctl -u caddy`；默认无访问日志；开启前处理查询串脱敏；
- **健康检查**：外部无法直接访问回环应用端口时，用 Caddy 的站点路径或应用健康端点（受 Basic Auth 保护，若需要免认证监控，显式在 Caddy 留一个只读路径并评估风险）。

---

## 8. 干净还原

按顺序，先撤销外部可达性，再删本地状态：

```bash
# 1) 停掉入口
sudo systemctl disable --now caddy

# 2) 删除 DNS 记录（<SITE> 的 CNAME/A）
#    删除路由器端口映射 <EXTERNAL_PORT> → <LAN_IP>:443
#    删除 UFW 允许 443/tcp 的规则

# 3) 删除配置与运行状态
sudo rm -f /etc/systemd/system/caddy.service \
  /etc/caddy/Caddyfile /etc/caddy/cloudflare.env /usr/local/bin/caddy
sudo systemctl daemon-reload
sudo rm -rf /var/lib/caddy /etc/caddy
# 可选：删除 caddy 系统用户/组
sudo userdel caddy 2>/dev/null || true
sudo groupdel caddy 2>/dev/null || true

# 4) 在 Cloudflare 撤销/删除该 API Token
```

如果应用已收窄为只监听回环、静态前端交给 Caddy，删除 Caddy 前要恢复应用的原有监听/静态托管，否则应用会失去浏览器入口。列一下相关应用和数据卷，确认不需要再回滚后再删除。

---

## 9. 边界与陷阱

- **高位端口不是安全措施**：它只是绕开运营商常见端口限制；认证、TLS、防火墙才是。
- **Caddy 不是 VPN/抗 DDoS**：它只做 HTTP(S) 层；标准构建没有内置限流/WAF。
- **Basic Auth 不是账户系统**：它是共享/个人站点凭据，没有自助管理；每个用的人都要有凭据；密码损坏/改密后浏览器缓存可能需要清理；敏感站点必须在 HTTPS 上。
- **应用层的真实 IP**：别忘了配 `trusted_proxies`/`reverseProxy`；否则限速和审计看到的是代理地址；但只应在应用不能被外部直连时才信任转发头。
- **80 跳转与省略协议**：本方案不映射、不监听 80，所以 `http://<SITE>`（强制 80）不可用；用户必须带 `:<EXTERNAL_PORT>`。省略 `https://` 输入 `<SITE>:<EXTERNAL_PORT>` 时，由 443 上的 `http_redirect` 返回 308 到 HTTPS 同一端口；它不是 80 端口跳转，也不能省掉端口。只有标准 80/443 被运营商放通并完成映射，才能恢复自动跳转和裸域名访问。
- **端口不一致**：外部端口与 Caddy 本机监听端口可以不同（由路由器映射），但 URL 必须使用外部端口；Caddy 不知道外部端口，不要依赖生成的重定向。
- **DNS-01 依赖 Token**：续期时 Token 必须有效；换 Token 后重启 Caddy；Token 权限只给目标 zone 的 DNS 编辑 + zone 读取。
- **访问日志的查询串**：`?code=`/token 会进日志；默认不启用访问日志，开启前必须过滤。
- **前端凭据**：`credentials: 'omit'` 会让 Basic Auth 下的 API 401；用 `same-origin`，并保持同源。
- **旧绝对 URL**：应用若保存绝对文件链接/消息，改入口后旧链接不会自动变；清理历史、改 `baseUrl` 为相对路径，或从新入口重新获取。
- **LAN 回环**：所有入口收敛到 Caddy 后，局域网设备也依赖域名解析 + 路由器 NAT 回环；若断网/回环失效，需要另加内部入口（或保留应用 LAN 绑定），这属于可用性取舍。
- **Caddy 不代理任意协议**：RTMP/RTSP/SMTP/裸 TCP 需要各自处理；HTTP/HTTPS/WebSocket 由 Caddy 支持。

---

## 示例文件

- [`examples/Caddyfile.example`](examples/Caddyfile.example)：带 DNS-01、Basic Auth、静态 SPA 和 API 反代的站点模板；
- [`examples/caddy.service.example`](examples/caddy.service.example)：systemd 单元；
- [`examples/cloudflare.env.example`](examples/cloudflare.env.example)：Token 环境文件占位；
- `local/README.md`：私有层约定；`local/instance.md`（忽略）记录本机实际取值。

## 参考与相关仓库

- [Caddy 文档](https://caddyserver.com/docs/)
- [caddy-dns/cloudflare](https://github.com/caddy-dns/cloudflare)
- [Caddy 下载/构建 API](https://caddyserver.com/api/download)
- [web-hosting：公网访问的两条路线](https://github.com/SiriLee/web-hosting)
- [dorm-server：公网 IPv4、端口映射、DDNS](https://github.com/SiriLee/dorm-server)
- [docker-deploy：Docker Compose + systemd](https://github.com/SiriLee/docker-deploy)

## 变更日志

- **2026-12-23**：初版。记录单机 Caddy 网关（DNS-01、Basic Auth、回环上游）与静态前端规范部署；整理本次部署中遇到的认证凭据与 origin 问题。
