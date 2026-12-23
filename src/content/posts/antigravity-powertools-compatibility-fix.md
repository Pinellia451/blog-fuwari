---
title: Antigravity 升级后 Power Tools 插件失效排查：UP (xW,QJc) 兼容性报错修复
published: 2026-12-23
description: "排查 Antigravity 升级到 2.43.0 后 agy-powertools 插件失效、健康检查报错 Antigravity compatibility: UP (xW,QJc) 的根因，提供手动应用上游 PR #812 补丁与 /health 验证步骤。"
tags: [antigravity, agy-powertools, plugin, macos, troubleshooting]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
device: MacBook Pro
---

在 macOS 上装了 [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) 之后，平时靠它做界面汉化、紧凑排版和用量面板，一直稳得很。结果 Antigravity 客户端一自动升到 **`2.43.0`**，重启一看——Power Tools 的界面增强瞬间全没了，左侧栏和面板也彻底隐身，整个客户端被打回原形。

遇上这种事，我的第一反应当然是“去 GitHub 把插件升到最新版不就完了”。结果一通排查下来发现，哪怕升到当时最新的稳定版 `v2.20.17`（甚至测试版 `v2.21.0-beta.22`）也照样挂——针对 `2.43.0` 的修复那会儿还在仓库的 PR 里躺着没合并。顺手把这次从定位到打补丁的完整过程记一下。

## 一、先查现场：调一下 sidecar 的 `/health` 接口

`agy-powertools` 是靠本地 sidecar 进程连上 Antigravity 的调试端口来注入原生 UI 的。它运行时的监听端口和鉴权 Token 都写在 `~/.gemini/antigravity/plugin_data/agy-powertools/runtime/` 下面，先读出来看看：

```shell
cat ~/.gemini/antigravity/plugin_data/agy-powertools/runtime/*.json
```

输出类似下面这样：

```json
{"id":"agy-powertools","version":"2.20.15","port":62452,"token":"<your-runtime-token>"}
```

拿到 `port` 和 `token`，直接 `curl` 一下本地的健康检查接口：

```shell
curl -sS -H "Authorization: Bearer <your-runtime-token>" http://127.0.0.1:<port>/health
```

吐出来的 JSON 一眼就指出了病根：

```json
{
  "id": "agy-powertools",
  "version": "2.20.15",
  "healthy": false,
  "bundleHash": "151e79d784e45c33",
  "compatibilityError": "Antigravity compatibility: UP (xW,QJc)",
  "clientVersion": "2.43.0",
  "connected": true,
  "debugPortReached": true,
  "lastPollError": null,
  "windows": [
    {
      "sshHost": null,
      "healthy": false,
      "bundleHash": "",
      "mounted": 0,
      "conversationId": ""
    }
  ],
  "pageTargets": [
    {
      "title": "<workspace> - Antigravity",
      "matched": true
    }
  ],
  "externalWakeCapable": true
}
```

`connected: true`、`debugPortReached: true`，说明调试端口和页面连接好好的，真正把挂载卡死的是这句：

```text
Antigravity compatibility: UP (xW,QJc)
```

## 二、顺藤摸瓜：组件指纹撞车，唯一性校验直接翻车

翻开已安装插件目录下的 `~/.gemini/config/plugins/agy-powertools/lib/native-bindings.js`，里面初始化原生组件绑定时写了个 `find(key, ...tests)` 辅助函数：

```js
const find=(key,...tests)=>{
  let lastMatches=[];
  for(const test of tests){
    const matches=functions.filter(e=>test(e.source,e.value));
    const unique=[...new Map(matches.map(e=>[e.callable,e])).values()];
    if(unique.length===1){names[key]=unique[0].name;bindings[key]=unique[0].value;return;}
    if(unique.length>1){lastMatches=unique;break;}
  }
  missing.push(`${key} (${lastMatches.map(e=>e.name).join(',')||'missing'})`);
};
```

这段校验逻辑相当铁面无私：**候选组件必须恰好只匹配到 1 个（`unique.length === 1`）才放行**；只要一次捞出多个（`unique.length > 1`），它就当场 `break`，把 `key (name1,name2)` 塞进 `missing` 列表，直接甩出兼容性报错。

再往下看 `native-bindings.js` 给 `UP`（设置行组件）写的指纹规则：

```js
find('UP',s=>/^\(\{label:/.test(s)&&s.includes('rightElement:')&&s.includes('extraContent:')&&s.includes('descriptionId:')&&!s.includes('options:'));
```

从本机 `~/Library/Application Support/Antigravity/DevToolsActivePort` 读出调试端口，把 Antigravity `2.43.0` 前端包 `main.js` 里的 `xW` 和 `QJc` 拉出来一对比，撞车原因就一目了然了：

- **`xW`（真正的原生 SettingsRow 组件）**：函数签名开头是 `({label:a,description:b,leftElement:c,rightElement:d,extraContent:f,...descriptionId:n,...})`，`rightElement:`、`extraContent:`、`descriptionId:` 全齐。
- **`QJc`（文本输入包装组件）**：函数签名开头同样是 `({label:a,description:b,placeholder:c,type:d="string",value:f,onChange:g,...})`，偏偏在 `2.43.0` 的打包产物里也顺带命中了 `UP` 的字符串包含检查，结果 `find('UP', ...)` 一网打尽，同时捞出了 `xW` 和 `QJc`，直接触发唯一性失败。

## 三、为什么升到官方最新版还是不好使？

我去 GitHub 仓库翻了眼 `v2.20.17`（当时最新稳定版）和 `v2.21.0-beta.22`（当时最新测试版）里的 `lib/native-bindings.js`，两边的 `find('UP', ...)` 都还停留在旧版单条规则，**还没把 Antigravity `2.43.0` 的适配合进去**。

顺手逛了下 Issue / PR 列表，果然已经有现成的追踪记录了：
- Issue **#813**：`[Bug]: Antigravity 2.43.0 兼容报错：Antigravity compatibility: UP (xW,QJc)`
- Open PR **#812**：`fix(native): 适配 Antigravity 2.43.0 的 UP 设置行组件指纹唯一匹配`

也就是说，在官方合并 PR #812 并打新包之前，光靠常规更新救不了场，得自己动手把 PR #812 的改动打进本地插件目录。

## 四、动手修复

### 1. （可选）先把插件升到最新稳定版 `v2.20.17`

如果手头还是早一点的版本（比如我原本的 `2.20.15`），建议先用官方 Release 包覆盖升到 `v2.20.17` 再打补丁（终端需要走代理的话，记得给 `curl` 加上 `-x http://127.0.0.1:<proxy-port>`）：

```shell
WORK_DIR=$(mktemp -d) && \
curl -fsSL -o "$WORK_DIR/agy-powertools-v2.20.17.zip" \
  "https://github.com/WhiteBr1ck/agy-powertools/releases/download/v2.20.17/agy-powertools-v2.20.17.zip" && \
unzip -q "$WORK_DIR/agy-powertools-v2.20.17.zip" -d "$WORK_DIR/extracted" && \
INSTALL_SH=$(find "$WORK_DIR/extracted" -maxdepth 2 -name install.sh | head -n1) && \
sh "$INSTALL_SH" && \
rm -rf "$WORK_DIR"
```

装完顺眼确认下 `~/.gemini/config/plugins/agy-powertools/plugin.json` 里的 `"version"` 已经变成 `"2.20.17"`。

### 2. 手动打上上游 PR #812 补丁

打开 `~/.gemini/config/plugins/agy-powertools/lib/native-bindings.js`，找到原来那行 `find('UP', ...)`：

```js
    find('UP',s=>/^\(\{label:/.test(s)&&s.includes('rightElement:')&&s.includes('extraContent:')&&s.includes('descriptionId:')&&!s.includes('options:'));
```

把它换成 PR #812 的三级渐进匹配规则：

```js
    const isUpCandidate=s=>/^\(\{label:/.test(s)&&s.includes('rightElement:')&&s.includes('extraContent:')&&s.includes('descriptionId:')&&!s.includes('options:');
    find('UP',
      s=>isUpCandidate(s)&&/^\(\{[^)]*\brightElement:/.test(s),
      s=>isUpCandidate(s)&&!s.includes('placeholder:')&&!s.includes('onChange:'),
      isUpCandidate
    );
```

这套过滤的层次很干净：
1. 第一档直接盯住函数参数解构头部 `({...})` 里带不带 `rightElement:`，一步锁定 `xW`。
2. 第二档退一步，把带着 `placeholder:` 和 `onChange:` 的输入包装组件 `QJc` 踢出去。
3. 第三档留着原规则兜底，避免把旧版客户端搞挂。

### 3. 跑一遍语法检查再重载插件

手改 JS 最怕漏个逗号括号，先拿 `node --check` 过一遍：

```shell
node --check ~/.gemini/config/plugins/agy-powertools/lib/native-bindings.js
```

返回退出码 `0`、安静无报错就稳了。

接下来让插件重新加载：
- 在 Antigravity 的插件管理页把 **`agy-powertools` 关掉再打开**（会实时重启 sidecar）；
- 嫌找开关麻烦的话，直接退出重开 Antigravity 也一样。

## 五、验收效果

重载完重新读一下 `~/.gemini/antigravity/plugin_data/agy-powertools/runtime/*.json` 拿到新的 `port` 和 `token`，再 `curl` 一次 `/health`：

```shell
curl -sS -H "Authorization: Bearer <your-runtime-token>" http://127.0.0.1:<port>/health
```

看到 `"healthy": true`、`"compatibilityError": null`（`windows` 里的 `mounted` 也重新大于 `0`），左侧栏熟悉的 Power Tools 入口和增强界面就全部回来了。

> [!NOTE]
> 这份改动本质上是针对 Antigravity `2.43.0` 的本地临时热修。等后面 `WhiteBr1ck/agy-powertools` 官方合并 PR #812 并发布新版后，直接正常覆盖升级插件就行，原有的配置和历史数据都不会丢。
