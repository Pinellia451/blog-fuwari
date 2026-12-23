---
title: Antigravity Remote-SSH 连接 Windows / WSL 报错与反向代理排障
published: 2026-12-23
description: 记录 macOS 下使用 Antigravity Remote-SSH 连接 Windows / WSL 时遇到 sh -s CommandNotFoundException 报错、修改 OpenSSH DefaultShell 为 bash.exe 及一键还原方法，以及通过 SSH RemoteForward 反向代理与 WSLENV 解决远端 OAuth 登录与 API 联网失败的完整排障过程。
tags: [antigravity, ssh, windows, wsl, proxy]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

最近拿 MacBook Pro 用 **Antigravity Remote-SSH** 连家里那台跑着 WSL2 的 Windows 台式机，本以为终端里 `ssh <win-host>` 早就畅通无阻、直接点连接就能开工，结果一上来连续踩了两个非常典型的坑：

1. 终端里明明秒连，Antigravity 里一点就弹窗报错 `UNKNOWN: Couldn't connect to the SSH host`，日志里赫然挂着 `CommandNotFoundException`；
2. 好不容易连上远端了，点登录时也正常弹出了我 Mac 本机的浏览器做 Google OAuth 授权，结果授权完回到 Antigravity 还是登录失败、模型 API 全部超时。

折腾完一圈回头看，其实两个问题背后的逻辑都很清晰。这篇把排障过程、两种落地方案（WSL 独立 `sshd` vs 改 Windows OpenSSH `DefaultShell`）以及反向代理隧道那三个最容易踩空的细节一并记下来，省得以后重装环境又忘。

## 一、连不上远端：`sh -s` 撞上 `CommandNotFoundException`

### 1. 现场报错与日志定位

在 Antigravity 里点击连接 `<win-host>`，界面直接弹了个红框：

```text
Couldn't connect to <win-host>
UNKNOWN: Couldn't connect to the SSH host. Try ssh to it in a terminal, and see the Antigravity log for details.
ssh exited (exit code 1): + FullyQualifiedErrorId : CommandNotFoundException
```

打开 Mac 本机的 `~/Library/Logs/Antigravity/main.log`，可以看到完整的引导命令和远端返回：

```text
[info]  [ssh <win-host>] $ ssh -T -D 127.0.0.1:65471 -o ExitOnForwardFailure=yes -o ServerAliveInterval=15 -o ServerAliveCountMax=3 -o ConnectTimeout=15 -o ForwardAgent=no -o ForwardX11=no -o ForwardX11Trusted=no -o RemoteCommand=none -o ControlMaster=no -o ControlPath=none -o LogLevel=INFO -- <win-host> sh -s
[info]  [ssh <win-host>] ssh: sh : 无法将“sh”项识别为 cmdlet、函数、脚本文件或可运行程序的名称。
[info]  [ssh <win-host>] ssh: + sh -s
[info]  [ssh <win-host>] ssh:     + CategoryInfo          : ObjectNotFound: (sh:String) [], CommandNotFoundException
[info]  [ssh <win-host>] ssh:     + FullyQualifiedErrorId : CommandNotFoundException
[error] [SSH] <win-host>: SSH connection failed: UNKNOWN ssh exited (exit code 1): + FullyQualifiedErrorId : CommandNotFoundException
```

> [!NOTE]
> 日志里偶尔会冒出 `` 乱码，不用管它——只是 Windows PowerShell 默认用 GBK 输出中文报错，而 Antigravity 按 UTF-8 去读标准错误流导致的。

### 2. 根因拆解：为什么在 `~/.ssh/config` 里加 `RemoteCommand` 没用？

看一眼日志就破案了：**SSH 网络和密钥认证其实早就过了**，问题出在 Antigravity 目前的远程引导默认对面是类 Unix（Linux / macOS）环境，固定在命令尾巴上塞了一句 `sh -s`。而 Windows OpenSSH Server 默认把会话交给 PowerShell（或 `cmd.exe`），PowerShell 压根不认识 `sh`，当场就甩了个 `CommandNotFoundException`。

我的第一反应也是偷个懒——在 Mac 本机的 `~/.ssh/config` 里加一行 `RemoteCommand wsl`，让连上去之后自动切进 WSL 不就行了？结果实测**完全无效**，踩完才发现有两个硬机制拦着：

1. **命令行参数直接覆盖配置**：仔细看上面那条启动命令，Antigravity 明确传了 `-o RemoteCommand=none`，命令行参数的优先级高于 `~/.ssh/config`，直接把配置文件里的 `RemoteCommand` 盖掉了；
2. **显式远端命令本身就会抑制它**：命令末尾已经带了 `sh -s`，OpenSSH 客户端只要收到显式远端命令，本来就不会执行 `RemoteCommand`。

### 3. 两条路可以走

#### 方案 A（最干净、互不打架）：WSL 里另起 `sshd` + `ProxyJump`

如果你平时终端 `ssh <win-host>` 还是想进 Windows PowerShell，只让 Antigravity 专程钻进 WSL，那这套最清爽，连 Windows 防火墙和 `netsh` 端口转发都不用碰：

1. 在 WSL 里装好并拉起 `openssh-server`，把 `/etc/ssh/sshd_config` 的端口改成 `2222`（避开 Windows 宿主机的 `22` 端口），再把公钥塞进 WSL 的 `~/.ssh/authorized_keys`；
2. 在 Mac 的 `~/.ssh/config` 里新加一个专指 WSL 的别名：

```text
Host win-wsl
    HostName 127.0.0.1
    Port 2222
    User <wsl-username>
    ProxyJump <win-host>
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

这样 `<win-host>` 纯粹当个跳板做 TCP 转发（完全不经过 PowerShell），Antigravity 的 `sh -s` 会直接落到 WSL 里。

#### 方案 B（改 Windows 服务端）：把 OpenSSH `DefaultShell` 换成 `bash.exe`

如果你本来就习惯连 `<win-host>` 一律直接进 WSL，懒得再多维护一套 `sshd`，可以直接在 Windows **管理员 PowerShell** 里改注册表并重启 `sshd`：

```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\bash.exe" -PropertyType String -Force
Restart-Service sshd
```

> [!IMPORTANT]
> 这里必须填 `C:\Windows\System32\bash.exe`，**千万别填成 `wsl.exe`**。Windows OpenSSH 执行远端命令时默认按 `-c "sh -s"` 的格式传参，`bash.exe` 原生认 `-c`，而 `wsl.exe` 不认 `-c`，换了照样报错。

怕改完哪天后悔的话，把查看和一键还原的命令也顺手备在这里（同样在管理员 PowerShell 里跑）：

```powershell
# 查看当前 OpenSSH 注册表配置
Get-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH"

# 还原为 Windows OpenSSH 出厂默认（cmd.exe，删除 DefaultShell 键值）
Remove-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -ErrorAction SilentlyContinue; Restart-Service sshd

# 或还原为 Windows PowerShell
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force; Restart-Service sshd
```

改完回到 Mac 终端测一条非交互命令，确认能稳稳落进 WSL 就行：

```bash
ssh -o ConnectTimeout=8 <win-host> "echo OK; uname -a; pwd; id"
```

这时候再点 Antigravity 连接，`main.log` 就会顺畅地走到下载并拉起远端服务端：

```text
[info]  [ssh <win-host>] Downloading the Antigravity server on <win-host>…
[info]  [ssh <win-host>] Installed the Antigravity server on <win-host>.
[info]  [ssh <win-host>] Remote server ready (pid 2469, version 2.39.0).
[info]  [SSH] Connected to <win-host> at https://127.0.0.1:43548/
```

---

## 二、登录明明走了 Mac 本机浏览器，为什么远端还是连不上？

刚庆祝完连上远端，第二个坑紧接着就来了：我家里那台台式机本身没配全局外网环境，但点登录时弹出来的明明是我 **Mac 本机的浏览器**，Google 账号也顺顺当当点完了“允许”，结果切回 Antigravity 照样登录失败、模型请求全超时。

### 1. 架构真相：浏览器只负责授权回调，真正干活的在远端

翻一下 `main.log` 的启动链路就明白了——SSH 连通之后，Antigravity 会在远端 WSL 里独立拉起一个 `language_server` 进程：

- **OAuth 登录授权页**：确实是由本地 UI 拉起 **Mac 浏览器** 完成 Google 账号登录和授权（这一步吃的是 Mac 的网络）；
- **Token 换取、刷新与模型调用**：授权回调回来之后，真正去连 `oauth2.googleapis.com`、`generativelanguage.googleapis.com`、`daily-cloudcode-pa.googleapis.com` 这些接口的，全都是跑在 **远端 WSL 里的 `language_server`**。

换句话说，不存在“让 Mac 代发所有模型请求”的偷懒开关，必须让远端进程自己能过代理出海。好消息是，只要把远端的代理隧道接回 Mac 本机，授权一次后 token 会直接落在远端，登录和模型调用一起搞定。

### 2. 用 SSH `RemoteForward` 把 Mac 代理反推给远端

回头翻上面日志里 Antigravity 的 SSH 参数，它虽然把 `RemoteCommand` 和 `ForwardAgent` 锁死了，但**并没有禁用 `RemoteForward`**。这就好办了——直接借 SSH 反向隧道，把 Mac 本机跑着的代理端口（Clash / Mihomo / Surge 的混合端口都行）映射回远端。

不过如果你走的是 **`Windows sshd → bash.exe (WSL)`** 这条路，实际配起来有 **3 个特别阴间的坑**，漏掉哪一个都会卡死，得逐个拆掉：

#### 坑 1：WSL2 默认 NAT 模式下，远端够不着 `RemoteForward` 端口

连的是 **Windows 宿主机的 `sshd`** 时，`RemoteForward 127.0.0.1:25123 127.0.0.1:<local-proxy-port>` 实际监听在 **Windows 宿主机** 的 `127.0.0.1:25123`。

偏偏 WSL2 默认是 NAT 网络模式，WSL 里的 `127.0.0.1` 和 Windows 宿主机的 `127.0.0.1` 并不互通（默认只放通了部分场景，SSH 反向转发监听的 loopback 往往直接连不通）。

**两个解法选一个就行**：

1. **Windows 11 直接开 WSL2 镜像网络**：在 Windows 的 `C:\Users\<username>\.wslconfig` 里加上：

```ini
[wsl2]
networkingMode=mirrored
```

然后在 Windows 终端跑一遍 `wsl --shutdown` 重启 WSL。切到 `mirrored` 之后，Windows 和 WSL 共用同一个 `127.0.0.1`，WSL 里直接打 `127.0.0.1:25123` 就能顺着隧道钻回 Mac；
2. **干脆切回方案 A（WSL 独立 `sshd` + `ProxyJump`）**：此时 `RemoteForward` 直接监听在 WSL 自己的 `127.0.0.1` 上，压根不用理会 WSL2 的 NAT 隔离。

#### 坑 2：`sh -s` 既不是交互 Shell 也不是登录 Shell，根本不读 `~/.bashrc`

这是三个坑里最容易让人怀疑人生的一个。Antigravity 拉起远端服务用的是 `ssh -T ... -- <win-host> sh -s`——**它既非交互式 Shell，也非登录 Shell**，所以 **`~/.bashrc`、`~/.bash_profile`、`~/.profile` 统统不会加载**。

如果你只在 WSL 的 `~/.bashrc` 里随手写了 `export https_proxy=http://127.0.0.1:25123`，你在终端里自己 `curl` 测得飞起，但 Antigravity 拉起来的 `language_server` 压根吃不到这几个变量。

**按你选的方案对号入座**：

- **走 `Windows sshd → bash.exe`（方案 B）**：最省心稳妥的做法是把下面四项直接配进 **Windows 系统环境变量**，然后重启 Windows 的 `sshd` 服务（`Restart-Service sshd`）：
  - `HTTP_PROXY=http://127.0.0.1:25123`
  - `HTTPS_PROXY=http://127.0.0.1:25123`
  - `NO_PROXY=127.0.0.1,localhost`
  - `WSLENV=HTTP_PROXY:HTTPS_PROXY:NO_PROXY`

  加上 `WSLENV` 之后，Windows 拉起 `bash.exe` 时就会自动把这几个代理变量透传进 WSL 的非交互 `sh -s` 进程。
- **走 WSL 独立 `sshd`（方案 A）**：去 WSL 的 `/etc/ssh/sshd_config` 里打开 `PermitUserEnvironment yes` 并重启 WSL 内的 `ssh` 服务，再把代理变量写进 WSL 的 `~/.ssh/environment`：

```ini
HTTP_PROXY=http://127.0.0.1:25123
HTTPS_PROXY=http://127.0.0.1:25123
NO_PROXY=127.0.0.1,localhost
```

#### 坑 3：Antigravity 强制带了 `-o ExitOnForwardFailure=yes`

留意日志里另一个容易被忽略的 flag：`-o ExitOnForwardFailure=yes`。意思是只要 `RemoteForward` 端口在远端已经被占住了，整条 SSH 连接会二话不说直接退掉。

如果你图省事把 `RemoteForward` 写进了平时终端也在用的 `<win-host>` 配置块里，只要自己手头开着一个 `ssh <win-host>` 窗口占着 `25123` 端口，Antigravity 再去连就会立刻报错断开。

**最简单的避坑方式**：在 Mac 的 `~/.ssh/config` 里专门给 Antigravity 拆一个独立 Host 别名（比如 `win-agy`），把 `RemoteForward` 只挂在这个别名下面，和平时敲命令用的 `<win-host>` 彻底隔开：

```text
Host <win-host>
    HostName <win-ip-or-domain>
    User <win-username>
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

# 专供 Antigravity Remote-SSH 使用，携带反向代理隧道
Host win-agy
    HostName <win-ip-or-domain>
    User <win-username>
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    RemoteForward 127.0.0.1:25123 127.0.0.1:<local-proxy-port>
```

> [!TIP]
> 连之前记得瞄一眼 Mac 本机代理工具是不是已经正常监听对应端口，同时别顺手在终端里也开了个 `ssh win-agy` 占着 `25123`。

---

## 三、端到端验收

全部配齐之后，别急着开客户端，先用一条非交互命令原样模拟 Antigravity 的 `sh -s` 环境，把环境变量透传和反向代理连通性一次验完：

```bash
ssh -T win-agy sh -s <<'EOF'
env | grep -iE 'http_proxy|https_proxy|no_proxy'
curl -sI --connect-timeout 8 https://oauth2.googleapis.com | head -n 5
EOF
```

只要能看到 `HTTPS_PROXY=http://127.0.0.1:25123` 乖乖打出来，而且 `curl` 吐出了 Google 接口的 HTTP 响应头，就说明两件事都通了：

1. 非交互 `sh -s` 确实吃到了代理环境变量；
2. 从 WSL 穿过 Windows 宿主机再回到 Mac 本机代理端口的反向隧道已经打通。

这时候再在 Antigravity 里连 `win-agy`、走一遍浏览器 OAuth 授权，远端 `language_server` 就能顺利换回 token，模型调用也彻底恢复正常。
