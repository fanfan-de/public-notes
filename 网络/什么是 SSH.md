---
title: 什么是 SSH
date: 2026-12-06
tags:
  - 网络
  - 安全协议
  - ssh
  - 密码学
---

# 什么是 SSH

**SSH（Secure Shell，安全外壳协议）是一套在不安全网络上建立安全通信通道的网络协议。** 最广泛使用的开源实现是 **OpenSSH**（包含客户端 `ssh` 与服务端守护进程 `sshd`，默认使用 TCP **22** 端口）。它最常见的用途是远程登录服务器执行命令，但底层提供的是一条经过身份认证、加密、完整性保护且支持多路复用的通用字节流隧道。[RFC 4251](https://www.rfc-editor.org/rfc/rfc4251.html) · [OpenSSH 手册](https://www.openssh.com/manual.html)

本文按现行标准 **SSH-2**（RFC 4251–4254）及 OpenSSH 实现整理，协议与版本事实核对至 **2026-12-06**。初代 SSH-1 因结构性安全缺陷早已废弃，现代系统中的 SSH 均指 SSH-2。

## 想回答的问题

为什么早期远程登录会被 SSH 取代？SSH 除了“远程敲命令”还能做什么？一次连接里对称加密与公钥密码怎样分工，“主机密钥”和“用户密钥”为什么是方向相反的两套密钥？端口转发（`-L` / `-R` / `-D`）与跳板机（`-J`）各自把流量引向哪里？它与 HTTPS（TLS）、VPN 的边界在哪里？

## 核心解释

### 它要解决什么问题

早期的远程登录与文件传输协议（如 Telnet、`rlogin`、`rsh`、传统 FTP）直接以**明文**发送所有数据。只要客户端到服务器途经的任一网段被监听或劫持，攻击者就能直接读出账号密码、看到敲入的每一条命令，甚至在会话中途注入恶意指令。

1995 年，芬兰赫尔辛基工业大学的 Tatu Ylönen 在校园网遭遇密码嗅探攻击后设计了初代 SSH；随后 IETF 工作组将其重新设计并标准化为 **SSH-2**。SSH 在不可信网络上同时解决三件事：[RFC 4251，第 4 节](https://www.rfc-editor.org/rfc/rfc4251.html#section-4)

1. **机密性（Confidentiality）**：传输内容全程加密，旁路监听者无法读出密码、命令或文件内容。
2. **完整性（Integrity）**：每条数据包附带消息认证码或采用认证加密（AEAD），中途篡改、重放或删减字节都会被立即检出并断开连接。
3. **双向身份认证（Authentication）**：客户端先确认“连上的确实是目标服务器，不是中间人冒充”，服务端再确认“登录者确实拥有目标系统账号的访问权限”。

### 不只是远程终端：四大常见用途

SSH 把底层安全隧道和上层业务解耦，常见工作都运行在同一套加密连接之上：

- **交互式远程终端与单次命令执行**：分配伪终端（PTY）进入远端 Shell（如 `ssh alice@example.com`），或不进入交互界面、直接执行单条命令并把标准输出与退出码带回本地（如 `ssh alice@example.com 'uname -a'`）。
- **安全文件传输（SFTP 与 SCP）**：**SFTP**（SSH File Transfer Protocol）作为 SSH 连接层上的独立子系统完成文件读写与目录管理。自 OpenSSH 9.0 起，`scp` 命令默认也改用 SFTP 协议传输，淘汰了早期依赖远端 Shell 解析路径的旧 `scp/rcp` 协议。[OpenSSH 9.0 发布说明](https://www.openssh.com/txt/release-9.0)
- **其他开发与运维工具的安全传输底座**：Git 的 SSH 远程仓库同步、`rsync` 增量备份、Ansible 无代理配置下发，以及各类 IDE 的远程开发模式，底层都是直接拉起本机 `ssh` 建立标准输入输出管道或转发通道。
- **端口转发与内网穿透（隧道）**：把其他 TCP 端口或 Unix 域套接字的流量封装进 SSH 连接转发，无需把内网数据库或管理后台直接暴露到公网。[RFC 4254，第 7 节](https://www.rfc-editor.org/rfc/rfc4254.html#section-7)

### SSH-2 的三层协议架构

SSH-2 没有把所有逻辑塞进单一协议，而是在 TCP 等可靠字节流之上分成三层，下层为上层提供安全保证：[RFC 4251，第 1 节](https://www.rfc-editor.org/rfc/rfc4251.html#section-1)

```mermaid
flowchart TB
  subgraph mux ["连接层之上：多路复用通道 (Channel)"]
    Shell["交互式 Shell / 命令"]
    SFTP["SFTP 文件子系统"]
    Fwd["TCP / 套接字端口转发"]
  end
  Conn["连接协议 (RFC 4254)：通道多路复用与独立流控"]
  Auth["用户认证协议 (RFC 4252)：公钥 / 证书 / 密码 / 交互挑战"]
  Trans["传输层协议 (RFC 4253)：密钥交换、服务端认证与对称加密"]
  TCP["TCP 可靠字节流 (默认端口 22)"]

  Shell --> Conn
  SFTP --> Conn
  Fwd --> Conn
  Conn --> Auth
  Auth --> Trans
  Trans --> TCP
```

- **传输层协议（[RFC 4253](https://www.rfc-editor.org/rfc/rfc4253.html)）**：协商双方支持的密码算法，完成临时密钥交换，验证**服务端主机身份**，并启用后续通信的对称加密与完整性校验。此时服务端还不知道登录用户是谁，但通道本身已经加密。
- **用户认证协议（[RFC 4252](https://www.rfc-editor.org/rfc/rfc4252.html)）**：运行在已加密的传输层之上，向服务端证明客户端用户的身份。常见方式包括公钥（`publickey`）、密码（`password`）、交互式挑战（`keyboard-interactive`，常用于二步验证）以及基于 CA 的 SSH 证书。
- **连接协议（[RFC 4254](https://www.rfc-editor.org/rfc/rfc4254.html)）**：把单一加密隧道拆成多个并发的逻辑**通道（Channel）**。每个通道有独立编号和流量控制窗口，因此一条物理 TCP 连接可以同时跑多个终端窗口、SFTP 传输和端口转发（OpenSSH 客户端的 `ControlMaster` 连接复用即利用这一能力免去重复握手）。

### 一次 SSH 连接究竟发生了什么

初学 SSH 最容易混淆两件事：**“既然配了公私钥，是不是所有命令都用公钥加密传输？”** 以及 **“`known_hosts` 和 `authorized_keys` 到底谁存谁的公钥？”** 把建连过程拆开就能一次理清：

```mermaid
sequenceDiagram
  participant C as 客户端 (ssh)
  participant S as 服务端 (sshd)
  C->>S: 1. TCP 建连，双方交换协议版本 (SSH-2.0)
  C->>S: 2. 交换算法列表，发送客户端临时密钥交换材料
  S->>C: 3. 返回服务端临时材料、主机公钥及主机私钥签名
  C->>C: 4. 核对 known_hosts 验证主机身份，算出共享会话密钥
  C->>S: 5. 切换至对称加密模式 (SSH_MSG_NEWKEYS)
  S->>C: 6. 确认启用对称加密与完整性保护
  C->>S: 7. 发送登录用户名、用户公钥及用户私钥对会话 ID 的签名
  S->>S: 8. 查 authorized_keys，用用户公钥验签
  S-->>C: 9. 认证成功，打开逻辑通道 (Shell / SFTP / 转发)
```

这里有三个核心机制：

#### 1. 会话正文用对称加密，每次连接临时协商密钥

公钥算法计算开销大，不适合实时加密大量终端输出或大文件。SSH 在第 2–4 步使用密钥交换算法（如椭圆曲线 Diffie-Hellman `curve25519-sha256`）让双方在不把秘密发上网络的前提下，各自算出同一份**临时共享密钥**，以及唯一标识本次连接的 **会话 ID（Session ID）**。第 5 步起，所有报文都改用高速认证加密算法（如 ChaCha20-Poly1305 或 AES-256-GCM）加解密。[RFC 4253，第 7 节](https://www.rfc-editor.org/rfc/rfc4253.html#section-7)

因为临时密钥用完即弃，哪怕服务器的长期主机私钥日后泄露，攻击者也无法解密过去录下的历史流量——这就是**前向保密（Forward Secrecy）**。为防范“现在截获密文、等未来量子计算机成熟后再破解”的风险，OpenSSH 自 9.0 起默认启用后量子混合密钥交换，并在 OpenSSH 10.0 中将默认算法升级为结合 NIST 标准 ML-KEM 与 X25519 的 `mlkem768x25519-sha256`。[OpenSSH 后量子密码说明](https://www.openssh.com/pq.html) · [OpenSSH 10.0 发布说明](https://www.openssh.com/txt/release-10.0)

#### 2. 两套方向相反的密钥对：主机密钥 vs 用户密钥

公钥密码在 SSH 里主要负责**数字签名验明身份**（原理参见[什么是 RSA](../密码学/什么是%20RSA.md)），而且客户端与服务端各自证明一次，所以存在两套职责完全不同的密钥对：

| 对比维度 | 主机密钥（Host Key） | 用户密钥（User Key） |
| --- | --- | --- |
| **要证明什么** | 向客户端证明“这台服务器确实是目标主机，不是中间人” | 向服务端证明“发起登录的人确实持有该账号允许的私钥” |
| **私钥保存在哪** | 服务端 `/etc/ssh/ssh_host_*_key` | 客户端 `~/.ssh/id_ed25519`（绝不上传到服务器） |
| **公钥保存在哪** | 客户端 `~/.ssh/known_hosts` | 服务端目标用户目录 `~/.ssh/authorized_keys` |
| **触发阶段** | 传输层密钥交换阶段（第 3–4 步，早于用户登录） | 用户认证阶段（第 7–8 步，已在对称加密保护下） |

首次连接一台陌生服务器时，客户端本地还没有它的主机公钥，终端会弹出公钥指纹请用户确认。确认后公钥被记入 `~/.ssh/known_hosts`，这种模式称为 **TOFU（Trust On First Use，首次使用信任）**。如果日后连同一地址时服务端返回了不同的主机公钥，SSH 会立即报警阻断——这要么意味着服务器重装了系统，要么意味着遭遇了中间人劫持。在机器数量多的团队里，也可以用 SSH CA 统一给服务器签发**主机证书**，客户端只需信任一张 CA 公钥即可自动校验所有服务器，免去手工核对指纹。

#### 3. 免密公钥登录时，私钥从未离开本地

采用公钥登录时，用户先把公钥（一行公开文本）追加到服务器的 `~/.ssh/authorized_keys`。登录时客户端并不是“把私钥发给服务器核对”，而是用本机**用户私钥**对包含当前 **会话 ID**、用户名和算法名的数据块生成**数字签名**；服务端取出对应的**用户公钥**验签。[RFC 4252，第 7 节](https://www.rfc-editor.org/rfc/rfc4252.html#section-7)

因为签名绑定了本次连接独有的会话 ID，即使服务端被恶意改装或攻击者在别处见过旧签名，也无法把这份签名拿到另一条 SSH 连接里重放冒充。

### 端口转发与跳板：用一条隧道承载其他连接

SSH 连接层可以把任意 TCP 连接打包进已建立的加密通道再还原出来，常用有四种形态：[OpenSSH ssh(1) 手册](https://man.openbsd.org/ssh.1)

| 模式 | 命令写法示例 | 监听端口开在哪一侧 | 典型用途 |
| --- | --- | --- | --- |
| **本地转发** | `ssh -L 15432:10.0.0.5:5432 alice@example.com` | 客户端本机（`127.0.0.1:15432`） | 在本机安全连远端内网里的数据库或内部 Web 服务 |
| **远程转发** | `ssh -R 8080:127.0.0.1:3000 alice@example.com` | 远端 SSH 服务器（`8080`） | 让远端入口临时访问处于 NAT / 内网后的本机开发端口 |
| **动态转发** | `ssh -D 1080 alice@example.com` | 客户端本机（SOCKS5 代理 `1080`） | 浏览器或命令行工具按请求动态经由远端主机访问不同目标 |
| **跳板连接** | `ssh -J alice@example.com bob@198.51.100.20` | 不额外暴露本地端口 | 经由公网跳板机（Bastion）直接与内网目标机建立端到端 SSH |

以最常用的**本地端口转发（`-L`）**为例，当远端内网数据库 `10.0.0.5:5432` 不对公网开放、只有同内网的服务器 `example.com` 能访问时，数据流向如下：

```mermaid
flowchart LR
  App["本机数据库客户端 (连 127.0.0.1:15432)"] --> SSHC["本机 ssh (-L)"]
  SSHC ==>|"SSH 加密隧道 (TCP 22)"| SSHD["远端 sshd (example.com)"]
  SSHD --> DB["远端内网数据库 (10.0.0.5:5432)"]
```

需要注意两点边界：

- **最后一段是否加密取决于目标协议本身**。上图中 SSH 只加密从本机 `ssh` 到远端 `sshd` 的公网路段；`sshd` 到 `10.0.0.5:5432` 的内网路段按原协议发出（若目标是 `127.0.0.1:5432`，则这段不出远端机器网卡）。
- **跨跳板机登录内网机器时，优先用 `ProxyJump`（`-J`）而不是 `ForwardAgent`**。`ProxyJump` 让本机客户端借跳板机的转发通道，与内网目标机直接完成端到端的第二层 SSH 握手，跳板机既拿不到本机私钥，也看不到内网会话明文；而开启 `ForwardAgent` 会把本机 `ssh-agent` 的签名套接字暴露在跳板机上，拥有跳板机 root 权限的人可在连接存活期间借用该身份向其他机器发起认证。

### 常用文件与客户端配置速查

OpenSSH 对密钥和配置文件权限要求严格——如果私钥或 `authorized_keys` 对其他系统用户可写或可读，SSH 会认为存在泄露或篡改风险并直接拒绝使用。

| 位置 | 作用 | 常见权限要求 |
| --- | --- | --- |
| 客户端 `~/.ssh/id_ed25519` | 用户私钥（建议设置口令 passphrase，配合 `ssh-agent` 内存解锁） | `600`（仅本人可读写） |
| 客户端 `~/.ssh/id_ed25519.pub` | 用户公钥，内容可复制到目标机器 | `644` |
| 客户端 `~/.ssh/known_hosts` | 已确认的服务端主机公钥记录 | `600` 或 `644` |
| 客户端 `~/.ssh/config` | 按主机别名管理地址、端口、用户、密钥、跳板与连接复用 | `600` |
| 服务端 `~/.ssh/authorized_keys` | 允许登录当前系统账号的客户端公钥列表（一行一把） | 目录 `700`，文件 `600` |
| 服务端 `/etc/ssh/sshd_config` | `sshd` 全局策略（端口、是否禁密码、是否禁 root 登录等） | root 管理 |

把常用参数写进客户端 `~/.ssh/config` 后，只需输入 `ssh prod-app` 即可自动走跳板、选密钥并复用已有连接：

```sshconfig
Host bastion
    HostName example.com
    User alice
    IdentityFile ~/.ssh/id_ed25519

Host prod-app
    HostName 198.51.100.20
    User bob
    ProxyJump bastion
    IdentityFile ~/.ssh/id_ed25519
```

## 适用范围与局限

### SSH、TLS（HTTPS）与 VPN 的区别

三者都用现代密码学保护网络流量，但工作层次与治理模型不同：

| 对比维度 | SSH | TLS（如 HTTPS） | VPN（如 WireGuard / IPsec） |
| --- | --- | --- | --- |
| **主要定位** | 远程系统登录、命令执行、文件传输与按端口建隧道 | 为 HTTP、数据库连接、邮件等任意应用协议提供传输层加密 | 在网络层把整机或子网接入虚拟局域网 |
| **服务端信任怎么建立** | 默认首次使用信任（`known_hosts`）或内部 SSH CA 证书 | 互联网公开场景依赖操作系统/浏览器预置的公共 CA 体系 | 预共享公钥（WireGuard）或内部证书/预共享密钥 |
| **客户端怎么认证** | 协议原生强制做系统用户认证（公钥、证书、密码等） | 公开网页多为匿名访问（应用层再登录），服务间可用 mTLS | 按设备/节点隧道密钥认证 |
| **流量粒度** | 终端流、子系统或指定的 TCP 端口 / Unix 套接字 | 单个应用连接 | 所有 IP 流量（天然支持 TCP、UDP、ICMP） |

### 工程实践中的常见边界与注意事项

- **新建密钥的算法选择**：生成新密钥对优先使用 **Ed25519**（`ssh-keygen -t ed25519`），密钥短、签名快且实现不易受侧信道影响。[RFC 8709](https://www.rfc-editor.org/rfc/rfc8709.html) 若必须兼容不支持 Ed25519 的旧设备，可使用至少 3072 位的 RSA 密钥并走 SHA-2 签名算法（`rsa-sha2-256` / `rsa-sha2-512`）。早期基于 SHA-1 的 `ssh-rsa` 签名因抗碰撞能力不足已在 OpenSSH 8.8 默认禁用，而旧式 DSA 密钥已在 OpenSSH 10.0 中彻底移除。[RFC 8332](https://www.rfc-editor.org/rfc/rfc8332.html) · [OpenSSH 旧算法迁移说明](https://www.openssh.com/legacy.html)
- **公网暴露 `sshd` 的基本收敛措施**：公网机器开启 22 端口后会持续收到自动化弱口令扫描。确认公钥登录可用后，通常在 `/etc/ssh/sshd_config` 中关闭密码认证（`PasswordAuthentication no`）并禁止 root 密码登录（`PermitRootLogin prohibit-password` 或 `no`）。修改默认端口只能减少低成本扫描噪音，不能替代禁用弱口令与及时更新补丁。
- **不适合长距离弱网交互或高实时 UDP 隧道**：SSH 运行在单条可靠字节流（TCP）之上。移动网络切换 IP 或高丢包环境下，底层 TCP 重传与阻塞会让按键回显明显卡顿（此类场景常配合 Mosh 等基于 UDP 状态同步的工具，但仍用 SSH 完成初始认证）；同理，用 SSH 隧道强行承载高丢包实时音视频或整网 IP 流量容易引发“TCP 套 TCP”的重传放大，此时选 WireGuard 等网络层方案更合适。

## 参考与关联

- [RFC 4251: The Secure Shell (SSH) Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251.html)
- [RFC 4252: The Secure Shell (SSH) Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252.html)
- [RFC 4253: The Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253.html)
- [RFC 4254: The Secure Shell (SSH) Connection Protocol](https://www.rfc-editor.org/rfc/rfc4254.html)
- [RFC 8332: Use of RSA Keys with SHA-256 and SHA-512 in the Secure Shell (SSH) Protocol](https://www.rfc-editor.org/rfc/rfc8332.html)
- [RFC 8709: Ed25519 and Ed448 Public Key Algorithms for the Secure Shell (SSH) Protocol](https://www.rfc-editor.org/rfc/rfc8709.html)
- [OpenSSH Manual Pages](https://www.openssh.com/manual.html) · [Post-Quantum Cryptography](https://www.openssh.com/pq.html) · [Legacy Options](https://www.openssh.com/legacy.html)
- 仓库内关联：[什么是 RSA](../密码学/什么是%20RSA.md)

[返回网络分类](README.md)
