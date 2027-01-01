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

手头有一台闲置很久的红米 K30 Pro（代号 `lmi`，骁龙 865，已解锁 Bootloader 并刷有 TWRP），因为屏幕和触摸彻底报废，又忘了锁屏密码，直接插电脑后 `adb devices` 只显示 `unauthorized`，成了一块彻底摸不着的“盲板”。

本篇的目标很明确：**在不拆不焊、零变砖风险的前提下，让这台无屏手机重新变成电脑可完全控制的“无头（Headless）”设备**。整体方案分为两块：先建立**避免变砖的兜底系统**，再通过**离线注入凭证与系统原生配置**打通开机自动连接的 USB / 无线 ADB 通道，最后辅以 `scrcpy` 实现电脑端投屏操作。

---

## 一、模块一：避免变砖的兜底系统

无屏设备最怕两件事：一是把底层分区刷坏救不回来；二是清空数据后失去 ADB 连接，再次陷入“屏幕看不到、电脑连不上”的死循环。

### 1.1 分区备份与校验策略

由于手机已解锁 Bootloader 且能通过实体键组合盲进 Fastboot，只要不破坏引导链，就永远拥有“重来一次”的底气。在动手清密码和改系统之前，先引导进入 TWRP（此时 Recovery 自带 Root 权限且支持免授权 ADB），通过 `adb exec-out` 流式拉取 10 个核心分区到本地并生成 `SHA256SUMS.txt`：

- **可恢复系统与启动层**：`boot`、`recovery`、`dtbo`、`vbmeta`、`vbmeta_system`，以及包含完整系统分区的 `super`（流式压缩打包为 `super.img.gz`）。
- **只备份不乱动的敏感分区**：`persist`（传感器与指纹校准）、`modemst1`、`modemst2`、`fsg`（基带与 IMEI）。

> [!CAUTION]
> **四条救砖红线**：
> 1. 绝不回锁 Bootloader，也不刷写未知来源的官方全量包覆盖掉已有的 Root 与 Recovery；
> 2. 除非明确确认基带或传感器损坏，否则**绝对不要盲目刷写 `persist`、`modemst1`、`modemst2`、`fsg`**；
> 3. 任何未经过内存试跑（`fastboot boot`）的新内核或 Recovery 镜像，不直接写入 Flash；
> 4. 每次清空 `/data` 或刷机后，必须先在 TWRP 确认连接通道初始化完毕再重启进系统。

---

## 二、模块二：突破未授权与打通开机自联 ADB

很多人在 TWRP 里把电脑公钥写进 `/data/misc/adb/adb_keys` 后，以为万事大吉；但如果顺手格式化 `/data` 清除了旧锁屏密码，重启进系统后依然会连不上。要想真正实现“上电即连”，必须同时打通下面两层。

### 2.1 公钥授权层：绕过死屏授权弹窗

Android 的 RSA 授权弹窗依赖屏幕点击，无屏状态下只能趁着处于 TWRP 模式时，直接把电脑端的 `~/.android/adbkey.pub` 写入 `/data/misc/adb/adb_keys`。

这里容易忽略的是**属主、权限与 SELinux 上下文**：`adbd` 对该文件校验极严，必须设置为 `1000:2000`（`system:shell`）、权限 `640`，并打上 `u:object_r:adb_keys_file:s0` 上下文，否则系统启动后会直接无视公钥。

### 2.2 系统配置层：离线接管 USB 枚举与开机向导

格式化 `/data` 后，手机会回到出厂初始状态——此时系统默认开启了开机向导、**关闭了 USB 调试（`adb_enabled=0`）**，且 USB 模式被锁在纯 MTP。

如果直接重启，系统只会停在“欢迎界面”且不启动 `adbd`。因此需要在首次初始化生成配置文件后，回到 TWRP 将其拉回电脑离线修补再推回手机，一次性完成四件事：
1. 开启 USB 调试（`adb_enabled=1`）并允许以 `mtp,adb` 模式枚举 USB；
2. 跳过开机向导（`device_provisioned=1`、`user_setup_complete=1`）；
3. 关闭锁屏密码验证并开启插电常亮防休眠（`stay_on_while_plugged_in=7`）；
4. 通过电脑端的 `scrcpy` 直接接管画面与键鼠，验证桌面可用。

---

## 三、疑难问题与解决方案

### 问题 1：格式化 `/data` 后，为什么塞了 Magisk 脚本还是连不上 ADB？

- **现象**：格式化 `/data` 清密码后，只把 `busybox` 放回 `/data/adb/magisk/` 并写入了 `service.d` 自启脚本，结果重启后不仅脚本没跑，电脑 `adb devices` 还是空的。
- **根因定位**：查看 `/cache/magisk.log.bak` 发现两层阻断：
  1. Magisk 初始化启动脚本时不仅依赖 `busybox`，还会校验完整环境（缺失配套二进制与 `stub.apk` 会直接报错 `cert: invalid APK format` 并中止）；
  2. 更关键的是，Android 13 的系统设置文件（`settings_global.xml`、`settings_secure.xml`）已改为 **ABX 二进制 XML** 格式，而 `persistent_properties` 则是 **protobuf** 二进制格式——它们把 USB 锁死在纯 MTP，在开机脚本运行前就阻断了 `adbd`。
- **解决方案**：
  1. 从官方 `Magisk.apk` 中提取完整的 13 个环境文件补齐 `/data/adb/magisk/`；
  2. 写一段轻量 Python 脚本直接解析并修改二进制 ABX 文件（改写 `adb_enabled`、`device_provisioned`、`user_setup_complete`、`stay_on_while_plugged_in`）和 protobuf 文件（追加 `persist.sys.usb.config=mtp,adb`），原样保留属主与 SELinux 上下文推回手机。重启后免授权 USB ADB 立刻上线。

### 问题 2：明明前一天还能连，主板断电重启后突然又变回 `unauthorized`？

- **现象**：拔电重插或者关机再开后，原本已经授权过的电脑突然连不上了。
- **根因与解法**：在 Android 11 及以上版本中，系统自带 7 天未连接自动吊销 ADB 授权的机制（无屏幕主板断电后系统时钟重置，联网经 NTP 校准跳变后极易误触发该机制），因此连上后务必执行 `settings put global adb_allowed_connection_time 0` 关闭过期限制，避免之后连不到 ADB。

---

## 附：常用命令与参考清单

### 核心分区流式备份（TWRP 环境下执行）

```bash
# 示例：备份引导与基带校准分区，super 分区流式压缩保存
for p in boot recovery dtbo persist modemst1 modemst2 fsg vbmeta vbmeta_system; do
  adb exec-out "dd if=/dev/block/by-name/$p bs=4M 2>/dev/null" > "${p}.img"
done
adb exec-out "dd if=/dev/block/by-name/super bs=4M 2>/dev/null | gzip -1" > super.img.gz
shasum -a 256 *.img super.img.gz > SHA256SUMS.txt
```

### 防失联关键配置与权限表

| 目标路径 | 关键修改项 | 必需属主 / 权限 / 上下文 |
| :--- | :--- | :--- |
| `/data/misc/adb/adb_keys` | 写入 `~/.android/adbkey.pub` | `1000:2000` / `640` / `u:object_r:adb_keys_file:s0` |
| `/data/system/users/0/settings_global.xml` | `adb_enabled=1`、`device_provisioned=1`、`stay_on_while_plugged_in=7` | `1000:1000` / `600` / `u:object_r:system_data_file:s0` |
| `/data/system/users/0/settings_secure.xml` | `user_setup_complete=1` | `1000:1000` / `600` / `u:object_r:system_data_file:s0` |
| `/data/property/persistent_properties` | 追加 `persist.sys.usb.config=mtp,adb` | `0:0` / `600` / `u:object_r:property_data_file:s0` |

### 每次进系统后的必跑加固命令

```bash
# 永久关闭 7 天 ADB 密钥自动吊销，并关闭锁屏
adb shell settings put global adb_allowed_connection_time 0
adb shell locksettings set-disabled true
```
