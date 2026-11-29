# 用 Android 手机通过 SSH 遥控多台电脑

这篇 SOP 记录了一套从 Android 手机远程操作两台 Mac 和一台 Linux 设备的方案。通过 Termux 发起 SSH 连接，经云服务器跳板进入目标设备，用 tmux 保持长任务。手机和电脑可以分处不同网络，各设备也可以按需通过同一个跳板互相调度。

## 架构与适用场景

~~~text
Android / Termux ── SSH ──► 云服务器 / sshd
                                 │
                             回环代理端口
                                 │
家中 Mac / Linux ── frpc ──► 云服务器 / frps
~~~

设备上的 `frpc` 主动建立出站连接。手机用 OpenSSH 的 `ProxyJump` 进入跳板，再接到云服务器回环地址上的设备端口。这套方案适合在手机上启动构建、看测试日志、传文件，或调用目标电脑上已有的开发工具。需要查看画面或拖拽窗口时，远程桌面更顺手。

在我的使用场景里，手机已有 VPN 在运行。SSH 和 frp 不需要再建立一个 Android VPN 连接。能否连通仍取决于当前网络、路由和代理设置。

## 准备工作

- 一台可以从公网访问的 Linux 云服务器，用于运行 `sshd` 和 `frps`。
- 一台装有 Termux 和 OpenSSH 的 Android 手机。在 Termux 运行 `pkg install openssh`。
- 每台被控设备安装 `frpc`、SSH 服务和 `tmux`。macOS 可在「系统设置 → 通用 → 共享」开启「远程登录」，再用 `brew install tmux`。
- 云服务器与设备安装相互兼容的 frp 版本。以下域名、用户名和端口都是示例。

| 设备 | SSH 别名 | 云服务器回环端口 |
| --- | --- | --- |
| 第一台 Mac | `mac-a` | `16001` |
| 第二台 Mac | `mac-b` | `16002` |
| Linux 设备 | `linux-a` | `16003` |

## 1. 在云服务器配置 frps

下面的示例将 frp 客户端入口设为 TCP `7000`，并用 `proxyBindAddr` 把代理端口绑定在回环地址。公网防火墙为 SSH 和 frp 客户端入口放行 TCP `22` 和 `7000`。TCP `16001`–`16003` 留给跳板在本机访问。

~~~toml
# /etc/frp/frps.toml
bindPort = 7000
proxyBindAddr = "127.0.0.1"
allowPorts = [{ start = 16001, end = 16003 }]

auth.method = "token"
auth.token = "REPLACE_WITH_A_STRONG_RANDOM_TOKEN"

transport.tls.force = true
transport.tls.certFile = "/etc/frp/tls/server.crt"
transport.tls.keyFile = "/etc/frp/tls/server.key"
~~~

配置服务端证书和私钥。证书应覆盖客户端配置的服务器域名，客户端应持有签发该证书的 CA 证书。替换示例 token，将配置和证书私钥限制为服务账户可读。先手动运行 `frps -c /etc/frp/frps.toml` 验证，再交给 systemd 托管。跳板 SSH 需要允许转发到示例中的回环端口，日常使用普通账户登录。

## 2. 给手机和目标设备配置 SSH 公钥

在手机的 Termux 中生成一把专用密钥：

~~~sh
ssh-keygen -t ed25519 -f ~/.ssh/phone_remote_ed25519 -C phone-remote
~~~

通过已有的可信登录方式，把 `phone_remote_ed25519.pub` 加入云服务器跳板账户和每台被控设备目标账户的 `~/.ssh/authorized_keys`。常用权限为目录 `700`、文件 `600`。给私钥设置口令，日常会话可用 `ssh-agent` 解锁。首次连接时，从设备本地或可信渠道核对 SSH 主机密钥指纹。

## 3. 给每台被控设备配置 frpc

下面是第一台 Mac 的例子。其余设备分别修改 `name` 和 `remotePort`，并确认 SSH 服务正在本机 TCP `22` 上监听。

~~~toml
# frpc.toml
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

先运行 `frpc -c /path/to/frpc.toml`。连接成功后，在云服务器用 `ss -ltn` 确认对应端口监听于 `127.0.0.1`。Linux 可以用 systemd 托管客户端。macOS 可以用 LaunchAgent 在用户登录后启动客户端。

## 4. 在 Termux 配置 SSH 跳板

把下面的配置加入手机的 `~/.ssh/config`，根据设备实际情况替换域名和用户名。

~~~sshconfig
Host relay
    HostName relay.example.net
    User relay-user

Host mac-a
    Port 16001

Host mac-b
    Port 16002

Host linux-a
    Port 16003

Host mac-a mac-b linux-a
    HostName 127.0.0.1
    User device-user
    ProxyJump relay

Host relay mac-a mac-b linux-a
    IdentityFile ~/.ssh/phone_remote_ed25519
    IdentitiesOnly yes
~~~

先验证跳板，再验证目标设备和后台会话：

~~~sh
ssh relay hostname
ssh mac-a hostname
ssh mac-b 'uname -s'
ssh linux-a 'tmux -V'
ssh -t mac-a 'tmux new-session -A -s remote-work'
~~~

如果 Mac 的非交互 SSH 找不到通过 Homebrew 安装的 `tmux`，可用 `/opt/homebrew/bin/tmux` 等实际安装路径。

## 多机互控与日常使用

- **按需授权设备间调用。** 例如让 Mac A 调度 Linux，就在 Mac A 上使用它自己的密钥，并将其公钥授权给跳板和 Linux 的对应账户。SSH 别名可以复用，`IdentityFile` 改为发起设备自己的密钥路径。
- **维护设备清单。** 在私有的 `machines.md` 里记设备别名、系统、项目路径、工具位置和非交互 SSH 的 `PATH`。例如把构建交给一台 Mac，用另一台 Linux 跑测试。
- **用 tmux 保留现场。** 手机掉线后可重新附着会话查看输出。电脑重启会结束 tmux 会话，长任务的日志和结果应写入磁盘。
- **桌面操作单独配置。** macOS 可以用 `open` 打开网页，用 AppleScript 操作支持的应用。点击菜单等辅助功能操作取决于 macOS 授权和已登录的桌面会话。Linux Wayland 下可针对网页优先考虑浏览器自动化，调试接口应限制在本机访问。

## 排查顺序

| 现象 | 先检查 |
| --- | --- |
| 手机能登录跳板，连不上目标设备 | 目标机是否在线、`frpc` 是否已注册、云服务器回环端口是否监听。 |
| frp 已连接，SSH 公钥认证失败 | 目标用户名、公钥所在账户、`authorized_keys` 权限和 SSH 日志。 |
| 交互终端能运行命令，远程单条命令找不到工具 | 非交互 shell 的 `PATH`。使用工具的绝对路径可快速确认。 |
| Mac 重启后公网隧道没回来 | 是否已登录桌面。用户的 LaunchAgent 要等对应会话启动。插电时也要留意自动休眠设置。 |
| SSH 正常但桌面操作失败 | 目标机是否有已登录的图形会话，以及应用的自动化或辅助功能权限。 |

## 参考资料

- [frp 服务端配置](https://gofrp.org/en/docs/reference/server-configures/)
- [frp 的 TLS 加密和证书验证](https://gofrp.org/en/docs/features/common/network/network-tls/)
- [OpenSSH 客户端配置与 ProxyJump](https://man.openbsd.org/ssh_config#ProxyJump)
- [tmux 快速入门](https://github.com/tmux/tmux/wiki/Getting-Started)
