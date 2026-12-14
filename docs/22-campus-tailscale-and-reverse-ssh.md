# 两台电脑都能上网，为什么 SSH 还是超时？

> Phase 6，2026 年 12 月 14 日。文中的时间均为北京时间（UTC+8）。仅保留原仓库已公开的机器名和用户示例。真实地址、校园网名称、转发端口及密钥材料均已省略。配置片段用于说明方向，尖括号内的值需要替换。使用自己的设备和获准的网络服务，先核对校园网和云服务商的使用规则。

返回[项目首页](../README.md) · 上一篇[从安装 Codex 到默认沙箱](21-codex-ssh-remote-development.md)

上午 10:20 左右，我让 Mac 留在手机热点，把小新切回校园 Wi-Fi。终端里接连出现了几次 `Connection timed out during banner exchange`。10:21，重试终于带回了两行输出。

```text
xin-server
dev
```

一分钟后，Tailscale 仍然 ping 不到这台机器。能让我登录的是一条新路径。我用原有的香港云服务器做跳板，让实验室的 Ubuntu 自己维持连接。后来才发现，终端已经能用了，Codex 还在等另一条隧道。

## 和上次欠费后的断联有什么区别

11 月那次失联，充值后网卡已有地址，外部 HTTPS 仍然超时。后来查到自动认证脚本遇到暂停标记就会退出。那次的恢复过程在[自动认证记录](07-auto-network-auth.md)里。

这次我先在 Ubuntu 本机做了一组对照。两个请求都用同一块网卡和同一个 IPv4 出口，只有目标不同。下面是便于复测的写法。

```bash
# Ubuntu 本机。只打印状态码，超时另外会有 curl 的错误提示。
for target in https://www.baidu.com/ https://controlplane.tailscale.com/key; do
  curl -4 --noproxy '*' -sS --max-time 8 -o /dev/null \
    -w "$target HTTP=%{http_code}\n" "$target"
done
```

百度返回 200，协调服务请求超时。Mac 上百度和 Apple 也能直连。我没有反复提交校园网密码，先保留了原来的自动认证定时器和暂停保护，接着查哪些目标能访问。

### 终端里的 OK 到底证明了什么

```bash
# 在 Ubuntu 本机核对，特别是刚刚切换过无线网络时
sudo wpa_cli -i wlo1 status | grep -E '^(ssid|wpa_state|ip_address)='
ip -br -4 addr show wlo1
ip -4 route show default
systemctl is-active '<CAMPUS_AUTH_TIMER>' tailscaled
```

- `select_network` 返回 `OK`，表示 [wpa_supplicant 接受了选择网络的请求](https://w1.fi/wpa_supplicant/devel/ctrl_iface_page.html)。等一会儿，再看目标 SSID 和 `wpa_state=COMPLETED`。
- 网卡拿到了地址，还要看默认路由。门户认证又是下一步。用外部 HTTPS 响应和预期目的地的实际连接判断当前能走到哪里。
- `active` 描述进程或定时器。登录是否成功、协调服务能否同步、SSH 能否完成握手，要各测一次。如果出现门户或外网普遍失败，就回到[校园网排障路径](04-campus-network.md)。

## Mac 顶部写着 Connected，左下角却是 Out of sync

点开 Tailscale 的诊断窗口，错误码是 [`not-in-map-poll`](https://tailscale.com/docs/reference/messages/client/not-in-map-poll)。客户端还在运行，但已经无法持续从协调服务同步设备信息。列表里仍有服务器的名字和地址，最后在线时间却可能来自缓存。仅凭这个时间，我判断不了小新有没有关机。

```bash
# Mac。先看当前网络，再测一个具体的对端，最后才试 SSH。
tailscale status
tailscale netcheck
tailscale ping --c=3 --timeout=3s '<SERVER_TAILSCALE_IP>'
ssh -o BatchMode=yes -o ConnectTimeout=8 xin-server 'hostname; id -un'
```

这里的 `xin-server` 在故障发生时指向 Tailscale，后来也保留了这个指向。下表把当时的结果和后来在手机热点上的结果放在一起。

| 观察点 | 两台设备都在校园 Wi-Fi | 两台设备都在手机热点 |
| --- | --- | --- |
| Ubuntu 访问普通网站 | HTTP 200 | 外网可用 |
| 两端直连协调服务的 `/key` | 超时 | 两端 HTTP 200 |
| Mac 的 `tailscale netcheck` | UDP 探测无响应，找不到可用的 DERP | UDP 有响应，最近中继显示东京 |
| Mac 到 Ubuntu 的 Tailscale Ping | 超时 | 约 12 ms，显示热点内网端点 |
| 用局域网地址和原主机密钥登录 SSH | 无法建立连接 | 成功 |
| 用 Tailscale 地址登录 SSH | 超时 | 成功 |

有两个细节很容易读错。

第一，热点上 `netcheck` 显示最近中继为东京，而那次 Ping 实际返回的是热点内网地址。最近的中继和这一包实际经过的路径要分开读。校园网下几个不同地区的 DERP 探测同样超时。[官方连接说明](https://tailscale.com/docs/reference/device-connectivity)解释了直连与中继的区别。

第二，在 Mac 上显式指定已有 HTTP 代理时，协调服务和几个中继的 HTTPS 探测都能返回 200。协议诊断却只取到了公钥，下一步握手仍然超时。这里的 200 只验证了那次请求，不能据此宣布 Tailscale 恢复。

```bash
# Mac。与前面的直连请求对照，不修改系统代理。
curl --noproxy '' -x 'http://127.0.0.1:<MAC_PROXY_PORT>' \
  -sS --max-time 8 -o /dev/null -w 'HTTP=%{http_code}\n' \
  https://controlplane.tailscale.com/key
```

### 两台机器明明在同一个网段

Mac 和 Ubuntu 的 IPv4 地址都落在同一个 /16 网段里。Mac 查 Ubuntu 的邻居项，ARP 多次停在 `incomplete`。改用 Wi-Fi 接口上的 IPv6 链路本地地址，邻居发现同样没有收到应答。连 SSH 主机密钥验证那一步都没走到。

这和[装机时的情况](05-remote-access.md)很像。无线终端隔离是一种可能，协调服务不可达则是另一组观测。现有证据定位到了网络路径差异，没有确认学校的具体策略，也没有证明两种现象出自同一个原因。

## 手机热点先救急，再做一次对照

机器在手边，外接显示器还能用。我保留了 Netplan 里原来的校园网配置，用 `wpa_cli` 临时添加有密码的个人热点。要在本机操作，切网会断开已有 SSH 会话。还要留意手机流量，尤其是服务器上有后台任务的时候。

1. `sudo wpa_cli -i wlo1 list_networks` 记下校园网编号。进入 `sudo wpa_cli -i wlo1` 的交互界面。
2. `add_network` 返回一个新编号。用这个编号依次设置 `ssid` 和 `psk`，只在本机输入。两项都返回 `OK` 后再执行 `select_network <HOTSPOT_ID>`，然后 `quit`。不要把示例编号当固定值，也不要覆盖校园网条目。
3. 这次没有运行 `save_config`。测试期间先保留内存中的两个条目。`reconfigure` 会重新读取磁盘配置，临时热点可能随之消失。
4. Mac 加入同一热点，在 Ubuntu 用 `ip -br -4 addr show wlo1` 查看新地址。若热点允许设备互访，可以从 Mac 直接登录。

拿到一个新地址时，怎样知道它还是原来的小新？Mac 的 `known_hosts` 已经有上次核验过的服务器主机密钥。我让 SSH 继续用原来的身份记录核验它，只有这一条命令改用热点地址。

```bash
# 这里假设原主机密钥按 Tailscale 地址保存在 known_hosts。
ssh -o HostName='<HOTSPOT_SERVER_IP>' \
  -o HostKeyAlias='<SERVER_TAILSCALE_IP>' \
  -o StrictHostKeyChecking=yes -o UpdateHostKeys=no \
  -o ClearAllForwardings=yes xin-server 'hostname; id -un'
```

如果没有旧记录，先在服务器本机核对主机公钥指纹。遇到不匹配就停下。这里没有清空 `known_hosts`，也没有关闭主机验证。

09:50 左右，两条 SSH 路径都成功了。要是到这里就收工，我一带着手机走，服务器的出口也跟着走了。下一次验收必须让小新用回校园网。

## 把已有的香港服务器用作跳板

我手上还有一台香港云服务器。先做了两个彼此独立的检查。Mac 用原来的 SSH 配置能登录香港机，小新切回校园网后也能连到香港机已有的 SSH 端口。后一个测试只完成了 TCP 连接，还没有验证公钥或转发权限。

小新能够主动连出去，所以我在它上面维持一条 [OpenSSH 远程转发](https://man.openbsd.org/ssh.1#R)。Mac 想登录时，通过香港机去连这条转发在香港机本地留下的入口。

```mermaid
flowchart LR
  M["Mac · 任意可达网络"]
  subgraph HK["香港跳板机"]
    J["已有 SSH 服务"]
    L["回环监听端口"]
    J -->|"只在本机连接"| L
  end
  subgraph Lab["实验室 Ubuntu"]
    C["systemd 用户服务里的 SSH 客户端"]
    S["OpenSSH 服务"]
  end
  C -->|"① 主动连接，申请远程转发"| J
  M -->|"② ProxyJump 登录"| J
  L -.->|"③ 数据沿已建隧道返回"| C
  C -->|"④ 连接本机 SSH 端口"| S
```

图里最重要的是两次使用 `127.0.0.1` 的位置。香港机上的回环端口是**入口**，实验室电脑上的回环地址是**终点**。Mac 的 `ProxyJump` 让香港机发起到入口的连接。把跳板参数删掉，Mac 就会去找自己机器上的端口。

### 只给反向隧道需要的权限

我把隧道身份和日常登录身份分开了。Ubuntu 本机生成一把专用密钥，私钥留在小新。香港机只登记对应公钥。小新还单独保存了已经在 Mac 上核验过的香港主机公钥。Mac 登录香港机和最终登录小新，各自仍使用原来的密钥。

下面是香港机的关键限制，账号和监听端口用占位符表示。只适用于专用账号，不能套在自己日常登录的账号上。

```text
Match User <TUNNEL_USER>
    AuthenticationMethods publickey
    PubkeyAuthentication yes
    PasswordAuthentication no
    KbdInteractiveAuthentication no
    AllowTcpForwarding remote
    PermitListen 127.0.0.1:<RELAY_PORT>
    PermitOpen none
    GatewayPorts no
    AllowStreamLocalForwarding no
    PermitTunnel no
    PermitTTY no
    MaxSessions 0
    AllowAgentForwarding no
    X11Forwarding no
    ClientAliveInterval 20
    ClientAliveCountMax 3
Match all
```

`MaxSessions 0` 阻止 shell 和子系统会话，仍允许上面指定的转发。`PermitListen` 限制申请监听的位置，`GatewayPorts no` 限制绑定范围。细节可查 [sshd_config](https://man.openbsd.org/sshd_config.5)。这台机器还给账号配了不可登录的 shell 和单独的公钥文件。

我检查了候选端口有没有被占用，分别核对普通账号和隧道账号的有效配置。`sshd -t` 通过后才重载服务，再从 Mac 新开连接验证原来的香港入口仍然能登录。

```bash
# 香港机。按实际环境补齐地址，检查 Match 最终对哪个账号生效。
sudo sshd -t
sudo sshd -T -C 'user=<TUNNEL_USER>,host=<CLIENT_HOST>,addr=<CLIENT_IP>' |
  grep -E '^(allowtcpforwarding|gatewayports|permitlisten|permitopen|maxsessions) '
# 隧道启动后再检查实际监听。看 Local Address 一列。
ss -ltn 'sport = :<RELAY_PORT>'
```

隧道上线后，实际监听的本地地址只有 `127.0.0.1`。没有在云安全组里开放这个转发端口。回环监听仍可被香港机上其他具备本地访问能力的进程连接，因此小新上的 SSH 身份验证依然重要。

### 让小新自己维护这条连接

Ubuntu 上的长期任务由 systemd 用户服务管理。下面把实际启动命令拆成多行，便于看清两端。首次验证时以前台方式运行，验证后退出，再交给服务管理。运行中的服务和手工命令不能抢同一个端口。

```bash
# 在实验室 Ubuntu 上运行。先核验香港机的主机公钥，准备专用 known_hosts。
ssh -NT -F /dev/null \
  -o BatchMode=yes -o IdentitiesOnly=yes -o IdentityAgent=none \
  -o StrictHostKeyChecking=yes -o UpdateHostKeys=no \
  -o 'UserKnownHostsFile=<RELAY_KNOWN_HOSTS>' \
  -o ExitOnForwardFailure=yes -o ConnectTimeout=10 \
  -o ServerAliveInterval=20 -o ServerAliveCountMax=3 \
  -i '<TUNNEL_PRIVATE_KEY_PATH>' \
  -R '127.0.0.1:<RELAY_PORT>:127.0.0.1:22' \
  '<TUNNEL_USER>@<RELAY_HOST>'
```

- `-N -T` 让这个客户端只负责转发。`ExitOnForwardFailure=yes` 使端口申请失败的进程退出，避免留下一个看起来还活着、实际没有入口的服务。
- SSH 两端都检查空闲连接，间隔 20 秒，连续 3 次无回应后清理。systemd 设置 `Restart=always`、`RestartSec=15s`。这些参数不能保证切网一定在某个固定秒数内完成。
- 在 Ubuntu 上为运行服务的用户启用了 [linger](https://www.freedesktop.org/software/systemd/man/latest/loginctl.html)，让用户服务可以在开机后启动、注销后继续运行。当天核对了 `enabled`、`active` 和 `Linger=yes`，没有为了验证而重启整台实验机。

这里保留用户服务的关键段落，省略实际的身份文件、主机地址和端口。`ExecStart` 需要一行完整的启动命令，路径用绝对路径或 systemd 的 `%h`，不要依赖交互式 shell 展开 `~`。

```ini
[Unit]
Description=Reverse SSH to a loopback listener
StartLimitIntervalSec=0

[Service]
Type=simple
ExecStart=/usr/bin/ssh -NT -F /dev/null -o BatchMode=yes -o IdentitiesOnly=yes -o IdentityAgent=none -o StrictHostKeyChecking=yes -o UserKnownHostsFile=%h/.ssh/<RELAY_HOST_KEYS> -o ExitOnForwardFailure=yes -o ConnectTimeout=10 -o ServerAliveInterval=20 -o ServerAliveCountMax=3 -i %h/.ssh/<TUNNEL_KEY> -R 127.0.0.1:<RELAY_PORT>:127.0.0.1:22 <TUNNEL_USER>@<RELAY_HOST>
Restart=always
RestartSec=15s
NoNewPrivileges=true
UMask=0077

[Install]
WantedBy=default.target
```

我把单元放在 `~/.config/systemd/user/` 下，先用 `systemd-analyze --user verify` 加文件路径检查，再执行 `systemctl --user daemon-reload` 和 `systemctl --user enable --now <TUNNEL_UNIT>`。这里的服务是以普通用户身份运行的。若将来要停用，先确认有另一个登录入口，再执行 `systemctl --user disable --now <TUNNEL_UNIT>`。会话经过这条隧道时，停用会立刻断开。

### Mac 只增加一个入口

保留原来指向 Tailscale 的 `xin-server`，新增 `xin-via-hk`。这里的 `<JUMP_ALIAS>` 指向 Mac 上一段已经可以单独登录香港机的 SSH 配置。`HostKeyAlias` 填原先存储主机密钥时使用的标识，我的旧记录按 Tailscale 地址保存。

```text
Host xin-via-hk
    HostName 127.0.0.1
    Port <RELAY_PORT>
    User dev
    ProxyJump <JUMP_ALIAS>
    HostKeyAlias <SERVER_TAILSCALE_IP>
    IdentityFile ~/.ssh/id_ed25519_xinserver
    IdentitiesOnly yes
    AddKeysToAgent yes
    IgnoreUnknown UseKeychain
    UseKeychain yes
    StrictHostKeyChecking yes
    UpdateHostKeys no
    ForwardAgent no
    ServerAliveInterval 30
    ServerAliveCountMax 3
    ConnectTimeout 10
```

这里虽然出现了 Tailscale 地址，它只作为查找已信任主机密钥的名字。实际连接走香港机。可对照 OpenSSH 的 [HostKeyAlias](https://man.openbsd.org/ssh_config.5#HostKeyAlias) 和 [ProxyJump](https://man.openbsd.org/ssh_config.5#ProxyJump)。

第一次在新别名上测试，我收到了 `Permission denied (publickey,password)`。同一把密钥，手动指定跳板却可以登录。对比两份配置后发现，我在 Mac 新别名里漏了旧配置的 `AddKeysToAgent yes` 和 `UseKeychain yes`。补齐后非交互登录也通过了。后者是这台 Mac 使用的钥匙串选项，示例加了 `IgnoreUnknown` 让不支持它的客户端跳过这一项。`IdentityFile` 要换成自己登录实验室电脑的密钥路径。

```bash
# 只在本机看解析结果，不把原始输出发到公开仓库。
ssh -G xin-via-hk | grep -E '^(hostname|port|user|proxyjump|hostkeyalias|identityfile) '
ssh -o BatchMode=yes -o ConnectTimeout=10 xin-via-hk 'hostname; id -un'
```

## 把两台电脑分开，才算测完

| 北京时间 | 我做了什么 | 看到的结果 |
| --- | --- | --- |
| 10:17 | 在 Ubuntu 启动隧道 | 香港机出现回环监听，原来的管理入口可用 |
| 10:19 | 两台电脑还在热点上，经跳板登录 | 返回 `xin-server` 和 `dev`。还缺一次跨网验证 |
| 10:20 左右 | 只把小新切回校园网，Mac 留在热点 | SSH 等待服务端标识时超时，旧会话未立即释放 |
| 10:21:09 | 查看用户服务日志 | 旧 SSH 连接因对端无响应而退出 |
| 10:21:25 | systemd 安排第 1 次重启 | 新连接建立，跨网络 SSH 登录成功 |
| 10:22 | 从同一台 Mac 分别测试两个入口 | Tailscale Ping 和旧 SSH 超时，香港跳板返回 `SSH_OK` |

日志里从旧进程退出到服务重新启动是 16 秒。我从切网到能重新登录等了约一分半钟，前面还有无线关联、获取地址和识别失效连接的时间。已经断开的终端也不会自动接回来。要让长任务在断线后继续，可以提前在 tmux 里启动，重新登录后再接回去。

## 终端已经能登录，Codex 为什么还在转圈？

我原先把 `xin-server` 写在两个地方。一个是桌面应用里的 SSH 主机，另一个是 Mac 上由 launchd 维护的 SSH 反向转发。新建 `xin-via-hk` 以后，两个旧入口都还指向 Tailscale。

这一次，Ubuntu 上 `ss` 明明能看到代理端口在监听，远端 curl 却一直等不到 HTTP 响应。检查结果如下。

| 检查 | 现场结果 | 接下来查什么 |
| --- | --- | --- |
| Mac 显式通过本地代理访问目标 | 收到 HTTP 200 | 继续检查远端转发 |
| Mac 使用新别名登录，在远端查找 `codex` | 找到 CLI，登录状态正常，项目目录在 | 远端执行入口存在 |
| Ubuntu 检查回环端口 | 仍在监听，但经它发出的请求超时 | 看旧连接归属，别急着再开一条同端口的转发 |
| 核对套接字与会话 | 监听属于旧的 Tailscale SSH 连接，积累了多条 `CLOSE-WAIT` | 确认旧会话是否还承载其他任务 |

我用 `ss -lnte` 查到监听套接字所属的会话，再对照 `loginctl` 和进程树。那条会话没有终端、项目进程或活跃的代理连接，只剩负责转发的 SSH 进程。重新核对身份后才单独结束旧转发。没有停止其他 SSH 会话，没有清理 Codex 的控制套接字，也没有重启服务器。

### 两条方向不同的反向转发

| 谁发起、谁维持 | 在哪里监听 | 流量最终送到哪里 | 什么情况下会受影响 |
| --- | --- | --- | --- |
| Ubuntu 的 systemd 用户服务 | 香港机回环端口 | Ubuntu 的 SSH 服务 | Ubuntu 断网、香港机不可达或隧道进程退出 |
| Mac 的 launchd 任务 | Ubuntu 的回环代理端口 | Mac 的本地 HTTP 代理 | Mac 休眠、代理退出、Mac 到服务器的 SSH 连接失效 |

我备份了原来的 LaunchAgent，只把 SSH 目标从 `dev@xin-server` 改为 `dev@xin-via-hk`，原来的两个端口和回环绑定都保留。重新加载这一项后，Ubuntu 端原有的代理配置无需修改。[第 21 篇](21-codex-ssh-remote-development.md)里那条反向转发现在仍然适用，只有最后的主机名变了。

```bash
# Mac 上验证远程执行入口
ssh -o BatchMode=yes xin-via-hk 'hostname; id -un; command -v codex; codex --version'
ssh xin-via-hk 'codex login status'
ssh xin-via-hk 'codex app-server daemon version'
ssh xin-via-hk 'codex sandbox -- /bin/pwd'
```

```bash
# Ubuntu 上测试真正使用的代理端口。自动隧道运行时，不再运行第二条 ssh -R。
curl -sS --noproxy '' --proxy 'http://127.0.0.1:<SERVER_PROXY_PORT>' \
  --connect-timeout 6 --max-time 16 -o /dev/null \
  -w 'CONNECT=%{http_connect} HTTP=%{http_code}\n' \
  https://chatgpt.com/robots.txt
```

第一次测整个首页，HTTP 状态已经是 200，curl 却在接收正文时超时。所以我换成小文件重测。这次 CONNECT 和 HTTP 都是 200，命令正常结束。对 API 发出的另一条无凭据请求返回 401，说明目标收到了请求并要求认证。两项都不能替代模型调用。

我还从 Mac 经新别名连接了远端正在运行的 Codex app-server。通过 `codex app-server proxy` 完成 WebSocket 握手后，[初始化、登录状态查询和模型列表请求](https://developers.openai.com/codex/app-server/)都有响应。默认沙箱在项目目录内执行 `pwd` 成功。这次没有新建模型对话，也没有把这些结果记成“桌面端已完成一轮远程任务”。

### 不开终端时，怎么回到远程项目

在桌面端进入 **设置 → 连接 → SSH**，选择或添加 `xin-via-hk`，启用连接后选中 Ubuntu 上原来的项目目录。主机名一栏只填别名。旧的 `xin-server` 仍保留给 Tailscale，不会随新别名一起切换。旧项目如果还指向它，就从新连接重新选择远程目录。

先让新对话只运行 `hostname`、`whoami` 和 `pwd`，核对机器、账号和工作目录，再打开原来的开发任务。桌面端会通过 SSH 管理远端 app-server，不必把它的控制端口开放到公网。具体入口见 [OpenAI 远程连接说明](https://learn.chatgpt.com/docs/remote-connections)。

## 下次断联，我先检查这三处

1. **Mac 能否登录香港机？** 原来的香港机别名也超时，就先查 Mac 到香港的路径。
2. **香港机上有没有回环监听？** 用 `ss -ltn` 看本地地址和端口。如果没有，回到 Ubuntu 检查外网、`systemctl --user status <TUNNEL_UNIT>` 和 `journalctl --user -u <TUNNEL_UNIT>`。刚切网时给旧连接一点退出时间。
3. **新别名能不能返回正确的主机名？** 如果 SSH 已通，只有 Codex 失败，再测 CLI、回环代理和 app-server。若主机指纹出错，先核验目标身份。

以后我关掉 Mac，实验室到香港的连接仍由小新自己维护。依赖 Mac 的那条 Codex 出网代理则会一起停下来。这是两条隧道最直观的区别。

这次验证了换网重连，没有做整机断电、重启和长期故障演练。校园网到 Tailscale 的问题仍待排查。后续如果开放给协作者，还要单独处理跳板和 Ubuntu 两边的账号、密钥、权限与撤销流程。当前验证范围仅限机主。
