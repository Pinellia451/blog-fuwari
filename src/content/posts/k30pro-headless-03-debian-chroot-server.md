---
title: 把碎屏红米 K30 Pro 改造成家用小服务器（三）：原生 Debian 12 chroot 共存、电池保护与防火墙
published: 2027-01-01
description: 解析如何在不装模拟器和虚拟机的前提下，让 Android 15 与原生 Debian 12 ARM64 共享 Linux 4.19 内核零开销共存，并解决 Linux 4.19 下的 OpenSSH/sudo 假死坑，落地 70%–80% 电池保护与单入口 iptables 防火墙。
tags: [linux, debian, chroot, android, ssh, firewall, easytier]
category: 环境与系统
draft: false
aigc: Antigravity
device: MacBook Pro
---

> [!NOTE]
> **系列导航**：
> 1. [（一）无屏救机与无头接管](/posts/k30pro-headless-01-rescue-and-takeover/)：从碎屏死局抢回系统访问权，建立防变砖与防失联基线
> 2. [（二）硬件路线取舍与盲刷 LineageOS 22.2](/posts/k30pro-headless-02-hardware-and-lineageos/)：为什么放弃假电池直供电、装回原中框并攻克无屏换系统
> 3. **（三）原生 Debian 12 chroot 共存、电池保护与防火墙**（本篇）：在手机里跑起 7×24 Linux 服务、70%–80% 充放电保护与独立链防火墙

把底层的硬件和纯净 Android 15 理顺之后，这台 K30 Pro 就成了一台非常有潜力的家庭小服务器。和手里已有的两台 2 核公网 VPS 相比，它的硬件底子明显更强：

| 对比维度 | K30 Pro (`poco-f2-pro`) | 常见 2C 公网 VPS |
| :--- | :--- | :--- |
| **处理器** | 骁龙 865（8 核 ARM64，最高 2.84 GHz） | 2 核 vCPU |
| **内存与存储** | **7.4 GiB RAM**（+ 4 GiB Swap）/ **106 GB UFS 3.1** | 1.7~3.6 GiB RAM / 40~59 GB 云盘 |
| **能耗与流量** | 家里待机仅 **1~2W**，无按量出网流量费 | 按出网流量计费或海外高延迟 |

当然它也有两个客观边界：**运行在 Android Linux 4.19 内核的 `chroot` 容器中，没有原生 `systemd` 和标准 Docker**（适合直接跑二进制服务、Python/Node/Go/Rust、Caddy、轻量数据库），且为 **ARM64 架构**。

---

## 一、核心原理：Android 15 与 Debian 12 是如何共存的？

很多人好奇“在手机里装 Debian”是不是跑了个虚拟机——其实不是。这里的方案本质上是**零虚拟化开销的原生 `chroot` 容器**：

```text
┌───────────────────────────────────────────────────────────┐
│                 硬件：骁龙 865 / 7.4G RAM / Wi-Fi 6        │
├───────────────────────────────────────────────────────────┤
│          共享同一个底层内核：Android Linux 4.19 内核         │
├─────────────────────────────┬─────────────────────────────┤
│       Android 15 空间        │    Debian 12 ARM64 (chroot) │
│  · 负责 Wi-Fi / 电池管理     │  · 解压在 /data/local/linux/ │
│  · 70-80% 充电保护守护       │    debian 目录下             │
│  · EasyTier 组网 (et0)      │  · 挂载了 /proc /sys /dev    │
│  · USB/无线 ADB 应急通道     │  · 运行 Dropbear SSH (2222)  │
│  · 开机自动拉起右侧 Debian    │  · 运行常规 Linux 服务与脚本  │
└─────────────────────────────┴─────────────────────────────┘
```

- **怎么装上去的**：把官方 Debian 12.15（Bookworm）ARM64 根文件系统解压到 `/data/local/linux/debian/`，开机时由控制脚本把 `/proc`、`/sys`、`/dev` 等内核接口绑定挂载进去，再用 `chroot` 切换根目录拉起 SSH 服务。
- **共存体验**：没有虚拟化翻译层，CPU 与内存直接吃满原生性能；网络也与 Android 完全共享，连上家里 Wi-Fi 和 EasyTier 后，日常直接在电脑终端 `ssh` 进去用，跟连一台普通的 ARM64 Linux 服务器几乎没有区别。

---

## 二、模块一：Debian 12 运行时与顺手的终端环境

### 2.1 运行时配置与联网权限打通

将官方 LXC rootfs 解压并把 `/data/local/linux/debian` 以 `suid,dev,exec` 重新挂载后，还需要处理两处 Android 特有的环境差异才能正常用 `apt`：
- **联网用户组**：Android 内核开启了网络权限校验（`CONFIG_ANDROID_PARANOID_NETWORK`），需要把 `aid_inet:x:3003:root,_apt` 写入 `/etc/group`；
- **关闭 `apt` 沙盒降权**：在 `/etc/apt/apt.conf.d/99android-sandbox` 写入 `APT::Sandbox::User "root";`，避免下载阶段因权限映射报错。

### 2.2 统一定制：`minium` 用户、主机名与 Zsh/Starship

为了让这台机器和其它 Linux 服务器保持一致的操作习惯：
1. **修改主机名**：将 `/etc/hostname`、`/etc/hosts` 与开机启动脚本统一设为 **`poco-f2-pro`**（不再显示默认的 `localhost`）；
2. **创建普通用户 `minium`**：加入 `sudo` 与 `aid_inet(3003)` 组，配置无密码提权与本机 SSH 公钥；
3. **终端美化与快捷别名**：安装 `zsh`、`zsh-autosuggestions`、`zsh-syntax-highlighting` 与 `starship`（同步 Mac 端极简风格配置，SSH 登录后显示 `minium@poco-f2-pro`），并在电脑端 `~/.ssh/config` 配好默认以 `minium` 登录的别名（如 `ssh poco-f2-pro`）。

---

## 三、模块二：7×24 长期运行的三大守护

为了像真正的服务器一样长期插电稳跑，我把此前在小米 13 上验证成熟的守护体系按 K30 Pro 的硬件特性移植了过来：

### 3.1 充到 80% 停充、掉到 70% 再充的电池保护

保留原装电池后，最需要防的是长期满电浮充导致的鼓包。通过移植 `battery-guard` 守护脚本（每 30 秒轮询 `/sys/class/power_supply/battery/capacity` 与 `temp`，控制高通节点 `/sys/class/power_supply/battery/input_suspend`）：
- **日常区间控制**：电量 **`≥ 80%`** 写 `input_suspend=1` 停充泄压，掉到 **`≤ 70%`** 写 `0` 恢复充电；
- **超温与低电兜底**：电池温度 **`≥ 43.0°C`** 强制停充、降回 **`≤ 39.0°C`** 恢复；电量 **`≤ 15%`** 无论处于何种状态强制恢复充电；脚本异常退出时自动恢复 `input_suspend=0`。

### 3.2 与 Android `netd` 和平共处的防火墙（为什么不用 UFW）

后续放在家里如果开启公网 IPv6，必须要有一道可靠的入站防火墙来保护端口（尤其是 ADB 5555 端口）。因为 Android 和 Debian 共享同一套内核，底层其实只有**同一张 `iptables` 表**，在 Debian SSH 里就能直接管整机防火墙。

**为什么不能直接开 `ufw`？**
1. 手机上的 Linux 4.19 内核跑的是 `iptables v1.8.10 (legacy)`，而 Debian 12 的 `ufw` 默认偏向 `nftables`；
2. 更关键的是，`ufw enable` 会接管并重置整个 `INPUT/FORWARD` 默认策略，极易把 Android 系统进程 `netd` 自己的网络、热点或 EasyTier（`et0`）路由一并拦死。

**最终方案——独立自定义链**：绝不清空全局表，只在 `INPUT` 最前面插入独立的自定义链（如 `ADB_TCP_IN`）：
- **无线 ADB（5555 端口）**：仅放行 `127.0.0.1/32`、`::1/128`、EasyTier 网段（`10.x.x.0/24`）以及家里局域网（`192.168.0.0/16`），其余所有 IPv4 和公网 IPv6 流量一律 `DROP`；
- **有线 USB ADB**：走 USB 通道（`/dev/usb-ffs/adb`），完全不受网络防火墙拦截，永远保留物理急救能力。

### 3.3 EasyTier 组网打底

在 `/data/adb/easytier/` 部署原生 `easytier-core` 守护，通过独立网卡 `et0` 与路由表 `200` 和系统网络隔离共存，实测与家中电脑、NAS 及公网节点直连稳定，不依赖端口转发也能随时 SSH 维护。

---

## 四、疑难问题与解决方案

在老旧的 **Linux 4.19 内核** 上运行 **Debian 12（glibc 2.36）** 用户态软件时，踩中了本次最隐蔽的两个兼容性大坑：

### 问题 1：OpenSSH `sshd` 与原版 `sudo` 双双 100% CPU 卡死

- **现象**：OpenSSH 服务端启动正常，但客户端连上来在 banner 握手阶段直接超时挂死；后来配置好普通用户 `minium` 后，执行 `sudo whoami` 同样直接卡死不返回，后台进程 CPU 占满 100%。
- **根因定位**：用 `strace` 跟踪发现，两个程序都死在了同一个系统调用上——glibc 2.36 的 **`close_range(3, 2147483647, 0)`**。Linux 4.19 内核尚未实现该系统调用，导致提权或子进程清理文件描述符时陷入死循环。
- **解决方案**：
  1. **SSH 服务端替换为 Dropbear**（`dropbear -R -s -p 2222`，仅允许密钥登录），轻量无 `close_range` 依赖，秒级响应；
  2. **安装 `opendoas` 替代 `sudo`**，配置 `/etc/doas.conf` 允许 `minium` 免密提权，并用两行脚本 `/usr/local/bin/sudo` 转发给 `/usr/bin/doas`，命令行习惯无缝兼容且零卡顿。

### 问题 2：Dropbear 拒绝 `useradd` 新建用户的公钥登录

- **现象**：创建 `minium` 并配好 `authorized_keys` 后，不加 `-o BatchMode=yes` 直接 `ssh` 会一直卡在等待密码阶段。
- **根因与解法**：`useradd` 默认在 `/etc/shadow` 里给新用户填了 `!`（账号锁定标记），Dropbear 会认为锁定账号不允许任何登录（包括公钥）。执行 `usermod -p '*' minium` 解除锁定标志即可秒连。

### 问题 3：LXC Debian rootfs 初始无法解析域名

- **现象**：刚解压完 rootfs 直接写入 `/etc/resolv.conf` 报错 `No such file or directory`，`apt-get update` 报域名解析失败。
- **根因与解法**：LXC 默认镜像里的 `/etc/resolv.conf` 是一个指向 `/run/systemd/resolve/stub-resolv.conf` 的悬空软链接，先 `rm -f` 删掉软链接再写入常规 DNS（如 `223.5.5.5`）即可。

---

## 附：常用命令与参考清单

### Debian `chroot` 日常管理（手机 Root 下执行）

```bash
/data/local/linux/debian-ctl.sh start   # 挂载内核接口并启动 2222 端口 Dropbear
/data/local/linux/debian-ctl.sh status  # 查看挂载状态与 dropbear 进程
/data/local/linux/debian-ctl.sh stop    # 安全停止进程并卸载挂载点（关机前建议执行）
```

### 防火墙规则核验（5555 ADB 端口独立链示例）

```bash
iptables -w -S ADB_TCP_IN
# 预期输出：
# -N ADB_TCP_IN
# -A ADB_TCP_IN -s 127.0.0.1/32 -j ACCEPT
# -A ADB_TCP_IN -s 10.x.x.0/24 -j ACCEPT
# -A ADB_TCP_IN -s 192.168.0.0/16 -j ACCEPT
# -A ADB_TCP_IN -j DROP
```

### 电脑端 SSH 别名模板（`~/.ssh/config`）

```text
Host poco-f2-pro k30pro
    HostName 10.x.x.x
    Port 2222
    User minium
    IdentityFile ~/.ssh/<your_key>.pub
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 3
```
