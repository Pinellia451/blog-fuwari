---
title: EasyTier 组网系列（二）：校园网直连与中转排查、ACL 防火墙隔离实测
published: 2026-12-23
description: 深入排查校园网内两台设备在 EasyTier 组网中“一台 P2P 直连、一台走中转”的底层原因（ULA IPv6、NAT66 汇聚与端口映射），分享自建与公益中继兜底策略，并基于 EasyTier 原生 ACL（含 v2.6.4 踩坑实录）与宿主机防火墙实现 T0–T3 分层零信任隔离。
tags: [easytier, nat, ipv6, acl, firewall, network, windows, linux]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

> [!NOTE]
> **EasyTier 组网系列导航**
> - **第一篇**：[EasyTier 组网系列（一）：与 Mihomo / Clash Verge 多端共存避坑指南](/posts/easytier-mihomo-clash-coexistence/)
> - **第二篇（本文）**：EasyTier 组网系列（二）：校园网直连与中转排查、ACL 防火墙隔离实测

上一篇把家里的 Mac、实验室 Windows、校园网 NAS 和随身手机在 Mihomo / Clash 下全都稳稳拉进 EasyTier Mesh 之后，本以为组网这事就算收工了——结果真用起来，很快又撞上两个更挠头的问题：

1. **同样都在校园网里，为什么一台机器能和家里直接 P2P 打洞，另一台却死活走中转？** 甚至有时候明明打通了直连，路由表却偏偏绕道另一台机器；
2. **公网 VPS 中继节点拉进内网后，怎么防止它们反向扫到家里的 NAS 和 Windows？** 如果只是临时点对点 SSH 穿透，[Tailcat](/posts/tailcat-ssh-tunnel/) 这种无控制平面的工具天然隔离；可既然上了全互联的 EasyTier Mesh，访问控制就必须自己把牢。

这篇把我在校园网多设备拓扑排查、多级中继兜底，以及用 EasyTier 原生 `[acl.acl_v1]` 配合宿主机防火墙做分层隔离的实测和踩坑记录一次整理出来。

---

## 一、同在校园网，为什么一台直连、一台走中转？

### 1.1 现象：直连与中转的拓扑差异

先看我在家里 Mac（`10.126.126.11`，家庭宽带，公网 IPv4 是 `PortRestricted` NAT，带运营商公网 IPv6）同时连校园网两台主机——实验室 Windows（`10.126.126.55`）和 NAS（`10.126.126.77`）时敲出的排查结果：

```bash
easytier-cli peer
easytier-cli route
easytier-cli node
```

看到输出的时候挺反直觉的：
- **情况 A**：Windows 和手机跟家里 Mac 走的是 **`udp6`（IPv6 UDP）P2P 直连**（延迟 76–100 ms），可同在校园网的 NAS 却只能走 `relay(2)` 两跳中转，延迟直接破百。
- **情况 B**：后来我给 NAS 打通了校园网端口映射，NAS 跟家里 Mac 变成了 **IPv4 UDP 1 跳直连**（16–22 ms）；结果开了 `latency_first = true` 之后，EasyTier 反手把 Windows 的下一跳切成了 **经 NAS 中转（2 跳，~22–27 ms）**。

### 1.2 根因一：ULA IPv6（`fd00::/8`）与 NAT66 公网汇聚

都在校园网里，凭什么实验室 Windows 和连着 Wi-Fi 的手机能走 `udp6` 直连，NAS 却不行？

分别扒了一遍 Windows 和手机的网卡地址与路由，再对照 `easytier-cli node` 里的 STUN 探测结果，真相一下子就清楚了：

| 对比维度 | 实验室 Windows / 手机 | 校园网 NAS |
|---|---|---|
| **内网位置** | 自建二级路由器下（`192.168.1.0/24`） | 另一台上级路由器下（`192.168.2.0/24`） |
| **内网 IPv6** | 各自独立的 ULA 私网地址（`fd00:...::/64`） | 仅链路本地地址（`fe80::/64`），无全局地址 |
| **公网 IPv6（STUN）** | **完全相同**的教育网公网 IPv6（如 `2001:db8:ae06::1`） | **无**（上级路由未下发 RA / 无前缀分配） |
| **IPv4 NAT 类型** | 双层 NAT（`Symmetric`） | 校园网 CGNAT + 路由 NAT（`Symmetric`） |
| **与家里 Mac 直连方式** | `udp6`（IPv6 NAT 打洞） | 仅能尝试 IPv4，跨运营商则落入中转 |

背后的关键其实是**公网 IPv6 汇聚（NAT66）**：

1. **内网各自独立**：`fd00::/8` 是 IPv6 的本地唯一地址（ULA），可以理解成 IPv6 版的 `192.168.x.x`，只在局域网里互通，公网压根路由不到。
2. **出口汇聚成同一个 IPv6**：校园网有线口通常只给路由器 WAN 口分**单个**公网 IPv6，不下发能二次分配的 Prefix Delegation 网段。于是自建路由器开了 **NAT66**——把底下 Windows 和手机出去的 IPv6 流量统统做源地址转换，**对外共用同一个公网 IPv6，靠不同源端口区分设备**。
3. **本质上还是打洞**：因为中间隔了一层 NAT66，这里的 `udp6` 并不是“两端都有公网 IPv6 直接硬连”，而是 EasyTier 完成了 **IPv6 NAT 打洞**。

> [!WARNING]
> **别把二级路由的 `udp6` 误判成校园网公共 Wi-Fi 支持打洞**：手机能走 `udp6` 直连，是因为它连在了插着有线网口的自建路由器 Wi-Fi 上；真切回需要网页认证的校园网公共 Wi-Fi，多半有客户端隔离或入向 UDP 阻断，表现完全不是一回事。

至于 NAS 那边，我用 `tcpdump` 抓了一把包，主动发出去的 ICMPv6 RS（Router Solicitation）根本收不到任何 RA（`nd-router-advert` 计数直接是 `0`）——上级路由器压根没下发公网 IPv6，NAS 自然也就丢掉了 `udp6` 打洞这条路。

### 1.3 根因二：上级路由端口映射 + `latency_first` 的最优路径选择

既然 NAS 没 IPv6，那就换条路走。我在 NAS 所在的上级路由器上配了一条固定端口转发（特意避开中继容器常用的 `11010`/`11011`）：

```text
校园网固定入口 10.10.20.45:11020 (TCP/UDP)  --->  NAS 宿主机 192.168.2.99:11020
```

然后在同在校园网的 Windows 配置里把这条显式节点加上，再打开延迟优先：

```toml
[[peer]]
uri = "udp://nas-campus.example.edu.cn:11020"

[[peer]]
uri = "tcp://nas-campus.example.edu.cn:11020"

[flags]
latency_first = true
```

这么一配，刚才看着反直觉的选路就全说得通了：

- **Windows ↔ NAS 1 跳直连（~4 ms）**：Windows 直接敲校园网内的固定映射端口 `11020`，全程不碰公网中继。
- **跨网访问自动选路**：
  - 当家里 Mac 和 NAS 碰巧分到**同运营商**出口时，IPv4 UDP 直连延迟只有 **16–22 ms**；而 Mac（家用宽带 IPv6）直连 Windows（教育网 IPv6）因为跨网绕路，哪怕是 `udp6` 1 跳直连，延迟也要 **76–90 ms**。开了 `latency_first = true` 后，EasyTier 会果断把 `Mac ↔ Windows` 切到 **`Mac ↔ NAS ↔ Windows`（~22–27 ms）**，绕一跳反而快了三倍。
  - 反过来，如果 NAS 那边的校园网 CGNAT 没分到同运营商出口、连不上家里，路由就会自动走 **`Mac —(udp6)—> Windows —(tcp)—> NAS`**，把原本 ~450 ms 的跨国/公网绕行生生压到 **~70 ms**。

---

## 二、多级中继节点兜底策略

两端都是严格的 `Symmetric` NAT 又没公网 IPv6 时，直连打洞注定失败，这时候中继怎么搭就决定了整张网稳不稳。

### 2.1 自建节点 + 公益中继的组合

我自己的做法是至少备**三层中继**，按延迟和可用性自动降级：

1. **国内自建 VPS（低延迟主力）**：延迟基本在 20–50 ms，跑 `tcp://203.0.113.10:11010` 和 `udp://203.0.113.10:11010`。
2. **海外自建 VPS + WSS（抗封锁/特殊网络兜底）**：在套了 Caddy/Nginx 反代的 `443` 端口上挂 `wss://et-overseas.example.com:443`，专治校园网、公司内网只放行 `80`/`443` 导致 `11010` 不通的场景。
3. **国内公益中继（纯兜底）**：自建节点临时维护或线路抽风时，靠社区公益节点顶上去（挑延迟稳、丢包 `0%` 的）。

### 2.2 纯中继隔离 vs 并入内网的取舍

自建 VPS 接 EasyTier 有两种跑法，后面隔离省不省心全看选了哪一种：

- **形态 A：纯中继节点（不进内网）**
  用 `--no-tun` 加上 `--relay-network-whitelist <your-mesh-name>` 启动。它**不需要**你的 `network_secret`，也不会拿 `10.126.126.x` 虚拟 IP，只在隧道层老老实实转发加密包，安全性最高。
- **形态 B：并入 Mesh 的边缘节点（提供内网反代/出口）**
  如果这台 VPS 上还挂着要走内网 IP 访问的私人服务（比如 `10.126.126.201:443`），那就得用同一个 `network_secret` 把它拉进内网。既然进来了，它就和家里的 NAS、Windows 躺在同一个三层虚拟局域网里，**必须靠下一节的 ACL 和防火墙把门锁死**。

> [!TIP]
> **顺手再提一嘴 KCP 代理的坑（`disable_kcp_input = true`）**：如果在部分节点开了 `enable_kcp_proxy = true` 给弱网 TCP 提速，而对端（Windows / Mac）没对齐，或者服务端（像游戏串流 Sunshine、Web 服务）对 KCP 代理敏感，入站连接很容易永久卡死在 `SynReceived | Kcp`。实测在 Mac 和 Windows 端加上 `disable_kcp_input = true`（只关入站 KCP，出站继续用 KCP）就能根治，大流传输照样跑满 50–100 Mbps。

---

## 三、网内服务的安全隔离：分层信任 + ACL + 宿主机防火墙

### 3.1 为什么 `no_tun = true` 和单纯按 IP 过滤靠不住？

排查 Windows 节点安全性时，我自己就踩过两个很典型的误区：

1. **`no_tun = true` 会绕过宿主机防火墙**：无 TUN 模式下，EasyTier 会在用户态接管发往 `10.126.126.55:<port>` 的流量，直接转给本机 `127.0.0.1:<port>`。也就是说，**哪怕你的数据库、本地 Web 面板只监听了 `127.0.0.1`，也会毫无遮拦地暴露给全网所有节点（包括公网 VPS）**，Windows 防火墙压根拦不住。切回真实虚拟网卡（`no_tun = false`，如 `et0`）后，流量才会老老实实走系统协议栈和防火墙。
2. **只按源 IP 过滤防不住内网 IP 冒充**：EasyTier 是去中心化 Mesh，真要哪天公网 VPS 失守，对方把 VPS 配置里的 `ipv4` 强行改成你主力设备的 IP，纯靠 `src_ips` 的规则当场就失效了。

### 3.2 T0–T3 分层信任模型与最小密钥分发

更靠谱的做法是直接上 EasyTier `v2.4.3+` 原生支持的 **`[acl.acl_v1]` 分组密钥体系**。节点之间靠密码学证明（`group_proof`）互相验明正身——手里没有对应组的 `group_secret`，就算把虚拟 IP 改成 `.11` 也冒充不了。

结合我的网段规划（`10.126.126.0/24`），把全网拆成 4 个信任层级，**全网其实只需要维护两把分组密钥（`t0-admin` 和 `t1-host`）**：

| 层级 | 分组名 (`members`) | 包含设备与 IP 段 | 入站策略与密钥持有原则 |
|---|---|---|---|
| **T0 核心控制层** | `t0-admin` | 随身终端：Mac (`.11`)、手机 (`.33`/`.44`)、平板 (`.66`) | 仅持有 `t0-admin` 密钥；Mac 可按需启用 `Inbound Drop` 放行 `t0-admin` 与 `t1-host` |
| **T1 私有主机层** | `t1-host` | 高价值宿主机：Windows (`.55`)、NAS (`.77`) | 持有 `t0-admin` + `t1-host` 声明；**强制开启 `Inbound Drop`（`stateful = true`）**，仅放行 `t0-admin` 与 `t1-host` |
| **T2 公网边缘层** | *(无分组)* | 公网云服务器：国内 VPS (`.101`)、海外 VPS (`.201`) | **不分发任何高权限密钥**；T0/T1 可主动访问其服务（`stateful` 自动放行回包），T2 **绝对无法**反向连入 T0/T1 |
| **T3 临时访客层** | *(无分组)* | 临时测速/排错探针 (`.250–.254`) | 无分组密钥，无法触达任何受保护主机 |

> [!NOTE]
> 公网中继转发走的是 EasyTier 底层隧道，不经过宿主机 TUN 网卡的入站 ACL。因此 T2 公网 VPS 虽然被拦在 T0/T1 门外，**中继转发能力完全不受影响**。

### 3.3 `[acl.acl_v1]` 配置与 `v2.6.4` 两个致命踩坑

在 NAS 和 Windows 上落地 `[acl.acl_v1]` 时，我一连踩中了 EasyTier `v2.6.4` 的两个硬坑，直接把自己锁在 SSH 门外——下面把原理和正确写法标出来，省得大家重演一遍。

#### 踩坑 1：`protocol = 0` 不是“全部协议”，`protocol = 5` 才是！

写 TOML 规则时，千万别顺手把 `protocol` 填成 `0`。翻一下 EasyTier 官方的 `acl.proto` 定义，枚举编号其实是这么排的：

| 数值 | 枚举名 | 实际行为 |
|---|---|---|
| `0` | `Unspecified` | **未指定——匹配逻辑里什么协议都不匹配！** |
| `1` | `TCP` | 仅匹配 TCP |
| `2` | `UDP` | 仅匹配 UDP |
| `3` | `ICMP` | 仅匹配 IPv4 `ping` |
| `4` | `ICMPv6` | 仅匹配 IPv6 `ping` |
| **`5`** | **`Any`** | **匹配任意协议（TCP + UDP + ICMP 全放行）** |

你要是写了 `protocol = 0` 再配上 `default_action = 2`（Drop），所有放行规则都会匹配落空，流量全掉进默认丢弃，连你自己的 T0 设备都进不去。

顺手把另外两个枚举也贴在这里方便查：
- **`chain_type`**：`1` = `Inbound`（入站）、`2` = `Outbound`（出站）、`3` = `Forward`（转发）
- **`action` / `default_action`**：`0` = `Noop`（跳过）、`1` = `Allow`（放行）、`2` = `Drop`（静默丢弃）

#### 踩坑 2：`enabled = false` + `default_action = 2` 依然会拦截全部流量

为了防止一把锁死自己，通常都会分两步上线：**阶段 1 先给所有 T0/T1 设备分发密钥并确认在线（只发卡、不装锁）**，**阶段 2 再开入站拦截**。

可我在 `v2.6.4` 上实测发现：如果阶段 1 就把 `[[acl.acl_v1.chains]]` 写进配置，哪怕把 `enabled = false` 而保留着 `default_action = 2`，EasyTier 也会跳过规则匹配，直接按 `default_action = 2` 把入站包全丢了！

所以**阶段 1 干脆不要写 `[[acl.acl_v1.chains]]` 块**，只留 `[acl.acl_v1.group]` 就好。确认所有控制端都拿着密钥上线了，再往 T1 主机（NAS / Windows）里补上完整的 `chains`：

```toml
# T1 受管主机（NAS / Windows）完整 ACL 示例
[acl.acl_v1.group]
members = ["t1-host"]

[[acl.acl_v1.group.declares]]
group_name = "t0-admin"
group_secret = "<your-t0-group-secret>"

[[acl.acl_v1.group.declares]]
group_name = "t1-host"
group_secret = "<your-t1-group-secret>"

[[acl.acl_v1.chains]]
name = "inbound_policy"
chain_type = 1        # 1 = Inbound（入站）
enabled = true
default_action = 2    # 2 = Drop（默认静默丢弃）

[[acl.acl_v1.chains.rules]]
name = "allow_t0_admin"
priority = 100
action = 1            # 1 = Allow
protocol = 5          # 5 = Any（务必写 5，不能写 0！）
stateful = true       # 有状态跟踪，自动放行出站回包
enabled = true
source_groups = ["t0-admin"]

[[acl.acl_v1.chains.rules]]
name = "allow_t1_host"
priority = 110
action = 1
protocol = 5
stateful = true
enabled = true
source_groups = ["t1-host"]
```

T0 个人终端（手机、平板这类）就简单多了，只要写 `[acl.acl_v1.group]` 表明自己是 `t0-admin`：

```toml
# T0 个人终端配置示例
[acl.acl_v1.group]
members = ["t0-admin"]

[[acl.acl_v1.group.declares]]
group_name = "t0-admin"
group_secret = "<your-t0-group-secret>"
```

### 3.4 宿主机防火墙纵深防御（UFW 与 Windows 防火墙）

EasyTier ACL 把 Mesh 内部不可信节点（T2/T3）挡在了外面，但**物理局域网（比如实验室多人共用的路由器、校园网内网）**的横向流量压根不走 EasyTier，这块还得靠宿主机防火墙兜底。

#### Linux / NAS（UFW + Docker 的关键注意点）

在我这台跑了一堆 Docker 容器的 NAS 上，`ufw` 默认开着 `active`（`deny incoming`），但有两件事容易疏忽：

1. **Docker 端口映射会绕过 UFW 的 `INPUT` 链**：Docker bridge 模式发布的端口走的是 `PREROUTING DNAT → FORWARD` 链，就算你在 UFW 里写了 `deny in on et0`，外部流量照样能穿透进容器（除非去改 `DOCKER-USER` 链）。好在 **EasyTier 原生 ACL 是在数据包灌进 `et0` 之前就先拦了一道**，等于一次性把宿主机服务和所有 Docker 容器都护住了。
2. **用 UFW 收紧物理网卡暴露面**：至于宿主机直接听在 `0.0.0.0` 上的管理端口（比如 Web 管理后台 `9443` 或文件服务端口），如果之前随手开了 `ALLOW IN Anywhere`，校园网物理局域网一样能扫到。把它收紧成只认 `et0` 进来的流量，物理网口上就直接隐身了：

```bash
# 仅允许通过 EasyTier 虚拟网卡 et0 访问宿主机 9443 端口
sudo ufw allow in on et0 to any port 9443 proto tcp comment "nas-https-et-only"
```

#### Windows 防火墙（兼顾开机启动竞态）

Windows 切回 Wintun（`no_tun = false`）后，常碰到的需求是“某个本地 Web 服务（比如 `6789` 端口）只想让 EasyTier 访问，别往实验室局域网暴露”。

**千万别图省事让应用硬绑 `10.126.126.55`**——开机时只要业务进程比 EasyTier 早起一步，或者 EasyTier 重启重建了 `et0` 网卡，硬绑虚拟 IP 就会直接报 `EADDRNOTAVAIL` 挂掉。更稳的做法是让应用继续听在 `0.0.0.0:6789`（或 `127.0.0.1` + `0.0.0.0`），再用一条精确的 Windows 防火墙入站规则锁死来源和目标网卡 IP：

```powershell
New-NetFirewallRule `
  -DisplayName "Private-Service-EasyTier-6789" `
  -Direction Inbound `
  -Action Allow `
  -Protocol TCP `
  -LocalPort 6789 `
  -LocalAddress 10.126.126.55 `
  -RemoteAddress 10.126.126.0/24 `
  -Profile Any
```

顺手把之前作用域是 `Profile = Any` 且 `RemoteAddress = Any` 的宽泛规则（SSH `22`、RDP `3389`、SMB `445`）都过一遍，把 `RemoteAddress` 收窄到 `10.126.126.0/24`，配合 EasyTier ACL 的二次鉴权，物理局域网上就彻底扫不到这些端口了。

---

## 四、隔离效果实测验证

全部改完重启后，用 `easytier-cli acl stats` 配合跨层级探测实测一轮：

```bash
# 在 T1 主机（NAS / Windows）上查看 ACL 命中统计
easytier-cli acl stats
```

实测结果如下：

| 测试路径 | 角色关系 | 实测结果 | ACL 统计观测 |
|---|---|---|---|
| **MacBook (`.11`) → NAS (`.77:22`)** | T0 (`t0-admin`) → T1 | ✅ 正常连通（返回 SSH Banner） | `allow_t0_admin` 规则命中递增 |
| **MacBook (`.11`) → Windows (`.55:22`)** | T0 (`t0-admin`) → T1 | ✅ 正常连通（返回 SSH Banner） | `allow_t0_admin` 规则命中递增 |
| **国内 VPS (`.101`) → NAS (`.77:22` / `:9443`)** | T2（无密钥）→ T1 | ❌ 超时无响应 | `DefaultDrops` 递增，`InboundPacketsDropped` 递增 |
| **国内 VPS (`.101`) → Windows (`.55:22`)** | T2（无密钥）→ T1 | ❌ 超时无响应 | `DefaultDrops` 递增 |

折腾到这里，整张 Mesh 网既跑通了**校园网内外自动选路（IPv6 NAT66 打洞 + 固定端口映射 + 多级中继兜底）**，也把公网 VPS 和物理局域网的横向渗透口子彻底锁死了，用起来终于踏实。

---

> [!NOTE]
> **EasyTier 组网系列导航**
> - **第一篇**：[EasyTier 组网系列（一）：与 Mihomo / Clash Verge 多端共存避坑指南](/posts/easytier-mihomo-clash-coexistence/)
> - **第二篇（本文）**：EasyTier 组网系列（二）：校园网直连与中转排查、ACL 防火墙隔离实测
