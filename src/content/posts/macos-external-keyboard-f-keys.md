---
title: macOS 外接机械键盘 F1–F12 强制变多媒体键？只针对单把键盘的无痛修复
published: 2026-12-14
description: 排查 macOS 外接迈从 MCHOSE G98 V2 在 Mac 模式下 F1–F12 强制触发多媒体键且无视系统 fnState 设置的原因，整理不装常驻软件、不影响内置键盘与其他设备的精准修复方案。
tags: [macos, keyboard, mchose, hid, env-setup]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

给 MacBook Pro 外接机械键盘时，最容易让人抓狂的一件事就是：**明明只想按一下 `F1–F12`（比如在 IDE 里调试、在终端里用快捷键），结果键盘直接给你调了屏幕亮度、唤出了调度中心、改了音量**——必须捏着 `Fn + F1–F12` 才能触发标准功能键。

更麻烦的是，手头这把 **迈从 MCHOSE G98 V2** 还不能用「改系统全局设置」或者「装一堆通用重映射软件」来糊弄过去。我的核心诉求很明确：**只修当前这把外接键盘，绝对不能影响 MacBook 内置键盘和其他外设的正常行为**。

这篇就记录一下从排查根因到最终零软件落地方案的完整过程。

## 一、先查现场：为什么系统开了标准 F 键还是没用？

第一反应当然是先确认 macOS 是不是没打开「将 F1、F2 等键用作标准功能键」。直接用终端看一眼当前连接的键盘 HID 设备列表，以及 `fnState` 的当前值：

```bash
hidutil list --matching '{"DeviceUsagePage":1,"DeviceUsage":6}'
defaults read -g com.apple.keyboard.fnState
```

实测输出的关键信息如下：

```text
Services:
VendorID ProductID LocationID         UsagePage Usage RegistryID  Transport            Class                         Product                            UserClass               Built-In
0x46d    0xb015    0x30a990e6         1         6     0x100103da9 Bluetooth Low Energy AppleUserHIDEventService      M720 Triathlon                     AppleUserHIDEventDriver 0
0x0      0x0       0x11b              1         6     0x100000bb4 FIFO                 AppleHIDKeyboardEventDriverV2 Apple Internal Keyboard / Trackpad (null)                  1
0x46d    0xb35a    0xffffffff8076ac35 1         6     0x100105b84 Bluetooth Low Energy AppleUserHIDEventService      MCHOSE G98 V2                      AppleUserHIDEventDriver 0
```

而 `defaults read -g com.apple.keyboard.fnState` 返回的结果是：

```text
1
```

这就很有意思了：`fnState` 已经是 `1`（说明 macOS 系统层面确实开启了标准功能键），那为什么 `MCHOSE G98 V2` 还是在触发多媒体功能？

原因不在 macOS，而在**键盘固件自己**。为了模仿苹果原厂键盘的默认操作习惯，很多国产三模机械键盘切到 **Mac 模式** 后（手头这把的切换快捷键是 `Fn + E`），固件会在硬件层面把顶排 `F1–F12` 直接硬编码成多媒体/系统控制信号（Consumer / System Control HID 键值），反过来把标准 `F1–F12` 塞进 `Fn` 组合层里。

换句话说，**按键信号在进入 macOS 之前就已经被键盘自己改写成了「调亮度 / 调音量」**，系统设置里的 `fnState` 根本管不到它。

## 二、顺手看了下 M HUB 驱动：发现没有 Mac Fn 层

既然是键盘固件的锅，最直觉的想法当然是打开迈从官方的 **M HUB** 驱动，把 Mac 模式下的 `F1–F12` 改回标准 F 键、把多媒体放到 `Fn` 层里。

结果打开 M HUB 一看，右侧的层列表里只提供了三个可编辑层：

- `Win 默认`
- `Win Fn`
- `Win Fn2`

并没有为 Mac 模式单独开放自定义层。

不过看着 `Win 默认` 的键位图，反而一下想通了：**`Win 默认` 层里，顶排 `F1–F12` 本来就是标准的 `F1–F12`！** 切到 Win 模式后，它在 Mac 上唯一别扭的地方，只是左下角的 `Win`、`Alt` 分别占着 Mac 上 `Option (⌥)`、`Command (⌘)` 的位置而已。

> [!TIP]
> 既然 Mac 模式把 F 区改成了多媒体、却又没法在驱动里改回来，那直接留在 Win 模式把 `F1–F12` 拿回来，再单独处理左下方那两个修饰键，比在 Mac 模式里跟多媒体键硬刚干净得多。

## 三、不装常驻软件、仅针对当前键盘的两种修复方案

顺着上面这个思路，有两套完全不需要装常驻后台软件、且严格只对这把键盘生效的方案，按自己平时的使用习惯二选一即可。

### 方案一：键盘切回 Win 模式 + macOS 按设备单独互换修饰键（最推荐）

如果这把键盘**平时还要切换连接 Windows 电脑或平板**，这是最省心的做法：

1. **键盘切回 Win 模式**：在键盘上按 **`Fn + W`**（如果键盘侧边有物理系统切换拨片，直接拨到 Win 档）。此时 `F1–F12` 立即恢复为标准功能键，多媒体功能回到 `Fn + F1–F12`。
2. **在 macOS 里只针对这把键盘互换修饰键**：
   - 打开 **系统设置 → 键盘 → 键盘快捷键 → 修饰键**；
   - 在顶部「选择键盘」下拉框中，**单独选中 `MCHOSE G98 V2`**（千万别选内置键盘）；
   - 将 **Option (⌥) 键**（物理 `Alt` 键）改为 `Command`，将 **Command (⌘) 键**（物理 `Win` 键）改为 `Option`。

这样处理的好处非常明显：

- **严格设备级隔离**：MacBook 内置键盘和其他外接键盘完全不受影响；
- **零常驻软件**：不依赖 Karabiner-Elements 或任何后台守护进程，蓝牙断开重连、电脑重启后设置依然生效；
- **跨平台无痛切换**：蓝牙切回 Windows 设备时，键盘本身就是 Win 布局，不用每次来回按 `Fn + W` / `Fn + E`。

### 方案二：在 M HUB 的 `Win 默认` 层直接板载互换 `Win` 与 `Alt`

如果这把键盘**固定只给 Mac 用**，甚至连 macOS 的修饰键设置都不用动：

1. 键盘保持在 **Win 模式（`Fn + W`）**；
2. 打开 M HUB（有线或 2.4G 连接），选中 **`Win 默认`** 层，直接把左下角的 **`Win`** 键和 **`Alt`** 键互换并保存进键盘板载内存。

保存之后，这把键盘接到任意一台 Mac 上，都是「标准 `F1–F12` + 正常的 `Control / Option / Command` 顺序」，真正做到硬件层一劳永逸。

### 几种思路横向对比

顺便把软件层方案也放在一起做个对比，方便取舍：

| 方案 | 适用场景 | 是否影响其他设备 | 稳定性 / 维护成本 |
| :--- | :--- | :--- | :--- |
| **Win 模式 + macOS 修饰键按设备互换** | Mac / Windows 多设备切换 | 仅对 `MCHOSE G98 V2` 生效 | 稳定性极高，零第三方软件，重连不失效 |
| **Win 模式 + M HUB 板载互换 `Win`/`Alt`** | 长期专接 Mac 使用 | 写入键盘板载，对 Mac 无侵入 | 稳定性极高，换台 Mac 接上照样直接用 |
| **Mac 模式 + `Karabiner-Elements`** | 必须保留键盘 Mac 模式固件层 | 支持按设备勾选，可隔离 | 需常驻后台软件，部分键仍受固件限制 |
| **Mac 模式 + `hidutil` 按 VID/PID 重映射** | 不想装 GUI 软件的折腾党 | 可用 `--matching` 精准匹配设备 | 较差，蓝牙重连或休眠后易重置 |

## 四、为什么不建议留在 Mac 模式硬上软件重映射（避坑）

刚开始排查时，我也考虑过不切 Win 模式，直接用 macOS 原生的 `hidutil` 按设备 VID/PID（`VendorID: 0x46d`、`ProductID: 0xb35a`）写一套重映射把多媒体键拉回 `F1–F12`。但实际梳理下来，这条路有几个很现实的坑：

1. **部分按键根本不走系统 HID**：像 Mac 模式下的 `F5` / `F6`（调键盘背光亮度），很多机械键盘是由固件在本地直接处理、根本不向主机发送 HID 键值，软件层连事件都抓不到，自然没法映射回 `F5` / `F6`；
2. **特殊功能键映射繁琐**：`F3`（调度中心）、`F4`（启动台）在不同固件批次下，下发的可能是 Consumer Usage，也可能是组合键，逐个排查和还原非常折腾；
3. **`hidutil` 状态不持久**：即便用 `--matching '{"VendorID":0x46d,"ProductID":0xb35a}'` 精准锁定了这把蓝牙键盘，重启后映射会清空，蓝牙断开重连或系统休眠唤醒后也可能失效，还得额外写个 `LaunchAgent` 在登录时重新下发，或者用蓝牙监听脚本在重连 / 唤醒时补发。

相比之下，切回 Win 模式直接绕开固件对 F 区的劫持，显然要省事太多。

## 五、小结

遇到 Mac 外接键盘 `F1–F12` 行为不符合预期时，先用 `hidutil list` 和 `defaults read -g com.apple.keyboard.fnState` 分清到底是系统设置没开，还是键盘固件在 Mac 模式下把 F 区硬改成了多媒体键。

对于像 **迈从 MCHOSE G98 V2** 这类在 Mac 模式下锁定多媒体、又没在驱动里开放 Mac Fn 层的机械键盘，最干净、不碰其他设备的解法就是：**键盘切回 Win 模式（`Fn + W`）+ 在 macOS 修饰键里只针对该键盘互换 `Option` 和 `Command`**（或者纯 Mac 使用时直接在 M HUB 的 `Win 默认` 层里板载互换）。既保住了全套标准 `F1–F12`，也不需要任何后台常驻软件。
