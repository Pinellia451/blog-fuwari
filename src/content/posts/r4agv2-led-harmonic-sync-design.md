---
title: 小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（三）：用系统时钟主节拍，给 GPIO 指示灯做「警灯同步」仪表盘
published: 2026-12-25
description: 为小米路由器 4A 千兆版 v2（R4AGv2 / MT7621）正面两颗双色 GPIO 指示灯设计状态监控仪表盘与夜间熄灯，重点复盘为何 Linux ledtrig-timer 总存在肉眼可见的先后偏移，以及如何用 OpenWrt 内置 ucode 基于系统单调时钟主节拍实现 120/120 零误差谐波同步。
tags: [openwrt, r4agv2, led, ucode, embedded, hardware]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

> [!NOTE]
> **小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造系列导航**
> - **第一篇**：[小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（一）：16MB 闪存 + 128MB 内存架构选型与边界分析](/posts/r4agv2-openwrt-mihomo-architecture/)
> - **第二篇**：[小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（二）：Docker 定制 OpenWrt 24.10、Breed 刷写与低内存调优实录](/posts/r4agv2-openwrt-mihomo-build-and-tuning/)
> - **第三篇（本文）**：小米路由器 4A 千兆版 v2（R4AGv2）极简代理改造（三）：用系统时钟主节拍，给 GPIO 指示灯做「警灯同步」仪表盘

既然砍掉了 LuCI 网页后台，路由器正面的两颗双色指示灯（`blue:status` / `yellow:status` 和 `blue:wan` / `yellow:wan`）就成了最直观的状态窗口。本文记录如何把这两颗普通的 GPIO 开关灯，改造成带校园网掉线告警、夜间自动熄灯以及「逐步同步齐闪」的桌面小仪表盘。

---

## 一、双灯语义设计与「校园网认证误报」避坑

两颗灯分别对应代理与上游网络，配合北京时间（`CST-8`）夜间自动熄灯：

- **左灯（系统灯 `status` — 监控 `mihomo` 与可用内存）**：
  - **蓝灯舒缓慢闪（亮 1.8s / 灭 1.2s）**：`mihomo` `9090` 接口响应正常，且 `/proc/meminfo` 中 `MemAvailable >= 12 MB`
  - **黄灯慢闪（`1500ms` 周期）**：`mihomo` 卡死无响应或可用内存低于 12 MB
- **右灯（网络灯 `wan` — 监控中继链路与校园网认证）**：
  - **蓝灯舒缓慢闪（亮 1.8s / 灭 1.2s）**：`wwan` / `wan` 在线且外网连通性校验通过
  - **黄灯快闪（`750ms` 周期）**：连着上游 Wi-Fi 但外网不通（常见于**校园网掉登录认证**，不用掏手机排查，抬头看灯就知道）
  - **熄灭**：上游未连接
- **宿舍夜间自动熄灯**：每天 **01:00 ~ 08:00** 四颗灯全部自动熄灭。

### 避坑：外网检测不要只测海外端点
最初检测外网用的是 `http://connect.rom.miui.com/generate_204` 和 `http://detectportal.firefox.com/success.txt`，实际使用中很快发现两个问题：
1. OpenWrt 自带的 `uclient-fetch` 对 `204 No Content` 返回非零退出码（`rc=4`），直接判真会误报；
2. 海外 `detectportal.firefox.com` 国内直连偶发抖动超过 3 秒，会导致右灯频繁误闪黄灯。

最终改成 **优先请求国内节点 `http://www.msftconnecttest.com/connecttest.txt`（严格校验返回值等于 `"Microsoft Connect Test"`，超时 4s）+ `detectportal.firefox.com` 兜底**，彻底消除了误报。

---

## 二、谐波节拍设计：让快闪与慢闪也能对齐

因为这两颗是普通 GPIO 开关灯（没有硬件 PWM，做不了渐变呼吸），用 `1.8s 亮 / 1.2s 灭` 的舒缓慢闪替代原本高频爆闪的 `netdev` 触发器。

更重要的是，为了实现「状态不同步时快慢灯也能在周期内对齐」，我把所有状态的周期设计成 **严格整数倍谐波（最小公倍数 3000ms）**：

| 状态 | 周期 `T` | 亮 / 灭 | 谐波倍率 |
| :--- | :--- | :--- | :--- |
| **正常蓝灯（左/右）** | `3000 ms` | `1800 ms / 1200 ms` | **1 倍拍** |
| **左黄告警** | `1500 ms` | `750 ms / 750 ms` | **2 倍拍**（每 2 拍与主拍对齐） |
| **右黄告警** | `750 ms` | `375 ms / 375 ms` | **4 倍拍**（每 4 拍与主拍对齐） |

---

## 三、为什么 Linux `ledtrig-timer` 总有肉眼可见的先后？

最开始我想省去常驻进程，直接用用户态脚本对齐相位后交给 Linux 内核自带的 `trigger=timer`。结果实测采样后发现，**内核 `timer` 几乎不可能让两颗独立的 GPIO 灯真正同步**：

1. **500ms 首拍黑箱**：向 sysfs 写入 `echo timer > trigger` 时，内核会先用默认的 `500ms / 500ms` 跑第一拍，随后写入 `delay_on` 和 `delay_off` 又会各自触发定时器重置，导致两颗灯经常一上来就错开 450ms 甚至整整 1200ms。
2. **串行 sysfs 写入延迟**：即使先 `trigger=none` 再顺序写两颗灯的 `timer`，每次打开/写入 sysfs 节点在 MIPS 上也要消耗几十毫秒，导致 `Sync match` 最高只能到 `22/24`（肉眼依然能看出 ~100ms 的一先一后）。

---

## 四、最终解法：系统单调时钟主节拍 + 阻尼靠拢（`ucode`）

与其去猜内核 `ledtrig-timer` 的异步状态机，不如换个思路：**直接规定一个由系统单调时钟单向确定的全局主节拍（`t % 3000 == 0`），两颗灯都往这个节拍上靠**。

利用 OpenWrt 24.10 原生内置的 `ucode` 写一个极轻量守护进程（`/usr/bin/led-daemon.uc` + `procd` 服务 `/etc/init.d/led-sync`）：

1. **接管驱动与句柄预打开**：启动时关闭 4 颗灯的内核 `trigger`（`none`），并预先 `fs.open()` 打开 4 个 `brightness` 文件句柄，后续切换只需 `write` + `flush`，同毫秒写入误差 **< 0.5 ms**。
2. **单向向主节拍阻尼收敛**：每颗灯维护自己相对全局主节拍 `now_ms() % T` 的相位偏移 `offset`。当状态切换产生相位差时，在每个上升沿将偏移量按阻尼系数收敛（直至归零锁定）：

```javascript
// 每个上升沿向系统主节拍 t % T == 0 单向收敛
if (beat_idx > st.last_beat) {
	st.last_beat = beat_idx;
	if (st.offset != 0) {
		let a = (st.offset < 0) ? -st.offset : st.offset;
		st.offset = (a <= 60) ? 0 : int(st.offset * 0.55);
	}
}
```

3. **边缘唤醒，稳态零开销**：守护进程计算出两颗灯下一次亮/灭切换的精确毫秒时间 `next_edge_ms`，直接 `sleep()` 到该时刻唤醒，平时占用内存仅 **~1.6 MB**，CPU 接近 **0%**。

```mermaid
sequenceDiagram
    participant Cron as "cron (每分钟 led-status.sh)"
    participant Target as "/tmp/led-target"
    participant Daemon as "ucode led-daemon.uc"
    participant Sysfs as "GPIO LEDs (pre-opened)"

    Cron->>Target: 写入目标状态 ("blue blue" / "yellow blue" / "off off")
    Daemon->>Target: 在最近一次边缘唤醒时读取新目标
    Note over Daemon: 计算相对全局时钟 t % T 的相位差 offset
    loop 4~5 个过渡节拍
        Daemon->>Sysfs: 按阻尼收敛 (offset *= 0.55) 同毫秒刷新双灯
    end
    Note over Daemon: offset 归零，锁死系统主节拍 t % 3000 == 0
```

### 实测效果：30ms 高频采样 `120 / 120`
在路由器上以 **每 30ms 采样一次、连续 120 次（覆盖完整 3.6 秒周期）** 验证 `blue:status/brightness` 与 `blue:wan/brightness` 的同步情况：

- **结果：`Sync match: 120/120`**（全程零错位）。

---

## 五、备选玩法：如果以后不怎么用代理了

如果以后这台路由器只当纯 AP 或普通中继、不再需要监控 `mihomo`，也可以随时停掉 `led-sync` 守护进程，切回内核原生的 **「心跳生命感（`heartbeat` 随 CPU 负载跳动）+ 5G 流量狂闪（`netdev`）」**：

```sh
/etc/init.d/led-sync stop && /etc/init.d/led-sync disable
sed -i '/led-status.sh/d' /etc/crontabs/root && /etc/init.d/cron restart

echo heartbeat > /sys/class/leds/blue:status/trigger
echo netdev > /sys/class/leds/blue:wan/trigger
echo phy1-sta0 > /sys/class/leds/blue:wan/device_name
echo 1 > /sys/class/leds/blue:wan/link
echo 1 > /sys/class/leds/blue:wan/rx
echo 1 > /sys/class/leds/blue:wan/tx
```

至此，这台 16MB 闪存 + 128MB 内存的 **小米路由器 4A 千兆版 v2** 从架构选型、定制固件、低内存调优到强迫症级的同步指示灯，全部折腾完毕。
