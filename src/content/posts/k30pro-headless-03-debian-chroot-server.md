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

把底层硬件和纯净 Android 15 理顺之后，这台 K30 Pro 作为家庭计算节点的潜力才真正释放出来。与手头在用的两台 2 核公网 VPS 相比，它的基础算力和性价比优势非常明显：

| 对比维度 | K30 Pro (`poco-f2-pro`) | 常见 2C 公网 VPS |
| :--- | :--- | :--- |
| **处理器** | 骁龙 865（8 核 ARM64，最高 2.84 GHz） | 2 核 vCPU |
| **内存与存储** | **7.4 GiB RAM**（+ 4 GiB Swap）/ **106 GB UFS 3.1** | 1.7~3.6 GiB RAM / 40~59 GB 云盘 |
| **能耗与流量** | 家里待机仅 **1~2W**，不计按量出网流量费 | 按出网流量计费或海外高延迟 |

当然它也有两个客观边界：**运行在 Android Linux 4.19 内核的 `chroot` 容器中，没有原生 `systemd` 和标准 Docker**（因此更适合直接运行编译好的二进制服务、Python/Node/Go/Rust、Caddy 或轻量数据库），且为 **ARM64 架构**。

---

## 一、核心原理：Android 15 与 Debian 12 是如何共存的？

在手机里跑 Debian，并不是装了个慢吞吞的虚拟机或用户态模拟器，而是利用 Root 权限做了一个**零虚拟化开销的原生 `chroot` 容器**：

```text
┌───────────────────────────────────────────────────────────┐
│                 硬件：骁龙 865 / 7.4G RAM / Wi-Fi 6        │
├───────────────────────────────────────────────────────────┤
│          共享同一个底层内核：Android Linux 4.19 内核         │
├─────────────────────────────┬─────────────────────────────┤
│       Android 15 空间        │    Debian 12 ARM64 (chroot) │
│  · 负责 Wi-Fi / 电池管理     │  · 解压在 /data/local/linux/ │
│  · 70-80% 充放电保护守护     │    debian 目录下             │
│  · EasyTier 组网 (et0)      │  · 挂载了 /proc /sys /dev    │
│  · USB/无线 ADB 应急通道     │  · 运行 Dropbear SSH (2222)  │
│  · 开机自动拉起右侧 Debian    │  · 运行常规 Linux 服务与脚本  │
└─────────────────────────────┴─────────────────────────────┘
```

- **它是怎么装上去的**：把官方 Debian 12.15（Bookworm）ARM64 根文件系统（`rootfs.tar.xz`）直接解压到 `/data/local/linux/debian/`。每次开机时，由 Magisk `service.d` 脚本把宿主的 `/proc`、`/sys`、`/dev`、`/dev/pts` 以及 `tmpfs` 绑定挂载进去，再用 `chroot` 切换根目录拉起 SSH 守护进程。
- **共存的实用体验**：因为共享同一个内核与网络协议栈，CPU 和内存性能零损耗；Android 连上家里 Wi-Fi 与 EasyTier 后，Debian 内直接共享网络，你在 Debian 里监听的任意端口都能直接被局域网或内网访问。日常直接在电脑终端 `ssh` 进去管理，手感与普通 ARM64 云服务器几乎一致。

---

## 二、模块一：Debian 12 运行时与终端环境定制

### 2.1 挂载规则与 Android 网络权限打通

Android 分区挂载默认可能带 `nosuid` 或限制进程网络权限，因此启动脚本 `debian-ctl.sh` 在挂载阶段必须做好两件事：
1. 对 `/data/local/linux/debian` 执行一次自绑定并 `mount -o remount,suid,dev,exec`，否则 `sudo`/`doas` 等提权程序会失效；
2. 由于 Android 内核开启了 `CONFIG_ANDROID_PARANOID_NETWORK`（只有特定 GID 的进程才能创建网络套接字），必须在 Debian 内的 `/etc/group` 中加入 `aid_inet:x:3003:root,_apt`，并在 `/etc/apt/apt.conf.d/99android-sandbox` 写入 `APT::Sandbox::User "root";`，这样 `apt` 和普通用户才能正常联网。

### 2.2 统一定制：`minium` 用户、主机名与 Zsh/Starship

为了和其它 Linux 服务器保持一致的操作习惯，顺手完成了全套终端定制：
- **修改主机名**：将 `/etc/hostname`、`/etc/hosts` 以及启动脚本统一设置为 **`poco-f2-pro`**（不再显示默认的 `localhost`）；
- **创建日常用户 `minium`**：加入 `sudo` 与 `aid_inet(3003)` 组，写入本机 `~/.ssh/common.pub` 公钥并配置免密提权，电脑端 `~/.ssh/config` 默认以 `minium` 登录；
- **Zsh + Starship 主题**：安装 `zsh`、`zsh-autosuggestions`、`zsh-syntax-highlighting` 与 `starship`（同步 Mac 端极简配置文件，SSH 登录时自动展示 `minium@poco-f2-pro` 提示符）。

---

## 三、模块二：7×24 长期运行的三大守护

硬件定型为保留原装电池后，为了让机器真正像服务器一样长期插电稳跑，我将此前在小米 13 上验证过的三套守护全部移植到了 K30 Pro 的 Magisk `service.d` 下。

### 3.1 充到 80% 停充、掉到 70% 再充的电池保护

长期插电最怕电池一直顶在 100% 满电电压下鼓包。关于高通机型旁路供电与区间保护的实测对比（包含小米 13 与 K30 Pro 的节点差异），可以单独看这篇：[《把手机改造成 7×24 服务器时，怎么靠 Root 搞定旁路供电与电池保护？》](/posts/android-bypass-charging-and-battery-guard/)。

在 K30 Pro 上通过移植 `battery-guard` 守护脚本，每 30 秒读取一次 `/sys/class/power_supply/battery/capacity` 与 `temp`，并直接控制高通节点 `/sys/class/power_supply/battery/input_suspend`：
- **日常区间保护**：电量 **`≥ 80%`** 时写 `input_suspend=1` 停充泄压，电量自然消耗掉到 **`≤ 70%`** 时写 `0` 恢复充电；
- **高温与低电兜底**：电池温度 **`≥ 43.0°C`** 强制停充、降回 **`≤ 39.0°C`** 恢复；电量 **`≤ 15%`** 无论何种状态强制恢复充电；守护进程退出时自动恢复 `input_suspend=0` 防止卡死不充电。

### 3.2 与 Android `netd` 和平共处的防火墙（为什么不用 UFW）

后续如果家里开启了公网 IPv6，把手机放在家庭网络里就必须有严格的入站防火墙。由于 Android 和 Debian 共享同一个内核，底层其实只有**同一张 `iptables` 表**——不存在“安卓一套、Linux 一套互相打架”的问题，在 Debian SSH 里就能管理整机防火墙。

**但为什么不直接在 Debian 里装 `ufw` 来管？**
1. 手机的 Linux 4.19 内核运行的是 `iptables v1.8.10 (legacy)`，而 Debian 12 的 `ufw` 默认偏向 `nftables`（内核缺少完整支持）；
2. `ufw enable` 会清空并接管整条 `INPUT/FORWARD` 默认策略，极易误伤 Android 系统进程 `netd` 自己的流量统计、Wi-Fi 热点或 EasyTier（`et0`）路由。

**最稳妥的做法是“独立自定义链”**：绝不动全局默认表，只在 `INPUT` 最前面插入我们自己的独立入站链（例如 `ADB_TCP_IN`）：
- **无线 ADB（5555 端口）**：仅放行本机回环（`127.0.0.1/32`、`::1/128`）、EasyTier 内网（`10.x.x.0/24`）以及家里局域网（`192.168.0.0/16`），其余所有 IPv4 与公网 IPv6 流量一律 `DROP`；
- **有线 USB ADB**：走 USB 通道（`/dev/usb-ffs/adb`），完全不受网络防火墙拦截，永远保留物理急救通道。

### 3.3 EasyTier 原生守护接入

在 `/data/adb/easytier/` 部署原生 `easytier-core` 守护，通过独立网卡 `et0` 与策略路由表 `200` 和系统网络隔离共存，实测与家里电脑、NAS 及公网节点直连延迟稳定，外网环境下无需路由器端口映射也能直接 `ssh poco-f2-pro`。

---

## 四、疑难问题与解决方案

### 问题 1：OpenSSH `sshd` 与原版 `sudo` 双双 100% CPU 卡死

- **现象**：Debian 12 装好 `openssh-server` 后，客户端连接会在 banner 握手阶段直接超时；后来新建普通用户 `minium` 并测试 `sudo whoami` 时，命令同样永久挂死，后台进程 CPU 占满 100%。
- **根因定位**：用 `strace` 跟踪后发现，这两个看似无关的程序居然死在了完全相同的系统调用上——Debian 12（glibc 2.36）新增调用了 **`close_range(3, 2147483647, 0)`**，而手机的 **Linux 4.19 内核** 尚未实现该调用，导致子进程清理文件描述符时陷入死循环。
- **解决方案**：
  1. **SSH 服务端替换为 Dropbear**（`dropbear -R -s -p 2222`，禁用密码仅允许公钥登录），轻量且不触发 `close_range`，连接秒开；
  2. **安装 `opendoas` 替代 `sudo`**，在 `/etc/doas.conf` 配置 `permit nopass minium as root`，并用两行包装脚本 `/usr/local/bin/sudo` 直接转调 `/usr/bin/doas`，命令行体验完全一致且零卡顿。

### 问题 2：Dropbear 拒绝 `useradd` 新建用户的公钥登录

- **现象**：给 `minium` 配好 `~/.ssh/authorized_keys` 后，不加 `-o BatchMode=yes` 直接 `ssh` 会一直卡在等待密码输入。
- **根因与解法**：`useradd` 默认会在 `/etc/shadow` 中给未设密码的新账号填入 `!`（锁定标记），Dropbear 会把带 `!` 的账号视为已禁用而拒绝一切认证（包括公钥）。执行 `usermod -p '*' minium` 将锁定标记替换为 `*` 后立即免密秒连。

### 问题 3：LXC 官方 rootfs 解压后无法解析域名

- **现象**：解压后直接向 `/etc/resolv.conf` 写入 DNS 报错 `No such file or directory`，`apt-get update` 全程解析超时。
- **根因与解法**：LXC 默认镜像里的 `/etc/resolv.conf` 是一个指向 `/run/systemd/resolve/stub-resolv.conf` 的悬空软链接，先 `rm -f` 删除该软链接，再重新写入可用 DNS（如 `223.5.5.5`）即可恢复。

---

## 五、系列总结与后续规划

至此，一台屏幕彻底报废的红米 K30 Pro 完成了全部改造：从最初只能靠 TWRP 抢救权限，到评估供电与散热后收敛回原中框稳态硬件，再到在 Linux 4.19 内核上跑起纯净 Android 15 + Debian 12.15 ARM64、70%–80% 电池保护与单入口 `iptables` 防火墙。

后续家里宽带配好公网 IPv6 后，只需要在这条独立防火墙链里按需放行具体服务端口（并配合 DDNS），这台待机不到 2W、拥有 8 核骁龙 865 与 7.4G 内存的静音小主机，就可以长期替代甚至超越常规入门级公网 VPS 承担各种家庭与个人服务了。

---

## 附：常用命令与参考清单

### 1. Debian `chroot` 控制脚本核心（`/data/local/linux/debian-ctl.sh`）

```sh
#!/system/bin/sh
ROOTFS=/data/local/linux/debian
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

mount_fs() {
  if ! grep -q " $ROOTFS " /proc/mounts; then
    mount -o bind "$ROOTFS" "$ROOTFS"
    mount -o remount,suid,dev,exec "$ROOTFS"
  fi
  grep -q " $ROOTFS/proc " /proc/mounts || mount -t proc proc "$ROOTFS/proc"
  grep -q " $ROOTFS/sys " /proc/mounts || mount -t sysfs sysfs "$ROOTFS/sys"
  grep -q " $ROOTFS/dev " /proc/mounts || mount -o bind /dev "$ROOTFS/dev"
  mkdir -p "$ROOTFS/dev/pts" "$ROOTFS/dev/shm" "$ROOTFS/run"
  grep -q " $ROOTFS/dev/pts " /proc/mounts || mount -t devpts devpts "$ROOTFS/dev/pts"
  grep -q " $ROOTFS/dev/shm " /proc/mounts || mount -t tmpfs -o mode=1777,size=512M tmpfs "$ROOTFS/dev/shm"
  grep -q " $ROOTFS/run " /proc/mounts || mount -t tmpfs -o mode=0755,size=64M tmpfs "$ROOTFS/run"
}

case "$1" in
  start)
    mount_fs
    hostname poco-f2-pro
    pgrep -x dropbear >/dev/null 2>&1 || chroot "$ROOTFS" /usr/sbin/dropbear -R -s -p 2222
    ;;
  stop)
    pkill -x dropbear 2>/dev/null || true
    for mp in run dev/shm dev/pts dev sys proc; do
      umount "$ROOTFS/$mp" 2>/dev/null || umount -l "$ROOTFS/$mp" 2>/dev/null || true
    done
    umount "$ROOTFS" 2>/dev/null || umount -l "$ROOTFS" 2>/dev/null || true
    ;;
esac
```

### 2. 防火墙独立链与电脑端 SSH 别名模板

```bash
# 查看 5555 无线 ADB 防火墙规则
iptables -w -S ADB_TCP_IN
# -N ADB_TCP_IN
# -A ADB_TCP_IN -s 127.0.0.1/32 -j ACCEPT
# -A ADB_TCP_IN -s 10.x.x.0/24 -j ACCEPT
# -A ADB_TCP_IN -s 192.168.0.0/16 -j ACCEPT
# -A ADB_TCP_IN -j DROP
```

```text
# ~/.ssh/config
Host poco-f2-pro k30pro
    HostName 10.x.x.x
    Port 2222
    User minium
    IdentityFile ~/.ssh/<your_key>.pub
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

---

## 五、托管前收尾：待机功耗排障、纯 C 功耗探针与 Agent 工作区

机器跑稳之后准备长期托管，临托管前又做了三件收尾工作，顺便抓出了一个隐藏很深的“电老虎”。

### 1. 无线待机 3 W 偏高排障：残留 `sudo` 进程卡死内核态

前面把 Debian 里的 `sudo` 换成了 `opendoas`，但替换前有 4 个遗留的 `sudo whoami` 进程因为 Linux 4.19 内核的 `close_range` 兼容问题卡在了内核态循环里，4 个核心长期满载，连 `kill -9` 都杀不掉，导致无屏纯待机功耗一直吊在 **3.0–3.39 W**。

确认 `opendoas` 已接管且脚本无误后，执行一次干净重启清掉了这 4 个僵尸进程，无线待机功耗立刻回落到 **0.49–0.71 W**（CPU 30–37 °C），按此估算一个月纯待机耗电仅约 **0.5–0.6 度**。

### 2. 纯 C 轻量功耗探针（`powerprobe` / `power-stat`）

为了像服务器探针一样随时回查最近 1 小时、24 小时或 7 天的能耗，没有用较重的 Python 或常驻安卓 App，而是写了一个零外部依赖的纯 C 小工具直接编进 `chroot`：

- **资源占用极低**：编译 `strip` 后仅 **67 KB**，后台守护进程常驻内存 **840 KB**，CPU 占用几乎为 0。
- **定长二进制记录**：每 15 秒采一次电池、USB 输入与 CPU 温度，按固定 **32 字节**追加写入 `/var/lib/powerprobe/samples.bin`，每天自动清理 30 天前的过期记录。
- **双模式积分**：配合 `battery-guard` 的 70%–80% 充放循环，断充直放时按电池 `V × I` 算主板功耗，插电补电时按 USB 输入扣除充电功率，终端敲 `power-stat now` 或 `power-stat 24h` 即可出实时瓦数、累计 Wh/kWh 与时间轴柱状图。

### 3. 初始化 AI Agent 工作区与自愈校验

托管后大概率会让不同的 AI Agent 远程接手维护，因此在 Debian 用户主目录初始化了 `~/AGENTS.md`（并软链为 `CLAUDE.md` 与 `GEMINI.md`）以及一键巡检脚本 `~/scripts/healthcheck.sh`：

- 明确写死核心红线：禁用原版 `sudo` / `openssh-server`（防止再触发 4.19 内核死循环）、无 `systemd` 的服务启停方式、EasyTier 与 `battery-guard` 守护位置、以及 `ADB_TCP_IN` 防火墙规则。
- 最后模拟了 **EasyTier 核心进程崩溃（`kill -9` 自动拉起）** 与 **通过组网远程重启（全套守护自愈恢复）** 两项压测，确认托管后断网自愈、重启自连、功耗与温控全部闭环。
