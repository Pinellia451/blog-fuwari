---
title: Mihomo (ClashX Meta) 与 EasyConnect 共存排障：解决“刷新后请尝试”
published: 2026-12-23
description: 排查 macOS 上 Mihomo (ClashX Meta) TUN + Fake-IP 模式与 EasyConnect 冲突导致“刷新后请尝试”(code 10015 / HTTP 403) 的原因，提供 fake-ip-filter 与 route-exclude-address 最小配置方案及热重载验证步骤。
tags: [mihomo, clash, easyconnect, macos, network]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

在 macOS 上开着 Mihomo（ClashX Meta）的 TUN + Fake-IP 模式，再打开校园网或公司内网的 EasyConnect 时，经常会直接卡在加载页，过一会儿甩给你一句很经典的提示：**“刷新后请尝试”**。

要是之前刚好动过代理配置里的网卡绑定，第一反应多半会怀疑是不是 `interface-name` 写歪了。我自己一开始也往那边查，结果抓了一遍日志和路由才发现，这次的锅压根不在网卡名，而是 **Fake-IP DNS 劫持**和 **TUN 路由回环**撞到了一起。

关于 Mihomo 的基础部署和 `LaunchDaemons` / TUN 劫持原理，可以先看 [Mihomo 设置指南](/posts/mihomo-config/)；如果本机同时还挂着 EasyTier 这类组网工具、多张 `utun` 网卡混在一起，也可以顺手对照 [EasyTier 与 Mihomo / Clash 共存排查](/posts/easytier-mihomo-clash-coexistence/)。

## 先翻日志：到底卡在哪一步？

EasyConnect 界面上就那一句“刷新后请尝试”，啥信息都不给，但翻一下它留在本地的两份日志，整条链路立马就清楚了：

1. **前端日志**（`~/Library/Logs/EasyConnect/EasyConnect_<user>.YYYYMMDD.log`）：
   里面会直接吐出一条很明确的错误码：
   ```text
   {"code":10015,"msg":"获取资源配置文件失败"}
   ```
2. **后台代理日志**（`/Library/Logs/Sangfor/EasyConnect/ECAgent.log`）：
   顺着往下翻 `ECAgent` 初始化和拉取配置的记录，能看到一连串 **HTTP 403**：
   ```text
   [InitECAgent] init ecagent type(1) address(vpn.example.edu.cn 443)
   [InitECAgent] init ecagent bakIP(198.18.0.18) bakPort(443)
   [FetchFromVPN] http response is error,status(403)
   [GetConfig][Agent] get config error 1 / 2
   ```

盯住日志里那个 `bakIP(198.18.0.18)`——`198.18.0.0/15` 正是 Mihomo 用来分 Fake-IP 的保留网段，线索到这儿基本就藏不住了。

## 问题出在哪两层？

把上面的日志和路由串起来，其实就是两层问题叠在了一起：

1. **Fake-IP 把 `Host` 请求头弄脏了，服务端直接回 403**
   开了 `tun.dns-hijack` + `dns.enhanced-mode: fake-ip` 之后，只要没把 VPN 网关域名放进 `fake-ip-filter`，本机去查 `vpn.example.edu.cn` 拿到的就是 `198.18.0.18` 这种假 IP。
   `ECAgent` 去 VPN 服务端拉证书和配置时，会把解析出来的 IP 直接塞进 HTTP 请求的 `Host` 头（或者干脆按 IP 直连）。服务端一校验，发现 `Host` 既不是域名也不是自己的真实 IP，直接拒之门外丢回 `403 Forbidden`。拿 `curl` 测一下就能复现这个区别：
   - `Host: vpn.example.edu.cn` → `200 OK`
   - `Host: 203.0.113.10`（真实服务器 IP）→ `200 OK`
   - `Host: 198.18.0.18`（Fake-IP）→ **`403 Forbidden`**
2. **VPN 外层隧道流量还会被 TUN 顺手拐走**
   就算 DNS 已经拿到真实 IP，如果 `tun.route-exclude-address` 里没把 VPN 网关的公网 IP 排除掉，EasyConnect 建立 SSL VPN 隧道时的外层连接照样会被 `auto-route` 拽进 Mihomo 的 `utun` 网卡，轻则绕远掉速，重则握手直接抽风。

> [!TIP]
> **开着 Fake-IP 怎么查 VPN 网关的真实 IP？**
> 直接在终端跑 `dig +short vpn.example.edu.cn` 会被 `dns-hijack` 半路截胡，拿到的还是 `198.18.x.x`。最省事的办法是直接拿 `curl` 调一下公共 DoH 接口，绕开系统 53 端口劫持：
> ```shell
> curl -s "https://dns.alidns.com/resolve?name=vpn.example.edu.cn&type=A"
> ```
> 或者嫌麻烦，临时把 ClashX Meta 的 TUN 模式关一下，再跑 `dig +short vpn.example.edu.cn` 或 `dscacheutil -q host -a name vpn.example.edu.cn`，一样能拿到真实的 A 记录。

## 最小改动：配置里各加一行

假设上面查出来的 VPN 网关域名是 `vpn.example.edu.cn`，真实公网 IP 是 `203.0.113.10`。打开 Mihomo 配置文件（比如 `~/.config/clash.meta/config.yaml`），在 `tun` 和 `dns` 两段下面各补一行就够了：

```yaml
tun:
  enable: true
  # ... 其他原有配置保持不变 ...
  route-exclude-address:
    - 192.168.0.0/16
    - 10.0.0.0/8
    - 203.0.113.10/32   # 替换为你的 <vpn-server-ip>/32，避免外层隧道流量进 TUN
    - fc00::/7

dns:
  enable: true
  enhanced-mode: fake-ip
  # ... 其他原有配置保持不变 ...
  fake-ip-filter:
    - "vpn.example.edu.cn"   # 放行 VPN 网关域名，避免 Fake-IP 触发服务端 403
```

> [!NOTE]
> 如果你们学校或单位的 VPN 不止一个域名，或者背后挂了多个负载均衡节点，域名那边直接写成通配符（比如 `"*.example.edu.cn"`），把解析出来的所有服务端 IP（或对应网段）一并填进 `route-exclude-address` 就稳了。

## 校验一下，再热重载

改完配置别急着硬重启客户端，先用内核自带的 `-t` 验一下语法和规则，确认没写错再调 External Controller API 热重载，省事很多。

### 1. 先跑内核校验

直接拿 ClashX Meta 内置的内核二进制来测（如果你是自己独立装的 `mihomo`，把前面的路径直接换成 `mihomo` 就行）：

```shell
"$HOME/Library/Application Support/com.metacubex.ClashX.meta/.private_core/com.metacubex.ClashX.ProxyConfigHelper.meta" \
  -d ~/.config/clash.meta/ \
  -f ~/.config/clash.meta/config.yaml \
  -t
```

末尾冒出 `configuration file ... test is successful`，就说明配置没毛病。

### 2. 调 API 热重载

往本地控制器端口（默认 `127.0.0.1:9090`；如果设了 `secret`，记得补上 `-H "Authorization: Bearer <your-secret>"`）发个 `PUT` 请求：

```shell
curl -s -i -X PUT "http://127.0.0.1:9090/configs?force=true" \
  -H "Content-Type: application/json" \
  -d "{\"path\":\"$HOME/.config/clash.meta/config.yaml\"}"
```

看到返回 `HTTP/1.1 204 No Content`，热重载就算生效了。

## 顺手验证三件事

重载完别光凭感觉，按下面三步确认一遍 DNS 和路由确实绕开了劫持：

1. **看 DNS 有没有恢复真实 IP**：
   ```shell
   dig +short vpn.example.edu.cn
   ```
   正常应该直接吐出真实 IP（比如 `203.0.113.10`），不再是 `198.18.x.x`。要是系统还死抱着旧缓存不放，顺手清一下：
   ```shell
   sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder
   ```
2. **看路由出口是不是走的物理网卡**：
   ```shell
   route -n get 203.0.113.10
   ```
   确认输出里的 `interface` 是物理网卡（比如 `en0`），而不是 Mihomo 的虚拟网卡（比如 `utun10`）。
3. **重开 EasyConnect**：
   因为 `ECAgent` 进程里可能还攥着上次缓存的 `bakIP`，直接点界面刷新未必管用，彻底退出 EasyConnect 再重新打开，登录页就能正常刷出来并连上了。

> [!WARNING]
> **顺手提一个多 `utun` 暗坑**：如果你在 Mihomo 配置里给某些内网 SSH 或代理节点写死了 EasyConnect 的 `interface-name: utunX`，本机同时跑着 EasyTier、Mihomo 和 EasyConnect 时，`utun` 编号是按启动顺序动态排的（比如 `utun6` 被 EasyTier 先占了，后连上的 EasyConnect 就会顺延成 `utun11`）。哪天突然发现某个内网节点不通，先拿 `ifconfig` 或 `netstat -rn -f inet` 对一眼当前的 `utun` 编号，多半就是它挪窝了。
