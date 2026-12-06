# 用 Android 手机通过 SSH 遥控多台电脑

这篇 SOP 记录了一套用 Android 手机远程操作两台 Mac 的方案，也覆盖两台 Mac 之间互相调用。手机里的 Termux 发起 SSH，经云服务器进入目标电脑，长任务放在 tmux 里跑。手机和电脑可以在不同网络。

**v2 更新（2026-12）：** 第一版只靠 frp 跳板。v2 加了一层 **Tailscale 内网**，控制服务器 Headscale 和中转节点 DERP 都自建在同一台国内云服务器上。现在三台设备之间任意方向都能连、都能传文件。电脑带去公司或咖啡馆、换了 WiFi、在 Clash 里切规则或全局模式、换节点、重启以后，连接都会自动恢复。frp 跳板保留下来作为备用通道。文末记录了升级时踩过的坑。

## v2 改进了什么

| 方面 | v1（只有 frp） | v2（Tailscale + frp 兜底） |
| --- | --- | --- |
| 两台 Mac 在同一 WiFi | 绕云服务器中转，受服务器带宽限制 | 自动走局域网直连，5MB 约 1 秒 |
| 两台 Mac 在不同网络 | 绕云服务器中转 | 优先点对点直连，打不通才走自建 DERP 中转 |
| 公司网络封了非常用端口 | frp 的 7000 端口可能被封，设备失联 | DERP 走 443 端口，基本都能通过 |
| Clash 全局模式或换节点 | 很多节点封 22 端口，Mac 连不上服务器 | 服务器地址被排除在 TUN 外，和模式、节点无关 |
| 电脑连手机 | 不支持 | 手机反向隧道，电脑可以 `ssh phone`、`scp 文件 phone:` |
| 设备移动后的 SSH 写法 | 不同网络要用不同别名 | 统一写 `ssh mac-a`，自动选最优路线 |
| 断线、重启后恢复 | 只有 frpc 会自动重连 | Tailscale、frpc、手机隧道都会自动恢复 |
| 依赖海外服务 | 无 | 无。Headscale 和 DERP 都在国内服务器上 |

## 架构

~~~text
                        ┌────────────── 云服务器（国内）──────────────┐
                        │ sshd :22    frps :7000    Headscale :80      │
                        │ DERP :443   STUN udp :3478                   │
                        │ 自己也是 Tailscale 节点 100.64.0.1           │
                        └──────────────────────────────────────────────┘
     SSH :22 ↗  ↖ 反向隧道           Tailscale 控制/中转 ↕          ↕ frpc（备用）
  Android/Termux                    Mac A ◄── Tailscale 直连 ──► Mac B
  （不装 Tailscale）                100.64.0.3                    100.64.0.2
~~~

每条线路的走法：

- **Mac ↔ Mac**：先走 Tailscale，不通走局域网，再不通走 frp。
- **手机 → Mac**：手机先 SSH 到云服务器，服务器经 Tailscale 内网接到 Mac；内网不通时自动换成 frp 的回环端口。
- **Mac → 手机**：手机向云服务器建一条反向 SSH 隧道，Mac 经云服务器接入。

手机没装 Tailscale，因为安卓同时只能开一个 VPN，会和手机上已有的代理软件冲突。由云服务器替手机进入内网，效果相同。

## 准备工作

- 一台国内 Linux 云服务器（示例为 Ubuntu 24.04），运行 `sshd`、`frps`、Headscale、DERP 和 Tailscale。
- 一台装有 Termux 和 OpenSSH 的 Android 手机。在 Termux 里运行 `pkg install openssh`。
- 每台 Mac 开启"远程登录"（系统设置 → 通用 → 共享），装好 `frpc`、`tmux` 和 Tailscale 应用（`brew install --cask tailscale-app`）。
- 云服务器的**安全组**入方向放行：TCP `22`、TCP `7000`、TCP `80`、TCP `443`、**UDP** `3478`。

文中的域名、用户名、端口、内网 IP 都是示例。

| 设备 | SSH 别名 | frp 回环端口 | Tailscale IP（示例） |
| --- | --- | --- | --- |
| 云服务器 | `relay` | — | `100.64.0.1` |
| 第一台 Mac | `mac-a` | `16001` | `100.64.0.3` |
| 第二台 Mac | `mac-b` | `16002` | `100.64.0.2` |
| 手机 | `phone` | `16022`（反向隧道） | — |

## 第一层：frp 跳板（v1，现为备用通道）

### 1. 云服务器配置 frps

~~~toml
# /etc/frp/frps.toml
bindPort = 7000
proxyBindAddr = "127.0.0.1"
allowPorts = [{ start = 16001, end = 16002 }]

auth.method = "token"
auth.token = "REPLACE_WITH_A_STRONG_RANDOM_TOKEN"

transport.tls.force = true
transport.tls.certFile = "/etc/frp/tls/server.crt"
transport.tls.keyFile = "/etc/frp/tls/server.key"
~~~

代理端口只绑定在回环地址，外网不能直接访问，只能经跳板 SSH 进来。先手动运行 `frps -c /etc/frp/frps.toml` 验证，再交给 systemd 托管。

### 2. 每台 Mac 配置 frpc

~~~toml
# frpc.toml（第一台 Mac；第二台改 name 和 remotePort）
serverAddr = "relay.example.net"
serverPort = 7000
loginFailExit = false

auth.method = "token"
auth.token = "REPLACE_WITH_A_STRONG_RANDOM_TOKEN"

transport.tls.enable = true
transport.tls.trustedCaFile = "/path/to/frp-ca.crt"

[[proxies]]
name = "ssh-mac-a"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 16001
~~~

用 LaunchAgent 托管，打开 `RunAtLoad` 和 `KeepAlive`。`loginFailExit = false` 让它连不上时一直重试。

### 3. SSH 公钥

在手机上生成专用密钥：`ssh-keygen -t ed25519 -f ~/.ssh/phone_remote_ed25519 -C phone-remote`。把公钥加入云服务器和每台 Mac 的 `~/.ssh/authorized_keys`。每台 Mac 也各有一把自己的密钥，互相授权，并授权给云服务器。首次连接时，通过可信渠道核对主机密钥指纹。

## 第二层：自建 Tailscale 内网（v2 新增）

### 4. 云服务器安装 Headscale（控制服务器）

从 Headscale 的 GitHub Releases 下载 `.deb` 安装。服务器访问 GitHub 不稳定的话，可以先在电脑上下载，再传上去。然后修改 `/etc/headscale/config.yaml` 里的这几项：

~~~yaml
server_url: http://relay.example.net:80
listen_addr: 0.0.0.0:80
derp:
  server:
    enabled: false              # 不用内置 DERP，改用下面单独部署的 derper
  urls:
    - https://controlplane.tailscale.com/derpmap/default   # 官方节点留作后备，可删
  paths:
    - /etc/headscale/derp.yaml  # 自建节点
dns:
  magic_dns: true
  base_domain: mesh.internal
  override_local_dns: false     # 不接管系统 DNS，避免和 Clash 的 DNS 冲突
~~~

> 控制服务器用的是 HTTP。Tailscale 的控制协议本身在 HTTP 之上做了 Noise 加密，所以不需要域名和备案。

装包时 Headscale 已经用默认配置自动启动了。改完配置一定要执行 `systemctl restart headscale`，否则它还在监听默认的 `127.0.0.1:8080`。这个坑见下文。

~~~sh
sudo systemctl restart headscale
sudo headscale users create me
sudo headscale preauthkeys create --user <用户ID> --expiration 24h   # 一次性接入密钥
~~~

### 5. 云服务器部署自建 DERP 中转（不需要域名）

用国内镜像装 Go，然后编译 derper：

~~~sh
curl -fsSL -o /tmp/go.tgz https://golang.google.cn/dl/<版本>.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf /tmp/go.tgz
GOPROXY=https://goproxy.cn,direct GOBIN=/usr/local/bin \
  /usr/local/go/bin/go install tailscale.com/cmd/derper@latest
~~~

内存小于 2GB 时，编译前先临时加 2GB swap，编译完再删掉。

derper 可以用服务器 IP **自动生成自签证书**，启动日志会打印证书指纹（`sha256-raw:...`），客户端锁定这个指纹即可，不需要域名：

~~~ini
# /etc/systemd/system/derper.service
[Service]
WorkingDirectory=/var/lib/derper
ExecStart=/usr/local/bin/derper -hostname 203.0.113.10 -certmode manual \
  -certdir /var/lib/derper/certs -a :443 -stun-port 3478 -http-port -1 -verify-clients
Restart=always
~~~

`-verify-clients` 只允许自己内网里的设备使用这个中转，所以服务器自己也要装 Tailscale 并接入 Headscale：

~~~sh
sudo tailscale up --login-server http://127.0.0.1:80 --authkey <密钥> --hostname relay --accept-dns=false
~~~

把日志里的指纹写进中转节点列表：

~~~yaml
# /etc/headscale/derp.yaml
regions:
  900:
    regionid: 900
    regioncode: relay-cn
    regionname: Self-hosted relay
    nodes:
      - name: 900a
        regionid: 900
        hostname: 203.0.113.10
        ipv4: 203.0.113.10
        certname: "sha256-raw:<derper 日志里打印的指纹>"
        stunport: 3478
        derpport: 443
~~~

### 6. Mac 接入内网

~~~sh
/Applications/Tailscale.app/Contents/MacOS/Tailscale up \
  --login-server http://relay.example.net --authkey <一次性密钥> \
  --hostname mac-a --accept-dns=false
~~~

- 不需要登录 Tailscale 官方账号。
- 首次安装时要在系统设置里允许 VPN 配置和系统扩展，这一步只能在本机点。
- 把 Tailscale 加入登录项：`osascript -e 'tell application "System Events" to make login item at end with properties {path:"/Applications/Tailscale.app", hidden:true}'`。
- **通过 SSH 执行上面的 `Tailscale up` 会报错**（"The Tailscale GUI failed to start"）。原因和解决办法见"踩过的坑"。

验证：在服务器上运行 `tailscale ping mac-a`，看到 `via <公网IP>:端口` 就是直连，看到 `via DERP(relay-cn)` 就是走自建中转。

### 7. 和 Clash（mihomo TUN 模式）共存

我在两台 Mac 上都开着 Clash Verge 的 TUN 模式，而且经常切换规则/全局模式和节点。规则在全局模式下不生效，所以**不要靠规则来放行**，要用 TUN 的排除地址，让这些流量在系统路由这一层就绕开 Clash：

~~~yaml
# Clash Verge 配置目录下的 config.yaml，tun 段
tun:
  route-exclude-address:
    - 203.0.113.10/32    # 云服务器：SSH、frp、Headscale、DERP 都直连
    - 192.168.0.0/16     # 局域网：Mac 之间直连
~~~

Tailscale 自己的 `100.64.0.0/10` 路由比 Clash 的路由更具体，所以内网流量天然走 Tailscale。实测 Clash 开着时，Tailscale 照样能点对点直连。

验证：`route -n get 203.0.113.10` 的出口应该是 `en0`（物理网卡），`route -n get 8.8.8.8` 的出口应该是 `utun`（Clash）。

## 第三层：SSH 自动选路

### 8. Mac 上：Tailscale → 局域网 → frp

在每台 Mac 的 `~/.ssh/config` **最前面**加下面几段。OpenSSH 对同一个选项只取第一次出现的值，所以前面匹配上的设置会覆盖后面的默认值。

~~~sshconfig
# 1. 优先 Tailscale（任何网络都可用）
Match originalhost mac-a exec "/usr/bin/nc -z -G 1 100.64.0.3 22 >/dev/null 2>&1"
  HostName 100.64.0.3
  ProxyJump none
Match originalhost mac-b exec "/usr/bin/nc -z -G 1 100.64.0.2 22 >/dev/null 2>&1"
  HostName 100.64.0.2
  ProxyJump none
# 2. 其次局域网直连
Match originalhost mac-b exec "/usr/bin/nc -z -G 1 192.168.1.10 22 >/dev/null 2>&1"
  HostName 192.168.1.10
  ProxyJump none
Match all

# 3. 最后走 frp（原 v1 配置）
Host mac-a
  HostName 127.0.0.1
  Port 16001
  ProxyJump relay
~~~

### 9. 手机上：经云服务器进 Tailscale，不通退回 frp

手机不在内网里，让云服务器替它判断走哪条路，一跳就够：

~~~sshconfig
Host mac-a
  User device-user
  HostKeyAlias mac-a          # 两条路线连的是同一台 sshd，共用一份主机密钥记录
  ProxyCommand ssh relay "nc -z -w 2 100.64.0.3 22 2>/dev/null && exec nc 100.64.0.3 22 || exec nc 127.0.0.1 16001"
  IdentityFile ~/.ssh/phone_remote_ed25519
  IdentitiesOnly yes
~~~

改用 `HostKeyAlias` 以后，要把原来 `[127.0.0.1]:16001` 下记录的主机密钥复制一份到 `mac-a` 名下，否则首次连接会报主机密钥校验失败。

## 第四层：电脑反向连手机（v2 新增）

### 10. 手机开启 SSH 服务，只允许经隧道访问

~~~text
# $PREFIX/etc/ssh/sshd_config.d/10-phone-link.conf
Port 8022
ListenAddress 127.0.0.1       # 只监听本机，在任何 WiFi 下都不对外暴露
PasswordAuthentication no
KbdInteractiveAuthentication no
~~~

把两台 Mac 的公钥加进 Termux 的 `~/.ssh/authorized_keys`。

### 11. 自动重连的反向隧道

~~~bash
#!/data/data/com.termux/files/usr/bin/bash
# ~/.local/bin/phone-link
exec 9>"$HOME/.cache/phone-link.lock"; flock -n 9 || exit 0   # 防止重复启动
termux-wake-lock
while true; do
  pgrep -x sshd >/dev/null || sshd
  ssh -N -o BatchMode=yes -o ExitOnForwardFailure=yes \
      -o ServerAliveInterval=20 -o ServerAliveCountMax=3 \
      -R 127.0.0.1:16022:127.0.0.1:8022 relay
  sleep 10
done
~~~

- **自动启动**：在 Termux 的 `~/.bashrc` 里加 `( "$HOME/.local/bin/phone-link" >/dev/null 2>&1 & )`。如果你用 Termux:Widget 的快捷方式启动，**`~/.shortcuts/` 里的脚本也要加这一行**，这些脚本不会读 `.bashrc`。
- **服务器端**：设置 `ClientAliveInterval 20` 和 `ClientAliveCountMax 3`，让断掉的旧隧道尽快释放端口，否则重连会因端口被占而失败。

### 12. Mac 上添加 `phone`

~~~sshconfig
Host phone
  HostName 127.0.0.1
  Port 16022
  User termux                 # Termux 的 sshd 不检查用户名
  HostKeyAlias phone
  ProxyJump relay
~~~

之后就可以 `scp report.pdf phone:/sdcard/Download/`，文件会直接出现在手机的"下载"文件夹里。

## 日常使用

- **手机遥控电脑**：`ssh mac-a`。长任务用 `ssh -t mac-a 'tmux new -A -s work'`。
- **传文件**：`scp`、`rsync` 在三台设备之间任意方向都能用。
- **远程驱动电脑上的 AI 编程工具**：在目标 Mac 的 tmux 里启动 Codex 或 Claude Code 命令行版，用 `tmux capture-pane -pt <会话名>` 读屏，用 `tmux send-keys` 输入。这样手机上的 AI 可以直接给电脑上的 AI 布置任务、跟进结果。桌面应用版看不到屏幕，必须用命令行版。

  ~~~sh
  ssh mac-b 'tmux new-session -d -s codex "zsh -lic \"codex \\\"把 Tailscale 加入登录项并验证\\\"\""'
  ssh mac-b 'tmux capture-pane -pt codex | tail -30'
  ~~~
- **远程操作浏览器**：`open -a "Google Chrome" <网址>` 可以打开网页。在 Chrome 菜单"显示 → 开发者"里打开"允许 Apple 事件中的 JavaScript"后，可以用 AppleScript 在页面里执行脚本、读取状态。再用 `screencapture -x` 截图传回手机查看。

## 实测数据

环境：家用宽带，两台 Mac 在同一 WiFi，云服务器带宽约 3Mbps。

| 线路 | 连接耗时 | 传 5MB |
| --- | --- | --- |
| Mac ↔ Mac（Tailscale 局域网直连） | 约 0.4 秒 | 约 1 秒 |
| 手机 → Mac（经服务器进 Tailscale） | 约 1.3 秒 | 15–30 秒 |
| Mac → 手机（反向隧道） | 约 1 秒 | 约 13 秒 |
| Mac ↔ Mac（v1，经 frp 中转） | 2–3 秒 | 约 15 秒 |

手机相关线路的速度上限就是云服务器带宽。要传大文件，可以升级服务器带宽，或者让手机也加入 Tailscale。

故障恢复实测：
- 手动掐断手机隧道后，5 秒内自动重连。
- 故意绕开 Tailscale 时，frp 备用通道正常可用。
- frps 重启后，两台 Mac 的 frpc 都自动重新注册。

## 升级过程中踩过的坑

| # | 现象 | 原因 | 解决 |
| --- | --- | --- | --- |
| 1 | 某台 Mac 突然连不上服务器，报 `kex_exchange_identification: Connection closed by remote host`，服务器日志里看不到登录请求 | Clash 切到全局模式后，去服务器 22 端口的流量进了代理节点，很多节点封 22 端口 | 在 TUN 的 `route-exclude-address` 里排除服务器 IP（第 7 节） |
| 2 | 加了"服务器 IP 走 DIRECT"的规则，切到全局模式又断了 | 全局模式下 Clash 不看规则 | 规则不可靠，改用 TUN 排除地址 |
| 3 | 另一台 Mac 同样是全局模式却能连 | 只是它当时的节点碰巧不封 22 端口，换个节点一样会断 | 两台都配排除地址，别依赖节点 |
| 4 | 通过 mihomo API `PATCH /configs` 只改 `tun.route-exclude-address`，结果整个 TUN 被关掉、代理断了 | 只传了部分 `tun` 字段时，没传的 `enable` 被当成 false | 一次传完整的 `tun` 对象，包含 `"enable": true`。改的同时把排除地址写进 `config.yaml`，保证重启后还在 |
| 5 | 热更新 TUN 时，执行命令的 SSH 会话被断开，改到一半 | TUN 重启会断开所有连接，包括 frp 隧道 | 用 `nohup` 把改动放到后台执行，等隧道重连后再验证 |
| 6 | 公钥已经加进 `authorized_keys`，仍然 `Permission denied (publickey)` | 文件里混进了把命令当文本写入的垃圾行，权限也不对 | 清理坏行，`chmod 700 ~/.ssh`、`chmod 600 ~/.ssh/authorized_keys`、`chmod go-w ~`，用 `ssh-keygen -lf authorized_keys` 逐行校验 |
| 7 | Headscale 状态显示 active，客户端却连不上 80 端口 | 装 `.deb` 时它已经用默认配置自启了，后面的 `systemctl enable --now` 不会重启它 | 改完配置执行 `systemctl restart headscale`，用 `ss -tlnp` 确认监听地址 |
| 8 | 服务器上的端口都在监听，外面就是连不上 | 云服务器安全组没放行（和系统防火墙是两回事） | 在云控制台放行 TCP 80/443、UDP 3478。注意 3478 要选 **UDP** |
| 9 | 用自己写的 STUN 包测 UDP 3478，一直显示"不通" | Tailscale 的 STUN 服务不回应格式不完整的通用请求 | 在服务器上用 `tcpdump -ni any udp port 3478` 看包到没到。包到了就说明安全组已放行 |
| 10 | 通过 SSH 运行 macOS 版 `Tailscale up`，报 "The Tailscale GUI failed to start" | macOS 版的命令行要在图形登录会话里运行 | 把命令写进 `.command` 文件，用 `open -a Terminal x.command` 在图形会话里执行，输出写到日志里再读回来 |
| 11 | 清理旧进程时 `pkill -f xxx` 把自己的 SSH 会话也杀了 | `-f` 匹配完整命令行，而当前这条命令本身就包含 `xxx` | 用 PID 文件，或者用 `pgrep -x` 精确匹配进程名 |
| 12 | 在 Mac 上 `brew install node` 以后，原来在用的 `node@24` 启动不了（缺 `libsimdjson`） | Homebrew 安装时顺带升级了两个 Node 共用的依赖库 | `brew reinstall node@24`。装软件前先用 `brew uses --installed <依赖>` 看会影响谁 |
| 13 | 交互终端能用的命令（`claude`、`codex`、`node`），远程执行单条命令时提示找不到 | 非交互 SSH 不读 `.zprofile`、`.zshrc` | 用 `zsh -lic '命令'`，或写绝对路径 |
| 14 | 从桌面小部件打开 Termux 时，电脑连不到手机 | `~/.shortcuts/` 里的脚本不读 `.bashrc`，隧道没启动 | 在快捷脚本里也加上拉起隧道的那一行 |
| 15 | 远程打开腾讯视频，提示"您所在区域暂无此内容版权" | Clash 全局模式把国内视频网站也送到海外节点；切换模式后，浏览器还在复用旧连接 | 用 API `PATCH {"mode":"rule"}` 切到规则模式（不会重启 TUN），再 `DELETE /connections` 断开旧连接，然后刷新页面 |
| 16 | 通过 SSH 读 Chrome 的历史记录数据库，提示 `Operation not permitted` | macOS 隐私保护（TCC）不允许 sshd 读浏览器数据 | 改用 Chrome 的 AppleScript 接口在页面里取数据 |

## 排查顺序

| 现象 | 先检查 |
| --- | --- |
| 手机能登录服务器，连不上 Mac | 服务器上运行 `tailscale status` 看 Mac 是否在线，`ss -ltn` 看 frp 回环端口是否在监听 |
| Mac 之间连不上 | 两台的 Tailscale 是否在运行；`ssh -G mac-b \| grep hostname` 看实际解析到了哪条路线 |
| 一切 Mac 侧连接突然都断了 | Clash 的 TUN 排除地址是否还在；`route -n get <服务器IP>` 的出口是不是物理网卡 |
| Tailscale 只走中转、没有直连 | UDP 3478 是否放行，当前网络是否限制 UDP。走中转也能用，只是慢一些 |
| 电脑连不到手机 | Termux 是否在运行；服务器上 `ss -ltn \| grep 16022` 看隧道端口 |
| 公钥认证失败 | 目标用户名、公钥所在的账户、`authorized_keys` 和 `~/.ssh` 的权限、sshd 日志 |
| 交互终端能用，远程命令找不到工具 | 非交互 shell 的 `PATH`，见坑 #13 |
| Mac 重启后连不回来 | 是否已登录桌面（Tailscale 和 frpc 的 LaunchAgent 都要等用户登录后才启动），以及是否进入了睡眠 |

## 参考资料

- [frp 服务端配置](https://gofrp.org/en/docs/reference/server-configures/)
- [frp 的 TLS 加密和证书验证](https://gofrp.org/en/docs/features/common/network/network-tls/)
- [Headscale](https://github.com/juanfont/headscale)
- [自建 DERP 服务器](https://tailscale.com/kb/1118/custom-derp-servers)
- [mihomo TUN 配置](https://wiki.metacubex.one/en/config/inbound/tun/)
- [OpenSSH 客户端配置：Match、ProxyJump、ProxyCommand](https://man.openbsd.org/ssh_config)
- [tmux 快速入门](https://github.com/tmux/tmux/wiki/Getting-Started)
