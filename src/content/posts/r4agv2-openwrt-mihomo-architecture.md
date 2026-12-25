---
title: 小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（一）：16MB 闪存 + 128MB 内存架构选型与边界分析
published: 2026-12-25
description: 针对小米路由器 4A 千兆版 v2（R4AGv2 / MT7621）16MB SPI-NOR 闪存与 128MB 内存极限，从项目需求、Armbian/dae/sing-box/Mihomo 内核对比、双网桥（代理/直连）Wi-Fi 隔离到 EasyTier 与硬改可行性边界的完整架构复盘。
tags: [openwrt, mihomo, r4agv2, mt7621, network, architecture]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

> [!NOTE]
> **小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造系列导航**
> - **第一篇（本文）**：小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（一）：16MB 闪存 + 128MB 内存架构选型与边界分析
> - **第二篇**：[小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（二）：Docker 定制 OpenWrt 24.10、Breed 刷写与低内存调优实录](/posts/r4agv2-openwrt-mihomo-build-and-tuning/)
> - **第三篇**：[小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（三）：用系统时钟主节拍，给 GPIO 指示灯做「警灯同步」仪表盘](/posts/r4agv2-led-harmonic-sync-design/)

手里翻出一台吃灰很久的 **小米路由器 4A 千兆版 v2（`R4AGv2`）**，网线接上电脑后没有收到 DHCP，但隐约记得当年刷过机。先用 IPv6 链路本地组播（`ff02::1%en8`）摸了一遍底，确认里面跑着一个 2022 年的第三方 LuCI OpenWrt 固件，并且底层刷过 **Breed 1.1 (r1337)**。

这次改造的目标非常明确，但硬件条件也极其苛刻：

- **使用场景**：在校园网里通过 **5GHz 无线中继（STA）** 上网，同时发射自己的 **2.4GHz / 5GHz 双频热点（AP）**，分成**走代理**和**纯直连**两套隔离网络。
- **维护方式**：彻底砍掉占空间又卡顿的 LuCI 网页管理端，只保留 **纯 CLI + SSH + 纯文本配置**，日常节点管理交给外部在线面板（0 闪存占用）。
- **硬件底牌**：`MT7621AT`（MIPS32le 880MHz 双核四线程，**无硬件 AES 加速**）、**128 MB DDR3** 内存、**16 MB SPI-NOR** 闪存（GigaDevice GD25Q128），且**无 USB 接口**。

---

## 一、内核与系统选型：为什么没有用 Armbian / dae / sing-box？

把目标拆成“极简系统 + 轻量代理内核”后，常见的几条路线在这台 `R4AGv2` 上其实很快就能排完：

| 候选方案 | 核心机制 | 在 R4AGv2（16MB/128MB MIPS）上的可行性 | 结论 |
| :--- | :--- | :--- | :--- |
| **Armbian** | Debian/Ubuntu ARM 发行版 | 不支持 MIPS 架构，且需要数百 MB 以上存储与更大内存 | 排除 |
| **dae（大鹅）** | Linux 内核 eBPF + BTF 透明代理 | 对内核版本、BTF 与内存要求高，MIPS 小闪存固件难以承载 | 排除 |
| **sing-box** | 多协议通用代理内核 | 内存略省，但原生不支持 Clash `proxy-providers` 机场订阅，需额外维护订阅转换 | 备选 |
| **无 LuCI OpenWrt 24.10.1 + 裁剪 Mihomo** | `nftables` TPROXY + `fake-ip` DNS | 原生支持 MT7621 交换机与双频驱动，100% 兼容现有 Clash Meta 协议与订阅 | **最终选定** |

这里有一个很容易踩的坑：**不能直接用官方预编译的通用 `mihomo` 二进制**。原因有三点：

1. **版本体积差异**：最新 `Meta` 分支（如 `v1.19.36`）近期合入了大量冷门协议与 WASM 运行时，即使去掉 `with_gvisor` 打包，加上 OpenWrt 基础系统后整包也达到 **17.30 MB**，直接超出 14.5 MB 的固件分区上限；而 **`mihomo v1.19.12`** 已经完整支持 `anytls`、`hysteria2`、`vless+reality`、`trojan`、`ss`、`vmess` 等全部主力协议，去掉 `with_gvisor` 编译后打入 xz 压缩 SquashFS，整包固件可以压到 **13.56 MB**。
2. **不要用 UPX 再压缩二进制**：SquashFS 本身采用 xz 高压缩，UPX 壳不仅会让 SquashFS 压缩率变差，运行时还必须把整个可执行文件解压进 128MB 内存，反而白白浪费几十 MB RAM；直接把 `strip` 后的原生 ELF 塞进 xz SquashFS，既省闪存又能按页按需加载。
3. **规则集瘦身**：放弃动辄 27 MB 的 `geoip.dat` / `geosite.dat` / `country.mmdb`，全部改用 `.mrs` 二进制规则集（`MetaCubeX/meta-rules-dat`），缓存放在 `/tmp/mihomo/` 内存盘，既不损耗 16MB NOR 闪存，也能每 24 小时自动更新。

---

## 二、双网桥隔离与校园网中继架构

为了兼顾「代理透明分流」、「老设备 2.4G 兼容」以及「校园网网页认证/直连设备不受干扰」，网络层拆成两张完全隔离的网桥：

```mermaid
flowchart LR
    STA["无线中继 wwan (5GHz STA) / 有线 wan"]
    LAN["br-lan 192.168.10.1/24 (Proxy-5G / Proxy-2.4G / LAN口)"]
    DIRECT["br-direct 192.168.20.1/24 (Direct-5G / Direct-2.4G)"]
    NFT["nftables (iifname br-lan)"]
    MIHOMO["Mihomo TPROXY :7893 + DNS :1053"]

    LAN --> NFT --> MIHOMO --> STA
    DIRECT -->|"完全绕过代理"| STA
```

- **代理网络（`br-lan`，`192.168.10.1/24`）**：承载有线 LAN 口与 `R4A-Proxy-5G` / `R4A-Proxy-2.4G` 两个热点。`nftables` 仅对 `iifname "br-lan"` 的入站流量做 `TPROXY`（`7893` 端口）和 `53` 端口 DNS 劫持（`1053` `fake-ip`），并放行私有网段与 `routing-mark: 666` 防环路。
- **直连网络（`br-direct`，`192.168.20.1/24`）**：承载 `R4A-Direct-5G` / `R4A-Direct-2.4G` 两个热点，防火墙直接转发到 `wan` 区域，完全不经过 `mihomo`。在学校需要弹校园网认证页、或者某些设备需要纯粹直连时，切到直连热点即可。
- **零占用的网页控制台**：`mihomo` 开启 `external-controller: 0.0.0.0:9090`，不往 16MB 闪存里塞任何前端静态文件，手机或电脑直接通过在线面板（如 `zashboard` / `metacubexd`）填写 `http://192.168.10.1:9090` 和 Secret 即可可视化切节点、测速与看连接日志。

---

## 三、闪存布局真相：为什么 Breed 下不能乱点“常规更新”

在动手前通过 Breed Telnet 读了一遍闪存头，发现一个非常关键的坑：机器原先用的是 Breed「公版 0x50000」布局，而官方 OpenWrt 24.10 DTS（`mt7621_xiaomi_mi-router-4a-common.dtsi`）的分区定义完全不同：

| 闪存偏移 | 大小 | 旧固件布局（Breed 公版） | 官方 OpenWrt 24.10 期望布局 |
| :--- | :--- | :--- | :--- |
| `0x00000` | `0x30000` | Breed Bootloader | `u-boot`（保留 Breed 不动） |
| `0x30000` | `0x10000` | 空（`0xff`） | `u-boot-env`（开启 Breed 环境变量） |
| `0x40000` | `0x10000` | **原厂 EEPROM** | `Bdata` |
| `0x50000` | `0x10000` | 旧 OpenWrt 内核起点 | **`factory`（2.4G/5G 无线 EEPROM 校准区）** |
| `0x180000` | `0xe80000` | 旧系统数据区 | **`firmware`（14.5 MB 内核 + SquashFS + overlay）** |

如果直接在 Breed 网页后台选默认 `0x50000` 刷入 OpenWrt 24.10，新系统不仅会覆盖引导、还会在 `0x50000` 找不到无线校准数据，轻则 5G 信号暴跌或丢 MAC，重则无限重启。因此正确的刷写姿势是：**先把备份的 64KB EEPROM 写入 `0x50000`，再把定制固件写入 `0x180000`，并在 Breed 环境变量设置 `autoboot.command=boot flash 0x180000`**。

---

## 四、扩展性边界：EasyTier 组网与硬件魔改值得做吗？

### 1. 本机能否再加一个 EasyTier 组网？
实测结论是**无法在保留 `mihomo` + 双频 Wi-Fi 的前提下本机同跑 EasyTier**。原因很直接：

- `easytier-linux-mipsel` 最新压缩包约 **9 MB**，解压后超 **10 MB**；而定制固件刷完后，可写 `/overlay` 仅剩 **~660 KB**，系统运行后 `available` 内存约 **20~36 MB**。无论放闪存还是放 `/tmp` 内存盘，都会立刻空间不足或 OOM。
- **零开销替代方案**：如果 EasyTier 虚拟网段（例如 `10.126.126.0/24`）里已经有一台常在线的大内存节点（VPS、NAS 或实验室主机），只需要把那台机器的代理入口接进 `mihomo`，路由器加一条 `IP-CIDR,10.126.126.0/24,<出口组>` 规则，所有连进 `R4A-Proxy` 的设备就能直接访问内网，**不增加路由器 1 KB 内存或闪存负担**。

### 2. 从板子上飞线加闪存芯片或 USB 口可行吗？
- **不建议**。`R4AGv2` 的 PCB 上既没有预留 USB 焊盘也没有 5V 供电电路，直接从 MT7621 引脚飞差分线极易干扰 2.4G；即使热风枪把 SPI-NOR 换成 32MB 芯片，**真正的死穴依然是 128MB RAM**（插 U 盘开 `swap` 只会让实时网络转发延迟飙升、Wi-Fi 卡死）。
- 考虑到这台机器二手残值仅几十元，如果确实需要路由器本机同时跑 `mihomo + EasyTier` 并追求高带宽加解密，直接换一台 **256MB+ 内存 / 128MB 闪存的 ARMv8 路由器**（如百元内的二手 360T7、WR30U 等）性价比高得多。

下一篇将进入具体实操：如何用临时 Docker 容器无污染构建 13.56 MB 极简固件、通过 Breed 精确刷写，以及上线后踩到的几个非常隐蔽的低内存性能坑。
