---
title: EasyTier 组网系列（一）：与 Mihomo / Clash Verge 多端共存避坑指南
published: 2026-12-23
description: 详解 EasyTier 与 Mihomo / ClashX Meta / Clash Verge Rev 在 macOS、Windows、NAS Docker 与 Root Android 上的双 TUN 共存方案，涵盖 route-exclude-address、bind_device 差异、Android 独立路由表 200 以及 disable_kcp_input 修复串流断连与 KCP 入站死锁。
tags: [easytier, mihomo, clash, network, macos, windows, android, nas]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

> [!NOTE]
> **EasyTier 组网系列导航**
> - **第一篇（本文）**：EasyTier 组网系列（一）：与 Mihomo / Clash Verge 多端共存避坑指南
> - **第二篇**：[EasyTier 组网系列（二）：校园网直连与中转排查、ACL 防火墙隔离实测](/posts/easytier-nat-traversal-and-acl/)

最近用 EasyTier（`v2.6.4`）把家里的 Mac、实验室 Windows、校园网 NAS 和 Root 手机拉进同一个虚拟局域网（下文统一以 `10.126.126.0/24` 为例）。本以为最折腾的会是跨网打洞，结果还没走到打洞这一步就先栽了跟头——**手头每台机器上几乎都常驻着 Mihomo / Clash 的 TUN 代理**。

双 TUN 一碰头，翻车症状倒是很统一：

1. **握手超时或路由环路**：`easytier-cli peer` 里中继节点一直卡在 `Connecting`，日志里满屏 `connect timeout` 或 `No route to host`——八成是 Clash TUN 把 EasyTier 的外连握手包或虚拟网段流量吸进了代理隧道；
2. **DNS 互相抢地盘**：原本调好的 Mihomo Fake-IP 和局域网分流突然失效；
3. **KCP 入站死锁与串流秒断**：为了提速开了 `enable_kcp_proxy = true`，结果平板用 Moonlight 连 Mac 端 Sunshine 刚摸到门就断，NAS 主动 SSH 连 Windows 更是直接卡死在 `SynReceived | Kcp`。

如果你之前也看过我写的 [Mihomo 设置指南](/posts/mihomo-config/) 或折腾过 [Mihomo 与 EasyConnect 冲突](/posts/mihomo-easyconnect-conflict/)，对虚拟网卡抢路由这套戏码应该不陌生。这篇就把 Mac、Windows、NAS 和 Root 安卓四端的共存配置、最隐蔽的 KCP 入站坑，以及每次改配置后的验收命令完整摊开聊一遍。

---

## 双 TUN 共存，先立两条规矩

不管落到哪个平台，EasyTier 和 Mihomo / Clash 能不能和平共处，说穿了就看两件事：**路由表谁管哪一段**、**DNS 到底归谁管**。

1. **DNS 全交给 Mihomo**：EasyTier 侧一律把 `accept_dns = false` 写死，别让它去抢系统 DNS，把代理客户端原本的 Fake-IP 和分流解析原样留着。
2. **代理侧显式放行组网网段和进程**：在 Mihomo 的 `tun.route-exclude-address` 里排除 `10.126.126.0/24`，别让 TUN 接管虚拟局域网流量；同时在 `rules` 最顶部塞上 `IP-CIDR,10.126.126.0/24,DIRECT,no-resolve` 和进程直连规则，免得应用走系统 HTTP/SOCKS 代理，或者 EasyTier 自己的外连流量被套娃二次代理。

至于 EasyTier 里的 `bind_device`（要不要把外连 socket 死绑到物理网卡），**各系统的脾气完全不一样，千万别一套配置抄到底**，下面按设备一个个拆。

---

## 1. macOS：EasyTier GUI + ClashX Meta

macOS 原生就能挂多个 `utun` 网卡，内核路由按**最长前缀匹配**挑出口。只要把 `bind_device` 和 ClashX Meta 的排除网段理顺，EasyTier GUI 和 ClashX Meta 的 TUN 模式可以相安无事。

### EasyTier 侧（`mac-gui.toml`）

```toml
hostname = "mac-local"
instance_name = "<your-network-name>"
dhcp = false
ipv4 = "10.126.126.11/24"
listeners = ["tcp://0.0.0.0:11010", "udp://0.0.0.0:11010"]

[network_identity]
network_name = "<your-network-name>"
network_secret = "<your-network-secret>"

[[peer]]
uri = "tcp://203.0.113.10:11010"

[[peer]]
uri = "wss://et-relay.example.com:443"

[flags]
no_tun = false
accept_dns = false
bind_device = false
enable_ipv6 = true
latency_first = true
enable_kcp_proxy = true
disable_kcp_input = true
```

> [!WARNING]
> **macOS 上一定把 `bind_device` 设为 `false`**。EasyTier 默认的 `bind_device = true` 会试图把外连 socket 死绑到物理网卡，可一旦 Mac 开着 ClashX Meta 的 `utun`，这招极易撞出路由冲突，直接给你吐 `No route to host` 或者长达 20 秒的 `connect timeout`。关掉之后交给系统路由表自己选路就行，配合下面 Clash 里的排除规则并不会绕成环。

### ClashX Meta 侧（`~/.config/clash.meta/config.yaml`）

在本地源配置文件里补两处（哪怕你原本已经排除了 `10.0.0.0/8`，也建议把 `/24` 单独拎出来写，后面排查一目了然）：

```yaml
tun:
  enable: true
  stack: system
  auto-route: true
  route-exclude-address:
    - 10.126.126.0/24

rules:
  - IP-CIDR,10.126.126.0/24,DIRECT,no-resolve
  # ... 原有规则保持在下方
```

改完先让内核过一遍语法检查，再去 ClashX Meta 菜单重载配置或直接重启客户端——ClashX Meta 的覆写机制只在重载时把 `route-exclude-address` 刷进缓存 YAML：

```sh
mihomo -t -f ~/.config/clash.meta/config.yaml
```

---

## 2. Windows：EasyTier-Core + Clash Verge Rev

Windows 上不少人图省事，直接给 EasyTier 开了 `no_tun = true`。我实测下来这其实埋了个大雷：**`no_tun = true` 会把本机 `127.0.0.1` 的回环监听端口（比如 `adb` 的 `5037`）直接映射暴露给整个 EasyTier 虚拟网，还顺带绕过了 Windows 防火墙**。

稳妥的做法还是老老实实用真实 Wintun 虚拟网卡（`no_tun = false`），顺手把 RPC 端口锁在回环地址上，再配合 Clash Verge 的全局合并模板。

### EasyTier 侧（`windows.toml` 与计划任务）

```toml
hostname = "windows"
instance_name = "<your-network-name>"
dhcp = false
ipv4 = "10.126.126.55/24"
listeners = ["tcp://0.0.0.0:11010", "udp://0.0.0.0:11010"]

[network_identity]
network_name = "<your-network-name>"
network_secret = "<your-network-secret>"

[[peer]]
uri = "tcp://203.0.113.10:11010"

[flags]
dev_name = "et0"
no_tun = false
accept_dns = false
bind_device = true
multi_thread = true
mtu = 1380
enable_ipv6 = true
latency_first = true
enable_kcp_proxy = true
disable_kcp_input = true
```

Windows 上顺手注意两处：
- **`bind_device = true`**：Windows 下物理网卡和各种虚拟网卡扎堆，打开 `bind_device = true` 能把外连 socket 牢牢绑在物理出口网卡上，省得绕进别的虚拟网卡打转；
- **把 `--rpc-portal` 锁在本地**：用 `SYSTEM` 权限计划任务配开机自启时，一定显式指定只监听本机回环，别放任它听在 `0.0.0.0:15888`：

```powershell
D:\Service\easytier\easytier-windows-x86_64\easytier-core.exe -c "D:\Service\easytier\windows.toml" --rpc-portal 127.0.0.1:15888
```

### Clash Verge Rev 侧（`profiles\Merge.yaml`）

别去动订阅生成的临时文件，直接在 Clash Verge 配置目录的全局合并模板 `profiles\Merge.yaml` 里加前置规则和 TUN 排除：

```yaml
prepend-rules:
  - IP-CIDR,10.126.126.0/24,DIRECT,no-resolve
  - PROCESS-NAME,easytier-core.exe,DIRECT

tun:
  route-exclude-address:
    - 10.126.126.0/24
```

> [!TIP]
> 改完 `Merge.yaml`，如果 Clash Verge GUI 正开着，记得在界面上**手动重载一次当前 Profile**（或者切一下配置再切回来），不然改动不会刷进后台服务目录的 `runtime\config.yaml`。

---

## 3. NAS：Docker `host` 模式 + 宿主机透明代理 Mihomo

我这台 NAS（Debian / 绿联这类 Linux 宿主机都差不多）本来就在宿主机用 `systemd` 跑着 `mihomo.service` 做全局透明代理，建了张 `gvisor` TUN 网卡并接管了独立路由表。既想让 NAS 进组网提供 SMB / SSH / WebDAV，又不想它跟宿主机透明代理掐架，最省心的办法就是用 Docker `host` 模式单跑一个 `easytier-nas` 容器。

### Docker Compose 与 `nas.toml`

给 `NET_ADMIN` 权限再挂上 `/dev/net/tun` 就够了，没必要开 `privileged: true`：

```yaml
name: nas-easytier
services:
  easytier-nas:
    image: easytier/easytier:latest
    container_name: easytier-nas
    restart: unless-stopped
    network_mode: host
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./nas.toml:/etc/easytier/nas.toml:ro
    entrypoint:
      - /sbin/tini
      - -g
      - --
      - easytier-core
    command:
      - -c
      - /etc/easytier/nas.toml
      - --rpc-portal
      - 127.0.0.1:15889
    security_opt:
      - no-new-privileges:true
```

`nas.toml` 里把 `bind_device = true` 打开，让它绑在宿主机物理口（比如 `bond0` / `eth0`）上，彻底绕开宿主机透明代理的 `gvisor` TUN 网卡：

```toml
hostname = "nas"
instance_name = "<your-network-name>"
dhcp = false
ipv4 = "10.126.126.77/24"
listeners = ["tcp://0.0.0.0:11010", "udp://0.0.0.0:11010", "tcp://0.0.0.0:11020", "udp://0.0.0.0:11020", "ws://0.0.0.0:11011"]

[network_identity]
network_name = "<your-network-name>"
network_secret = "<your-network-secret>"

[[peer]]
uri = "tcp://203.0.113.10:11010"

[flags]
dev_name = "et0"
no_tun = false
accept_dns = false
bind_device = true
enable_ipv6 = true
latency_first = true
enable_kcp_proxy = true
disable_kcp_input = true
```

### 宿主机 Mihomo 侧（`/home/<your-user>/Service/mihomo/config.yaml`）

宿主机这边的 Mihomo 同样把网段和进程排掉：

```yaml
tun:
  route-exclude-address:
    - 10.126.126.0/24

rules:
  - IP-CIDR,10.126.126.0/24,DIRECT,no-resolve
  - PROCESS-NAME,easytier-core,DIRECT
```

用 `mihomo -t` 过一遍没报错，`sudo systemctl restart mihomo` 重启就完事。

---

## 4. Android（Root）：Magisk 原生守护 + 独立路由表 `200`

非 Root 安卓最让人头疼的就是系统同一时间只放一个 `VpnService` 坑位，EasyTier App 和 Clash App 只能二选一。如果手头手机已经 Root（Magisk），最干脆的解法就是**卸载或停用 EasyTier GUI，直接通过 `/data/adb/service.d/10-easytier.sh` 拉起原生 `easytier-core` 二进制**，彻底绕开 `VpnService` 的限制。

### 关键：`et0` + 独立路由表 `200`

原生 `easytier-core` 拉起 `et0` 网卡之后，还得用 `ip route` 配合高优先级 `ip rule` 把 `10.126.126.0/24` 锁进独立的路由表 `200`。这样不管 Clash 怎么折腾主路由表和策略路由，组网流量都稳稳走自己的通道：

```sh
# 1. 将组网 CIDR 写入独立路由表 200
ip -4 route replace 10.126.126.0/24 dev et0 src 10.126.126.44 table 200

# 2. 添加高优先级策略路由规则（9000 / 9001）
ip -4 rule add to 10.126.126.0/24 lookup 200 pref 9000
ip -4 rule add from 10.126.126.44/32 lookup 200 pref 9001
```

开机守护脚本 `/data/adb/service.d/10-easytier.sh` 很简单，等系统启动完拉起常驻脚本就行：

```sh
#!/system/bin/sh

until [ "$(getprop sys.boot_completed)" = 1 ]; do
    sleep 2
done

nohup /data/adb/easytier/run.sh </dev/null >/dev/null 2>&1 &
```

对应的 `config.toml` 一样保持 `dev_name = "et0"`、`mtu = 1380`、`accept_dns = false`、`bind_device = true` 和 `disable_kcp_input = true`。

---

## 全网必踩大坑：`disable_kcp_input = true`

四端都通了之后，我为了把跨网大流传输速度再拉高一点，顺手在各端 `[flags]` 里都开了 `enable_kcp_proxy = true`——结果立马撞上两个特别隐蔽的怪现象：

1. **Sunshine / Moonlight 串流秒断**：平板上的 Moonlight 去连 Mac 端 Sunshine（`:47989/serverinfo`）直接报错，扒状态一看，连接在 EasyTier KCP 代理表里刚建起来就瞬间关掉；临时绕开 KCP 走普通 TCP 请求同一个接口，秒回 `HTTP 200`。
2. **`SynReceived | Kcp` 入站死锁**：开了 `enable_kcp_proxy = true` 的 NAS 主动连 Windows 的 `10.126.126.55:22`（SSH）或 `6789` 端口，连接永久卡死在 `SynReceived | Kcp`，一个字节都吐不出来；可反过来 Windows 主动从 NAS 拉大文件却能跑 7–12 MB/s。

**根因和解法都很干脆**：EasyTier 的入站 KCP 代理在处理部分长连接、串流握手或跨系统虚拟网卡入站时，很容易把状态机卡死或直接断流。解决办法就一行——在 Mac、Windows、NAS、Android 这些**所有个人终端和内网受管节点的 `[flags]` 里统一加上**：

```toml
enable_kcp_proxy = true
disable_kcp_input = true
```

`disable_kcp_input = true` 的意思很纯粹：**只关掉入站方向的 KCP 代理**，让发往本机的入站连接老老实实走原始 TCP；本机**主动出站**去连别的节点（比如开了入站 KCP 的跨境中转 VPS）时，依然能正常吃上 KCP 加速，两头都不耽误。

---

## 改完先校验，再做连通性验收

每次动 `.toml` 之前，最好养成先静态检查再重启的习惯，免得远端节点手滑写错一行直接失联：

```sh
# 1. 静态校验配置文件语法（静默退出码为 0 即表示通过）
easytier-core --check-config -c /path/to/config.toml

# 2. 查看当前节点连接状态、延迟与打洞类型（若指定了非默认 RPC 端口需加上 -p）
easytier-cli -p 127.0.0.1:15888 peer
```

一切顺畅的话，`tunnel` / `cost` 列会显示 `p2p` 或 `relay(2)`，而且 `loss` 稳在 `0.0%`。如果你只是临时想打通单点 SSH、不想折腾整套 Mesh，也可以顺手看看之前写过的 [用 Tailcat 搭建免账号的 SSH 穿透通道](/posts/tailcat-ssh-tunnel/)，拿来当应急通道挺顺手。

四端和 Clash 和平共处之后，下一篇我们接着聊组网真正用起来后的另外两道坎：同在校园网里为什么一台能 P2P 直连、一台死活走中转，怎么靠多级中继把延迟兜住，以及怎么用 `[acl.acl_v1]` 配合宿主机防火墙把公网 VPS 彻底关在门外。

> [!NOTE]
> **EasyTier 组网系列导航**
> - **第一篇（本文）**：EasyTier 组网系列（一）：与 Mihomo / Clash Verge 多端共存避坑指南
> - **第二篇**：[EasyTier 组网系列（二）：校园网直连与中转排查、ACL 防火墙隔离实测](/posts/easytier-nat-traversal-and-acl/)
