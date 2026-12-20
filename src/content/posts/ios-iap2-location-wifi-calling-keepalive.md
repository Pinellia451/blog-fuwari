---
title: macOS 用 iAP2 模拟外接 GPS：零残留激活 Apple Watch 功能与拉起英国卡 Wi-Fi Calling 保号
published: 2026-12-20
description: 记录在 macOS 上使用 accessory-location 通过 USB iAP2 模拟外接 GPS 修改 iPhone 定位的完整实践：包含自包含归档脚本、排查手机代理导致 Result Number 3 报错的真正根因、激活 Apple Watch 地区健康功能，以及配合英国坐标拉起 Wi-Fi Calling 发短信保号与收尾恢复流程。
tags: [ios, macos, apple-watch, wifi-calling, iap2, esim]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

不管是想在国内给国行/外版 **Apple Watch** 激活受地区限制的健康功能（如睡眠呼吸暂停通知、高血压通知、ECG 等），还是想在无漫游信号时给**英国手机卡（eSIM / 实体卡）拉起 Wi-Fi Calling 发短信保号**，很多时候都会卡在同一个前提上：**怎么让 iPhone 在不越狱、不装流氓软件、不留系统残留的前提下，稳定且可信地“身处目标地区”？**

传统修改 iTunes 备份或者依赖开发者模式的方案，要么操作繁琐、有改坏备份的风险，要么每次系统大升级都要重新折腾。相比之下，利用苹果原生的 **iAP2（Intelligent Accessory Protocol 2）外接配件协议**，在 Mac 上通过 USB 模拟一个车载 GPS 或外置定位配件给 iPhone 喂 NMEA 坐标，是一条非常干净的路线：

- **iOS 端零残留**：不需要越狱、不装 App、不装描述文件、不改系统文件。断开 USB 后即刻结束外接定位会话。
- **可信度高**：在系统层面等同于外接车载导航提供的硬件 GPS，能直接绕过很多针对系统软件或 VoWiFi 的地区定位校验。

这篇文章记录我使用开源项目 [`aur3l14no/accessory-location`](https://github.com/aur3l14no/accessory-location) 从环境搭建、自包含归档、排查 `Result Number 3` 报错，到**英国卡拉起 Wi-Fi Calling 保号**与 **Apple Watch 功能激活**的完整实战笔记。

---

## 一、原理简析与同类项目对比

### 1. 有效期与残留分析
- **工具本身是会话级的**：按 `Ctrl-C` 退出或拔掉 USB 线，外接定位就立即停止。
- **激活一次健康功能是否需要定期激活？**
  一旦成功在「健康」App 里点亮 Apple Watch 的某项地区功能，配置会写入账号和手表记录中，**通常长期有效，不需要定期续期**（除非日后手表抹除重置、换新机配对，或极少数跨大版本系统更新触发地区重验）。
- **如果是用于英国卡定期保号**：则是每次需要发短信保号时连一次电脑，用完即退。

### 2. 和 `D1ngtalk/iap2loc` 通用吗？
GitHub 上还有一个很火的跨平台项目 [`D1ngtalk/iap2loc`](https://github.com/D1ngtalk/iap2loc)，两者的关系如下：

| 对比维度 | `aur3l14no/accessory-location` | `D1ngtalk/iap2loc` |
| --- | --- | --- |
| **底层原理** | USB iAP2 模拟外接 GPS，发 GGA/RMC NMEA 坐标 | 同样走 iAP2 + NMEA，实现思路同源 |
| **MFi 凭据** | `certificate.p7b` + `identity.pk8` | **完全通用**，同一套文件直接放入 `./identity` 即可 |
| **交互与功能** | 极简命令行 + macOS `local-only.sb` 断网沙盒 | 带本地 Web 地图选点（支持 WGS-84 / GCJ-02 纠偏）、轨迹、抖动、跨平台客户端 |
| **适用场景** | 偶尔切区、追求代码极简与纯本地断网审计 | 高频改定位、地图随手点选或无电脑移动端使用 |

> 如果只是偶尔激活手表或隔几个月给英国卡保一次号，用极简且自带断网沙盒的 `accessory-location` 归档脚本已经非常趁手。

---

## 二、本地环境搭建与自包含归档

为了避免凭据散落在系统 `~/Library/Application Support/` 目录里不好管理，我把项目、依赖和 MFi 凭据全部收口到了同一个本地归档目录（例如 `~/applewatch`）中。

### 1. 克隆项目并同步依赖
需要 macOS、Python 3.11+ 和 `uv`：

```bash
mkdir -p ~/applewatch && cd ~/applewatch
git clone https://github.com/aur3l14no/accessory-location.git
cd accessory-location
uv sync --locked
```

### 2. 提取并归档 MFi 实验性凭据
iOS 校验 iAP2 配件需要 MFi-v3 证书（`.p7b`）与私钥（`.pk8`）。项目自带了从 DiPlay v0.2.7 APK 提取测试凭据的脚本（带 SHA-256 校验，仅提取两个文件，不会安装 APK）：

```bash
uv run python tools/import_diplay_identity.py --download
```

默认它会把凭据保存到 `~/Library/Application Support/accessory-location/identity/`。为了做到**单目录自包含、零外部残留**，可以将其直接迁入 git 仓库外的 `~/applewatch/identity/`，并保留最小权限，再清理外部目录与全局缓存：

```bash
mv ~/Library/Application\ Support/accessory-location/identity ~/applewatch/identity
chmod 700 ~/applewatch/identity
chmod 600 ~/applewatch/identity/certificate.p7b ~/applewatch/identity/identity.pk8
rm -rf ~/Library/Application\ Support/accessory-location
uv cache clean
```

### 3. 封装一键启动脚本 `run_hk.sh`
在 `~/applewatch/run_hk.sh` 写入如下脚本并赋予执行权限（`chmod +x run_hk.sh`），支持传入 `[纬度] [经度] [持续秒数]`：

```bash
#!/usr/bin/env bash
set -euo pipefail

DIR="$(cd "$(dirname "$0")" && pwd)"
export ACCESSORY_MFI_CERT_FILE="$DIR/identity/certificate.p7b"
export ACCESSORY_MFI_KEY_FILE="$DIR/identity/identity.pk8"

LAT="${1:-22.2819}"
LON="${2:-114.1589}"
DURATION="${3:-300}"

cd "$DIR/accessory-location"
exec /usr/bin/sandbox-exec -f tools/local-only.sb \
  uv run --no-sync accessory-location send --transport usb \
  --auth-helper tools/local_mfi_v3_helper.py \
  --latitude "$LAT" --longitude "$LON" --duration "$DURATION"
```

这样既能用 `--no-sync` 离线秒启，又通过 macOS 原生的 `tools/local-only.sb` 彻底封死了定位发送器的外网访问，只保留本地 USB 通信所需的 Unix Socket。

---

## 三、避坑实录：`ConnectionFailedError: Result Number 3` 的真正根因

在多次连接时，我遇到了一个非常典型的报错——脚本已经识别到了设备（`{"event": "device_connected", "transport": "usb"}`），但紧接着就断开：

```json
{"event": "error", "type": "ConnectionFailedError", "detail": "got an error message: {'MessageType': 'Result', 'Number': 3}"}
```

哪怕对比测试基础的 `com.apple.mobile.heartbeat` 服务，同样报 `Result Number 3`；换了好几根数据线、甚至取消信任重配对依然无效。

**最终排查出的真正元凶：iPhone 上开启着代理 / VPN！**

当手机端开着代理或 VPN 时，它会拦截或接管 iOS 本地的端口路由，导致 `usbmuxd` 无法正常把端口转发到设备上的 `lockdownd` / `carkit.service`。**只要把手机本机的代理 / VPN 关掉，重新运行脚本立刻秒通**，终端顺利输出握手成功事件：

```json
{"event": "device_connected", "transport": "usb"}
{"event": "link_ready", "control_session": 1}
{"event": "identification_accepted"}
{"event": "authentication_succeeded"}
```

> **排查优先级建议**：
> 1. **先关闭手机本机 VPN / 代理**（最核心）；
> 2. 保持 iPhone **解锁亮屏**，确保弹窗已点「信任此电脑」；
> 3. 确认使用的是支持完整数据传输的 USB 数据线（劣质/仅充电线同样会报错）；
> 4. 如曾反复插拔或取消配对导致守护进程卡死，可在 Mac 执行 `sudo killall usbmuxd` 后重插。

---

## 四、实战一：配合英国坐标拉起 Wi-Fi Calling 保号

### 为什么这套组合非常有效？
1. **绕过 VoWiFi 的本地位置/合规封锁**：很多英国运营商及 iOS 在建立 `ePDG`（IPSec）隧道注册 Wi-Fi Calling 时会参考设备 GPS 位置，身处中国大陆时常被直接拒绝注册。通过 iAP2 注入英国坐标（如 `51.1227, -0.1283`），系统在底层会认为设备位于英国本土。
2. **避免手机代理与 IPSec 的冲突**：由于要求**关闭手机本机代理**，改为通过路由器/旁路由提供英国出口（确保放行 UDP 500 / 4500），既让 USB `usbmuxd` 顺利打通，也让系统原生的 Wi-Fi Calling IPSec 隧道稳定建立。
3. **本土计费、低成本闭环**：拉起 Wi-Fi Calling 后，发送短信按英国本土资费结算（而非昂贵的国际漫游），直接给自己发短信即可同时完成有效出站计费与双向收发验证。

### 完整操作流程

1. **准备网络与手机状态**
   - **关闭手机本机 VPN / 代理**。
   - 开启手机 **飞行模式**（屏蔽国内 MCC 460 基站信息）。
   - 手动打开 **Wi-Fi**，连接已配置好英国出口且支持 UDP 500 / 4500 的路由器或旁路由 Wi-Fi。
2. **连接 Mac 并注入英国定位**
   - 用数据线连接 iPhone 和 Mac，保持解锁亮屏。
   - 运行脚本注入英国坐标（`51.1227, -0.1283`，无需 `sudo`）：
     ```bash
     ./run_hk.sh 51.1227 -0.1283 300
     ```
   - 终端出现 `authentication_succeeded` 后，打开 iPhone 上的 **Apple 地图**点定位图标刷新。
   - *如果蓝点没动*：保持脚本运行且不要拔线，去「**设置 → 隐私与安全性 → 定位服务**」关闭约 10 秒再重新打开，回地图刷新即可切到英国。
3. **拉起 Wi-Fi Calling**
   - 确认「**设置 → 蜂窝网络 → 对应英国号码 → Wi-Fi 通话**」处于开启状态。
   - 等待状态栏或控制中心出现运营商的 **Wi-Fi Calling** 标识。
4. **执行保号动作**
   - 确认 Wi-Fi Calling 拉起后，**直接发一条短信给这张保号的英国卡本身**（自己给自己发短信：触发本土计费出站记录，同时收到回信即可确认链路正常）。
5. **收尾恢复（重要顺序）**
   - 确认短信收发完成后，在终端按 `Ctrl-C` 退出，**拔掉 USB 数据线**；
   - **先把手机上的「定位服务」和「Wi-Fi」关掉**；
   - **再把「飞行模式」关掉**（恢复正常蜂窝网络）；
   - **最后重新打开「定位服务」**，即可干净恢复真实定位。

---

## 五、实战二：激活 Apple Watch 地区限制健康功能备忘

如果是为了给 Apple Watch 开通中国香港等地区支持的功能（如睡眠呼吸暂停通知、高血压通知、ECG 等），流程基本一致：

1. 直接不带参数运行 `./run_hk.sh`（默认香港中环 `22.2819, 114.1589`）。
2. 关闭手机本机代理，开启 **飞行模式 + 蓝牙 + 香港出口 Wi-Fi**，并在 Apple 地图确认蓝点已切到香港。
3. 打开 iPhone「**健康**」App 对应项目完成设置。
   - **避坑提醒**：在设置睡眠呼吸暂停或高血压通知时，系统通常会询问「是否曾被医生诊断患有……」，**务必选「否」**，否则会被系统出于医疗合规考量永久禁用该筛查功能。
4. 开通完成后按同样的收尾顺序（`Ctrl-C` → 拔线 → 关定位和 Wi-Fi → 关飞行模式 → 重新打开定位）恢复即可。
