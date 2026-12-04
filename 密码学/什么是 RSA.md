---
title: 什么是 RSA
tags:
  - 密码学
  - 公钥密码
---

# 什么是 RSA

**RSA 是一种公钥密码算法，可以用来加密或做数字签名。** 它的名字来自提出者 Rivest、Shamir 和 Adleman 的姓氏首字母。RSA 使用一对数学上相关的密钥：公钥可以公开，私钥由持有者保管。 [RSA 原论文](https://dspace.mit.edu/entities/publication/a2e09fea-6f05-48a5-9ce9-5073dfcde567)

## 公钥和私钥分别做什么

**加密**保护消息内容，要用接收方的密钥对。**签名**让接收方验证消息是否被改过、签名是否来自对应私钥的持有者，要用签名方的密钥对。要把签名归到某个人或服务名下，还需要先确认公钥确实属于对方。 [RFC 8017，第 7–8 节](https://www.rfc-editor.org/rfc/rfc8017.html#section-7)

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over A,B: 加密消息
    A->>A: 用 Bob 的公钥加密
    A->>B: 发送密文
    B->>B: 用 Bob 的私钥解密
    Note over A,B: 签名消息
    A->>A: 用 Alice 的私钥签名
    A->>B: 发送消息和签名
    B->>B: 用 Alice 的公钥验签
```

## 为什么一对密钥能配合工作

以最常见的双素数 RSA 为例，先选出两个大素数 $p$ 和 $q$，把它们相乘得到模数 $n$。公钥包含 $n$ 和公开指数 $e$。生成密钥时，利用 $p$ 和 $q$ 选出私有指数 $d$，使得先用 $e$ 做模幂、再用 $d$ 做模幂可以还原输入。模幂就是做乘方，再对 $n$ 取余数。

把 $p$ 和 $q$ 相乘很容易。只有乘积 $n$ 时，要把一个足够大、生成得当的模数分解回这两个素数，在经典计算条件下很困难。知道因数就能算出有效的私有指数。 [RSA 原论文](https://dspace.mit.edu/entities/publication/a2e09fea-6f05-48a5-9ce9-5073dfcde567) · [RFC 8017，第 3 节](https://www.rfc-editor.org/rfc/rfc8017.html#section-3)

用小数字可以手算一遍。取 $p=5$、$q=11$，得到 $n=55$。选 $e=3$、$d=27$，因为 $3 \times 27$ 除以 $(5-1)(11-1)=40$ 余 $1$。把整数 $7$ 当作消息：

1. 加密时算 $7^3 \bmod 55$，得到密文 $13$。
2. 解密时算 $13^{27} \bmod 55$，还原消息 $7$。

## 实际系统如何使用 RSA

- **加密**可以采用 RSA-OAEP。它能加密的数据长度有限。加密大文件时，可以让 AES-GCM 等对称算法加密正文，RSA-OAEP 只加密一把短小的对称密钥。 [RFC 8017，第 7 节](https://www.rfc-editor.org/rfc/rfc8017.html#section-7)
- **签名**可以采用 RSA-PSS。它使用消息的哈希值和专门的编码步骤生成签名。验签需要消息本身、签名和公钥。 [RFC 8017，第 8 节](https://www.rfc-editor.org/rfc/rfc8017.html#section-8)
- **HTTPS** 中的 TLS 1.3 可以用 RSA-PSS 验证握手签名，已移除早期版本基于 RSA 的密钥传输。 [RFC 9846，第 1.3 节](https://www.rfc-editor.org/rfc/rfc9846.html#section-1.3)

直接对消息做上述模幂，每次加密同一条消息都会得到相同的密文。小数字算例仅演示数学原理。实际应用使用密码库提供的标准方案。 [RFC 8017，第 7.1 节](https://www.rfc-editor.org/rfc/rfc8017.html#section-7.1)

[返回密码学](README.md)
