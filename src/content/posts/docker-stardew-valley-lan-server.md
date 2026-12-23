---
title: 工位组团摸鱼：局域网 Docker 部署星露谷联机（含 24642/udp 与 Mihomo 策略路由排坑）
published: 2026-12-23
description: 记录在 NAS 上用 Docker（JunimoServer / sdvd/server）部署免 Steam 账号的星露谷物语 24 小时联机服务端，并重点排查容器已监听但客户端无法连接 24642/udp 的两层网络拦截：ufw 默认 INPUT DROP 与宿主机 Mihomo 透明代理策略路由（table 2022）劫持 UDP 回包。
tags: [docker, stardew-valley, mihomo, ufw, network, nas]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

工位跑实验、等编译的间隙，最解压的集体活动莫过于喊上隔壁几个同学一起开一局《星露谷物语》——有人趁着喝水的功夫浇个地，有人午休顺手钓两杆鱼，下班前再合体下个矿。但如果靠谁的个人电脑当房主，不仅电脑得 24 小时挂着、房主一走全员掉线，还动不动就顶掉主力 Steam 账号。

最省心的姿势，自然是把农场直接丢到常驻开机的 NAS 上，用 Docker 跑 **JunimoServer（`sdvd/server:latest`）**：没人摸鱼时游戏时间自动暂停，谁点进来就自动接着走，谁都不用当工具人房主。

本来以为拉个镜像十分钟就能喊大伙儿上号种地，结果服务跑起来才发现真正的拦路虎在网络层——**容器日志一片祥和地写着 LAN 联机已开启、宿主机 `ss -ulnp` 也明明白白挂着 `24642/udp`、路由器端口转发也配好了，但工位上大伙儿不管是填局域网域名还是虚拟组网 IP，全卡在连接界面干瞪眼，一个都进不去。**

下面先把免 Steam 账号的 Docker 建服基线快速过一遍，重点留给后面把我按在地上摩擦的两层网络拦截：**宿主机 `ufw` 防火墙默认 `INPUT DROP`**，以及 **Mihomo 透明代理策略路由（`table 2022`）把 UDP 回包吸走**。

---

## 1. 建服基线：免账号抽 Linux 游戏文件 + Docker 一键起服

星露谷官方没给纯命令行服务端，社区成熟方案是「Linux 版游戏本体 + SMAPI + JunimoServer + 虚拟桌面（noVNC）」。为了不把自己的主力 Steam 账号密码或令牌塞进 NAS（顺便彻底告别顶号），直接从本地已经登录的 Steam 客户端把官方 Linux Depot 拖下来传给 NAS 就完事。

### 提取纯 Linux 版游戏文件

在本地终端（macOS / Windows 都行）直接唤起 Steam 控制台：

```sh
open steam://open/console
```

在弹出的 Steam **Console** 页面底部输入并回车（`413150` 为星露谷 App ID，`413153` 为官方 Linux 版 Depot ID）：

```text
download_depot 413150 413153
```

下载完，把生成的 `depot_413153` 目录整个丢进 NAS 的 `/volume1/docker/stardew-valley/game/`。

### 写好 `.env` 和 `compose.yaml`

在 NAS 的 `/volume1/docker/stardew-valley/` 目录下准备好 `.env`：

```ini
VNC_PASSWORD=<your-vnc-password>
API_KEY=<your-api-key>
API_ENABLED=true
API_PORT=8080
VNC_PORT=5800
GAME_PORT=24642
SERVER_NAME=MyValley
SERVER_TPS=60
SERVER_FPS=0
```

以及 `compose.yaml`：

```yaml
name: stardew-valley
services:
  server:
    image: sdvd/server:latest
    container_name: stardew-server
    restart: unless-stopped
    stdin_open: true
    tty: true
    ports:
      - "${GAME_PORT:-24642}:24642/udp"
      - "${VNC_PORT:-5800}:5800"
      - "${API_PORT:-8080}:${API_PORT:-8080}"
    volumes:
      - ./game:/data/Stardew
      - ./saves:/root/.config/StardewValley
      - ./settings:/data/settings
      - ./diagnostics:/data/diagnostics
    environment:
      - USER_ID=0
      - GROUP_ID=0
      - SETTINGS_PATH=/data/settings/server-settings.json
      - VNC_PASSWORD
      - SERVER_NAME
      - SERVER_TPS
      - SERVER_FPS
      - API_ENABLED
      - API_PORT
      - API_KEY
      - DISABLE_RENDERING=true
```

> [!WARNING]
> **挂载路径和默认权限别手痒乱改**。`sdvd/server:latest` 镜像里的 `/startapp.sh` 会死盯 `/data/Stardew/StardewValley` 在不在（只有存在才会跳过内置 `steamcmd` 下载），而且 `init_xauthority()`、`init_smapi()`、`init_permissions()` 全都依赖默认的 `USER_ID=0` / `GROUP_ID=0`（`HOME=/root`）去写 `/data/smapi.zip` 和存档目录 `/root/.config/StardewValley`。强行换非 root UID 或者改挂载路径，启动脚本会直接摆烂退出。

拉起容器，顺手瞄一眼日志确认农场开张：

```sh
cd /volume1/docker/stardew-valley
sudo docker compose up -d
sudo docker logs stardew-server --tail 30
```

刷出 `Starting server. Protocol version: 1.6.15`、`Starting LAN server` 和 `Auto Mode On!` 就说明游戏进程稳了，再敲一遍 `ss -ulnp | grep 24642` 也能看到宿主机老老实实监听着 `24642/udp`。

> [!NOTE]
> **能不能偷懒复用 Caddy 的 443 端口配个域名，省掉开 `24642/udp`？**
> 没戏。像 EasyTier 的 `wss://` 是把流量套在标准 HTTPS/TLS 壳子里、带着 SNI 域名走的，所以 Caddy 才能在 `443` 上按域名分流反代。星露谷局域网联机走的是原生 **Lidgren UDP** 协议，客户端查完 DNS 就直接往 `IP:24642/udp` 怼裸 UDP 包，既不走 TLS 也不带域名信息，更不支持 DNS SRV 记录，路由器上只能老老实实把 **`24642/udp`** 转发到 NAS（内网 IP 如 `<nas-lan-ip>`）。

---

## 2. 摸鱼受阻：服务端明明在监听，为什么就是连不上 `24642/udp`？

农场搭好了，路由器也配好 `24642/udp` 转发了，我兴冲冲在群里喊大家上号——结果打开游戏 **合作 → 加入局域网游戏**，不管是填 `nas.example.com` 还是虚拟组网 IP（这里以 `10.126.126.0/24` 网段的 `10.126.126.77` 为例），**两条路全军覆没，一个都连不进去**。

### 第一步排障：先看包到底进没进容器

遇到“端口开着但连不上”的灵异事件，最直接的分界线就是看容器里的 UDP 计数器 `/proc/net/snmp`，判断包是死在半路还是被游戏进程拒收了。从客户端往 `24642/udp` 戳几个探测包，前后各看一眼容器统计：

```sh
sudo docker exec stardew-server grep -E '^Udp:' /proc/net/snmp
```

实测结果：

```text
=== Before ===
Udp: 15 0 0 15 0 0 0 18 0
=== After ===
Udp: 15 0 0 15 0 0 0 18 0
```

`InDatagrams` 死死钉在 `15` 一动不动，破案一半：客户端发出来的 UDP 包**压根就没摸到容器的门，直接在 NAS 宿主机上被吞了**。

### 拦截一：NAS 宿主机 `ufw` 默认 `INPUT DROP`

顺手拉出 NAS 宿主机的防火墙链看一眼（UGOS / Debian 系 NAS 很常见这套默认策略）：

```sh
sudo iptables -S INPUT
sudo iptables -S ufw-user-input
```

一看输出就明白了：`INPUT` 链默认策略是 `-P INPUT DROP`，而 `ufw-user-input` 里只放了 `22`、`5800`、`5000` 这几个常见管理端口，**压根没有 `24642/udp`**。虽然 `docker-proxy` 听在宿主机上，但入站包得先过宿主机 `INPUT` 链这一关——于是不管从局域网还是 EasyTier 虚拟网卡进来的 `24642/udp` 报文，全在 NAS 大门口被静默丢进了黑洞。

### 拦截二：宿主机 Mihomo 透明代理策略路由（`table 2022`）半路劫走回包

以为放行防火墙就大功告成了？如果你的 NAS 上还挂着 Mihomo 透明代理（参见 [Mihomo 设置指南](/posts/mihomo-config/) 和 [EasyTier 与 Mihomo 多端共存避坑指南](/posts/easytier-mihomo-clash-coexistence/)），恭喜，马上会撞上第二堵墙——**包是进去了，但容器吐出来的 UDP 回包被吸进了代理隧道**。

敲一行 `ip rule` 看看 NAS 宿主机的策略路由优先级：

```text
0:      from all lookup local
9000:   from all to 198.18.0.0/30 lookup 2022
9001:   not from all dport 53 lookup main suppress_prefixlength 0
9001:   from all iif wlan9 goto 9010
9002:   not from all iif lo lookup 2022
9002:   from 0.0.0.0 iif lo lookup 2022
9002:   from 198.18.0.0/30 iif lo lookup 2022
9010:   from all nop
32765:  from <nas-lan-ip> lookup table_bond0
32766:  from all lookup main
32767:  from all lookup default
```

再拿 `ip route get` 模拟一下游戏容器（网桥 IP `172.29.0.2`）给局域网/校园网客户端（假设 `10.10.0.1`）回包时，内核到底把它送哪儿去了：

```sh
ip route get 10.10.0.1 from 172.29.0.2
```

输出直接把真凶抓了个现行：

```text
10.10.0.1 from 172.29.0.2 via 198.18.0.2 dev wlan9 table 2022
    cache iif br-a6903dc2e462
```

整条链路瞬间通透了：容器发出的回包从 Docker 网桥（`br-...`）进到宿主机后，**`iif` 不是 `lo`**，于是精准踩中了优先级 `9002: not from all iif lo lookup 2022`！只要局域网/校园网客户端不在 `main` 表的直连子网前缀里（需要走默认网关），`9001` 的 `suppress_prefixlength 0` 就会把 `main` 表的默认路由跳过，最后把星露谷的 UDP 回包一脚踹进 Mihomo 的 `wlan9` 隧道口（`198.18.0.2`）。客户端苦等握手响应，回包却已经跑代理隧道里游山玩水去了。

---

## 3. 精准放行与开荒验收

两层拦截都查明白了，各做一条最小化放行就能搞定，既不用裸奔关 `ufw`，也不用停掉 Mihomo。

### 第一步：宿主机防火墙放行 `24642/udp`

```sh
sudo ufw allow 24642/udp
```

顺手确认规则已经落进 `ufw-user-input`：

```sh
sudo iptables -S ufw-user-input | grep 24642
# -A ufw-user-input -p udp -m udp --dport 24642 -j ACCEPT
```

### 第二步：插一条高优先级 `ip rule`，把回包从 Mihomo `table 2022` 嘴里抢回来

在 Mihomo 占着的 `9000` 段策略路由前面（比如抢个 `8900` 的位置），把所有**源端口是 `24642/udp`** 的出站回包直接交给 `main` 表：

```sh
sudo ip rule add pref 8900 from all ipproto udp sport 24642 lookup main
```

检查策略路由顺序，确认 `8900` 排在 `9000`–`9002` 之前：

```sh
ip rule | head -n 6
```

预期输出：

```text
0:      from all lookup local
8900:   from all ipproto udp sport 24642 lookup main
9000:   from all to 198.18.0.0/30 lookup 2022
9001:   not from all dport 53 lookup main suppress_prefixlength 0
...
```

> [!TIP]
> `ip rule add` 默认只在当前开机周期有效。NAS 重启或者 Mihomo 重载服务时可能会重写路由规则，最好把这条 `ip rule add pref 8900 ...` 顺手塞进 Mihomo 的启动后脚本或系统开机钩子里，免得哪天重启完大家又进不了农场。

### 第三步：端到端验收，正式开荒

1. **先验 UDP 报文确实进了容器**：
   在局域网客户端和虚拟组网节点上分别朝 `nas.example.com:24642`、`10.126.126.77:24642` 各发一个测试 UDP 包，再刷一遍容器里的 `/proc/net/snmp`：

   ```sh
   sudo docker exec stardew-server grep -E '^Udp:' /proc/net/snmp
   ```

   这回 `InDatagrams` 乖乖从 `15` 跳到了 `17`，两条链路都穿墙直达游戏进程。

2. **客户端进服实测**：
   打开《星露谷物语》→ **合作** → **加入局域网游戏** → 直接填 `nas.example.com`（不用带端口号），农场和联机小屋秒加载出来——24 小时工位摸鱼农场正式营业。
