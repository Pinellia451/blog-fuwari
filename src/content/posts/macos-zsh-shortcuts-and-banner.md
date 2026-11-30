---
title: Mac 终端顺手化改造：把零散隧道收进 tun，顺手把 Zsh 开屏提示压成 3 行
published: 2026-11-30
description: 记录一次 macOS 本机 Zsh 日常效率优化：用统一入口 tun 收口多条 SSH 正反向转发，按「默认开启 / off 关闭 / status 查看」统一 dshweb 与 nas 交互约定，补齐 Zsh Tab 自动补全，并把每次开新终端的提示压缩成对齐 Starship 配色的 3 行速查栏。
tags: [macos, zsh, shell, ssh, env-setup, tooling]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

MacBook 用久了，每个人的 `~/.zshrc` 多半都会经历一次「野蛮生长」：今天为了给远端 GPU 服务器打一条代理反向隧道，加了 `proxy-on` / `proxy-off`；明天为了把本机 Magpie 网关转发出去，又添了 `magpie-on` / `magpie-status`；后天顺手塞进 `pi-web-remote`、`dshon`、`nas`……

短期内确实顺手，过两个月回头看就全是心智负担：
- **命名五花八门**：有的带 `-on`/`-off`，有的用 `-stop`，有的干脆直接拼在命令末尾；
- **状态分散难排查**：想确认当前开了几条 SSH 隧道、准备合盖前一键全关，得挨个敲一遍；
- **没有 Tab 补全**：每次连远端服务器还得靠记忆手敲 `~/.ssh/config` 里的主机别名；
- **开屏提示太占地方**：本来为了防忘写的启动备忘，一到 80 列分屏终端里直接折行刷屏，跟 Starship 提示符配色也不搭。

趁着今天整理 Mac 终端环境，我把 `~/.zshrc` 里这套日常快捷命令和开屏提示彻底重构了一遍。这篇记录把**设计约定、命令速查、核心实现细节（SSH `ControlMaster`、Tab 补全、自卸载 `precmd` 钩子）以及回滚方式**完整整理出来，供同样想把 macOS 终端收拾利落的朋友参考。

## 一、先定一套不费脑子的设计约定

重构 Shell 配置最忌讳「一边改一边加特例」。动手前先定死四条原则，后面写函数和补全都会非常顺滑：

1. **统一开关语义**：所有需要维护后台状态的服务或隧道，统一遵循**「默认开启，末尾加 `off` 关闭，加 `status` 查看状态」**。
2. **按职责收口**：所有 SSH 正/反向端口转发全部归入统一入口 `tun`，并提供 `tun status` 与 `tun off` 两个全局聚合子命令。
3. **避免命令名冲突与破坏性变更**：
   - 本地 Web 工作区命名为 `dshweb`，避免与 `~/.local/bin/dsh` 同名冲突；
   - `nas` 保留原有的 `up` / `down` / `toggle` / `status` / `logs` / `open` / `--help`，同时兼容 `on` / `off` 别名，老习惯不打架。
4. **补全与安全兜底并重**：
   - 给 `tun` 和 `dshweb` 补齐 Zsh Tab 补全，其中 `tun proxy` 与 `tun magpie` 直接复用 SSH 主机名补全；
   - 改动前先备份 `~/.zshrc`，确认新开终端无异常再收工。

先看一眼重构前后的命令对比，直观感受下收口后的清爽程度：

| 旧命令 | 新命令 |
| :--- | :--- |
| `proxy-on <host>` / `proxy-off` / `proxy-status` | `tun proxy <host>` / `tun proxy off` / `tun proxy status` |
| `magpie-on <host>` / `magpie-off` / `magpie-status` | `tun magpie <host>` / `tun magpie off` / `tun magpie status` |
| `pi-web-remote` / `pi-web-remote-stop` | `tun piweb` / `tun piweb off` |
| `dshon` / `dshoff` | `dshweb` / `dshweb off` |

## 二、统一转发入口 `tun`

### 1. 命令速查

重构后，所有 SSH 端口转发都收在 `tun` 下管理：

| 命令 | 作用 | 默认端口与状态管理 |
| :--- | :--- | :--- |
| `tun proxy <host> [port] [ssh选项]` | 开启本机代理反向隧道到远端 | 本机 `${RATADASH_PROXY_PORT:-7899}` → 远端 `17899`，PID 存于 `~/.proxy-tunnel.pid` |
| `tun proxy [host] off` | 关闭 SSH 代理隧道 | 支持 `tun proxy off` 或末尾加 `off` |
| `tun proxy status` | 查看 SSH 代理隧道状态 | — |
| `tun magpie <host> [port] [ssh选项]` | 开启本机 Magpie 反向隧道到远端（走 `[::1]`） | 本机 `${MAGPIE_LOCAL_PORT:-3425}` → 远端 `13425`，控制套接字 `~/.magpie-tunnel.sock`，状态 `~/.magpie-tunnel.state` |
| `tun magpie [host] off` | 关闭 Magpie 远程转发 | — |
| `tun magpie status` | 查看 Magpie 远程转发状态 | — |
| `tun piweb` | 开启 Pi Web 本地转发 | 本机 `30141` → `<user>@<remote-host>:127.0.0.1:30141` |
| `tun piweb off` | 关闭 Pi Web 转发 | — |
| `tun piweb status` | 查看 Pi Web 转发状态 | — |
| `tun status` | 一次查看全部 3 条隧道状态 | 聚合输出 |
| `tun off` | 一次关闭全部 3 条隧道 | 合盖 / 切网前一键清理 |

日常使用基本就是这几条：

```zsh
tun proxy gpu-server           # 开启代理转发到 gpu-server（远端 17899）
tun proxy gpu-server 18899     # 指定远端端口
tun proxy off                  # 关闭代理转发（也支持 tun proxy gpu-server off）

tun magpie gpu-server          # 开启 Magpie 转发到 gpu-server（远端 13425）
tun magpie off                 # 关闭 Magpie 转发

tun piweb                      # 开启 Pi Web 本地转发
tun piweb off                  # 关闭 Pi Web 本地转发

tun status                     # 查看全部隧道状态
tun off                        # 关闭全部隧道
```

### 2. 实现里的几个实用细节

把命令包成函数而不只是 `alias`，最大的好处是可以把平时容易踩的坑一次写死：

- **用 `ControlMaster` 套接字替代裸 `pidfile`**：像 `tun magpie` 这种高频启停的隧道，用 `ssh -o ControlMaster=yes -o ControlPath=~/.magpie-tunnel.sock` 管理生命周期比 `pgrep + kill` 干净得多——查询状态直接 `ssh -O check`，关闭直接 `ssh -O exit`，既不会误杀别的 SSH 会话，也不会留下僵死的 PID 文件。
- **反向转发显式走 `[::1]` 避开端口冲突**：VS Code Remote 偶尔会把远端同名端口自动转发回本机 `127.0.0.1:3425`，如果反向隧道也绑 `127.0.0.1` 容易打架；改为指向本机 `[::1]:3425` 并在启动前用 `curl --noproxy '*'` 探活一次 `/v1/models`，能第一时间发现本机服务没起。
- **强制 `ExitOnForwardFailure=yes` + 幂等重启**：每次开启新隧道前先静默执行一次 `off` 清理旧连接，同时加上 `ExitOnForwardFailure=yes` 与 `ServerAliveInterval=30`，避免端口被占时 SSH 进程「假活」在后台。
- **允许末尾追加 `off`**：比如从终端历史里按上方向键翻出 `tun proxy gpu-server`，不用移动光标删主机名，直接在末尾补一个 `off` 回车就能关掉（通过判断 `${@[-1]} == "off"` 实现）。

精简后的路由入口与 `ControlMaster` 隧道核心写法如下：

```zsh
_tun_magpie() {
  local sock="$HOME/.magpie-tunnel.sock" statefile="$HOME/.magpie-tunnel.state"
  if (( $# == 0 )) || [[ "$1" == "-h" || "$1" == "--help" ]]; then
    echo "用法: tun magpie <ssh主机> [远程端口] [ssh选项...] | tun magpie [ssh主机] off | tun magpie status" >&2
    return 2
  fi

  if [[ "${@[-1]}" == "off" ]]; then
    local host
    if [[ -S "$sock" ]]; then
      [[ -s "$statefile" ]] && read -r host _ < "$statefile"
      command ssh -o ControlPath="$sock" -O exit "${host:-magpie-tunnel}" >/dev/null 2>&1 || true
    fi
    rm -f "$sock" "$statefile"
    echo 'magpie tunnel: off'
    return 0
  fi

  if [[ "$1" == "status" || "${@[-1]}" == "status" ]]; then
    local host remote_port local_port check_out pid
    if [[ -S "$sock" ]]; then
      [[ -s "$statefile" ]] && read -r host remote_port local_port < "$statefile"
      if check_out="$(command ssh -o ControlPath="$sock" -O check "${host:-magpie-tunnel}" 2>&1)"; then
        pid="${check_out#*pid=}"; pid="${pid%%)*}"
        echo "magpie tunnel: on (pid $pid, host $host, local ${local_port:-3425} -> remote $remote_port)"
        return 0
      fi
      rm -f "$sock" "$statefile"
    fi
    echo 'magpie tunnel: off'
    return 0
  fi

  local host="$1" remote_port=13425 local_port="${MAGPIE_LOCAL_PORT:-3425}"
  shift
  if (( $# )) && [[ "$1" != -* ]]; then
    remote_port="$1"
    shift
  fi

  if ! curl --noproxy '*' -fsS --max-time 3 "http://[::1]:${local_port}/v1/models" >/dev/null 2>&1; then
    echo "warning: 本机 [::1]:$local_port 不可用，请确认本机服务已启动" >&2
  fi

  _tun_magpie off >/dev/null 2>&1
  rm -f "$sock"
  command ssh -fNT \
    -o ControlMaster=yes \
    -o ControlPath="$sock" \
    -o ControlPersist=no \
    -o ExitOnForwardFailure=yes \
    -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
    -R "127.0.0.1:${remote_port}:[::1]:${local_port}" \
    "$@" "$host" || {
      echo "error: magpie tunnel 启动失败" >&2
      return 1
    }

  printf '%s %s %s\n' "$host" "$remote_port" "$local_port" >| "$statefile"
  echo "magpie tunnel on: $host | local: $local_port -> remote: $remote_port"
}

tun() {
  case "${1:-}" in
    proxy)  shift; _tun_proxy "$@" ;;
    magpie) shift; _tun_magpie "$@" ;;
    piweb)  shift; _tun_piweb "$@" ;;
    status) _tun_proxy status; _tun_magpie status; _tun_piweb status ;;
    off)    _tun_proxy off; _tun_magpie off; _tun_piweb off ;;
    ''|-h|--help|help)
      echo '用法: tun <proxy|magpie> <host> [port] [ssh选项...] | tun <proxy|magpie> [host] off'
      echo '      tun piweb [off|status] | tun status | tun off'
      [[ -z "${1:-}" ]] && return 2 || return 0
      ;;
    *)
      echo "未知转发目标: $1（支持 proxy / magpie / piweb / status / off）" >&2
      return 2
      ;;
  esac
}
```

## 三、工作环境与额度速查

除隧道外，日常高频使用的本地服务与工具也一并收口：

| 命令 | 作用 | 备注 |
| :--- | :--- | :--- |
| `dshweb` | 启动 `dsh` Web 工作区 | 端口 `${DSH_PORT:-3080}`，目录 `~/ai-workspace`，PID `~/.dsh/web.pid`，日志 `~/.dsh/logs/web-ai-workspace.log` |
| `dshweb off` | 停止 `dsh` Web 工作区 | — |
| `dshweb status` | 查看 `dsh` Web 状态 | — |
| `nas [on\|off\|status\|toggle\|logs\|open\|--help]` | 管理 NAS WebDAV 挂载 | 调用 `~/mnt/Makefile`，不传参数默认 `toggle` |
| `paseo` | 启动 Paseo 远程访问 | 外部命令 |
| `agy-quota-all` | 查询所有 Antigravity 账号额度 | `~/.local/bin/agy-quota-all` |

这里有两个在 macOS 上写后台脚本很好用的小技巧：

1. **`dshweb` 后台脱离 + 日志轮询吐出带 Token 链接**：启动前先用 `lsof -nP -iTCP:"$port" -sTCP:LISTEN` 查端口冲突；启动时用 `(cd "$dir" && exec dsh web --port "$port" --no-open) >| "$log" 2>&1 &!` 把进程彻底脱离 Zsh 作业表（关闭当前标签页也不会误杀），随后轮询日志抓取带 token 的本地地址直接打印出来，省去手动翻日志复制链接。
2. **`nas` 保持薄封装**：挂载脚本、凭据与清理逻辑全放在 `~/mnt/Makefile` 里，`~/.zshrc` 只做一层参数校验和 `on` → `up`、`off` → `down` 的语义映射，避免把几十行挂载细节糊进 Shell 启动文件：

```zsh
_nas_make() {
  if (( $# > 1 )); then
    print -u2 -- '用法：nas [on|off|up|down|toggle|status|logs|open|--help]'
    return 2
  fi
  local action="${1:-toggle}"
  case "$action" in
    --help|-h) action=help ;;
    on)  action=up ;;
    off) action=down ;;
    up|down|toggle|status|logs|open|help) ;;
    *) print -u2 -- "未知 NAS 指令：$action；使用 nas --help 查看用法"; return 2 ;;
  esac
  command make --no-print-directory -f "$HOME/mnt/Makefile" "$action"
}
alias nas='_nas_make'
```

## 四、给自定义函数补上 Zsh Tab 自动补全

很多人写完 Shell 函数就结束了，结果过两周忘了子命令还得 `cat ~/.zshrc`。其实在 Zsh 里用 `compadd` + `compdef` 补一层 Tab 补全只要十几行代码；更爽的是，直接调用 Zsh 内置的 `_ssh_hosts`，就能在敲 `tun proxy <Tab>` 或 `tun magpie <Tab>` 时直接拉出 `~/.ssh/config` 里的所有主机别名：

```zsh
_tun_complete() {
  if (( CURRENT == 2 )); then
    compadd -- proxy magpie piweb status off
  elif (( CURRENT == 3 )); then
    case "${words[2]}" in
      proxy|magpie)
        compadd -- off status
        _ssh_hosts 2>/dev/null || true
        ;;
      piweb)
        compadd -- off status
        ;;
    esac
  elif (( CURRENT >= 4 )) && [[ "${words[2]}" == (proxy|magpie) ]]; then
    compadd -- off
  fi
}
compdef _tun_complete tun

_dshweb_complete() {
  (( CURRENT == 2 )) && compadd -- off status
}
compdef _dshweb_complete dshweb
```

> [!TIP]
> 确保 `compdef` 写在 `compinit` 初始化之后（使用 Oh My Zsh 或手动调用 `autoload -Uz compinit && compinit` 之后），否则加载 `~/.zshrc` 时会报 `command not found: compdef`。

## 五、把开屏提示压成 3 行，对齐 Starship 配色

每次新开终端窗口，我习惯留一小段极简速查提示，提醒自己有哪些自建快捷命令。之前的版本行数偏多、在 80 列分屏下会折行，这次直接压缩成 **3 行**，按「转发 / 环境 / 额度」分类，宽屏和 80 列分屏下都不会折行：

```text
转发 │ tun proxy <host> · magpie <host> · piweb [off|status]
环境 │ dshweb [off|status] · nas [on|off|status] · paseo
额度 │ agy-quota-all Antigravity 额度
```

实现上没有直接在 `~/.zshrc` 顶层 `echo`，而是挂到 `precmd` 钩子上，**只在第一个提示符渲染前打印一次并立即卸载自身**：

```zsh
_proxy_status_once() {
  add-zsh-hook -d precmd _proxy_status_once
  local label='' cmd='' dim='' rst=''
  if [[ -t 1 && ${TERM:-dumb} != dumb && ! -v NO_COLOR ]]; then
    label='%B%F{blue}' cmd='%F{cyan}' dim='%F{8}' rst='%f%b'
  fi

  local sep="${dim} · ${rst}" bar="${dim}│${rst}"
  print -rP -- "${label}转发${rst} ${bar} ${cmd}tun${rst} ${cmd}proxy${rst} ${dim}<host>${rst}${sep}${cmd}magpie${rst} ${dim}<host>${rst}${sep}${cmd}piweb${rst} ${dim}[off|status]${rst}"
  print -rP -- "${label}环境${rst} ${bar} ${cmd}dshweb${rst} ${dim}[off|status]${rst}${sep}${cmd}nas${rst} ${dim}[on|off|status]${rst}${sep}${cmd}paseo${rst}"
  print -rP -- "${label}额度${rst} ${bar} ${cmd}agy-quota-all${rst} ${dim}Antigravity 额度${rst}"
}
autoload -Uz add-zsh-hook
add-zsh-hook precmd _proxy_status_once
```

这样写有三个顺带的好处：
- **不污染非交互输出**：`precmd` 只在交互式提示符前触发，同时额外判断了 `[[ -t 1 ]]`、`${TERM:-dumb} != dumb` 和 `NO_COLOR`，脚本管道或无色终端下自动降级为纯文本；
- **配色和 Starship 统一**：我的 `~/.config/starship.toml` 里目录模块用的就是 `bold blue`，这里标签用 `%B%F{blue}`、命令用 `%F{cyan}`、分隔符和可选参数用暗灰 `%F{8}`，视觉上和主提示符浑然一体；
- **零常驻开销**：第一行提示符出来后钩子就通过 `add-zsh-hook -d` 自卸载了，后续敲任何命令都不会再多跑一次。

## 六、备份与一键回滚

改 `~/.zshrc` 之前一定先留份带时间戳的快照，比如：

```zsh
cp ~/.zshrc ~/.zshrc.backup.20261130-before-tun
```

改完后先新开一个终端标签页验证 `tun status`、Tab 补全和开屏排版都正常，再关掉旧窗口；万一改坏了随时一条命令还原：

```zsh
cp ~/.zshrc.backup.20261130-before-tun ~/.zshrc && exec zsh
```

## 小结

这轮 Mac 终端优化没装任何新插件，本质上只是做了四件减法与整理：
- 用 `tun` 收口所有 SSH 隧道，把「默认开启 / `off` / `status`」变成肌肉记忆；
- 把进程与端口管理交回 `ControlMaster`、`lsof` 和 `Makefile`，减少后台孤儿进程；
- 用 20 行 `compdef` 把子命令和 SSH 主机名全部交给 Tab；
- 把开屏提示压到 3 行、80 列不折行，克制且对齐 Starship 视觉风格。

花半小时把 `.zshrc` 里的历史债还清，后面每天敲几十次命令都会轻松不少。
