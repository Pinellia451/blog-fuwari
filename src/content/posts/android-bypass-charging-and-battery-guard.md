---
title: 把手机改造成 7×24 服务器时，怎么靠 Root 搞定旁路供电与电池保护？
published: 2027-01-01
description: 对比实测小米 13（fuxi）与红米 K30 Pro（lmi）在高通内核充电节点上的差异：为什么直接写 input_suspend=1 只是小循环泄压，如何用 night_charging=1 在小米 13 上开启准旁路供电，以及不支持真旁路的旧机型如何用 70%–80% 区间保护防止鼓包。
tags: [android, magisk, hardware, shell, troubleshooting]
category: 环境与系统
draft: false
aigc: Antigravity
device: MacBook Pro
---

> [!NOTE]
> **关联阅读**：
> - 红米 K30 Pro 完整改造系列：[（一）无屏救机](/posts/k30pro-headless-01-rescue-and-takeover/) · [（二）硬件取舍与刷机](/posts/k30pro-headless-02-hardware-and-lineageos/) · [（三）Debian 12 chroot 与守护](/posts/k30pro-headless-03-debian-chroot-server/)
> - 本文重点展开「长期插电防鼓包」的电源控制原理，覆盖**小米 13（主力桌面节点）**与**红米 K30 Pro（无头 Linux 节点）**两台真机的实测对比。

把废旧或闲置手机改造成 7×24 小时插电运行的家庭服务器、桌面常显屏或内网穿透节点时，最绕不开的一个硬件隐患就是**电池长期满电浮充鼓包**。

最理想的方案当然是“**旁路供电（Bypass Charging）**”——插着 USB 线时，由充电器直接给主板供电，电池既不充电也不放电（电流接近 `0 mA`），既充当物理 UPS 防掉电，又彻底零循环、不发热。

但在实际折腾 **小米 13（`fuxi`）** 和 **红米 K30 Pro（`lmi`）** 这两台不同代际的高通骁龙机器时，我发现不同内核对充电节点的支持差异非常大。本篇把两台机器的节点实测结论、真旁路开启方式以及 `battery-guard` 守护脚本的演进完整整理出来。

---

## 一、先分清两种“停充”的本质区别

在 Linux 内核的 `/sys/class/power_supply/` 或高通 `/sys/class/qcom-battery/` 下，很多人容易把“停充”当成“旁路供电”，但高负载下一测电流就露馅了：

| 控制方式 | USB 输入状态 | 电池端电流 | 实际效果 |
| :--- | :--- | :--- | :--- |
| **`input_suspend=1`**（挂起输入） | `online=0`（切断取电） | **正数放电**（如 `+200~980 mA`） | **不是旁路**：手机完全靠电池供电，掉电到阈值再充，会走小循环，但能安全防满电鼓包 |
| **真/准旁路节点**（如 `night_charging=1`） | `online=1`（正常取电） | **接近 `0 mA`**（仅微弱波动） | **真旁路**：主板功耗全由 USB 承担，电池电压不升、零循环、发热最低 |

---

## 二、两台高通机器的真机实测对比

为了排除“100% 满电状态下本来就不充电”的干扰，以下测试全部在 **70%–75% 非满电区间 + 多核 CPU 满载** 下进行采样。

### 2.1 小米 13（骁龙 8 Gen 2 / `qcom-battery` 驱动）：支持准旁路

小米 13 在 `/sys/class/qcom-battery/` 下同时暴露了 `input_suspend` 与 `night_charging` 两个节点。在 `73%` 电量、开启 4 核 CPU 满载的实测中：

- **开启 `input_suspend=1` 时**：`usb/online=0`、`iusb=0 mA`，电池以 `+207 mA` 放电；
- **开启 `night_charging=1` + `input_suspend=0` 时**：
  - `usb/online=1`，USB 端持续提供 **`1397 mA`** 给主板跑满载；
  - 电池端电流仅为 **`-17 ~ -57 mA`**（几乎零充放，电池电压不仅没涨反而从 `4.071 V` 微降至 `4.066 V`）。

**结论**：小米 13 的 `night_charging=1` 在非满电高负载下，确实能把绝大部分主板供电交给 USB 承担，实现极佳的准旁路效果。

### 2.2 红米 K30 Pro（骁龙 865 / `smb5` 驱动）：仅支持区间保护

K30 Pro 上没有 `night_charging` 节点，但在 `/sys/class/power_supply/battery/` 下存在 `input_suspend` 和 `battery_charging_enabled`。实测在 `75%` 电量、4 核负载下写入 `battery_charging_enabled=0`（同时 `input_suspend=0`）：

- 虽然 `usb/online=1`，但 USB 输入电流跌到了 **`80 mA`**，电池端反而以 **`+942 ~ +981 mA`** 大电流放电——也就是说在这代老芯片驱动上，关闭电池充电通路并不会把主板切换成纯 USB 直供，效果和 `input_suspend=1` 一样。

**结论**：对于 K30 Pro 这类不支持真旁路的老机型，老老实实使用 `input_suspend=1` 配合 **70%–80% 区间充放电保护**（把电量稳在最健康的 3.85V~4.1V 区间）是最稳妥的防鼓包方案。

---

## 三、落地方案：`battery-guard` 统一守护架构

基于上述实测差异，我用同一套轻量 Shell 守护框架（30 秒轮询、单实例 PID 锁、512 KB 日志轮转、退出自动恢复充电），分别给两台机器配好了最适合它们的策略：

1. **核心状态机**：
   - **高于 `80%`**：用 `input_suspend=1` 切断 USB 进电，让电池自然泄压到 `80%`；
   - **`70%–80%` 保持段**：
     - **小米 13** 切换为 **`night_charging=1, input_suspend=0`**，让 USB 直供主板、电池进入近乎零电流的旁路待命；
     - **K30 Pro** 保持 **`input_suspend=1`**，缓慢消耗至 `70%`；
   - **低于 `70%`**：恢复正常充电直至 `80%`；
   - **双保险兜底**：电池温度 **`≥ 43.0°C`** 强制 `input_suspend=1` 断流降温（降至 `≤ 39.0°C` 恢复）；电量 **`≤ 15%`** 无论处于何种状态强制恢复充电。

---

## 四、疑难问题与解决方案

### 问题 1：为什么不能在 100% 满电时测旁路节点？

- **原因**：锂电池在 100% 满电状态下，充电 IC 本身就会进入截止状态（电流天然接近 `0 mA`），此时写入任何限制节点看起来都像“不充电了”，极易误判。**正确测法**：必须先让电量降到 `80%` 以下（比如 `73%`），再人为拉起 CPU 负载（例如 4 个 `yes >/dev/null`），同时盯着 `usb/input_current_now` 和 `battery/current_now` 两个电流值，才能一眼看出到底是 USB 在供电还是电池在放电。

### 问题 2：如何防止脚本异常退出后手机彻底充不上电？

- **解法**：在守护脚本中注册 `trap cleanup EXIT HUP INT TERM` 信号捕获——只要脚本被手动停掉或系统关机退出，会立刻将 `input_suspend` 复位为 `0`（以及小米 13 的 `night_charging` 复位为 `0`），保证手机恢复原生正常充电行为。

---

## 五、小结

- **支持真/准旁路的新机型（如小米 13）**：在 70%–80% 保持段优先用 `night_charging=1` 走 USB 直供，彻底免去电池充放循环；
- **不支持真旁路的旧机型（如红米 K30 Pro）**：用 `input_suspend=1` 把电量牢牢锁在 70%–80% 健康区间，配合 43°C 超温断充，一样可以安全 7×24 插电运行，完全不用担心鼓包。

---

## 附：常用命令与参考清单

### 10 秒快速自测手头机器是否支持真旁路（需 Root）

```sh
# 在电量 <80% 时执行，观察 usb 输入电流与电池电流变化
B=/sys/class/power_supply/battery
U=/sys/class/power_supply/usb
# 若有 /sys/class/qcom-battery/night_charging 则写入 1 测试
echo 1 > /sys/class/qcom-battery/night_charging
for i in 1 2 3; do
  sleep 3
  echo "usb_on=$(cat $U/online) iusb=$(cat $U/input_current_now 2>/dev/null) ibat=$(cat $B/current_now) status=$(cat $B/status)"
done
echo 0 > /sys/class/qcom-battery/night_charging
```

### 小米 13 准旁路模式核心状态切换逻辑（`/data/adb/battery-guard/guard.sh` 片段）

```sh
if [ "$thermal_hold" = 1 ]; then
    wanted_suspend=1; wanted_night=0; state=thermal_hold
elif [ "$capacity" -gt 80 ]; then
    wanted_suspend=1; wanted_night=0; state=high_charge_discharge
elif [ "$limit_hold" = 1 ]; then
    wanted_suspend=0; wanted_night=1; state=bypass_hold
else
    wanted_suspend=0; wanted_night=0; state=charge
fi
```
