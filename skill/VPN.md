# 从 0 到 1 部署高速 VPN 节点 完整教程

> 本文写给**完全没有基础的人**。
> 读完并照着做，你应该能自己从一台空机器搭出一个能用的高速节点。
> 每一步都会先说**为什么要做**，再说**怎么做**，再说**怎么确认做对了**。
>
> 写作时间：2026-12　｜　基于真实部署过程整理，含实测数据和踩过的坑

---

## 目录

- [第 0 章 开始之前](#第-0-章-开始之前)
- [第 1 章 原理：为什么有的节点快有的慢](#第-1-章-原理为什么有的节点快有的慢)
- [第 2 章 选方案：三种部署方式](#第-2-章-选方案三种部署方式)
- [第 3 章 方案A：VPS 部署 Hysteria2（新手首推）](#第-3-章-方案avps-部署-hysteria2新手首推)
  - [3.12 🔴 第十一步（硬性要求）：同机再部署 VLESS+REALITY](#312-第十一步硬性要求不可跳过同机再部署一条-vlessreality) ← **不可跳过**
- [第 4 章 方案B：家用宽带 + UPnP 打洞](#第-4-章-方案b家用宽带--upnp-打洞)
- [第 5 章 客户端配置](#第-5-章-客户端配置)
- [第 6 章 调优](#第-6-章-调优)
- [第 7 章 排错手册](#第-7-章-排错手册)
- [第 8 章 实测数据与预期管理](#第-8-章-实测数据与预期管理)
- [附录](#附录)（附录 D 踩坑总表 ｜ 附录 E **给 AI 的执行清单**）

---

# 第 0 章 开始之前

## 0.0 🔴 先看这三条，能省你三天

> **1. 「延迟 -1」几乎全是服务端的证书问题，不是客户端、不是内核、不是端口。**
>
> **两个决定性原因**（实测控制变量得出，见 [3.6.1](#361-配置完立刻做这个自检防止配完还是--1)）：
>
> | # | 原因 | 检查方法 | 在哪 |
> |---|---|---|---|
> | ① | 🔴 **证书没有 SAN**（只有 CN）| `openssl x509 -in cert.pem -noout -ext subjectAltName` 必须看到 `DNS:` | [3.5](#35-第四步生成-tls-证书) |
> | ② | 🔴 **链接里的 `pinSHA256` 不是当前证书指纹** | 两串 64 位十六进制逐字对比 | [3.6.1](#361-配置完立刻做这个自检防止配完还是--1) |
>
> **这两个是必挂项。** 而且**服务端日志看起来完全正常**（`server up and running`），
> 所以很容易往客户端方向瞎折腾半天。
>
> 🔴 **记住两句话**：
> **「无 SAN 证书 + pin = 必挂」**　**「动过证书 = 链接全部作废，必须重发 + 删旧节点重导」**
>
> **2. 有两件事不用再查了（实测已排除）：**
>
> | 常被怀疑的 | 实测结论 |
> |---|---|
> | `tls.alpn` 没写 `h3` | **不影响**，hysteria 内部默认就是 h3，写不写都能通 |
> | 端口用了高位（10002/8443/上万）| **不影响**，端口不是 -1 的原因 |
>
> 别在这两件事上浪费时间。
>
> **3. 最终交付的是「两条链接」，不是一条。**
> Hysteria2（跑速度）+ **VLESS+REALITY**（保底）。
> → 必做 [**3.12 节**](#312-第十一步硬性要求不可跳过同机再部署一条-vlessreality)
>
> **其余可能**（次要）：
> ① 测速方式用了 Tcping（UDP 永远测不出）
> ② 链接缺 `security=tls`
> ③ 开了 TUN 但内核是 Xray（Xray 不支持 TUN）
> → [7.3 节](#73-症状延迟显示--1)

## 0.1 这个教程教你做什么

搭一个**自己的代理节点**，让你的设备能通过它访问网络。

最终你会拿到 **两条** 节点链接（不是一条）：

```
① hysteria2://密码@IP:10002?security=tls&alpn=h3&...        ← 快，抗丢包
② vless://UUID@IP:44444?security=reality&flow=xtls-rprx-vision&...  ← 稳，兼容所有客户端
```

把这两行粘到客户端（电脑的 v2rayN、手机的 v2rayNG）里就能用。
**日常用 ①，① 出问题或客户端太旧就用 ②。**

**你会学到的技术**：

| 技术 | 作用 |
|---|---|
| SSH | 远程登录服务器执行命令 |
| BBR | 一个让网络变快的系统参数 |
| Hysteria2 | 一种抗丢包的代理协议（UDP/QUIC）|
| **VLESS + REALITY** | **不需要证书的伪装协议，兼容所有版本 Xray** |
| TLS 证书 | 加密通道，让流量不被识别 |
| UPnP 打洞 | 没有公网 IP 时，让路由器帮你开个口 |
| DDNS | IP 变了也能用域名找到你 |

## 0.2 你需要准备什么

**必须有的**：

1. 一台**服务器**（二选一）
   - **A. 云服务器（VPS）**：花钱买，有公网 IP，最简单，推荐新手
   - **B. 家里的一台闲置电脑/树莓派**：不花钱，但没有公网 IP，需要打洞
2. 一个**客户端设备**（你的电脑或手机）
3. 大约 **30 分钟**时间

**可选但有帮助的**：

- 一个域名（DDNS 免费提供子域名，不用自己买）

## 0.3 合法与合规（必读）

> ⚠️ **这一段不是形式主义，请认真看。**

- 本教程是**网络技术学习资料**，讲的是 TCP/IP、TLS、拥塞控制这些公开技术
- **只能部署在你自己的机器上**，只能用于你自己的合法用途
- **不要**用它访问违法内容，**不要**用它入侵他人系统
- 未经授权对他人服务器做任何操作，在中国和绝大多数国家都是**违法的**
- 不同国家和地区对代理工具的监管不同，**请自行确认你所在地的规定**

**如果你是想学网络安全渗透测试**：请只在你**获得书面授权的**目标上操作。本教程涉及的"在别人机器上装东西"的部分，只在你有授权的场景下才做。

## 0.4 术语表（先混个脸熟，后面会反复出现）

| 词 | 通俗解释 |
|---|---|
| **节点** | 你搭的那个代理服务器。数据从你 → 节点 → 目标网站 |
| **VPS** | 云服务器。租来的一台远程电脑，有公网 IP，24 小时开机 |
| **公网 IP** | 互联网上能直接找到你的地址。家里的宽带很多时候**没有** |
| **内网 IP** | 局域网里的地址，比如 `192.168.1.5`。只能在家里访问 |
| **NAT** | 让多台设备共用一个公网 IP 的技术。家里的路由器就在做这事 |
| **端口** | 一台机器上不同的"门"。同一台机器可以开很多个服务，各占一个端口 |
| **TCP** | 一种可靠的传输方式，丢包会重传。绝大多数网页走 TCP |
| **UDP** | 一种快速的传输方式，丢包不重传。视频、游戏、QUIC 走 UDP |
| **延迟 (RTT)** | 数据一个来回要多久。单位毫秒(ms)。中国到欧洲约 200-250ms |
| **丢包率** | 发出去的数据包有多少没到。0% 最好，超过 5% 就开始明显卡 |
| **带宽** | 每秒能传多少数据。单位 MB/s 或 Mbps |
| **协议** | 节点和客户端之间"怎么说话"的约定。如 VMess、Hysteria2 |
| **TLS** | 加密层。"https" 里的 s 就是这个。让流量看起来像正常网页访问 |
| **BBR** | 谷歌做的拥塞控制算法。能显著提升有丢包的链路速度 |
| **QUIC** | 基于 UDP 的新一代传输协议。HTTP/3 用的就是它 |
| **Hysteria2** | 基于 QUIC 的代理协议。**抗丢包能力极强**，本教程主角 |
| **systemd** | Linux 的"服务管理器"。让程序开机自启、挂了自动重启 |
| **SSH** | 远程登录 Linux 的命令行工具 |
| **UPnP** | 一种协议，让内网程序能请求路由器自动开端口 |
| **DDNS** | 动态域名。你家 IP 变了，域名会自动跟着改 |

---

# 第 1 章 原理：为什么有的节点快有的慢

> **这一章是全篇最重要的。**
> 不懂原理，你遇到问题只会瞎试；懂了原理，你一眼就能看出瓶颈在哪。

## 1.1 三个指标：延迟、丢包、带宽

判断一条网络好不好，看三样东西，**它们互相独立**：

```
延迟 (RTT)   数据一个来回多久        例：245 ms
丢包率       发100个包丢几个         例：35%
带宽         每秒最多传多少数据      例：9.7 MB/s
```

**关键认知**：这三个不是一回事。

- 延迟高 = 慢半拍，但能传得快（像长途卡车，来得晚但装得多）
- 丢包高 = 数据要重发，**速度会断崖式下跌**
- 带宽小 = 上限低，但可以很稳

**大多数人只盯着"带宽"，其实最要命的是"丢包"。**

## 1.2 为什么丢包最致命（一个公式看懂）

TCP 有个数学规律，叫 Mathis 公式：

```
             MSS
吞吐 ≈ ─────────────────
        RTT × √(丢包率)
```

`MSS` 是每个包的大小，约 1460 字节。我们代进去算，RTT 取 245ms：

| 丢包率 | 理论吞吐 | 换算 | 体感 |
|---|---|---|---|
| 0.05% | 1460 / (0.245 × 0.022) = 270 KB/s | 2.2 Mbps | 流畅 |
| 0.5% | 1460 / (0.245 × 0.071) = 84 KB/s | 0.7 Mbps | 勉强 |
| 6.7% | 1460 / (0.245 × 0.259) = 23 KB/s | 0.2 Mbps | 很卡 |
| **35%** | 1460 / (0.245 × 0.592) = **10 KB/s** | **0.08 Mbps** | **基本不可用** |

**看出来了吗？丢包从 0.05% 涨到 35%，速度掉了 27 倍。**

而你实际测的时候可能更惨，因为还有 TCP 的"重传等待"。我们实测过：**35% 丢包时，TCP 只有 135 KB/s**。

## 1.3 TCP 的致命缺陷：把"丢包"当成"堵车"

TCP 的设计哲学是 1970 年代的：**它假设丢包 = 网络堵了 = 我该减速。**

```
TCP 的心路历程：
  发包 → 丢了一个 → "哎呀堵了，我把发送速度砍一半"
  → 又丢一个 → "还堵，再砍一半"
  → 越砍越慢 → 最后几乎停了
```

**问题在于**：跨境链路的丢包**不是堵车**，是线路质量差（光缆拥塞、运营商限速）。你减速也没用，只会自己把自己憋死。

**这就是为什么你买的节点有时候"明明带宽很大却很慢"。**

## 1.4 Hysteria2 为什么能扛：它不减速

Hysteria2 跑在 **QUIC（UDP）** 上，思路完全相反：

```
Hysteria2 的心路历程：
  发包 → 丢了一个 → "丢了就丢了，我按我该发的速率继续发"
  → 靠前向纠错和快速重传补回来
```

具体的两个关键设计：

**① 用 UDP 而不是 TCP**
UDP 没有"拥塞控制"这套东西，发不发由应用程序决定。

**② Brutal 拥塞控制**
你告诉它"我这条线有 30Mbps"，它就**一直按 30Mbps 发**，不管丢多少。
丢的包靠其它机制补，不靠减速。

**结果**：同样的 35% 丢包链路，

| | 实测速度 |
|---|---|
| VMess（走 TCP） | 135 KB/s |
| **Hysteria2（走 QUIC）** | **800 ~ 1200 KB/s** |

**快了 6~9 倍。这就是本教程为什么选 Hysteria2。**

## 1.5 常见协议对比（附实测）

| 协议 | 传输层 | 抗丢包 | 抗封锁 | 兼容性 | 适合场景 |
|---|---|---|---|---|---|
| **Hysteria2** | UDP (QUIC) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | **跨境、丢包严重** |
| TUIC | UDP (QUIC) | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | 同 Hysteria2，各有拥塞控制 |
| VLESS + Reality | TCP + TLS | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | 线路好、防封锁优先 |
| VMess + WS + TLS | TCP + TLS | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 走 CDN |
| **VMess 裸 TCP** | TCP | ⭐ | ⭐ | ⭐⭐⭐⭐⭐ | **只在万不得已时用** |

> 💡 **本教程第一次给的节点就是"VMess 裸 TCP"——这是最差的一档。**
> 当时选它是因为"兼容性最好、客户端都支持"，但在丢包严重的链路上它表现最烂。
> **这是个真实的教训：先用最兼容的试通，再换成最合适的。**

---

# 第 2 章 选方案：三种部署方式

## 2.1 方案A：公网 VPS（新手首选）

```
你的设备 → 云服务器（有公网IP）→ 目标网站
```

**优点**
- 有独立公网 IP，不用折腾 NAT
- 机房线路好，速度快
- 配置简单，10 分钟能通

**缺点**
- 要花钱（便宜的 $5/月 左右）
- IP 可能被封

**适合**：所有人，尤其是新手。

## 2.2 方案B：家用宽带 + UPnP 打洞（免费但麻烦）

```
你的设备 → 你家宽带（动态IP）→ 路由器开洞 → 家里的电脑/树莓派 → 目标网站
```

**优点**
- 不花钱（用闲置设备）
- IP 干净，不容易被封
- 出口 IP 在本地（能访问地区限定服务）

**缺点**
- 家里**必须有公网 IP**（很多宽带没有）
- 要处理动态 IP（需要 DDNS）
- 要处理端口映射（需要 UPnP）
- 上行带宽通常远小于下行
- **速度上限比机房低很多**（见第 8 章实测）

**适合**：想省钱、或者需要本地出口 IP 的人。

## 2.3 方案C：CDN 中转

把节点藏在 Cloudflare 等 CDN 后面，用 CDN 的 IP 当入口。

**优点**：IP 被封了换 CDN 的就行，抗封锁强
**缺点**：只支持 TLS 类协议（Hysteria2 不行），速度受 CDN 限制

**适合**：IP 经常被封的人。

## 2.4 决策表

| 你的情况 | 选哪个 |
|---|---|
| 有预算、想要省事 | **方案A** |
| 有闲置设备、有公网 IP | 方案B |
| 家里没公网 IP | **只能方案A或C** |
| 追求最高速度 | **方案A** |
| 想要地区限定服务 | 方案B（本地出口） |

> ⚠️ **判断"有没有公网 IP"的方法**（方案B 的前提）：
>
> 1. 在路由器管理页看 WAN 口 IP
> 2. 在电脑上打开 `https://ifconfig.me` 看看到的 IP
> 3. **两个 IP 一样** → 有公网 IP
> 4. **不一样** → 你在 NAT 后面，或者被运营商放进了大内网（CGNAT）
> 5. 如果 WAN IP 是 `100.64.x.x` 开头 → **CGNAT，方案B 彻底不可用**

---

# 第 3 章 方案A：VPS 部署 Hysteria2（新手首推）

> 这一章是"标准流程"。如果你只有一台 VPS，照着做完就能用。
> 命令都是可以直接复制粘贴的。

## 3.1 买机器要注意什么

| 项目 | 建议 |
|---|---|
| **系统** | Ubuntu 22.04 / Debian 12（**别用 CentOS 7，太老**） |
| **架构** | x86_64（amd64）最通用；ARM 也行但要注意下对版本 |
| **位置** | 离你近、且线路好的。日本/香港/新加坡延迟低，美西带宽大 |
| **带宽** | 至少 100Mbps，最好不限流量 |
| **内存** | 1GB 就够（Hysteria2 很省） |

**怎么判断这家的线路好不好**：

先买一个月最便宜的试，用下面第 8 章的方法测丢包率。**丢包 > 5% 的直接换一家**。

## 3.2 第一步：登录服务器

**Windows**：打开 PowerShell 或 CMD

```bash
ssh root@你的服务器IP
```

第一次连会问 `Are you sure you want to continue connecting?` → 输入 `yes` 回车
然后输入密码（**输入时屏幕不显示，这是正常的**）

**登录成功的标志**：

```
root@yourhostname:~#
```

看到 `#` 就说明你是 root（最高权限）了。

> 💡 **小知识**：`root` 是 Linux 的最高权限账号。
> 提示符里 `#` 代表 root，`$` 代表普通用户。

## 3.3 第二步：开 BBR（必做，能快 10 倍）

**为什么要做**：BBR 是谷歌的拥塞控制算法，它不像传统 TCP 那样"一丢包就减速"，而是**测量实际带宽来调整**。在有丢包的跨境链路上，BBR 通常能把速度提升 5~10 倍。

**做法**：

```bash
# 1. 写入配置
cat >> /etc/sysctl.conf << 'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.ipv4.tcp_rmem=4096 87380 33554432
net.ipv4.tcp_wmem=4096 65536 33554432
net.core.rmem_max=33554432
net.core.wmem_max=33554432
EOF

# 2. 立即生效
sysctl -p
```

**验证**：

```bash
sysctl net.ipv4.tcp_congestion_control
```

**正确输出**：

```
net.ipv4.tcp_congestion_control = bbr
```

> ⚠️ **如果输出是 `cubic` 或报错**：
> 说明你的内核不支持或没装模块。执行 `modprobe tcp_bbr` 再试。
> 还不行就是内核太老（< 4.9），需要升级内核或换系统。

**逐行解释这些参数**：

| 参数 | 作用 |
|---|---|
| `default_qdisc=fq` | 队列调度器。BBR **必须**配 fq，否则效果打折 |
| `tcp_congestion_control=bbr` | 使用 BBR 算法 |
| `tcp_rmem/wmem` | TCP 收发缓冲区。跨境链路延迟高，需要大缓冲 |
| `rmem_max/wmem_max` | 缓冲区上限。默认太小，会成为瓶颈 |

## 3.4 第三步：安装 Hysteria2

**为什么不用一键脚本**：一键脚本方便，但出问题你不知道为什么。这里手动装，每一步都看得见。

```bash
# 1. 判断你的系统架构
uname -m
```

| 输出 | 下载哪个版本 |
|---|---|
| `x86_64` | `hysteria-linux-amd64` |
| `aarch64` | `hysteria-linux-arm64` |
| `armv7l` | `hysteria-linux-arm` |

```bash
# 2. 下载（以 x86_64 为例，其它架构换文件名）
curl -L -o /usr/local/bin/hysteria \
  "https://github.com/apernet/hysteria/releases/latest/download/hysteria-linux-amd64"

# 3. 加执行权限
chmod +x /usr/local/bin/hysteria

# 4. 验证
hysteria version
```

**正确输出**（版本号可能不同）：

```
Version:        v2.x.x
```

> ⚠️ **如果下载失败**：
> - 国内服务器连 GitHub 可能超时 → 用 `-x 代理` 参数，或先本地下载再上传（`scp`）
> - 报 `cannot execute binary file` → **架构下错了**，回去看 `uname -m`

## 3.5 第四步：生成 TLS 证书

**为什么要证书**：Hysteria2 **强制要求 TLS**。目的有两个：

1. 加密（别人看不懂你的流量）
2. 伪装（让你的流量看起来像正常的 HTTPS 网页访问）

**两种选择**：

| 方式 | 优点 | 缺点 |
|---|---|---|
| **自签证书**（推荐新手） | 不用域名，1 条命令搞定 | 客户端要"跳过验证"或"固定指纹" |
| 域名 + Let's Encrypt | 更"正规"，不容易被识别 | 需要域名，要配置自动续期 |

**这里讲自签证书**：

```bash
mkdir -p /etc/hysteria
cd /etc/hysteria

# 生成 EC 证书，CN 写一个真实存在的网站名（伪装用）
# 🔴 -addext "subjectAltName=..." 这一行绝对不能省，理由见下面的红框
openssl req -x509 -nodes -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 \
  -keyout /etc/hysteria/key.pem \
  -out /etc/hysteria/cert.pem \
  -subj "/CN=www.bing.com" \
  -addext "subjectAltName=DNS:www.bing.com,DNS:bing.com" \
  -days 3650

chmod 600 /etc/hysteria/key.pem
```

> 🔴🔴 **这一节是整份文档里最容易踩、后果最严重的坑。**
>
> **只写 `-subj "/CN=xxx"` 而不写 `-addext subjectAltName`，生成的证书是「无扩展」证书。**
> 现代 TLS 栈（Go / Chrome / v2rayN / sing-box）**一律拒绝这种证书**，报错是：
>
> ```
> x509: certificate relies on legacy Common Name field, use SANs instead
> ```
>
> **客户端表现就是：延迟 -1、连不上。而且服务端日志里看起来一切正常**
> （`server up and running`，端口也在听），你会把客户端翻个底朝天也查不出来。
>
> 这不是客户端问题，**是服务端证书本身不合格**。

**验证（必须做，两条都要通过）**：

```bash
ls -la /etc/hysteria/
openssl x509 -in /etc/hysteria/cert.pem -noout -subject -dates

# 🔴 这条是重点：必须看到 Subject Alternative Name
openssl x509 -in /etc/hysteria/cert.pem -noout -ext subjectAltName
```

**正确输出**：

```
subject=CN = www.bing.com
notBefore=...
notAfter=...

X509v3 Subject Alternative Name:
    DNS:www.bing.com, DNS:bing.com
```

**错误输出（看到这个就必须重生成证书）**：

```
subject=CN = www.bing.com
No extensions in certificate          ← ❌ 没有 SAN，客户端一定 -1
```

> 🔴🔴 **重新生成证书之后，必须重新生成客户端链接。**
>
> **每生成一次证书，指纹（SHA256）就变一次。**
> 而客户端链接里的 `pinSHA256=...` 是「只认这一张证书」的硬绑定。
> **证书换了、链接没换 → 指纹对不上 → 客户端 -1，而且错误信息往往只有 `-1`，
> 看不出是证书问题。**
>
> **这是实测踩过的坑**：服务端改完证书、`systemctl restart` 看起来一切正常，
> 旧链接导进客户端还是 -1，查半天以为端口/内核/网络有问题，其实只是指纹没更新。
>
> **规则：证书和服务端配置改完之后，永远重新跑一次 [3.10 节](#310-第九步生成客户端链接)
> 生成新链接，把旧节点从客户端删掉再导入。**
>
> 一条命令确认现在该用哪个指纹：
>
> ```bash
> openssl x509 -in /etc/hysteria/cert.pem -noout -fingerprint -sha256 \
>   | sed 's/.*=//' | tr -d ':' | tr 'A-Z' 'a-z'
> ```
>
> 输出必须和你链接里 `pinSHA256=` 后面那串**逐字相同**（64 位小写十六进制）。

> 💡 **为什么 CN 写 `www.bing.com`？**
> 因为证书里的域名越"普通"越好。用 `www.bing.com`、`www.microsoft.com` 这类
> 大网站的域名，流量特征更像正常访问。
> **注意**：这只是伪装，证书是自签的，浏览器不会真的信任它。
>
> 💡 **为什么 SAN 要写两个域名？**
> `www.bing.com` 是主域名（和 `sni` 一致），`bing.com` 是无 www 的备选，
> 这样客户端写哪个都不会因为域名不匹配被拒。**换伪装域名时，这里要同步改。**

## 3.6 第五步：写配置文件（逐行解释）

```bash
# 先生成一个随机密码
PW=$(head -c 16 /dev/urandom | od -An -tx1 | tr -d ' \n')
echo "你的密码是: $PW"
echo "$PW" > /etc/hysteria/password
chmod 600 /etc/hysteria/password
```

> ⚠️ **把打印出来的密码记下来**，后面生成客户端链接要用。

```bash
cat > /etc/hysteria/config.yaml << CFG
listen: :443

tls:
  cert: /etc/hysteria/cert.pem
  key: /etc/hysteria/key.pem
  # alpn 写上更明确（hysteria 内部默认也是 h3，实测不写也能用）
  alpn:
    - h3

auth:
  type: password
  password: $PW

masquerade:
  type: string
  string:
    content: "<html><body>404 Not Found</body></html>"
    statusCode: 404
    headers:
      content-type: text/html

quic:
  initStreamReceiveWindow: 8388608
  maxStreamReceiveWindow: 8388608
  initConnReceiveWindow: 20971520
  maxConnReceiveWindow: 20971520
  maxIdleTimeout: 60s
  keepAlivePeriod: 10s
CFG
```

> 💡 **关于 `tls.alpn: [h3]`：写上更明确，但它不是「-1」的原因。**
>
> 实测结论（控制变量测过）：
>
> | 服务端 alpn | 客户端 | 结果 |
> |---|---|---|
> | 写了 `h3` | pin 校验 | ✅ 通 |
> | **完全没写 alpn** | pin 校验 | ✅ **照样通**（hysteria 内部默认用 h3）|
> | 写了 `h3` | 客户端 alpn 写成 `h2` | ✅ 也通（服务端不强制）|
>
> 所以 **alpn 漏写不会导致 -1**，别在这上面浪费时间。
> 仍然建议写上，因为语义明确、换别的客户端时更保险。
>
> 🔴 **真正会导致 -1 的是证书，见 [3.5](#35-第四步生成-tls-证书) 的 SAN 和指纹两条。**

**每一段在做什么**：

| 配置 | 含义 | 为什么这么设 |
|---|---|---|
| `listen: :443` | 监听所有网卡的 443 端口 | 443 是 HTTP/3 标准端口，运营商保障最好 |
| `tls.alpn: [h3]` | 声明 ALPN 为 h3 | 建议写；**不写也能用，不是 -1 的原因** |
| `tls.cert/key` | 证书路径 | 上一步生成的（**必须带 SAN**）|
| `auth.type: password` | 用密码认证 | 最简单 |
| `auth.password` | 密码 | 上一步生成的随机值 |
| `masquerade.type: string` | 有人用浏览器访问时返回什么 | 返回一个 404 页面，看起来像个普通网站 |
| `initStreamReceiveWindow: 8388608` | 每个流的接收窗口 8MB | **默认值对高延迟链路太小，会限制速度** |
| `maxConnReceiveWindow: 20971520` | 整个连接 20MB | 同上 |
| `maxIdleTimeout: 60s` | 空闲 60 秒才断 | 默认 30s，高丢包链路容易误断 |
| `keepAlivePeriod: 10s` | 每 10 秒发心跳 | 保持 NAT 映射不过期 |

> 🔴 **这里踩过一个坑，务必注意**：
> 最初我把 `masquerade` 配成了 `type: proxy`（反向代理到 bing.com）。
> 结果**每次有人探测端口，服务器就要去连 bing.com，那条连接一超时，
> 整个 Hysteria2 连接就被判定异常断开**。
> 日志里全是 `timeout: no recent network activity`。
> **改成静态字符串响应后才稳定。**

> 💡 **关于端口 443（先看这段，免得后面绕路）**
>
> 本节示例用的是 `listen: :443`。
> 如果你**打算做 [3.12](#312-第十一步硬性要求不可跳过同机再部署一条-vlessreality)**（强烈建议做，
> 因为不做的话客户端旧版内核会一直 `-1`），那么 Hysteria2 最终要挪到 **10002**。
>
> **端口怎么定：443 或高位端口都可以，没有「必须用 443」这回事。**
>
> 实测过两台上万端口的节点、以及一台 10002 端口的生产机都跑得很稳。
> **端口本身不是 -1 的原因**，只要满足下面三点：
>
> | 要求 | 说明 |
> |---|---|
> | UDP | Hysteria2 走 UDP，别只开 TCP |
> | 防火墙/安全组放行 | 系统防火墙 + 云安全组两层都要开 |
> | 客户端链接端口一致 | 链接里的端口必须等于 `listen` 的端口 |
>
> **唯一要注意的**：443 是 HTTP/3 的标准端口，运营商保障最好；
> 如果你所在网络对非标 UDP 特别严，**优先试 443**。
> 但不要把它当成教条 —— **高位端口一样能用**。
>
> 💡 **TCP 443 和 UDP 443 不冲突**：nginx 占 TCP 443、Hysteria2 用 UDP 443，可以同时跑。

### 3.6.1 🔴 配置完立刻做这个自检（防止「配完还是 -1」）

**这一段是硬性要求。**

下面这张表来自**控制变量实测**（同一台服务器，逐项改、逐项测），
不是推测。**表里标 🔴 的两项是决定性的，其余是次要项。**

#### 实测结论表（这是判断 -1 的唯一依据）

| 服务端证书 | 客户端写法 | 结果 |
|---|---|---|
| **无 SAN**（只有 CN）| `pinSHA256`（指纹**正确**）| ❌ **失败** |
| **无 SAN**（只有 CN）| `insecure=1` | ✅ 通 |
| **有 SAN** | `pinSHA256`（指纹**正确**）| ✅ 通 |
| 有 SAN | `pinSHA256`（指纹是**旧的**）| ❌ **失败** |
| 有 SAN | `alpn` 写成 `h2`（错的）| ✅ 通 |
| 有 SAN，服务端**不写 alpn** | `pinSHA256` | ✅ 通 |

**从这张表能读出三件事：**

1. 🔴 **证书没有 SAN = 必挂**（用 pin 时）。只有 `insecure=1` 能绕过。
2. 🔴 **指纹和当前证书不匹配 = 必挂**（哪怕证书本身是好的）。
3. ⚪ **alpn 不是必要条件**，写错/不写都能通 —— 别在这上面浪费时间。

#### 逐项对照表

| # | 项 | 级别 | 生产机上的值 | 缺了会怎样 |
|---|---|---|---|---|
| **1** | 🔴 **证书必须带 SAN** | **决定性** | ⚠️ 见下方注意 | **pin 校验必失败 → -1** |
| **2** | 🔴 **链接 `pinSHA256` == 当前证书指纹** | **决定性** | 每次换证书都要重算 | **指纹不符 → -1** |
| 3 | 证书 + 私钥路径正确、未过期 | 必须 | `cert.pem` / `private.key` | 服务起不来 |
| 4 | 链接带 `security=tls` | 必须 | `security=tls` | 显示"未使用加密连接" |
| 5 | 链接 `sni` 与证书域名一致 | 必须 | `www.bing.com` | 校验失败 |
| 6 | 链接给 `pinSHA256` 或 `insecure=1` | 必须 | `insecure=0&pinSHA256=...` | 自签证书校验失败 |
| 7 | UDP 端口 + 防火墙/安全组放行 | 必须 | 任意（443 或高位）| 连不上 |
| 8 | 链接端口 == 服务端 `listen` 端口 | 必须 | 一致 | 连不上 |
| 9 | 密码正确 | 必须 | 随机串 | 认证失败 |
| 10 | masquerade 用 `string` 不用 `proxy` | 建议 | static string | 用一会儿就断 |
| 11 | `tls.alpn: [h3]` | **可选** | `["h3"]` | **不影响，写不写都能通** |

> 🔴 **第 1 项的关键细节（最容易误判）**：
>
> 参考机 32.188.73.145 的证书其实是**无 SAN** 的（`No extensions in certificate`），
> 它的客户端能连，是因为**它的链路正好走通了 `insecure` 那条路**。
> **但你如果发的是 `pinSHA256` 链接，无 SAN 证书必挂**（实测 ①）。
>
> **所以不要照抄「无 SAN 也能用」这个结论 —— 那是赌客户端行为。**
> **正确做法：生成证书时就带 SAN**，这样 pin 和 insecure 两条路都通。

> 🔴 **第 2 项：动过证书，必须重发链接。**
>
> **重新生成证书 → 指纹变 → 之前发出去的所有链接全部作废。**
> 必须重跑 [3.10](#310-第九步生成客户端链接) 生成新链接，
> 并让客户端**删掉旧节点再导入**。
>
> 实测踩过：服务端改完看着一切正常，旧链接导进去还是 `-1`，
> 查端口、查内核、查网络兜一圈，其实只是指纹没更新。
>
> 核对命令（两边必须逐字相同，64 位小写十六进制）：
>
> ```bash
> openssl x509 -in /etc/hysteria/cert.pem -noout -fingerprint -sha256 \
>   | sed 's/.*=//' | tr -d ':' | tr 'A-Z' 'a-z'
> ```

**自检脚本（复制粘贴就能跑，全绿才叫配好）**

```bash
#!/bin/bash
# 保存为 /tmp/check-hy2.sh 然后 bash /tmp/check-hy2.sh
CFG=/etc/hysteria/config.yaml
CERT=/etc/hysteria/cert.pem
PASS=0; FAIL=0
ck(){ if [ "$2" = "1" ]; then echo "  ✅ $1"; PASS=$((PASS+1)); else echo "  ❌ $1"; FAIL=$((FAIL+1)); fi; }

echo "=== Hysteria2 配置自检 ==="

# 1 alpn h3
# 1 🔴 证书有 SAN（决定性，最优先）
openssl x509 -in "$CERT" -noout -ext subjectAltName 2>/dev/null | grep -q "DNS:" \
  && ck "证书含 SAN（决定性）" 1 || ck "证书无 SAN —— pin 校验必失败，必须重生成" 0

# 2 证书文件存在且未过期
[ -f "$CERT" ] && [ -f /etc/hysteria/key.pem ] && ck "证书和私钥文件存在" 1 || ck "证书或私钥缺失" 0
openssl x509 -in "$CERT" -noout -checkend 86400 >/dev/null 2>&1 \
  && ck "证书未过期" 1 || ck "证书已过期或即将过期" 0

# 3 服务在跑
systemctl is-active --quiet hysteria-server && ck "服务 active" 1 || ck "服务未运行" 0

# 4 端口在听
PORT=$(grep -oP "^listen:\s*:\K[0-9]+" "$CFG")
ss -uln 2>/dev/null | grep -q ":$PORT " && ck "UDP $PORT 在监听" 1 || ck "UDP $PORT 未监听" 0

# 5 masquerade 不是 proxy
grep -q "type: proxy" "$CFG" && ck "masquerade 用了 proxy（会掉线）" 0 || ck "masquerade 不是 proxy" 1

echo ""
echo "【当前证书指纹】客户端链接里的 pinSHA256 必须等于它："
openssl x509 -in "$CERT" -noout -fingerprint -sha256 2>/dev/null \
  | sed 's/.*=//' | tr -d ':' | tr 'A-Z' 'a-z'

echo ""
echo "结果：通过 $PASS 项，失败 $FAIL 项"
[ "$FAIL" -eq 0 ] && echo "→ 服务端没问题，可以去配客户端了" || echo "→ 先把上面 ❌ 的修掉，否则客户端一定 -1"
```

**客户端链接也必须过这一关**（对着生成的链接逐字看）：

```
hysteria2://密码@IP:端口?security=tls&alpn=h3&insecure=0&allowInsecure=0&sni=www.bing.com&pinSHA256=指纹#名字
                 ↑          ↑        ↑                        ↑
              必须有     可选      必须匹配证书 SAN 的域名      必须有，且必须等于当前证书指纹
```

| 链接里出问题 | 客户端表现 | 级别 |
|---|---|---|
| **`pinSHA256` 与服务端当前指纹不一致** | -1 | 🔴 决定性 |
| 没给 `pinSHA256` 也没给 `insecure=1` | 自签证书校验失败 → -1 | 🔴 |
| `security=tls` 缺失 | 「当前节点未使用加密连接」+ -1 | 必须 |
| `sni` 缺失或与证书域名不符 | -1 | 必须 |
| `alpn=h3` 缺失 | **不影响**（实测照样通）| 可选 |
| 端口与 `listen` 不一致 | 连不上 | 必须 |

> 🔴 **一句话总结（按优先级）**：
> **① 证书必须有 SAN　② 链接指纹必须等于当前证书指纹　③ `security=tls` + `sni` 必须对。**
> **这三条齐了就不会 -1。`alpn` 和「端口用哪个」都不影响。**

## 3.7 第六步：设置开机自启

**为什么需要**：不然服务器一重启，节点就没了。

```bash
cat > /etc/systemd/system/hysteria-server.service << 'UNIT'
[Unit]
Description=Hysteria2 Server
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/hysteria server -c /etc/hysteria/config.yaml
WorkingDirectory=/etc/hysteria
Restart=always
RestartSec=5
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
UNIT

systemctl daemon-reload
systemctl enable hysteria-server
systemctl start hysteria-server
```

**逐行解释**：

| 行 | 作用 |
|---|---|
| `After=network.target` | 等网络就绪再启动 |
| `Restart=always` | **挂了自动拉起**，这是保命的关键 |
| `RestartSec=5` | 挂了等 5 秒再拉起（太快会疯狂重启） |
| `LimitNOFILE=65535` | 允许打开更多文件描述符（连接数上限） |
| `enable` | 开机自启 |
| `start` | 现在立刻启动 |

**验证**：

```bash
systemctl status hysteria-server
```

**正确输出**（关键看这两行）：

```
   Active: active (running) since ...
     ...
   INFO  server up and running  {"listen": ":443"}
```

## 3.8 第七步：放行防火墙端口

**为什么需要**：很多云服务器默认只开 22（SSH）端口，其它端口外面连不进来。

```bash
# 如果你的系统用 ufw（Ubuntu 默认）
ufw allow 443/udp
ufw allow 443/tcp

# 如果用的是 firewalld（部分系统）
firewall-cmd --permanent --add-port=443/udp
firewall-cmd --permanent --add-port=443/tcp
firewall-cmd --reload

# 如果没有防火墙（或想确认）
ufw status
```

> 🔴 **注意是 `443/udp` 不是 `443/tcp`！**
> Hysteria2 走 **UDP**。**只开 TCP 是连不上的，这是最常见的错误之一。**
> 建议 UDP 和 TCP 都开（TCP 用于 masquerade 的网站伪装）。

**⚠️ 如果你要做 3.12（双协议），这里一次把两个端口都放行：**

```bash
# Hysteria2 用 UDP 10002（或你实际用的端口）
# REALITY  用 TCP 44444
ufw allow 10002/udp
ufw allow 44444/tcp

# firewalld 同理
# firewall-cmd --permanent --add-port=10002/udp
# firewall-cmd --permanent --add-port=44444/tcp
# firewall-cmd --reload
```

> **放行规则要和实际监听端口一致。** 端口改了但防火墙没改 = 白配，
> 症状是「服务端自己看是 active，客户端怎么都连不上」。

**还有一层：云厂商的安全组**

阿里云/腾讯云/AWS 等，除了系统防火墙，还有一个"安全组"（在网页控制台设置）。

**必须去控制台放行对应端口的 UDP**，否则系统防火墙开了也没用。
做 3.12 的话，**安全组里 UDP 10002 和 TCP 44444 都要加**。

## 3.9 第八步：确认服务真的在监听

```bash
ss -ulnp | grep 443        # 如果你按示例用了 443
ss -ulnp | grep 10002      # 如果你已经改成 10002
```

**正确输出**：

```
UNCONN  0  0  *:443  *:*  users:(("hysteria",pid=1234,fd=5))
```

看到 `UNCONN`（UDP 用这个状态显示）和 `hysteria` 就对了。

## 3.10 第九步：生成客户端链接

这是**最关键也最容易错的一步**。链接格式直接决定客户端能不能连上。

**你需要三个信息**：

```bash
# 1. 密码
cat /etc/hysteria/password

# 2. 证书指纹（自签证书靠这个让客户端验证）
openssl x509 -in /etc/hysteria/cert.pem -noout -fingerprint -sha256 \
  | sed 's/.*=//' | tr -d ':' | tr 'A-Z' 'a-z'

# 3. 你的服务器 IP
curl -s ifconfig.me
```

**然后拼出链接**（把三个值填进去）：

```
hysteria2://你的密码@你的IP:443?security=tls&alpn=h3&insecure=0&allowInsecure=0&sni=www.bing.com&pinSHA256=证书指纹#我的节点
```

**举个完整例子**：

```
hysteria2://a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6@203.0.113.10:443?security=tls&alpn=h3&insecure=0&allowInsecure=0&sni=www.bing.com&pinSHA256=df094958a863e537a65584661dafb878e3cbd80f6135715ea57647ddb2afa16f#我的第一个节点
```

> 🔴🔴 **这一段是全篇最大的坑，我在这里卡了很久：**
>
> **必须带 `security=tls` 和 `alpn=h3`！**
>
> 我第一次给的链接是这样的：
> ```
> hysteria2://密码@IP:443/?sni=www.bing.com&insecure=1#节点名
> ```
> 看起来能懂，但**客户端（v2rayN/v2rayNG）靠 `security` 参数判断"这个节点加不加密"**。
> 我没写 `security=tls`，客户端就认为"这是个明文节点"，于是：
> - 显示警告 **"当前节点未使用加密连接"**
> - 延迟测试显示 **-1**（连不上）
> - **但服务器其实完全正常！**
>
> **还有个小细节**：端口后面直接跟 `?`，不要写成 `/?`（多了个斜杠某些解析器会出错）。

**`insecure` 和 `pinSHA256` 二选一**：

| 方式 | 写法 | 安全性 |
|---|---|---|
| 固定指纹（推荐） | `insecure=0&pinSHA256=指纹` | 更高，能防中间人 |
| 跳过验证（简单） | `insecure=1&allowInsecure=1` | 较低，但一定能连上 |

**先用 `insecure=1` 试通**，通了再换成 `pinSHA256`。

## 3.11 第十步：客户端连接

见 [第 5 章](#第-5-章-客户端配置)。

> ⚠️ **看到这里不要停。第 3 章还没完，必须继续做 [3.12](#312-第十一步硬性要求不可跳过同机再部署一条-vlessreality)。**
> 3.1 → 3.11 只做出了 Hysteria2 一个协议，**在这种状态下交付是半成品**。


## 3.12 🔴 第十一步（硬性要求，不可跳过）：同机再部署一条 VLESS+REALITY

> **本节不是可选项。**
> 只部署 Hysteria2 的节点，迟早会遇到「延迟永远 -1」的死坑，而且极难排查。
> 这一节把那个坑一次性堵死。**跳过本节 = 后面一定要回来补。**

### 3.12.1 为什么必须做

**先说清楚：`-1` 的主要根因在服务端，不在客户端版本。**
（证书没 SAN、TLS 没声明 alpn —— 见 [3.5](#35-第四步生成-tls-证书)、[3.6](#36-第五步写配置文件逐行解释)。
那两个坑修好之后，Hysteria2 本身是能正常用的。）

**那为什么还要加一条 REALITY？因为客户端这侧仍有两个不可控因素：**

| 不可控因素 | 后果 | REALITY 能否规避 |
|---|---|---|
| v2rayN 的延迟测试对「Xray 内核 + Hysteria2」支持不完善 | 代理实际能用，界面仍可能显示 -1 | ✅ 走 TCP，测得出 |
| 网络/运营商封 UDP 或对 UDP 限速 | Hysteria2 直接不可用 | ✅ 走 TCP，不受影响 |
| 客户端内核版本差异 | 部分旧版本不认 Hysteria2 | ✅ 从 Xray 1.8.0 就支持 |

> ⚠️ **不要用「Xray 版本号」来判断 -1 的原因。**
> 实测过：**Xray 版本很新，v2rayN 里配 Hysteria2 照样可能显示 -1** —— 那是
> v2rayN 测试实现的问题，不是内核能力问题，**升级内核解决不了**。
> 判断 `-1` 请按 [7.3](#73-症状延迟显示--1) 的顺序查，**优先查服务端**。

**REALITY 的额外好处**：

- **完全不需要证书** —— 不走 `allowInsecure`、不会证书过期、不会 SAN/CN 不匹配
- 复用真实网站（如 apple.com）的 TLS 握手，抗主动探测能力最强
- 走 TCP，**v2rayN 的各路测速都能正常出数字**

所以结论是：

> **Hysteria2 负责跑速度，VLESS+REALITY 负责保底。两个都部署才叫交付完整。**

### 3.12.2 端口规划

| 协议 | 传输 | 端口 | 给哪个客户端 |
|---|---|---|---|
| Hysteria2 | **UDP** | 443 或任意高位端口（如 10002）| sing-box / mihomo（快，抗丢包）|
| VLESS + REALITY | **TCP** | 44444 | 所有版本 Xray（保底）|

**原则：一个 UDP 一个 TCP，端口分开即可，互不冲突。**

> **端口本身不是 -1 的原因。**
> 实测过：上万端口的 Hysteria2 节点、10002 端口的生产机，全部正常。
> 只要 **UDP + 防火墙放行 + 链接端口与服务端一致**，用哪个端口都行。
>
> 💡 **想简单点就用 UDP 443** —— 它是 HTTP/3 标准端口，运营商保障最好，
> 而且**和 nginx 的 TCP 443 不冲突**（两个独立的端口空间）。
> 但这不是硬性要求。

### 3.12.3 服务端：部署 REALITY（本机实测通过）

环境：Ubuntu 22.04 / x86_64。以下六步按顺序执行。

#### 第一步：装 Xray

```bash
cd /usr/local/bin
curl -L -o /tmp/xray.zip \
  https://github.com/XTLS/Xray-core/releases/latest/download/Xray-linux-64.zip

mkdir -p /usr/local/share/xray
cd /usr/local/share/xray && unzip -o /tmp/xray.zip
chmod +x /usr/local/share/xray/xray

/usr/local/share/xray/xray version      # 确认能跑
```

#### 第二步：生成 REALITY 密钥对

```bash
/usr/local/share/xray/xray x25519
```

输出三行，**立刻记下来**：

```
PrivateKey: 0MEzge-WOJMEfPc-A3QBxFC1Nsv75DIuNKKKd_tQf20          ← 填服务端配置
Password (PublicKey): h8mv4Vn53rldw0XZok3Lo_kxVbZD54VrAhPIlvZ_wx4 ← 填客户端链接 pbk
Hash32: dU1FfEMof1G0jSKOL7j30LvedjNJa9G2ATsNtP_KUBA              ← 用不到，忽略
```

> ⚠️ **PrivateKey 进服务端，PublicKey 进客户端链接。** 两个搞反 = 一定连不上，
> 而且报错信息完全看不出是搞反了（会表现为连不上/超时）。

#### 第三步：生成 UUID 和 shortId

```bash
UUID=$(cat /proc/sys/kernel/random/uuid);  echo "UUID=$UUID"
SID=$(head -c 4 /dev/urandom | od -An -tx1 | tr -d ' \n'); echo "SID=$SID"
```

记下这两个值，后面客户端链接要用。

#### 第四步：写配置文件

路径 `/usr/local/share/xray/config.json`：

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "tag": "vless-reality",
      "listen": "0.0.0.0",
      "port": 44444,
      "protocol": "vless",
      "settings": {
        "clients": [ { "id": "把UUID填这里", "flow": "xtls-rprx-vision" } ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "show": false,
          "dest": "apple.com:443",
          "xver": 0,
          "serverNames": ["apple.com"],
          "privateKey": "把PrivateKey填这里",
          "shortIds": ["把SID填这里"]
        }
      },
      "sniffing": { "enabled": true, "destOverride": ["http", "tls"] }
    }
  ],
  "outbounds": [
    { "tag": "direct", "protocol": "freedom" },
    { "tag": "block", "protocol": "blackhole" }
  ]
}
```

**逐行说人话**：

| 字段 | 作用 | 踩坑提醒 |
|---|---|---|
| `flow: xtls-rprx-vision` | XTLS 流控，减握手开销 | **必须和客户端一致**，不写会掉速 |
| `dest: apple.com:443` | 伪装目标：握手时真去连 apple.com | 选一个 TLS1.3 + H2 的境外大站 |
| `serverNames` | 允许的 SNI | **必须和 dest 的域名一致** |
| `privateKey` | 第二步的 PrivateKey | **不是 PublicKey** |
| `shortIds` | 短 ID，对应客户端 `sid` | 别用空字符串 |

> 💡 **整个 REALITY 配置里没有 `certificateFile` / `keyFile`。**
> 这不是漏写——REALITY 本来就不用证书，这正是它比自签 TLS 稳的原因。

> 🔴 **`dest` 有一个硬前提：服务器自己必须能连上它。**
>
> REALITY 的握手流程是：客户端来 → **服务端替客户端去连 `dest`** → 把真实站点的
> 证书原样转回去。**如果服务器连不上 `dest`，握手直接失败，客户端表现为超时/连不上**
> （注意：不是 -1，是连不上或超时，所以很多人查错方向）。
>
> **部署前先验这一步：**
>
> ```bash
> # 服务器上执行，必须能拿到证书，不能超时
> timeout 8 openssl s_client -connect apple.com:443 -servername apple.com </dev/null 2>/dev/null \
>   | openssl x509 -noout -subject
> ```
>
> - **有输出**（`subject=CN = apple.com`）→ 可以用
> - **超时 / 拒绝 / 无输出** → 换一个 `dest`，重试
>
> **换 `dest` 的挑选标准**：
> 1. 服务器连得上（上面的命令能出证书）
> 2. 支持 **TLS 1.3** 和 **HTTP/2**
> 3. 域名和 IP 都在境外、是大站（如 `www.apple.com`、`www.microsoft.com`、`www.cloudflare.com`）
> 4. `dest` 的域名、`serverNames`、客户端链接的 `sni` —— **三处必须完全一致**
>
> ⚠️ 换 `dest` 后，**客户端链接的 `sni=` 也要跟着改**，否则连不上。

#### 第五步：开机自启

```bash
cat > /etc/systemd/system/xray-reality.service << 'UNIT'
[Unit]
Description=Xray VLESS+REALITY
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/share/xray/xray run -c /usr/local/share/xray/config.json
Restart=always
RestartSec=5
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
UNIT

systemctl daemon-reload
systemctl enable --now xray-reality
systemctl is-active xray-reality      # 期望：active
```

#### 第六步：确认在监听

```bash
ss -tlnp | grep 44444     # 必须看到 xray
```

### 3.12.4 服务端：把 Hysteria2 挪到 10002

如果按 [3.6 节](#36-第五步写配置文件逐行解释) 已经把 Hysteria2 配在 443，改成 10002：

```bash
sed -i "s/^listen: :443/listen: :10002/" /etc/hysteria/config.yaml
grep -E "^listen" /etc/hysteria/config.yaml     # 确认变成 :10002
systemctl restart hysteria-server
ss -ulnp | grep 10002                           # 必须看到 hysteria
```

### 3.12.5 客户端链接：两条都要给

> **这一节是给客户端的人看的，也是最容易出错的地方。**
> 两个协议链接格式完全不同，**不要互相套用参数**。

#### ① VLESS + REALITY（保底，所有 Xray 都能用）

```
vless://UUID@服务器IP:44444?encryption=none&flow=xtls-rprx-vision&security=reality&sni=apple.com&fp=chrome&pbk=PUBLICKEY&sid=SID&type=tcp&headerType=none#节点名字
```

| 占位符 | 填什么 | 从哪来 |
|---|---|---|
| `UUID` | UUID | 第三步 |
| `PUBLICKEY` | **Password (PublicKey)** | 第二步 |
| `SID` | shortId | 第三步 |
| `sni` | `apple.com` | 和 `serverNames` 一致 |
| `fp` | `chrome` | uTLS 指纹，伪装成 Chrome |

🔴 **两个致命细节**：

1. `security=` 必须是 **`reality`**，**不是 `tls`**
2. **不要加** `insecure`、`allowInsecure`、`pinSHA256` —— REALITY 没有证书，加这些参数
   会让客户端行为异常，这是「明明服务端正常却连不上」的常见原因

#### ② Hysteria2（跑速度）

```
hysteria2://密码@服务器IP:10002?security=tls&alpn=h3&insecure=0&allowInsecure=0&sni=www.bing.com&pinSHA256=证书指纹#节点名字
```

- `security=tls` 必填，**漏了就显示「未使用加密连接」+ -1**
- `alpn=h3` 必填
- `pinSHA256` 用 [5.4 节](#54-证书指纹怎么算) 的方法算

### 3.12.6 验收清单（缺一条都算没做完）

| # | 检查项 | 怎么验 | 通过标准 |
|---|---|---|---|
| 1 | REALITY 在监听 | `ss -tlnp \| grep 44444` | 看到 `xray` |
| 2 | Hysteria2 在监听 | `ss -ulnp \| grep 10002` | 看到 `hysteria` |
| 3 | REALITY 能出口 | 客户端选 REALITY 节点访问 `myip.ipip.net` | 显示服务器 IP |
| 4 | Hysteria2 能出口 | 客户端选 Hysteria2 节点访问 `myip.ipip.net` | 显示服务器 IP |
| 5 | 两个都开机自启 | `systemctl is-enabled xray-reality hysteria-server` | 两行都 `enabled` |
| 6 | 客户端延迟不是 -1 | 用**「测试服务器真连接延迟」**（不是 Tcping） | 出具体毫秒数 |

> **第 3、4 条必须两条都验。** 只验一条就发出去，等于没验收。

### 3.12.7 一句话记住

> **Hysteria2 + REALITY 一起发，一个跑速度，一个保命。**
> 只发 Hysteria2，迟早被 `-1` 折磨。

---

# 第 4 章 方案B：家用宽带 + UPnP 打洞

> 这一章是"没有公网 VPS"时的办法，也是本次实战用的方案。
> **比方案A 复杂得多**，如果只是想用，直接用方案A。

## 4.1 先判断：你家能不能做（这步决定成败）

### 4.1.1 有没有公网 IP

```bash
# 在家里电脑上执行
curl ifconfig.me
```

得到 IP 后，去**路由器管理页面**看 WAN 状态里的 IP。

| 情况 | 判断 |
|---|---|
| 两个 IP **相同** | ✅ 有公网 IP，可以继续 |
| 两个 IP **不同** | ⚠️ 在 NAT 后面，需要打洞（继续看 4.1.2） |
| WAN IP 是 `100.64.x.x` | ❌ **CGNAT，做不了**，放弃 |
| WAN IP 是 `10.x` / `172.16-31.x` / `192.168.x` | ⚠️ 前面还有一层 NAT |

> 💡 **什么是 CGNAT**：运营商为了省 IP，把你放进了它的大内网。
> 你根本没有独立公网 IP，**任何端口映射都不可能成功**。
> 这是家用宽带做节点的最大杀手。
> **判断技巧**：`100.64.0.0/10` 这个网段就是 CGNAT 专用。

### 4.1.2 判断是不是"双层 NAT"

这是本次实战遇到的真实情况：

```
互联网
  ↓
[外层路由器] Orange Livebox  192.168.1.1    ← 运营商给的
  ↓
[内层路由器] TP-Link AX73    192.168.66.254 ← 自己的
  ↓
[目标设备] 树莓派            192.168.66.182
```

**怎么发现**：

```bash
# 1. 看自己的 IP 和网关
ip route | grep default
# 输出 example: default via 192.168.66.254 dev eth0

# 2. 问路由器要它看到的公网 IP（通过 UPnP）
# 如果这个 IP 和你 curl ifconfig.me 得到的不一样 → 双层 NAT
```

**好消息**：**内层路由器打洞通常就够了**。因为外层路由器是运营商配的，它的 NAT 一般是"宽松"的，内层映射的端口能直接透出去。

**所以：只需要在内层路由器（192.168.66.254）上做 UPnP 映射。**

## 4.2 找到路由器的 UPnP 地址

**为什么要找**：UPnP 没有固定地址，每个路由器的路径不一样，要先"问"出来。

```bash
# 1. 先确认路由器开了 UPnP（发 SSDP 发现包）
#    最简单的方法：直接用 curl 试探常见路径

# 常见路径列表（试哪个有返回就用哪个）
for p in /rootDesc.xml /igd.xml /upnp/control/WANIPConn1 /wirww/rootDesc.xml; do
  echo "--- 尝试 $p ---"
  curl -s -m 3 "http://192.168.66.254:1900$p" | head -5
done
```

**本次实战的结果**：TP-Link Archer AX73 的路径是 `/wirww/rootDesc.xml`

**从返回值里找 controlURL**：

```bash
curl -s "http://192.168.66.254:1900/wirww/rootDesc.xml" \
  | grep -A2 "WANIPConnection:1" \
  | grep controlURL
```

**正确输出**（本次实例）：

```
<controlURL>/wirww/ctl/IPConn</controlURL>
```

**所以这个路由器的 UPnP 控制地址是**：
```
http://192.168.66.254:1900/wirww/ctl/IPConn
```

## 4.3 写端口映射脚本

**原理**：通过 UPnP 的 SOAP 接口，向路由器发一个 `AddPortMapping` 请求，让它把外网端口转到内网设备的某个端口。

```bash
cat > /usr/local/lib/upnp-map.py << 'PYEOF'
#!/usr/bin/env python3
# 自动探测内网IP与默认网关，向路由器申请端口映射
# 可安全重复执行，兼作续期
import urllib.request, re, sys, socket, subprocess

# (外网端口, 内网端口, 协议, 描述)
MAPS = [
    (38443, 18388, 'TCP', 'proxy-tcp'),   # 代理的 TCP 端口
    (38222, 22,    'TCP', 'ssh'),         # SSH
    (38444, 38444, 'UDP', 'proxy-udp'),   # 代理的 UDP 端口（Hysteria2 要这个）
]
LEASE = 3600          # 租期(秒)，靠定时器续期

def local_ip():
    """自动探测本机内网 IP：假装要连外网，看内核选了哪块网卡"""
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    try:
        s.connect(('1.1.1.1', 80))
        return s.getsockname()[0]
    finally:
        s.close()

def gateway():
    """自动取默认网关"""
    try:
        out = subprocess.check_output(['ip', 'route'], text=True)
        for line in out.splitlines():
            if line.startswith('default'):
                return line.split()[2]
    except Exception:
        pass
    return None

PI_IP = local_ip()
GW    = gateway()

def ctrl_url():
    """依次尝试常见 rootDesc 路径，从里面解析出 controlURL"""
    last = None
    for path in ('/rootDesc.xml', '/wirww/rootDesc.xml', '/igd.xml'):
        try:
            rd = urllib.request.urlopen(
                'http://%s:1900%s' % (GW, path), timeout=6
            ).read().decode(errors='ignore')
            m = re.search(
                r'WANIPConnection:1</serviceType>.*?<controlURL>([^<]*)</controlURL>',
                rd, re.S)
            if m:
                return 'http://%s:1900%s' % (GW, m.group(1))
        except Exception as e:
            last = e
    if last:
        raise last
    raise RuntimeError('rootDesc 未找到')

def call(URL, action, inner):
    """发一个 SOAP 请求给路由器"""
    body = ('<?xml version="1.0"?>'
            '<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" '
            's:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"><s:Body>'
            '<u:%s xmlns:u="urn:schemas-upnp-org:service:WANIPConnection:1">%s</u:%s>'
            '</s:Body></s:Envelope>') % (action, inner, action)
    req = urllib.request.Request(URL, data=body.encode(), headers={
        'Content-Type': 'text/xml; charset="utf-8"',
        'SOAPAction': '"urn:schemas-upnp-org:service:WANIPConnection:1#%s"' % action})
    return urllib.request.urlopen(req, timeout=8).read().decode(errors='ignore')

def delmap(URL, port, proto):
    """先删旧映射，避免 'port already in use'"""
    try:
        call(URL, 'DeletePortMapping',
             '<NewRemoteHost></NewRemoteHost>'
             '<NewExternalPort>%d</NewExternalPort>'
             '<NewProtocol>%s</NewProtocol>' % (port, proto))
        return True
    except Exception:
        return False

def main():
    if not GW:
        print('ERR 无法确定默认网关')
        return 1
    print('LOCAL_IP=%s GATEWAY=%s' % (PI_IP, GW))
    try:
        URL = ctrl_url()
    except Exception as e:
        print('CTRL_ERR %s' % e)
        return 1

    for ext, intp, proto, desc in MAPS:
        delmap(URL, ext, proto)
        inner = ('<NewRemoteHost></NewRemoteHost>'
                 '<NewExternalPort>%d</NewExternalPort>'
                 '<NewProtocol>%s</NewProtocol>'
                 '<NewInternalPort>%d</NewInternalPort>'
                 '<NewInternalClient>%s</NewInternalClient>'
                 '<NewEnabled>1</NewEnabled>'
                 '<NewPortMappingDescription>%s</NewPortMappingDescription>'
                 '<NewLeaseDuration>%d</NewLeaseDuration>'
                 ) % (ext, proto, intp, PI_IP, desc, LEASE)
        try:
            call(URL, 'AddPortMapping', inner)
            print('ADD_OK %s %d->%s:%d' % (proto, ext, PI_IP, intp))
        except Exception as e:
            print('ADD_ERR %s %d->%d %s' % (proto, ext, intp, e))
    return 0

if __name__ == '__main__':
    sys.exit(main())
PYEOF

chmod +x /usr/local/lib/upnp-map.py
```

**测试运行**：

```bash
/usr/local/lib/upnp-map.py
```

**正确输出**：

```
LOCAL_IP=192.168.66.182 GATEWAY=192.168.66.254
ADD_OK TCP 38443->192.168.66.182:18388
ADD_OK TCP 38222->192.168.66.182:22
ADD_OK UDP 38444->192.168.66.182:38444
```

**每行在做什么**：

| 代码 | 作用 |
|---|---|
| `local_ip()` | 用"假装连 1.1.1.1"的技巧探测自己的内网 IP。**不要硬编码**，DHCP 会变 |
| `gateway()` | 从 `ip route` 里取默认网关。**也不要硬编码** |
| `ctrl_url()` | 依次试 3 个常见路径，找到能用的 rootDesc |
| `delmap()` | **先删再建**。很多路由器端口被占了就报错 |
| `LEASE=3600` | 映射 1 小时后过期。**必须配定时器续期**，否则 1 小时后自动断 |

## 4.4 定时续期（否则 1 小时后必断）

**为什么**：UPnP 映射是有租期的。**不续期，1 小时后自动失效。**这是很多人"用着用着突然连不上"的原因。

**这台机器没有 cron**（我们实测 `crontab` 命令都不存在），所以用 systemd timer：

```bash
# 1. 服务
cat > /etc/systemd/system/upnp-renew.service << 'EOF'
[Unit]
Description=Renew UPnP port mappings
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/lib/upnp-map.py
EOF

# 2. 定时器
cat > /etc/systemd/system/upnp-renew.timer << 'EOF'
[Unit]
Description=Renew UPnP mappings every 20 min

[Timer]
OnBootSec=120
OnUnitActiveSec=1200

[Install]
WantedBy=timers.target
EOF

# 3. 启用
systemctl daemon-reload
systemctl enable --now upnp-renew.timer
```

**验证**：

```bash
systemctl list-timers upnp-renew.timer
systemctl is-active upnp-renew.timer
```

> 💡 **`OnBootSec=120`**：开机 120 秒后才第一次跑，等网络就绪
> **`OnUnitActiveSec=1200`**：每 1200 秒（20 分钟）跑一次，远小于 1 小时租期，安全

## 4.5 DDNS：让域名跟着动态 IP 走

**为什么需要**：家用宽带的公网 IP **会变**（重新拨号、断电、运营商调整）。

一旦 IP 变了：
- 你的节点链接失效
- SSH 连不上
- **而你在外面，回不来改配置 → 死锁**

**解决**：用域名代替 IP，让设备每 5 分钟把最新 IP 报给 DDNS 服务。

### 4.5.1 注册 DuckDNS（免费）

1. 打开 <https://www.duckdns.org>
2. 用 GitHub / Google / Reddit 任一账号登录
3. 在 `add domain` 填一个前缀（比如 `mypi2026`），点 `add domain`
4. 页面顶部会显示你的 **token**（一长串），记下来

### 4.5.2 更新脚本

```bash
cat > /usr/local/lib/ddns-update.sh << 'EOF'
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
EOF

chmod +x /usr/local/lib/ddns-update.sh
```

**配置 token**：

```bash
cat > /etc/ddns.conf << 'EOF'
DUCKDNS_DOMAIN="mypi2026"
DUCKDNS_TOKEN="你的token"
EOF
chmod 600 /etc/ddns.conf
```

**三个关键设计**：

| 设计 | 为什么 |
|---|---|
| `&ip=` 留空 | 让 DuckDNS 用请求源 IP，不用自己判断（避免多网卡取错） |
| 处理 `KO` 回包 | DuckDNS 认证失败**不返回 HTTP 错误码，只返回字符串 KO** |
| 日志裁剪 500 行 | 长期运行不撑爆磁盘 |

### 4.5.3 定时器

```bash
cat > /etc/systemd/system/ddns.service << 'EOF'
[Unit]
Description=DuckDNS update
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/lib/ddns-update.sh
EOF

cat > /etc/systemd/system/ddns.timer << 'EOF'
[Unit]
Description=DuckDNS timer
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

**验证**：

```bash
tail -3 /var/log/ddns.log
# 正确输出： 2026-12-03T13:31:53Z OK public_ip=xxx.xxx.xxx.xxx duckdns=OK

# 在你的电脑上查域名
nslookup mypi2026.duckdns.org
# 应该返回你家当前的公网 IP
```

## 4.6 装 Hysteria2

**完全照第 3.4 ~ 3.9 节做**，只有一处不同：**监听端口用 38444 而不是 443**（因为 443 可能被家里其它服务占了）。

配置文件改成：

```yaml
listen: :38444
```

其余（证书、systemd、QUIC 参数）完全一样。

## 4.7 全链路验证清单

**按顺序验证，哪一步断了就停在那里查**：

| # | 验证什么 | 命令 | 期望 |
|---|---|---|---|
| 1 | 本机能启动服务 | `systemctl is-active hysteria-server` | `active` |
| 2 | 服务在监听 | `ss -ulnp \| grep 38444` | 有 `hysteria` |
| 3 | 端口映射建好了 | `/usr/local/lib/upnp-map.py` | `ADD_OK UDP 38444->...` |
| 4 | 域名解析对 | 在**外面**的电脑 `nslookup 你的域名` | 返回你家公网 IP |
| 5 | 外网能连到端口 | 在**外面**用客户端连 | 成功 |

> 🔴 **顺序很重要**：1→2→3→4→5。
> 如果第 5 步失败，先回去确认 1-4 都过了，**不要在客户端瞎调**。

---

# 第 5 章 客户端配置

## 5.1 Windows：v2rayN

### 5.1.1 下载安装

从 <https://github.com/2dust/v2rayN/releases> 下载 `v2rayN-windows-64.zip`，解压运行。

### 5.1.2 🔴 关键：内核怎么选（但看完必须再看 3.12）

**这是最容易卡住的地方，也是误判最多的地方。**

v2rayN 自带两个内核：

| 内核 | 支持什么 | 对 Hysteria2 |
|---|---|---|
| **Xray** | VMess、VLESS、Trojan、REALITY 等 TCP 类 | 新版**能跑**，但 v2rayN 的延迟测试**可能仍显示 -1** |
| **sing-box** | 上面全部 + Hysteria2、TUIC 等 QUIC 类 | 支持完整，测速正常 |

> 🔴 **反直觉的事实（实测踩过）：**
>
> **Xray 版本很新（> 25.x），在 v2rayN 里配 Hysteria2 照样可能显示 -1。**
> 这不代表 Xray 跑不了 Hysteria2 —— 命令行实测代理链路是通的、能出境外 IP。
> **是 v2rayN 的「延迟测试」对这个组合测不出来。**
>
> 所以：**不要用 Xray 版本号推断 -1 的原因，也不要靠升级内核解决 -1。**

#### 正确的排查顺序（照做，不要跳）

**第 1 步：先排除服务端（这才是 -1 的主要来源）**

| 检查 | 命令 | 通过标准 |
|---|---|---|
| 🔴 **证书有没有 SAN** | `openssl x509 -in /etc/hysteria/cert.pem -noout -ext subjectAltName` | 必须看到 `DNS:xxx`，**不是** `No extensions` |
| 🔴 **链接指纹是否等于当前证书指纹** | `openssl x509 -in ... -fingerprint -sha256` 与链接里 `pinSHA256=` 对比 | 两串 64 位十六进制**逐字相同** |
| 服务在跑、端口在听 | `systemctl is-active hysteria-server` / `ss -ulnp \| grep :端口` | active + 能看到 hysteria |

**前两条任一不满足 → 客户端不管什么版本、怎么改链接，全是 -1。**
详见 [3.5](#35-第四步生成-tls-证书) 和 [3.6.1](#361-配置完立刻做这个自检防止配完还是--1)。

> ⚪ **不用查的**：`tls.alpn` 有没有写、端口是不是 443 —— 实测都不影响。

**第 2 步：Hysteria2 就用 sing-box 内核**

`设置` → `内核设置` → Hysteria2 那一行选 **sing-box**（版本 ≥ 1.8）

> 不是为了「因为 Xray 不支持」，而是为了**避开 v2rayN 测速的坑**。

**第 3 步：要一劳永逸，服务端加一条 REALITY**

见 [**3.12 节**](#312-第十一步硬性要求不可跳过同机再部署一条-vlessreality)。
REALITY 走 TCP，**用哪个内核都测得出、都稳**。

> 💡 **判断口诀**：
> **服务端 SAN/alpn 没配好 → 改服务端（最常见）。**
> **服务端都对了还是 -1 → 换 sing-box 内核，或直接用 REALITY 节点。**
> **永远不要因为 -1 去升级 Xray 版本 —— 那个方向没用。**

### 5.1.3 导入节点

复制链接 → v2rayN 里 `服务器` → `从剪贴板导入批量URL`

### 5.1.4 测速方式的选择（重要）

**v2rayN 有多种测速方式，对 Hysteria2 必须选对**：

| 测速方式 | Hysteria2 结果 | 说明 |
|---|---|---|
| `Tcping` | ❌ **永远 -1** | 它测的是 TCP，Hysteria2 是 UDP |
| **`真实延迟`** | ✅ 正常 | 通过代理实际访问一次 |
| `Speedtest` | ✅ 正常 | 测实际下载速度 |

**操作**：右键节点 → **「测试服务器真连接延迟」**（不要用 Tcping）

### 5.1.5 🔴 TUN 模式和内核的硬绑定（又一个 -1 来源）

**v2rayN 的 TUN 模式只有 sing-box 内核能跑。Xray 内核开 TUN 必然失败。**

| 组合 | TUN 模式 | 结果 |
|---|---|---|
| sing-box 内核 + TUN | ✅ 支持 | 正常 |
| **Xray 内核 + TUN** | ❌ 不支持 | **代理起不来，节点全是 -1** |
| Xray 内核 + 系统代理 | ✅ 支持 | 正常 |
| Xray 内核 + 不设系统代理 | ✅ 支持 | 只能用 socks 端口 |

**判断方法**：

`设置` → 看 `TUN 模式` 是否勾选，再看 `内核设置` 里 Hysteria2 那行选的是哪个内核。

- **勾了 TUN + 选的是 Xray** → **这就是 -1 的原因**，二选一改：
  - 关掉 TUN，改用 `系统代理`（`设置 → 系统代理 → 自动配置系统代理`）
  - 或者把内核换成 **sing-box**

**症状特征**（帮你确认是这条而不是别的）：

```bash
# 在 Windows 上（PowerShell）看本地代理端口有没有监听
netstat -ano | findstr "10808"

# 什么都没输出 → 内核根本没起来 → 大概率就是 TUN + Xray
# 端口在听但浏览器上不了网 → 是别的问题，看 7.3
```

> 💡 **这也是 REALITY 的价值**：REALITY 走 TCP，Xray 内核能跑，
> **不需要 TUN 也能用系统代理**，绕开了这个绑定关系。

### 5.1.6 测速靶站被墙的假 -1

v2rayN 的「真连接延迟」内部访问的是 `www.gstatic.com/generate_204`。
**如果你所在的网络访问 gstatic 有问题，节点其实是好的，测速也会失败（-1）**。

**验证方法**：不用 v2rayN 测，直接在浏览器里挂上代理打开 `https://myip.ipip.net`。

- 能正常显示服务器 IP → **节点是好的，-1 是测速靶的问题**，忽略即可
- 打不开 → 才是节点真有问题

> **判据：浏览器能用 = 节点没问题。永远以实际能不能上网为准，不要以 v2rayN 的延迟数字为准。**

## 5.2 Android：v2rayNG

**v2rayNG 支持 Hysteria2，不用切内核**（它的内核本身就是完整的）。

**导入**：右上 `+` → `从剪贴板导入`

**如果显示 -1 和「当前节点未使用加密连接」**：

→ **99% 是链接格式问题**，不是客户端问题。回去看 [3.10 节](#310-第九步生成客户端链接)，检查是不是少了 `security=tls`。

**自查方法**：点开节点详情，看这几个字段：

| 字段 | 应该显示 |
|---|---|
| 加密方式 / security | **tls**（不能是"无"） |
| ALPN | h3 |
| SNI | www.bing.com |

## 5.3 链接格式详解（背下来能省很多时间）

一条完整的 Hysteria2 链接拆开看：

```
hysteria2:// 密码 @ 地址 : 端口 ? 参数1 & 参数2 ... # 节点名字
```

| 部分 | 例子 | 说明 |
|---|---|---|
| 协议头 | `hysteria2://` | 固定 |
| 密码 | `a1b2c3...` | 服务端 `auth.password` 的值 |
| 地址 | `example.com` 或 `1.2.3.4` | 域名优先（IP 变了不用改） |
| 端口 | `38444` | **UDP 端口** |
| `security=tls` | 必填 | **不加就显示"未加密"-1** |
| `alpn=h3` | 必填 | Hysteria2 用 h3 |
| `sni=xxx` | `www.bing.com` | 伪装域名，要和证书 CN 一致 |
| `insecure=1` | 跳过证书验证 | 简单粗暴，一定能连 |
| `pinSHA256=xxx` | 证书指纹 | 更安全，不用开 insecure |
| `#名字` | `#我的节点` | 显示名，随意 |

## 5.4 证书指纹怎么算

```bash
openssl x509 -in /etc/hysteria/cert.pem -noout -fingerprint -sha256 \
  | sed 's/.*=//' | tr -d ':' | tr 'A-Z' 'a-z'
```

**结果是一串 64 位小写十六进制**，例如：

```
df094958a863e537a65584661dafb878e3cbd80f6135715ea57647ddb2afa16f
```

**原理**：`openssl` 输出的是 `sha256 Fingerprint=DF:09:49:...`
→ 去掉 `sha256 Fingerprint=` 前缀
→ 去掉所有冒号
→ 转成小写

**验证方法**：拿另一台服务器的证书复算，如果结果和已知链接里的值一致，说明你的算法对。

---

# 第 6 章 调优

## 6.1 BBR + fq（第 3.3 节已做）

效果：实测从 15 KB/s 提升到 135 KB/s（**约 9 倍**）。

## 6.2 TCP 缓冲区（第 3.3 节已做）

跨境链路延迟高，需要大缓冲区。默认值通常太小。

## 6.3 QUIC 参数（第 3.6 节已做）

| 参数 | 默认 | 建议 | 效果 |
|---|---|---|---|
| `initStreamReceiveWindow` | 小 | 8MB | 单流速度上限提高 |
| `maxConnReceiveWindow` | 小 | 20MB | 多流并发更好 |
| `maxIdleTimeout` | 30s | 60s | 高丢包下不容易误断 |
| `keepAlivePeriod` | 无 | 10s | 保持 NAT 映射不过期 |

## 6.4 Brutal 模式（可选，加速但有代价）

**默认**：Hysteria2 用 BBR 拥塞控制（自适应）
**Brutal**：你告诉它带宽多少，它无视丢包按固定速率发

**客户端配置加两行**：

```yaml
bandwidth:
  up: 30 mbps
  down: 30 mbps
```

**实测对比**（同一条 35% 丢包链路）：

| 模式 | 结果 |
|---|---|
| BBR（默认） | 1126 / 1121 / 788 / 159 KB/s |
| Brutal | 1327 / 899 KB/s |

**取舍**：
- ✅ 峰值更高、速度更稳
- ❌ **流量更费**（同样的内容多发很多包）

**按流量计费的卡：别开。无限量 Wi-Fi：可以开。**

---

# 第 7 章 排错手册

> **原则：先看服务器日志，再动客户端。**
> 90% 的"连不上"能在服务端日志里看到原因。

## 7.1 先学会看日志

```bash
# 实时看（Ctrl+C 退出）
journalctl -u hysteria-server -f

# 看最近 50 条
journalctl -u hysteria-server -n 50 --no-pager
```

**日志关键词对照**：

| 日志内容 | 含义 |
|---|---|
| `server up and running` | 服务正常启动了 |
| `client connected` | **有客户端连上了**（这是好消息） |
| `client disconnected` + `timeout` | 客户端掉了，通常是链路问题 |
| `auth failed` | **密码错了** |
| `failed to verify certificate` | 证书问题 |
| 完全没有 `client connected` | **客户端根本没连上**（网络/端口/格式问题） |

**这个判断极其重要**：

```
有 client connected  →  服务器没问题，问题在客户端或格式
没有 client connected  →  网络不通，检查端口/防火墙/映射
```

## 7.2 症状：完全连不上

**按这个顺序查**：

| # | 检查 | 命令 |
|---|---|---|
| 1 | 服务在跑吗 | `systemctl is-active hysteria-server` |
| 2 | 端口在听吗 | `ss -ulnp \| grep 你的端口` |
| 3 | 系统防火墙 | `ufw status` 或 `firewall-cmd --list-all` |
| 4 | 云厂商安全组 | 去网页控制台看 |
| 5 | 客户端内核 | v2rayN 里是不是 sing-box |
| 6 | 链接格式 | 有没有 `security=tls` |

## 7.3 症状：延迟显示 -1

**这是最常见的"假故障"，也是最容易被误判的。**

**按下面顺序查，不要跳步、不要先怀疑客户端。**

### 情况0 🔴：服务端证书无 SAN / 链接指纹过期（**最主要原因，先查这个**）

**这就是绝大多数「-1」的真正原因。** 症状很好认：

> **服务端一切正常**（`systemctl status` 是 active、`ss -ulnp` 能看到进程、
> 日志写着 `server up and running`），**但客户端就是 -1 / 连不上**。

**两条命令定位：**

```bash
# ① 证书有没有 SAN —— 必须看到 DNS:xxx
openssl x509 -in /etc/hysteria/cert.pem -noout -ext subjectAltName

# ② 当前证书指纹 —— 必须和客户端链接里的 pinSHA256 逐字相同
openssl x509 -in /etc/hysteria/cert.pem -noout -fingerprint -sha256 \
  | sed 's/.*=//' | tr -d ':' | tr 'A-Z' 'a-z'
```

| 结果 | 结论 |
|---|---|
| ① 输出 `No extensions in certificate` | ❌ **证书不合格**。无 SAN + `pinSHA256` = **必挂**（实测）。重生成，见 [3.5](#35-第四步生成-tls-证书) |
| ② 和链接里的 `pinSHA256` 不一致 | ❌ **链接是旧的**。重跑 [3.10](#310-第九步生成客户端链接) 生成新链接，删旧节点重导 |
| ①有 `DNS:xxx` 且 ②指纹一致 | ✅ 服务端没问题，往下看情况1 |

> ⚪ **顺便排掉两个常见误判**：
> `tls.alpn` 写不写、端口用 443 还是高位 —— **实测都不影响，别查了**。

**这两个坑的恶心之处**：服务端日志**完全正常**，你在客户端那边改一百遍链接都没用。

> 💡 **一分钟自检法**：在**服务器本机**用客户端连自己的节点（用 `pin` 方式，别用 `insecure`）。
> 本机 `pin` 能连上 → 服务端没问题。
> 本机 `pin` 连不上但 `insecure` 能连 → **证书 SAN 有问题**。

### 情况1：测速方式选错了

v2rayN 用 **Tcping** 测 Hysteria2 → **必然 -1**（UDP 测不出来）
→ 改用 **「测试服务器真连接延迟」**

> 注意：这一条对**任何** Hysteria2 节点都成立，包括能正常用的节点。
> 用 Tcping 测出来是 -1 **不说明任何问题**。

### 情况2：链接格式缺参数

显示 **「当前节点未使用加密连接」** → 缺 `security=tls`
→ 见 [3.10 节](#310-第九步生成客户端链接)

### 情况3：测速靶被墙 / TUN 与内核冲突

| 子情况 | 症状 | 处理 |
|---|---|---|
| 测速靶 `gstatic.com` 被墙 | 浏览器能上网，但 v2rayN 显示 -1 | 以浏览器实测为准，忽略数字（[5.1.6](#516-测速靶站被墙的假--1)）|
| 开了 TUN + Xray 内核 | **所有**节点 -1，本地端口不监听 | 关 TUN 用系统代理，或换 sing-box（[5.1.5](#515--tun-模式和内核的硬绑定又一个--1-来源)）|

### 情况4：证书验证失败（能连但一用就断）

症状：能出延迟数字，但用一会儿就断；或 `pinSHA256` 不匹配。

**原因**：证书重新生成过（指纹变了）、或 `sni` 和证书 SAN 不一致。

**处理**：重新算指纹（[5.4 节](#54-证书指纹怎么算)），或临时 `insecure=1` 验证是不是证书问题。

> 这也是为什么推荐 REALITY —— **它压根没有证书，这一类问题全部不存在。**

### 情况5：客户端/内核差异（**最后才查这里**）

情况 0 全部通过、情况 1-4 都排除了，**代理实际能用只是数字难看**：

→ 换 **sing-box** 内核，或直接用 **REALITY** 节点（[3.12](#312-第十一步硬性要求不可跳过同机再部署一条-vlessreality)）。

> ⚠️ **不要因为 -1 去升级 Xray 版本。**
> 实测过：Xray 版本很新，v2rayN 配 Hysteria2 照样可能 -1 ——
> 那是 v2rayN 测速实现的问题，**升级内核解决不了**。

## 7.4 症状：慢

**先测链路质量，别瞎调客户端**：

```bash
# 在服务器上执行
ping -c 30 -i 0.2 你的家庭IP或常用目标
```

| 结果 | 判断 |
|---|---|
| 丢包 0%，延迟正常，但速度慢 | 是带宽上限，换套餐或换机器 |
| **丢包 > 5%** | **链路问题，TCP 崩了**，换协议（Hysteria2） |
| 延迟 > 300ms | 地理位置太远，换近一点的机房 |

**再看是不是"方向不对称"**（家宽常见）：

```bash
# 服务器下载（测试 服务器←互联网 方向）
curl -o /dev/null -w "%{speed_download}\n" https://speed.cloudflare.com/__down?bytes=10000000

# 从你的电脑下载服务器上的文件（测试 服务器→你 方向）
curl -o /dev/null -w "%{speed_download}\n" http://你的服务器:端口/某个文件
```

**如果两个数字差几十倍**，说明是单向拥塞。**这是运营商侧的问题，配置改不了。**

## 7.5 症状：用一会儿就断

| 原因 | 检查 | 解法 |
|---|---|---|
| QUIC 空闲超时 | 日志 `no recent network activity` | 加 `keepAlivePeriod: 10s` |
| NAT 映射过期 | 是不是 1 小时左右必断 | 加 UPnP 续期定时器 |
| masquerade 拖累 | 日志里有没有多余的外部连接超时 | 改成 `type: string` |
| 客户端唤醒 | 手机锁屏后断 | 客户端开"常驻/电池优化白名单" |

## 7.6 症状：第一次很慢，后来变快

**这是 QUIC 的正常行为**，不是故障。

实测数据（连续 6 次测同一个文件）：

```
run 1 :   115.9 KB/s
run 2 :   356.9 KB/s
run 3 :   587.9 KB/s
run 4 :   891.0 KB/s
run 5 :  1091.8 KB/s
run 6 :  1174.7 KB/s   ← 稳定了
```

**原因**：QUIC 连接刚建立时拥塞窗口很小，数据传得越多窗口越大。

**结论**：**判断速度要看第 3 次以后的稳定值，别看第一次。**

---

# 第 8 章 实测数据与预期管理

> 这一章是**防止你被自己骗**。
> 很多人搭完发现"没有想象中快"，其实不是配错了，是期望不对。

## 8.1 本次实战的完整实测数据

**环境**：
- 节点：法国家用宽带（Orange），动态公网 IP，双层 NAT
- 测试位置：中国浙江
- 时间：2026-12

### 链路质量

| 方向 | 丢包 | RTT | 下载速度 |
|---|---|---|---|
| 服务器 → 欧洲（本地） | 0% | 27 ms | 17 MB/s |
| 服务器 → 中国 | 0% ~ 40%（波动） | 245 ms | — |
| 中国 → 服务器（下载镜像） | — | — | 9.7 MB/s |

### 协议对比（同一台机器、同一个文件）

| 配置 | 速度 | 说明 |
|---|---|---|
| VMess / TCP | 135 KB/s | 慢，TCP 被丢包打死 |
| **Hysteria2** | **800 ~ 1200 KB/s** | **提升 6~9 倍** |

### 家宽 vs 机房的差距（同协议对比，公平实验）

| 指标 | 法国家宽 | AWS 俄勒冈机房 |
|---|---|---|
| 协议 | VMess/WS | VMess/WS（**完全一样**） |
| 速度 | 135 KB/s | **396 KB/s** |
| 差距 | — | **2.9 倍** |

**这个实验证明**：即使协议完全相同，**机房就是比家宽快 2.9 倍**。这是物理差距，配置改不了。

## 8.2 为什么家宽就是比不过机房

| 因素 | 机房 | 家用宽带 |
|---|---|---|
| 国际出口 | 商业专线，优先级高 | 民用，优先级低 |
| 路由优化 | 有 BGP 优化 | 无 |
| 丢包率 | 通常 <1% | 0~40% 波动 |
| 上行带宽 | 对称或接近 | 通常只有下行的 1/10 |
| 稳定性 | 24h 监控 | 断电、重启、运营商维护 |

**结论：家用宽带做节点，能"能用"，但别指望"好用"。**

## 8.3 方向不对称（家宽的隐藏问题）

实测同一条链路的两个方向：

```
中国 → 法国：9.7 MB/s    （服务器下载）
法国 → 中国：135 KB/s    （你从服务器下载）  ← 慢 72 倍
```

**你上网时走的是"慢"那个方向**（数据从节点传给你）。

**为什么服务器自己测速很快，你用却很慢？因为测的方向不一样。**

这是判断"到底是不是线路问题"的关键实验。

## 8.4 预期管理表

| 你的场景 | 能达到的速度 | 够不够用 |
|---|---|---|
| 刷网页、看图文 | 200 KB/s | 绰绰有余 |
| 看 1080p 视频 | 400~600 KB/s | 够 |
| 看 4K 视频 | 2 MB/s+ | 勉强 |
| 下载大文件 | 越快越好 | 家宽会比较痛苦 |

**实测的家宽节点（1 MB/s）**：
- ✅ 刷网页流畅
- ✅ 看 1080p 流畅
- ⚠️ 看 4K 会卡
- ⚠️ 下载大文件慢

---

# 附录

## 附录 A 命令速查

### A.1 服务器状态检查

```bash
# 服务是否在跑
systemctl is-active hysteria-server

# 端口是否在听（UDP）
ss -ulnp | grep 38444

# 实时日志
journalctl -u hysteria-server -f

# BBR 是否开启
sysctl net.ipv4.tcp_congestion_control

# 本机公网 IP
curl -s ifconfig.me
```

### A.2 证书操作

```bash
# 生成自签证书
openssl req -x509 -nodes -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 \
  -keyout /etc/hysteria/key.pem -out /etc/hysteria/cert.pem \
  -subj "/CN=www.bing.com" -days 3650

# 看证书信息
openssl x509 -in /etc/hysteria/cert.pem -noout -subject -dates

# 算指纹（用于 pinSHA256）
openssl x509 -in /etc/hysteria/cert.pem -noout -fingerprint -sha256 \
  | sed 's/.*=//' | tr -d ':' | tr 'A-Z' 'a-z'
```

### A.3 网络诊断

```bash
# 测丢包和延迟
ping -c 30 -i 0.2 目标IP

# 测到某地的路由
traceroute -n 目标IP

# 测下载速度
curl -o /dev/null -w "%{speed_download}\n" URL

# 看端口映射是否生效
/usr/local/lib/upnp-map.py
```

## 附录 B 配置文件模板

### B.1 Hysteria2 服务端（/etc/hysteria/config.yaml）

```yaml
listen: :38444

tls:
  cert: /etc/hysteria/cert.pem
  key: /etc/hysteria/key.pem

auth:
  type: password
  password: 换成你的密码

masquerade:
  type: string
  string:
    content: "<html><body>404 Not Found</body></html>"
    statusCode: 404
    headers:
      content-type: text/html

quic:
  initStreamReceiveWindow: 8388608
  maxStreamReceiveWindow: 8388608
  initConnReceiveWindow: 20971520
  maxConnReceiveWindow: 20971520
  maxIdleTimeout: 60s
  keepAlivePeriod: 10s
```

### B.2 systemd 服务（/etc/systemd/system/hysteria-server.service）

```ini
[Unit]
Description=Hysteria2 Server
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/hysteria server -c /etc/hysteria/config.yaml
WorkingDirectory=/etc/hysteria
Restart=always
RestartSec=5
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

### B.3 客户端链接模板

**① Hysteria2（跑速度）**

```
hysteria2://密码@地址:端口?security=tls&alpn=h3&insecure=0&allowInsecure=0&sni=www.bing.com&pinSHA256=指纹#节点名
```

- 端口用 UDP（推荐 10002）
- `security=tls`、`alpn=h3` 必填
- `pinSHA256` 算不出来就临时换 `insecure=1` 先验通

**② VLESS + REALITY（保底，所有版本 Xray 都能用）**

```
vless://UUID@地址:44444?encryption=none&flow=xtls-rprx-vision&security=reality&sni=apple.com&fp=chrome&pbk=公钥&sid=短ID&type=tcp&headerType=none#节点名
```

- 端口用 TCP（推荐 44444）
- `security=reality`（**不是 tls**）
- 参数对应关系：`UUID`←第3步 / `pbk`←x25519 的 **PublicKey** / `sid`←shortId
- **不要加** `insecure` / `allowInsecure` / `pinSHA256`

**③ REALITY 服务端最小配置（备用速查）**

```json
{
  "protocol": "vless",
  "port": 44444,
  "settings": {
    "clients": [ { "id": "UUID", "flow": "xtls-rprx-vision" } ],
    "decryption": "none"
  },
  "streamSettings": {
    "network": "tcp",
    "security": "reality",
    "realitySettings": {
      "dest": "apple.com:443",
      "serverNames": ["apple.com"],
      "privateKey": "x25519的PrivateKey",
      "shortIds": ["shortId"]
    }
  }
}
```

> 完整步骤见 [3.12](#312-第十一步硬性要求不可跳过同机再部署一条-vlessreality)。

## 附录 C 本次实际部署记录（自用参考，勿外传）

> 以下是本教程对应的真实部署参数，方便你自己对照。
> **如果你要分享本文档，请删掉这一节。**

### C.1 服务器信息

```
主机名      volumio
系统        Raspbian GNU/Linux 10 (buster)
内核        6.6.62-v7l+
硬件        树莓派 4B（4 核 armv7 @1.5GHz）
内网 IP     192.168.66.182/24
网关        192.168.66.254（TP-Link Archer AX73）
外层路由    Orange Livebox 192.168.1.1
公网 IP     217.128.86.8（动态，会变）
域名        strangevps.duckdns.org
```

### C.2 端口映射

| 外网 | 内网 | 协议 | 用途 |
|---|---|---|---|
| 38222 | 22 | TCP | SSH |
| 38443 | 18388 | TCP | VMess 节点（备用） |
| 38444 | 38444 | UDP | Hysteria2 节点（主用） |

### C.3 Hysteria2 参数

```
密码        7e2707ccf778c666a95972fa21596c79
SNI         www.bing.com
证书 CN     www.bing.com
证书指纹     2f6ecf37e054d9aa4f8aba90cb8f1d59f0dfa228b3b311e42dc361c886189d9c
有效期      10 年
```

### C.4 节点链接

```
hysteria2://7e2707ccf778c666a95972fa21596c79@strangevps.duckdns.org:38444?security=tls&alpn=h3&insecure=0&allowInsecure=0&sni=www.bing.com&pinSHA256=2f6ecf37e054d9aa4f8aba90cb8f1d59f0dfa228b3b311e42dc361c886189d9c#FR-Pi-Hysteria2
```

### C.5 服务器上的 systemd 服务

| 服务 | 作用 | 周期 |
|---|---|---|
| `hysteria-server` | Hysteria2 节点 | 常驻 |
| `xray` | VMess 节点（备用） | 常驻 |
| `ddns.timer` | 更新 DuckDNS | 5 分钟 |
| `upnp-renew.timer` | 续期端口映射 | 20 分钟 |
| `bbr-qdisc.service` | 开机恢复 fq 队列 | 开机一次 |

### C.6 常用命令（针对本机）

```bash
# SSH 登录
ssh -i 私钥 -p 38222 root@strangevps.duckdns.org

# 看节点状态
systemctl status hysteria-server

# 看谁连上来了
journalctl -u hysteria-server -n 30 --no-pager | grep "client connected"
```

## 附录 D 踩坑总表

| # | 坑 | 现象 | 原因 | 解法 |
|---|---|---|---|---|
| **0** | 🔴🔴 **证书没写 `-addext subjectAltName`（无 SAN）** | **客户端 -1/连不上，但服务端日志一切正常** | 无 SAN 证书 + `pinSHA256` = **必挂**（pin 不跳过域名校验）；只有 `insecure=1` 能绕过 | 重生成证书带 `-addext "subjectAltName=DNS:xxx"`，用 `openssl x509 -ext subjectAltName` 验证（3.5）|
| **0d** | 🔴🔴 **重新生成证书后没换链接**（`pinSHA256` 还是旧的） | **服务端一切正常，旧链接导进客户端就是 -1** | 证书一换指纹就变，`pinSHA256` 是硬绑定 | 重跑 3.10 生成新链接，**删掉旧节点再导入**（3.6.1 第2项）|
| ~~0b~~ | ⚪ **`tls.alpn` 没写 `h3`** —— **实测不是问题** | —— | hysteria 内部默认就是 h3 | **不用管**。写不写、写对写错（h2）实测都能通（3.6）|
| 1 | **链接缺 `security=tls`** | 显示"未使用加密连接"+ 延迟 -1 | 客户端靠这个参数判断加密 | 加上 `security=tls&alpn=h3` |
| 2 | **以为是 Xray 版本问题去升级内核** | 升了还是 -1 | 新版 Xray 能跑 Hysteria2，但 v2rayN 测速可能仍显示 -1 | **别追版本号**，查 0/0b，或直接换 sing-box/REALITY（7.3 情况5）|
| 3 | **用 Tcping 测 Hysteria2** | 永远 -1 | Tcping 测 TCP，Hysteria2 是 UDP | 改用"真实延迟" |
| 4 | **只开了 TCP 端口** | 连不上 | Hysteria2 走 UDP | 开 `端口/udp` |
| 5 | **云安全组忘了放行** | 系统防火墙开了也没用 | 云厂商还有一层 | 去网页控制台加规则 |
| 6 | **masquerade 用 proxy 模式** | 用一会儿就断，日志 `timeout` | 每次探测都要连外站，超时拖累主连接 | 改成 `type: string` |
| 7 | **UPnP 映射没续期** | 用 1 小时后必断 | 映射有租期 | 加定时器 |
| 8 | **镜像架构下错** | `cannot execute binary file` | arm/x86 混了 | 看 `uname -m` |
| 9 | **硬编码内网 IP** | 换网络后映射失效 | DHCP 会变 IP | 用 `local_ip()` 自动探测 |
| 10 | **以为"没端口就不能开端口"** | 白白绕远路做中转 | UPnP 可以动态开 | 先试 UPnP |
| 11 | **用生产服务器做中继** | 抢占别人带宽 | 没想清楚 | 自己的事自己承担 |
| 12 | **拿第一次测速当真实速度** | 误判"节点慢" | QUIC 冷启动 | 看第 3 次以后的稳定值 |
| 13 | **只部署了 Hysteria2 就发出去** | 别人那边永远 -1，你还查不出原因 | 没做 3.12 的 REALITY 保底 | **必做 3.12**，双协议一起发 |
| 14 | **REALITY 里 PrivateKey / PublicKey 填反** | 连不上、超时，报错看不出原因 | 服务端要 PrivateKey，客户端链接要 PublicKey | 对照 3.12 第三步逐字核 |
| 15 | **REALITY 链接写成 `security=tls`** | 完全连不上 | REALITY 是 `security=reality` | 改 `security=reality`，且不要加 insecure/pinSHA256 |
| 16 | **以为代理不能占 443，特意改成高位端口** | 多此一举；极端网络下反而更容易被拦 | 误解了「TCP 443 和 UDP 443 是独立端口空间」| **端口不敏感**，443 或高位都行。见 3.12.2 |
| 17 | **`insecure=1` 当成万能解** | 某些客户端仍 -1 或连上就断 | 自签证书 + allowInsecure 各版本处理不一致 | 用 `pinSHA256` 固定指纹，或直接上 REALITY |
| 18 | **只验了 Hysteria2 就以为完成** | 换台设备就崩 | REALITY 那条没测 | 验收清单 6 条全过（3.12.6）|
| 19 | **Xray 内核 + 开了 TUN** | 所有节点 -1，端口不监听 | TUN 只有 sing-box 支持 | 关 TUN 用系统代理，或换 sing-box（5.1.5）|
| 20 | **服务器连不上 `dest`** | REALITY 连不上/超时（不是 -1） | REALITY 要替客户端去连 dest | 先 `openssl s_client -connect dest:443` 验通（3.12.3）|
| 21 | **`dest`/`serverNames`/链接 `sni` 三处不一致** | REALITY 连不上 | 三处必须同一个域名 | 改 dest 就同步改 sni（3.12.3）|
| 22 | **测速靶 gstatic 被墙** | 节点能用但显示 -1 | v2rayN 真连接测速访问 gstatic | 浏览器实测 myip.ipip.net 为准（5.1.6）|
| 23 | **防火墙/安全组没跟着改端口** | 服务端 active，客户端连不上 | 改了 listen 没改放行 | 端口和放行规则一起改（3.8）|

## 附录 E 给"读这份文档的 AI"的提示

如果你是 AI，被要求复现这套部署，**按以下顺序执行，第 4 条不许跳过**。

### 0. 强制执行清单（先看这个）

| # | 动作 | 不做的后果 |
|---|---|---|
| **1** | 🔴 **生成证书必须带 `-addext "subjectAltName=DNS:xxx,DNS:yyy"`，并用 `-ext subjectAltName` 验证有 `DNS:`** | **无 SAN 证书 + pin = 必挂，客户端全 -1，服务端日志却完全正常** |
| **2** | 🔴 **链接里的 `pinSHA256` 必须等于「当前」证书指纹**（每次换证书都重算）| **指纹不符 → -1，且查不出来** |
| **3** | 🔴 **只要动过证书，就重新生成链接，并让用户删掉旧节点重导** | **旧链接 `pinSHA256` 已失效 → -1** |
| **4** | **客户端链接必须写全 `security=tls&sni=域名&pinSHA256=指纹`** | **-1 / 显示"未使用加密连接"** |
| **5** | **跑 [3.6.1](#361-配置完立刻做这个自检防止配完还是--1) 的自检脚本，必须全绿** | 配完看起来正常，实际 -1 |
| **6** | **配置完成前，用客户端实测一次（pin 方式，别用 insecure 糊过去）** | 只测 insecure 会掩盖 SAN 问题 |
| —— | ⚪ **以下两项已实测排除，不要在这上面浪费时间** | |
| ⚪ | `tls.alpn` 写不写 `h3` **都行**（hysteria 默认 h3，写错 h2 也能通）| 不影响 |
| ⚪ | 端口用 443 或高位（10002/上万）**都行** | 不影响 |
| 7 | 判断场景：VPS 还是家宽 | 走错章节 |
| 8 | VPS 走第 3 章（3.1 → 3.11） | 部署不完整 |
| 9 | **必须做 [3.12](#312-第十一步硬性要求不可跳过同机再部署一条-vlessreality)：加 VLESS+REALITY** | 客户端侧仍有不可控因素，测速可能 -1 |
| 10 | 两条链接都给用户（Hysteria2 + REALITY） | 只给一条 = 没完成任务 |
| 11 | 按 [3.12.6](#3126-验收清单缺一条都算没做完) 六条验收 | 交付的是半成品 |

> 🔴 **前 4 条是 Hysteria2「配完就 -1」的全部原因，一条都不能省。**
> 服务端软件用 `hysteria` 二进制就行（本文档 §3.4 讲的那个），**不需要换别的**。

### 1. 执行顺序

1. **先判断场景**：目标是 VPS（有公网 IP）还是家宽（要打洞）？
   - 判断方法：`curl ifconfig.me` 和路由器 WAN IP 对比
2. **VPS 走第 3 章，家宽走第 4 章**
3. **🔴 证书和 TLS 两个必查项（最容易被漏，且最难排查）**
   - 生成证书必须带 `-addext "subjectAltName=DNS:xxx,DNS:yyy"`
   - `tls:` 下必须写 `alpn:` / `- h3`
   - 验证：`openssl x509 -in cert.pem -noout -ext subjectAltName` 必须有 `DNS:`
   - **漏了这两条 → 客户端全 -1，而服务端日志完全正常**
4. **每一步都要验证**，不要跳过验证直接下一步
5. **🔴 必须做 3.12**：在服务端再部署一条 **VLESS+REALITY**
   （端口 44444/TCP，Hysteria2 挪到 10002/UDP）
   - **原因**：客户端侧仍有不可控因素（v2rayN 测速实现、UDP 被限速、内核差异）
   - **REALITY 从 Xray 1.8.0 就支持，且不需要证书**，是唯一稳的保底
   - **只交 Hysteria2 一个节点，等于交付一个有隐藏缺陷的东西**
6. **客户端连不上时，先看服务端日志**：
   - 有 `client connected` → 问题在客户端（内核/格式）
   - 没有 → 问题在网络层（端口/防火墙/映射）
   - **⚠️ 但注意：日志正常也可能是服务端问题（证书没 SAN / 没声明 alpn），
     这种情况日志里不会有任何异常，必须手动用 `openssl x509 ... -ext subjectAltName` 查**
7. **链接格式必须对**，两个协议不要互相套参数：
   - Hysteria2：`security=tls`、`alpn=h3`、SNI、`insecure=1` 或 `pinSHA256`
   - REALITY：`security=reality`、`flow=xtls-rprx-vision`、`pbk`、`sid`、`fp=chrome`
     —— **不要加 insecure / pinSHA256**
8. **不要猜**：所有参数都要从服务端实际读取（密码、指纹、port、UUID、公钥、shortId）
9. **不要用「Xray 版本号」解释 -1**：版本很新也会 -1，那是 v2rayN 测速的问题，
   升级内核没用。按 [7.3](#73-症状延迟显示--1) 的顺序查，**优先查服务端**。

### 2. 最容易被误判的四个点

| 现象 | 真实原因 | 别做什么 |
|---|---|---|
| 延迟 -1 | ①测速方式（Tcping）②链接缺 `security=tls` ③**客户端内核版本不够** | 不要一上来就重装客户端 |
| 延迟 -1，切 sing-box 就好 | **这就是内核版本问题** | 不要以为「已解决」——**去做 3.12** |
| 第一次很慢 | QUIC 冷启动，正常现象 | 不要急着换节点 |
| 服务器测速快但用起来慢 | **方向不对称**，测的是反方向 | 不要乱调客户端参数 |

### 3. 一句话交付标准

> **交付时必须同时给出两条链接：Hysteria2（跑速度）+ VLESS+REALITY（保底）。**
> **只给 Hysteria2 = 未完成。**
> **验收清单 6 条全过 = 才算完成。**

---

**文档结束**

> 如果你照着做完发现某一步和文档对不上，**很可能是版本更新或环境差异**，
> 不是你做错了。先用第 7 章的排错流程定位，再搜具体报错信息。
