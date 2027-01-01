---
title: 把碎屏红米 K30 Pro 改造成家用小服务器（一）：无屏救机与无头接管
published: 2027-01-01
description: 记录一台屏幕与触摸完全报废的红米 K30 Pro（lmi）如何在忘记锁屏密码、ADB 未授权的死局下，通过建立避免变砖的兜底系统、TWRP 离线注入公钥以及修补 ABX/protobuf 原生配置，安全拿回系统控制权。
tags: [android, adb, magisk, troubleshooting]
category: 环境与系统
draft: false
aigc: Antigravity
device: MacBook Pro
---

> [!NOTE]
> **系列导航**：
> 1. **（一）无屏救机与无头接管**（本篇）：从碎屏死局抢回系统访问权，建立防变砖与防失联基线
> 2. [（二）硬件路线取舍与盲刷 LineageOS 22.2](/posts/k30pro-headless-02-hardware-and-lineageos/)：为什么放弃假电池直供电、装回原中框并攻克无屏换系统
> 3. [（三）原生 Debian 12 chroot 共存、电池保护与防火墙](/posts/k30pro-headless-03-debian-chroot-server/)：在手机里跑起 7×24 Linux 服务、70%–80% 充放电保护与独立链防火墙

手头有一台闲置的红米 K30 Pro（代号 `lmi`，骁龙 865，8GB + 128GB），屏幕和触摸已经彻底报废，机主又忘了锁屏密码。插上电脑后，`adb devices` 只显示一个冷冰冰的 `unauthorized`——屏幕亮不起来没法点“允许 USB 调试”，密码解不开也进不去桌面，几乎成了一块完全摸不着的“盲板”。

幸运的是，这台机器之前已经**解锁了 Bootloader（BL）**，并且刷有第三方 **TWRP Recovery**（命令行自动化友好）。有了这两个支点，我们就有办法在不拆机、零变砖风险的前提下，把这台废屏手机改造成电脑可以完全接管的**无头（Headless）计算节点**。

本篇的整体思路非常清晰，分为两大块：
1. **避免变砖的兜底系统**：在动任何系统数据之前，通过 TWRP 流式拉取全量关键分区并做 SHA256 校验，划定不可触碰的分区红线；
2. **突破未授权与打通开机自联 ADB**：先用 TWRP 离线注入公钥绕过弹窗，再针对清密码后遇到的“二次失联”，直接离线修补 Android 原生二进制配置文件，让手机开机即自动启用 USB ADB 并关闭锁屏，配合 `scrcpy` 实现电脑端完整控屏。

---

## 一、模块一：避免变砖的兜底系统

无屏设备折腾最怕两件事：一是误刷底层分区导致直接黑砖，连 Fastboot 都进不去；二是清空 `/data` 后失去了所有调试通道，重新掉进“屏幕看不见、电脑连不上”的死循环。

### 1.1 十个关键分区的流式备份与分类

K30 Pro 采用的是 **A-only（非 A/B）分区架构**，拥有独立的 `recovery` 分区。引导至 TWRP 后，Recovery 本身自带完整 Root 权限且支持免授权 ADB，非常适合用 `adb exec-out` 直接把底层分区流式拉回电脑保存（无需占用手机内部存储）。

在实际动手前，我将 10 个核心分区按风险等级分为两类进行全量备份与校验：

| 分区类别 | 分区名称 | 备份用途与恢复策略 |
| :--- | :--- | :--- |
| **系统与引导层（可恢复）** | `boot`、`recovery`、`dtbo`、`vbmeta`、`vbmeta_system`、`super` | 容纳内核、Recovery、设备树、AVB 校验头与完整系统镜像（`super` 经 `gzip` 流式压缩后约 1.2 GB）。系统起不来时随时可用 `fastboot` 原样刷回。 |
| **校准与基带层（只看不碰）** | `persist`、`modemst1`、`modemst2`、`fsg` | 保存传感器/屏幕指纹校准参数与基带 IMEI。**极其敏感，备份完封存即可，除非明确确认损坏，否则绝对不主动刷写。** |

> [!CAUTION]
> **无屏改造的四条防变砖红线**：
> 1. **严禁回锁 Bootloader**：一旦回锁且系统无法启动，没有屏幕几乎无法再盲操解锁；
> 2. **严禁触碰底层引导与基带**：`xbl`、`abl`、`tz`、`hyp` 与上述基带/校准分区绝不盲刷；
> 3. **先内存试跑，再永久刷写**：任何新下载或新修补的 `recovery.img` / `boot.img`，先用 `fastboot boot` 在内存中引导验证通过后再执行 `fastboot flash`；
> 4. **重启前先初始化连接**：每次清空 `/data` 或刷入新系统，必须在 TWRP 确认 ADB 公钥与 USB 调试配置已就位，再重启进 Android。

---

## 二、模块二：突破未授权与打通开机自联 ADB

有了完整备份兜底后，接下来的任务是把“盲板”变成“开机即连、跳过锁屏、随时能投屏”的无头节点。这需要同时打通**公钥授权**与**系统原生 USB 枚举**两层。

### 2.1 公钥授权层：绕过死屏的 RSA 确认弹窗

平时连接电脑时手机弹出的“允许 USB 调试吗？”本质上是把电脑端的 `~/.android/adbkey.pub` 写入手机 `/data/misc/adb/adb_keys`。在 TWRP 模式下挂载解密 `/data` 后，可以直接把这个公钥推送到目标路径。

这里有一个极易踩坑的细节：**`adbd` 对 `adb_keys` 的文件属主、权限位和 SELinux 标签校验非常严格**。如果直接 `adb push` 上去变成 `root:root` 且上下文不对，进系统后依然会被当成未授权设备拒绝连接。推送后必须同步修正三项属性：
- 属主：`chown 1000:2000`（`system:shell`）
- 权限：`chmod 640`
- SELinux 上下文：`chcon u:object_r:adb_keys_file:s0`

### 2.2 系统配置层：格式化清密码后的原生配置接管

由于原系统设有锁屏密码且已遗忘，在 TWRP 中执行 `twrp format data` 清除了加密的用户数据。但问题随之而来：格式化 `/data` 会让手机回到“全新出厂初始化”状态——首次开机时，**Android 默认关闭 USB 调试（`adb_enabled=0`），开启开机向导，并将 USB 功能锁定在纯 MTP 传输模式**。

这就意味着，光有 `adb_keys` 根本不够——`adbd` 在开机时压根不会被拉起。要让无屏手机跳过向导并主动暴露 ADB，必须在系统首次初始化生成 `/data/system/users/0/` 与 `/data/property/` 下的文件后，回到 TWRP 将其拉回电脑离线修补再推回手机：
1. 在 `settings_global.xml` 中将 `adb_enabled` 设为 `1`、`device_provisioned` 设为 `1`、`stay_on_while_plugged_in` 设为 `7`（插电永不休眠）；
2. 在 `settings_secure.xml` 中将 `user_setup_complete` 设为 `1`（直接跳过开机向导进桌面）；
3. 在 `persistent_properties` 中追加 `persist.sys.usb.config=mtp,adb`；
4. 重启进系统连上 ADB 后，执行 `locksettings set-disabled true` 关闭锁屏，并用 `scrcpy` 验证桌面操作完全正常。

---

## 三、疑难问题与解决方案

### 问题 1：格式化 `/data` 后，为什么塞了 Magisk 开机脚本还是连不上 ADB？

- **现象**：刚开始为了省事，在格式化 `/data` 后把之前提取的 `busybox` 放回 `/data/adb/magisk/`，并往 `post-fs-data.d` 和 `service.d` 写入了强制开启 USB ADB 与跳过向导的脚本。结果重启进系统后，电脑端 `adb devices` 依然空空如也。
- **根因排查**：重启回 TWRP 读取 `/cache/magisk.log.bak`，发现了两层阻断：
  1. **Magisk 环境校验失败**：格式化 `/data` 清空了整个 `/data/adb/magisk/`。Magisk 在启动阶段不仅需要 `busybox`，还会校验同目录下的 `stub.apk` 与配套二进制文件——只放单个 `busybox` 会直接报错 `cert: invalid APK format` 并中止执行所有开机脚本；
  2. **二进制配置文件锁死 USB**：从 Android 12/13 开始，`/data/system/users/0/settings_*.xml` 不再是纯文本 XML，而是 Google 的 **ABX（Android Binary XML）** 二进制格式；而 `/data/property/persistent_properties` 则是 **protobuf** 二进制格式。因为原生配置里写着 `adb_enabled=0`，系统 `UsbDeviceManager` 在用户态还没跑起来之前就把 USB 锁死在了纯 MTP（`0x4ee1`）。
- **解决方案**：
  1. 从官方 `Magisk.apk` 中解出完整的 13 个核心环境文件（二进制、脚本与 `stub.apk`）全部同步至 `/data/adb/magisk/`；
  2. 用 Python 写一段轻量脚本离线解析并修改 ABX 与 protobuf 文件（按原格式写回，不破坏任何其他键值），再严格还原 `uid/gid`（`1000:1000` / `0:0`）、`600` 权限与 SELinux 上下文。修改后重新引导，手机一进桌面就立刻弹出了已授权的 `device` 状态。

### 问题 2：前一天还好好的，断电重启后突然又变回 `unauthorized`？

- **现象**：头一天明明已经用 `adb_keys` 稳稳连上了电脑，结果主板彻底断电再重启一次，电脑又变成了未授权状态。
- **根因与解法**：在 Android 11 及以上版本中，系统自带 7 天未连接自动吊销 ADB 授权的机制（无屏幕主板断电后系统时钟重置，联网经 NTP 校准跳变后极易误触发该机制），因此连上后务必执行 `settings put global adb_allowed_connection_time 0` 关闭过期限制，避免之后连不到 ADB。

---

## 四、小结与下篇预告

到这里，这台碎屏红米 K30 Pro 已经彻底脱离了“盲板”状态：我们有了完整的底层分区备份、验证了不依赖屏幕的离线配置接管链路，并且能在 Mac 上通过 USB ADB 和 `scrcpy` 顺畅操作桌面。

但此时的手机仍然是一台带着破损屏幕总成、跑着臃肿 Android 13（内置 68 个 Google 相关包）的普通手机。接下来在 **中篇** 里，我会记录它是如何从零散硬件方案收敛回“原装中框 + 拆屏敞口散热”，以及如何在无屏状态下绕过各种坑把系统重刷为纯净的 LineageOS 22.2。

---

## 附：常用命令与参考清单

### 核心分区流式备份（TWRP 环境下执行）

```bash
# 1. 备份引导、设备树与基带校准分区
for p in boot recovery dtbo persist modemst1 modemst2 fsg vbmeta vbmeta_system; do
  adb exec-out "dd if=/dev/block/by-name/$p bs=4M 2>/dev/null" > "${p}.img"
done

# 2. 流式压缩备份 super 系统大分区并生成校验和
adb exec-out "dd if=/dev/block/by-name/super bs=4M 2>/dev/null | gzip -1" > super.img.gz
shasum -a 256 *.img super.img.gz > SHA256SUMS.txt
```

### 无头接管关键配置与权限对照表

| 手机内目标路径 | 作用与关键修改项 | 必需属主 / 权限 / SELinux 上下文 |
| :--- | :--- | :--- |
| `/data/misc/adb/adb_keys` | 写入 `~/.android/adbkey.pub` 绕过授权弹窗 | `1000:2000` / `640` / `u:object_r:adb_keys_file:s0` |
| `/data/system/users/0/settings_global.xml` | ABX 修改：`adb_enabled=1`、`device_provisioned=1`、`stay_on_while_plugged_in=7` | `1000:1000` / `600` / `u:object_r:system_data_file:s0` |
| `/data/system/users/0/settings_secure.xml` | ABX 修改：`user_setup_complete=1` | `1000:1000` / `600` / `u:object_r:system_data_file:s0` |
| `/data/property/persistent_properties` | protobuf 追加：`persist.sys.usb.config=mtp,adb` | `0:0` / `600` / `u:object_r:property_data_file:s0` |

### 首次连上 ADB 后的必跑加固命令

```bash
# 永久关闭 7 天 ADB 密钥自动吊销，关闭锁屏并开启无线 ADB（5555 端口）
adb shell settings put global adb_allowed_connection_time 0
adb shell locksettings set-disabled true
adb tcpip 5555
```
