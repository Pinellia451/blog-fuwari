---
title: Mihomo 设置指南
published: 2025-10-05
updated: 2026-12-23
description: 记录我平时在 Android、macOS 上折腾 Mihomo 的配置推送、内核托管方式，以及一次 macOS TUN 模式与 DNS 劫持失效的完整排查。
tags: [mihomo, proxy, clash, env-setup]
category: 环境与系统
draft: false
device: Windows
---

平时跨设备折腾 Mihomo 时攒下了一些零散但高频的实操记录，涵盖 Android 推送配置、macOS 直接托管内核，以及一次让我排查了半天的 macOS TUN + DNS 故障，趁着有空整理成一篇方便回头查阅。

## Android：用 ADB 推送配置

在电脑上改完规则模块后，如果懒得在手机上倒腾文件传输，直接用 `adb push` 把新配置推到 Mihomo 的 Android 配置目录最省事：

```shell
adb push "$HOME/Downloads/TT/Clash配置.yaml" /sdcard/Android/Clash
```

## macOS：直接用 LaunchDaemons 跑 Mihomo 内核

macOS 版的 Clash Verge Rev 在我这台设备上跑得不太稳，后来索性绕开 GUI 客户端，直接把 Mihomo 内核做成 `LaunchDaemons` 系统服务放后台跑。部署和日常启停常用到的几条命令都记在这里：

```shell
macOS sudo mv mihomo.plist /Library/LaunchDaemons
# 加载服务
sudo launchctl load /Library/LaunchDaemons/mihomo.plist
# 查看服务
sudo launchctl list | grep mihomo
# 卸载停止服务
sudo launchctl unload /Library/LaunchDaemons/mihomo.plist

# 启动服务
sudo launchctl start mihomo
# 停止服务
sudo launchctl stop mihomo


```

## macOS TUN 与 DNS 排查复盘

> 记录日期：2026-08-12

那次在 macOS 上开 Mihomo TUN 模式时，遇到了一个挺诡异的现象：抖音、百度这类国内网站明显卡顿，Google 直接打不开；但只要关掉 TUN，国内站立马顺滑，而手动挂上系统 SOCKS 代理后 Google 又能正常访问。

### 排错过程

一开始我怀疑是代理节点或分流规则出了岔子，但测完发现压根不是这回事——哪怕把模式切到全局 `DIRECT`，所有流量依然得经过 TUN 的入站协议栈，只要 TUN 路径本身有异常，连接照样受影响。

顺着 TUN 协议栈的思路，我挨个调了一轮参数：把 `stack` 从 `gvisor` 换成 `system`、删掉配置里无效的 `device: wlan9`、关掉 `strict-route` 和 IPv6，还把 MTU 降到了 1380。一通折腾下来，Google 还是打不开。

### 定位根因

最后顺着 DNS 解析链路查下去，才算真正抓到元凶：**macOS 的局域网 DNS 请求根本没被 Mihomo 劫持到**。

来看当时生效的核心配置片段：

```yaml
tun:
  enable: true
  stack: system
  auto-route: true
  auto-detect-interface: false
  dns-hijack:
    - any:53
    - tcp://any:53
  strict-route: false
  mtu: 1380
  route-exclude-address:
    - 192.168.0.0/16
    - fc00::/7

interface-name: en0
ipv6: false
```

问题就出在路由排除和系统 DNS 的“撞车”上：macOS 当时的系统 DNS 指向局域网路由器（例如 `192.168.x.1`），而 `route-exclude-address` 又把整个 `192.168.0.0/16` 给排除了。结果发往路由器 53 端口的 DNS 查询压根不会拐进 TUN 网卡，`dns-hijack` 自然形同虚设。

雪上加霜的是，路由器当时给 `www.google.com` 返回的是一个错误的公网地址，而 Mihomo 自己的 DNS 返回的才是正常的 Fake-IP（`198.18.x.x`）。这也顺带解释了为什么之前切系统 SOCKS 代理就能上 Google——走显式 SOCKS 代理时，域名会直接交给 Mihomo 去解析，绕开了系统那套查路由器的逻辑。

### 解决方法与验证

搞清原理后，解法就很干脆了：把 macOS Wi-Fi 的普通 DNS 改成公网 DNS（不再落在 `192.168.0.0/16` 里），这样 53 端口的查询流量就会乖乖进入 TUN，交给 Mihomo 的 `dns-hijack` 接管，改完顺手清一下本地 DNS 缓存：

```shell
sudo networksetup -setdnsservers Wi-Fi 223.5.5.5 119.29.29.29
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

接着跑一条解析测试验明正身：

```shell
dscacheutil -q host -a name www.google.com
```

在开启 Fake-IP TUN 的情况下，如果返回的是 `198.18.x.x` 而不是之前路由器给的错误公网 IP，就说明劫持已经生效了。

### 顺带确认：改普通 DNS 会弄坏 AirDrop 或局域网发现吗？

动手前我也担心过改了系统 DNS 会不会把 Bonjour/mDNS 搞挂，实测下来完全不用慌。mDNS 走的是 UDP 5353 端口和组播地址 `224.0.0.251`/`FF02::FB`，跟走 53 端口的普通 DNS 是两条路，所以 `.local` 设备发现、AirPlay、AirDrop 和 Bonjour 打印机全都能正常用。

唯一可能受影响的，只是那些依赖路由器普通 DNS 提供的 `nas`、`router.lan` 这类内部域名（而非 `设备名.local`）。如果你还是不放心，直接跑一句 `dns-sd -G v4v6 设备名.local` 测一下 mDNS 就清楚了。

## 踩坑记录：`fallback` 策略组顺手写了 `proxies: [REJECT]`

写策略组模板时我还踩过一个特别阴间的坑：给走 `use:`（订阅提供者）或 `include-all: true` 的自动分组兜底时，为了怕节点列表为空直接报错，顺手留了一行 `proxies: [REJECT]`。组类型是 `select` 的时候相安无事，可一旦改成 `fallback`，整个分组立马断网。

回头看原理其实就两条规则撞一起了：

1. 同一个策略组里，静态写死的 `proxies:` 顺序**永远排在 `use:` / `include-all` 动态拉进来的节点前面**；
2. 内置策略 `REJECT` 永远被内核当成“存活可用”。

所以 `type: fallback` 从头往后挑第一个可用节点时，压根轮不到后面的机场节点，上来就锁死在排第一的 `REJECT` 上，面板里看着一切正常，流量却全被拒掉了。

解法也很干脆：把 `fallback`（以及所有靠 `use:` / `include-all` 动态拉节点的测速/故障转移组）里的 `proxies: [REJECT]` 直接删掉，只留真正参与探测的节点池就行：

```yaml
proxy-groups:
  - name: 优化自动
    type: fallback
    use:
      - my-provider
    filter: "优化"
    # 不要在这里写 proxies: [REJECT]
```

## 顺带聊聊：为什么 Mihomo / Clash Mi 重启后流量统计会清零？

不管是 macOS 上的 ClashX Meta，还是 iOS 上的 Clash Mi，底层跑的都是同一个 `mihomo` 内核。之前我也纳闷过：配置里明明把 `profile.store-selected` 和 `profile.store-fake-ip` 都打开了，怎么每次一重启内核或者切个配置，面板里的流量统计还是立马归零？

原因说穿了其实很简单：**Mihomo 内核的流量和连接统计（也就是 `/traffic`、`/connections` 接口吐出来的累计值）全攥在内存里，内核压根没提供把流量统计落盘的配置项。**

- `cache.db` 里只存策略组上次选了哪个节点（`store-selected`）以及 Fake-IP 映射（`store-fake-ip`），不管流量记账；
- MetacubeXD、Zashboard 这类 WebUI 本质上就是纯前端壳子，只负责把内核当前这次运行的实时数字画出来，自己不带数据库。

所以想留住历史流量，只能靠内核外面的采集程序或者客户端 App 自己记账：

- **macOS / 桌面端**：可以在后台挂个常驻采集服务（比如 `clash-traffic-monitor`，或者自己撸个小脚本配 `launchd`），定时订阅 External Controller 的 `/traffic` 或 `/connections` 接口，把增量落进 SQLite，发现内核重启归零了就接着累加。
- **iOS（Clash Mi）**：受限于 iOS `NetworkExtension` 的内存天花板和后台回收机制，手机本地没法常驻外部采集进程，一重载配置或者后台被杀，数字就会归零。如果只是想看总流量还剩多少，直接看机场订阅带回来的 `subscription-userinfo` 最省心；要是真需要按天/按规则查历史明细，就得换那种在 App 层自带本地数据库记账的客户端（比如 Surge、Stash）。

## 相关排障记录

- [Mihomo (ClashX Meta) 与 EasyConnect 共存排障：解决“刷新后请尝试”](/posts/mihomo-easyconnect-conflict/)
- [EasyTier 与 Mihomo / Clash 共存排查](/posts/easytier-mihomo-clash-coexistence/)
