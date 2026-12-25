---
title: 小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（二）：Docker 定制 OpenWrt 24.10、Breed 刷写与低内存调优实录
published: 2026-12-25
description: 详细记录小米路由器 4A 千兆版 v2（R4AGv2 / MT7621）的无污染 Docker 交叉编译与 OpenWrt 24.10.1 ImageBuilder 打包（17.30MB 瘦身至 13.56MB）、Breed 精确分区刷写（0x50000 EEPROM + 0x180000 固件），以及订阅万行膨胀、SquashFS 代码页颠簸与测速口径排查全过程。
tags: [openwrt, mihomo, r4agv2, breed, docker, nftables, performance]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

> [!NOTE]
> **小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造系列导航**
> - **第一篇**：[小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（一）：16MB 闪存 + 128MB 内存架构选型与边界分析](/posts/r4agv2-openwrt-mihomo-architecture/)
> - **第二篇（本文）**：小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（二）：Docker 定制 OpenWrt 24.10、Breed 刷写与低内存调优实录
> - **第三篇**：[小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（三）：用系统时钟主节拍，给 GPIO 指示灯做「警灯同步」仪表盘](/posts/r4agv2-led-harmonic-sync-design/)

上一篇定下了 **小米路由器 4A 千兆版 v2（`R4AGv2`）** 的整体方案：无 LuCI 的 OpenWrt 24.10.1 + 裁剪版 `mihomo v1.19.12` + `nftables` TPROXY 双网桥隔离。这篇直接进入构建、刷机和上线后的真实踩坑复盘。

为了不污染宿主机环境，所有产物（`backups/`、`firmware/`、`router-config/`、`build-scripts/`）全部收敛在独立目录中，交叉编译与打包全程在 `--rm` 临时 Docker 容器里完成。

---

## 一、第一步：进 Breed 备份救砖底稿

连上路由器按住 `Reset` 上电约 5 秒进入 Breed（`192.168.1.1`）后，第一件事不是刷机，而是把无线校准数据和整片闪存拉到本地校验：

- **EEPROM（`http://192.168.1.1/backup.html?type=eeprom`）**：必须严格等于 `65536` 字节（64 KB），头部为 MT7603 标识，且 `0x8000` 偏移处非全 `0xff`（MT7663 5GHz 校准数据）。
- **编程器全量备份（`http://192.168.1.1/backup.html?type=full`）**：必须严格等于 `16777216` 字节（16 MB）。

两份底稿校验通过前，绝不做任何擦写操作。

---

## 二、Docker 交叉编译 Mihomo 与 OpenWrt 24.10 打包瘦身

### 1. 裁剪编译 `mihomo v1.19.12`（无 `with_gvisor`）
由于路由器直接走内核态 `nftables` TPROXY，不需要 TUN/gvisor 协议栈，在 `golang:1.24-alpine` 容器内去掉 `with_gvisor` 编译：

```sh
CGO_ENABLED=0 GOOS=linux GOARCH=mipsle GOMIPS=softfloat \
  go build -trimpath -ldflags="-s -w -buildid= -X github.com/metacubex/mihomo/constant.Version=v1.19.12" \
  -o /out/mihomo .
```

对比两个版本的压缩体积：
- `Meta` 最新版（`v1.19.36`）：编译后 41.4 MB，`xz` 压缩约 **8.25 MB** → 打进 OpenWrt 后总固件 **17.30 MB**（超出 14.5 MB 分区 2.16 MB，失败）。
- **`v1.19.12`**：编译后 29.3 MB，`xz` 压缩仅 **5.92 MB** → 打进 OpenWrt 后总固件 **13.56 MB**（`14,222,443` 字节），正好留出 **896 KB** 给 JFFS2 `/overlay` 可写分区。

### 2. ImageBuilder 极简系统打包与关键脚本
基于 OpenWrt `24.10.1` (`ramips/mt7621`) ImageBuilder，去掉 `ppp`、`odhcp`、`luci`、`opkg` 与硬件加密驱动，仅保留 TPROXY 必需包：

```sh
make image PROFILE="xiaomi_mi-router-4a-gigabit-v2" \
  PACKAGES="-ppp -ppp-mod-pppoe -odhcpd-ipv6only -odhcp6c -luci -luci-ssl -opkg -kmod-crypto-hw-eip93 kmod-nft-tproxy kmod-nft-socket ip-tiny ca-bundle" \
  FILES="/work/files"
```

在 `FILES` 叠加层里预先放入三份核心文件：
1. **`etc/uci-defaults/99-custom-router`**：首次开机自动创建 `br-lan`（`192.168.10.1/24`，代理）、`br-direct`（`192.168.20.1/24`，直连）、`wwan`（无线中继 DHCP），并在 `radio0`（2.4G）和 `radio1`（5G）分别生成对应热点。
2. **`etc/mihomo/nftables.nft`**：只对 `iifname "br-lan"` 生效的透明代理与 DNS 劫持规则，`br-direct` 完全放行：

```nft
table inet mihomo {
	set local_ipv4 {
		type ipv4_addr
		flags interval
		elements = { 0.0.0.0/8, 10.0.0.0/8, 100.64.0.0/10, 127.0.0.0/8,
		             169.254.0.0/16, 172.16.0.0/12, 192.168.0.0/16,
		             224.0.0.0/4, 240.0.0.0/4 }
	}
	chain prerouting {
		type filter hook prerouting priority mangle; policy accept;
		iifname != "br-lan" return
		meta mark 666 return
		ip daddr @local_ipv4 return
		meta l4proto { tcp, udp } meta mark set 1 tproxy ip to 127.0.0.1:7893 accept
	}
	chain dstnat_dns {
		type nat hook prerouting priority dstnat - 5; policy accept;
		iifname "br-lan" meta l4proto { tcp, udp } th dport 53 redirect to :1053
	}
}
```

3. **`etc/init.d/mihomo`**：`procd` 服务脚本，启动时加载 `ip rule fwmark 1 table 100` 与 `nftables.nft`，并注入内存控制环境变量。

---

## 三、Breed 精确刷写与环境变量引导

在 Breed 网页后台「环境变量设置」启用 `0x30000`（64 KB）后，本机起一个临时 HTTP 服务，通过 Breed Telnet 精确写入对应分区：

```text
# 1. 写入 64KB EEPROM 到 OpenWrt 24.10 期望的 factory 分区 (0x50000)
wget http://<电脑IP>:8000/eeprom.bin
flash erase 0x50000 0x10000
flash write verify 0x50000 0x80001000 0x10000

# 2. 写入定制固件到 0x180000（按 64KB 向上取整擦除 0xda0000）
wget http://<电脑IP>:8000/r4agv2-mihomo-sysupgrade.bin
flash erase 0x180000 0xda0000
flash write verify 0x180000 0x80001000 0xd9046b

# 3. 绑定启动地址并重启
env set autoboot.command "boot flash 0x180000"
env save
reset
```

> **一个小插曲**：重启后一开始发现网口能通 IPv6 链路地址却死活连不上 SSH，排查才意识到网线还插在 **WAN 口** 上——Breed 里三个网口是全互通的，进入 OpenWrt 后 WAN 口默认有防火墙拦截入站，改插到 LAN 口立刻拿到 `192.168.10.x` 连上。

---

## 四、上线后的三个真实性能坑与根因排查

固件刷上去只是开始，真正把机场配置和手机流量接进来后，连续遇到了三个非常有代表性的低配设备故障：

### 坑 1：482 KB 的机场订阅直接把路由拖死
某家机场的订阅链接返回的不是纯节点列表，而是一份 **10,025 行（482 KB）的完整 Clash 配置文件**（里面塞了近万行无用 `rules`）。Go 在 128MB 内存的 MIPS 机器上解析这个巨大的 YAML AST 时内存瞬间飙升，直接触发 GC 死锁。

**解法**：写了一个极简的 `update-sub.sh`（配合 `cron` 每 6 小时更新一次），拉取订阅时只截取 `proxies:` 节点段：

```sh
uclient-fetch -qO- "<YOUR_SUB_URL>" \
  | awk '/^proxies:/{f=1;print;next} /^[a-zA-Z0-9_-]+:/{f=0} f{print}' > /tmp/mihomo/proxies/sub.yaml.tmp
```

文件直接从 **482 KB（10,025 行）缩成 9.5 KB**，`mihomo` 启动解析耗时降到 **~0.4–0.5 秒**。

### 坑 2：`29% io + 60% sys` 的 SquashFS 代码页颠簸
即便裁剪了订阅，手机看视频时管理面板偶尔还是会卡到超时（甚至因为 `hostapd` 抢不到 CPU 导致直连热点也加不进去）。`top` 抓现场时发现一个很反直觉的现象：**空闲内存还有 ~40 MB，但 CPU 却处于 `60% sys + 29% io`、Load 飙到 7.98**。

原因在于 **SquashFS 代码页颠簸（Page Thrashing）**：
- `mihomo` 堆内存冲高到 50MB+ 时，把 Linux 文件缓存（`cached`）挤压到了只剩 13 MB；
- 而 `mihomo` 可执行文件有 **29 MB** 且存放在 xz 压缩的 SquashFS 闪存里；
- 一旦文件缓存小于热代码体积，内核就必须不断丢弃代码页、再从闪存里重新解压 256KB 的 xz 块，CPU 全忙着解压代码，本地 `9090` 端口也跟着卡死。

**解法（保留核心能力，把内存留给 Page Cache）**：
1. 在 `/etc/init.d/mihomo` 设置 **`GOMEMLIMIT=38MiB`、`GOGC=40`**（既给基线堆留足空间避免高频 GC，又把多余内存留给 Linux 文件缓存常驻 `.text`）；
2. 保持 **`sniffer: true`**（防止绕过 53 端口的 DoH 请求丢失域名分流）以及 `url-test` / `fallback` 自动故障切换，但加上 **`lazy: true`**（`interval: 600`）并关闭 `tcp-concurrent` 和 `proxy-providers` 重复测速；
3. 调优后 `cached` 稳定回升到 **30 MB 左右**，`io` 降为 **0%**，管理面板 `/proxies`（~34 KB）毫秒级响应。

### 坑 3：为什么面板批量测速显示 1000~2000ms？
同一个机场在 Mac 上测速是绿色 100~300ms，但在路由器面板一键测速全是 1000~2000ms：
- **主因**：MT7621AT 没有硬件 AES/TLS 加速，一键并发对几十个节点同时做 TLS 握手时，CPU 算力排队导致握手时间被拉长；单独点一个节点测速数字就会正常很多。
- **口径**：路由器配置里务必保留 **`unified-delay: true`**（去掉 TCP/TLS 握手耗时，只测建立连接后的单次 RTT），与桌面端保持一致。

---

## 五、安全收尾与日常维护

1. **Dropbear 免密公钥**：将本机公钥写入 `/etc/dropbear/authorized_keys`（权限 `600`），配合 `root` 密码兜底，后续 `ssh root@192.168.10.1` 1 秒直连维护。
2. **清理构建缓存**：将编译产出的 `1.1 GB` ImageBuilder 解压目录、`176 MB` 压缩包和 `765 MB` 临时 Docker 镜像全部清理，只保留 `backups/`、`firmware/`、`router-config/`、`build-scripts/` 和归档手册，整个项目归档体积极致压缩到 **30 MB**。

到这里，路由器的网络与代理部分已经完全稳态运行。下一篇聊聊整个项目里最有意思的收尾彩蛋：**在没有硬件 PWM 的前提下，怎么用系统时钟给正面两颗双色 GPIO 灯做出「120/120 零误差齐闪」的谐波同步仪表盘**。
