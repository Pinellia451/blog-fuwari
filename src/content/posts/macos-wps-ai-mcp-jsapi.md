---
title: macOS 给 WPS 接入外部 AI（MCP / JSAPI）实测与踩坑
published: 2026-12-23
description: 记录在 macOS 上通过 WPS JS 加载项（JSAPI）与本地 MCP 桥接外部 AI（Antigravity）操控 WPS 文档的完整实测，涵盖无 COM 接口限制、TCC 权限与安装脚本踩坑、wpp_* 并发调用导致插件卡死排查，以及安全手动卸载清单。
tags: [macos, wps, mcp, jsapi, ai, antigravity]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

想在 macOS 上让外部 AI Agent（比如 Antigravity、Claude Code 或 Cursor）直接读写当前打开的 WPS 文档，省得来回复制粘贴——听起来是个很小的需求，但真动手试了一圈才发现，Mac 端 WPS 的生态和 Windows 完全是两码事。

这篇记录我从架构选型、部署开源项目 `lewis-hui1202/WPS-AI`（原名「灵犀AI」，现更名为「文小舟」）、接入 Antigravity MCP，到实测 `wpp_*` 并发调用把 WPS 搞卡死，最后安全卸载清理的全过程。

## 为什么 macOS 不能直接照搬 Windows 的 WPS MCP 方案

在 GitHub 上搜一圈 `wps mcp`，排在前面的很多项目（比如 `wps-multitool-mcp`、`wps-mcp-server`）底层走的全是 **Windows COM 自动化接口**——外部 Python / Node.js 进程直接通过 COM 句柄操控本机正在运行的 WPS。

到了 **macOS** 上，这条路彻底走不通：

1. **没有 COM 接口**：Mac 版 WPS 运行在 macOS App Sandbox 沙盒容器内，外部进程无法直接接管已经打开的文档对象。
2. **唯一深度入口是 JSAPI**：官方留给外部扩展的入口只有 **WPS JS 加载项（JSAPI）**，运行在 WPS 内嵌的 `WKWebView` 侧边栏（TaskPane）里。

所以，想让外部 AI 操控 Mac 版 WPS，架构上必须绕一层本地桥接：

```text
[Mac WPS 文档]
   │  WPS JSAPI (读写 Selection / Range / Shape / Slide)
   ▼
[WPS 内嵌 JS 加载项 (WKWebView TaskPane)]
   │  HTTP 长轮询 / WebSocket (127.0.0.1:3890)
   ▼
[本地 Bridge / Proxy 服务 (Node.js)]
   │  MCP JSON-RPC (stdio)
   ▼
[外部 AI 客户端 (Antigravity / Claude Code / Cursor)]
```

顺着这个思路看现成开源项目，`lewis-hui1202/WPS-AI` 虽然主打的是内置侧边栏聊天（需要配各家大模型 API Key），但从 v1.4 开始内置了 **MCP Server 模式**：

- 本地 `proxy-server.js`（默认端口 `3890`）负责和 WPS 侧边栏里的 `mcp-bridge.js` 做长轮询通信（`/mcp/register`、`/mcp/poll`、`/mcp/result`）；
- `mcp-server.js` 走标准 `stdio` 暴露 MCP 接口给外部客户端，**不需要填任何内置模型 API Key**；
- 工具层还自带前后文本快照、文件级备份和 Word 修订模式（`TrackRevisions`）支持。

唯一的使用前提是：**WPS 右侧的插件 TaskPane 必须保持打开状态**（可以拖窄放一边），否则 Mac WPS 的 `WKWebView` 不会维持长轮询，MCP 桥就会断线。

## 安装与配置：一口气踩了三个上游脚本的坑

我把仓库克隆到 `~/Project/clone/WPS-AI` 后，直接跑了仓库里的 macOS 永久安装脚本 `plugin/install-permanent-mac.sh`（本机 WPS 版本 `12.1.23540`，低于仓库 README 提到的不兼容版本 `26884`；Node 版本 `v22.22.3`）。脚本原本的设计很省事：生成四端（文字/表格/演示/PDF）插件到 `~/.lingxi-ai/`、往 WPS 沙盒容器写 `publish.xml`、再注册一个 `LaunchAgent` 开机自启 `3889`（静态资源）和 `3890`（代理与 MCP 桥）两个端口。

但实际跑下来，连续踩了三个坑：

### 坑 1：写入 `publish.xml` 被 macOS TCC 拦截

脚本跑到第 3 步直接中断：

```text
[3/5] 写入 WPS 加载项注册（两个 Container 各一份）...
install-permanent-mac.sh: line 60: ~/Library/Containers/com.kingsoft.wpsoffice.mac/Data/.kingsoft/wps/jsaddons/publish.xml: Operation not permitted
```

这是 macOS 的应用容器隐私保护（TCC）拦截了未授权终端对其他 App 沙盒目录的读写——甚至直接 `ls` 那个目录都会报 `Operation not permitted`。

解决办法二选一：
- **继续走源码脚本**：去 **系统设置 → 隐私与安全性 → 完全磁盘访问权限** 勾选当前终端，**`Cmd + Q` 彻底重启终端**后再重跑安装脚本；
- **不想给终端开权限**：直接用项目官网提供的 `.pkg` 安装包，走系统 `Installer.app` 写入容器。

### 坑 2：`pkill -9 -f proxy-server` 把 Antigravity 一起杀了

给终端开了权限重跑安装脚本，这次安装倒是跑完了，但**正在运行中的 Antigravity 突然直接崩溃重启**。

翻了一下 `install-permanent-mac.sh` 第 22 行，瞬间破案：

```bash
pkill -9 -f proxy-server 2>/dev/null || true
```

`pkill -f` 是按完整命令行做子串模糊匹配的。而在 macOS 上挂了本地代理的 Antigravity（以及其他带 `--proxy-server=...` 启动参数的 Electron / Chromium 应用），进程命令行长这样：

```text
/Applications/Antigravity.app/Contents/MacOS/Antigravity --remote-debugging-port=0 --proxy-server=http://127.0.0.1:7899 ...
```

命令行里明晃晃带着 `proxy-server`，被安装脚本一刀全端了。**如果电脑上开着带代理参数的 Electron 应用，千万别直接跑这个脚本（包括同仓库的卸载脚本）。**

### 坑 3：脚本漏拷依赖模块，导致 WPS 顶栏不出现

安装脚本提示「永久安装完成」，彻底退出（`Cmd + Q`）重开 WPS 后，虽然弹了加载项提示，但顶部功能区根本没有出现「文小舟」标签。

查一下 `3889` / `3890` 端口和日志 `~/.lingxi-ai/server.log`，立马看到循环报错：

```text
Error: Cannot find module './ribbon-position'
Require stack:
- ~/.lingxi-ai/tools/serve-permanent.js
```

原因是 `install-permanent-mac.sh` 只拷贝了 `serve-permanent.js` 和 `proxy-server.js` 两个文件到 `~/.lingxi-ai/tools/`，漏拷了同目录下被 `require` 的 `ribbon-position.js`、`kv-store.js`、`pick-node.js`、`ssrf-guard.js` 等一堆依赖模块，导致后台服务一直在崩溃重启，`3889` 端口压根没监听。

手动把 `plugin/tools/*.js` 全量补齐，再用 `launchctl kickstart` 拉起服务即可（注意不要重跑原脚本）：

```bash
cp ~/Project/clone/WPS-AI/plugin/tools/*.js ~/.lingxi-ai/tools/
launchctl kickstart -k "gui/$(id -u)/com.lingxi-ai.server"
```

验证端口与 `ribbon.xml` 响应：

```bash
lsof -iTCP:3889 -iTCP:3890 -sTCP:LISTEN
curl -sI http://127.0.0.1:3889/wpp/ribbon.xml | head -n 5
```

看到两个端口都处于 `LISTEN` 且 `ribbon.xml` 返回 `HTTP/1.1 200 OK` 后，再次 `Cmd + Q` 重启 WPS，顶栏入口就出来了。

## 接入 Antigravity MCP 与连通性实测

打开 WPS 右侧插件面板，进入 **设置 → MCP**，打开「MCP 服务」开关（不需要配任何模型 API Key），点「一键复制配置」拿到本机生成的 `WPS_MCP_TOKEN`。

接着把配置写入 Antigravity 的全局 MCP 配置文件 `~/.gemini/config/mcp_config.json`：

```json
{
  "mcpServers": {
    "wps-ai": {
      "command": "/Users/<your-username>/.local/share/fnm/node-versions/v22.22.3/installation/bin/node",
      "args": [
        "/Users/<your-username>/.lingxi-ai/tools/mcp-server.js"
      ],
      "env": {
        "WPS_PROXY_PORT": "3890",
        "WPS_MCP_TOKEN": "<your-wps-mcp-token>"
      }
    }
  }
}
```

这里有个小细节：**`command` 尽量写 `which node` 查出来的绝对路径**，尤其是用 `fnm` / `nvm` 管理 Node 的环境，否则 GUI 启动 MCP 子进程时很可能因为拿不到 shell `PATH` 找不到 `node`。

写完可以先在终端做一次本地状态检查和 `stdio` JSON-RPC 握手冒烟测试：

```bash
# 1. 确认 WPS 插件已连上本地代理
curl -s -H "Authorization: Bearer <your-wps-mcp-token>" http://127.0.0.1:3890/mcp/status
# 返回：{"ok":true,"pluginAlive":true,"toolCount":164,...}

# 2. 验证 stdio initialize + tools/list
(printf '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}\n{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}\n'; sleep 1) \
  | WPS_PROXY_PORT=3890 WPS_MCP_TOKEN="<your-wps-mcp-token>" \
    node ~/.lingxi-ai/tools/mcp-server.js
```

握手顺利返回 `lingxi-wps-ai 1.0.0` 和 164 个跨宿主工具（覆盖 `wps_*`、`et_*`、`wpp_*`、`pdf_*`）。

回到 Antigravity 刷新 MCP Servers 后，先测只读工具 `get_host_info`，正常返回当前打开的 PPT：

```json
{
  "host": "wpp",
  "label": "WPS 演示",
  "document": "demo.pptx"
}
```

接着测试 `wpp_get_presentation_info`，也能准确读到文档元信息：

```json
{
  "name": "demo.pptx",
  "path": "~/Downloads",
  "saved": false,
  "slideCount": 3,
  "slideWidth": 960,
  "slideHeight": 540
}
```

## 实战翻车：`wpp_*` 并发调用直接把 WPS 插件干卡死

连通性测通后，我试着让 Antigravity 帮我检查当前 PPT 页面里的组件布局（把图例移进下方的模块里，顺便调一下旁边区块的排版）。

结果在这里直接踩了两个大坑：

1. **演示（WPP）端缺少「读取当前选中元素」工具**：
   WPS 文字（Writer）侧有 `wps_read_selection` 可以直接读选区，但演示（WPP）侧的 40 多个 `wpp_*` 工具里并没有专门读取当前选中 `Shape` 的接口，只能退而求其次读整页形状（`wpp_read_slide`）或导出整页截图（`wpp_export_slide_as_image`）。
2. **并发调用多个 `wpp_*` 工具触发超时与卡死**：
   Agent 在同一轮里并发发出了 3 个 MCP 工具调用：
   - `wpp_get_presentation_info`
   - `wpp_read_slide`
   - `wpp_export_slide_as_image`

   结果只有第一个 `wpp_get_presentation_info` 在 2 秒内成功返回；紧接着第二个 `wpp_read_slide` 卡满 60 秒超时，第三个直接报插件断连：

   ```text
   calling "tools/call": 调用 WPS 工具失败: plugin 未在 60s 内返回结果
   calling "tools/call": 调用 WPS 工具失败: WPS plugin 未连接
   ```

   之后再单发 `wpp_list_slides` 或 `get_host_info`，全部返回 `WPS plugin 未连接`，而且 WPS 客户端本身也彻底卡死了。

原因其实很好理解：WPS 宿主端的 JSAPI 执行是单线程的，`mcp-bridge.js` 在 `WKWebView` 里靠串行长轮询（`GET /mcp/poll`）拉取任务。外部 Agent 一旦并发下发多个涉及遍历页面形状或导出图片的重量级 `wpp_*` 调用，很容易把插件事件循环和桥接队列一起堵死。

如果还要继续用这套 `wps-ai` MCP，**务必在 Prompt 或规则里约束 Agent 对 `wpp_*` 工具只做单次顺序调用，禁止并发**。

---

**26.12.15 补：** 后来还是把这套 WPS AI / 灵犀本地服务卸载了，原因是实测下来对我最需要的「PPT 选中元素微调」场景体验并不顺手：一是 WPP 侧没有现成的读取当前选中形状的 MCP 工具，只能读整页再靠猜；二是 Agent 稍微并发调两个 `wpp_*` 接口就容易触发 60 秒超时甚至把 WPS 搞卡死；三是平时为了维持长轮询，既要常驻一个 `LaunchAgent` 占着 `3889 / 3890` 两个本地端口，又得一直开着 WPS 右侧边栏，折腾成本比直接手动调还高。

这里留一份**安全手动卸载清单**，给同样想彻底清干净的人参考。

> [!WARNING]
> **不要直接运行仓库自带的 `uninstall-permanent-mac.sh`（或 `install-permanent-mac.sh`）！** 脚本里包含 `pkill -9 -f proxy-server`，会模糊匹配并误杀带有 `--proxy-server=...` 启动参数的 Antigravity 或其他 Electron 应用。

按下面 4 步精准清理即可：

1. **精准停掉并删除 LaunchAgent**（不影响其他进程）：

```bash
launchctl bootout "gui/$(id -u)" ~/Library/LaunchAgents/com.lingxi-ai.server.plist 2>/dev/null \
  || launchctl unload ~/Library/LaunchAgents/com.lingxi-ai.server.plist
rm -f ~/Library/LaunchAgents/com.lingxi-ai.server.plist
```

2. **删除 WPS 容器内的加载项注册文件**（需在已开启「完全磁盘访问权限」的终端中执行）：

```bash
rm -f ~/Library/Containers/com.kingsoft.wpsoffice.mac/Data/.kingsoft/wps/jsaddons/publish.xml
rm -f ~/Library/Containers/com.kingsoft.wpsoffice.mac.global/Data/.kingsoft/wps/jsaddons/publish.xml
```

3. **清理运行时目录与本地克隆源码**：

```bash
rm -rf ~/.lingxi-ai ~/Project/clone/WPS-AI
```

4. **移除 Antigravity MCP 配置**：编辑 `~/.gemini/config/mcp_config.json`，删掉 `"wps-ai"` 这一项，然后彻底退出并重开 WPS 和 Antigravity 即可。
