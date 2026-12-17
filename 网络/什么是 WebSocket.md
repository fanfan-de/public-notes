---
title: 什么是 WebSocket
date: 2026-12-17
tags:
  - 网络
  - 实时通信
  - websocket
---

# 什么是 WebSocket

一台在内网里的电脑正在渲染视频。它可以向云端报告进度，云端又怎么在用户点下「取消」时，立刻把指令发给这台电脑？

可以让电脑先连上云端，并保持这条连接。**WebSocket 是一种全双工通信协议，连接建立后，双方随时都能主动发消息。** 哪怕本地电脑暂时没有进度要报告，云端也能沿这条连接发出取消指令。[RFC 6455 第 1 节](https://www.rfc-editor.org/rfc/rfc6455.html#section-1)

## 为什么会有 WebSocket

早期网页要及时收到新消息，常用两种办法。**短轮询**让客户端每隔几秒问一次，代价是许多空请求和一段等待时间。**长轮询**让服务端等到有消息或超时再响应，客户端收到响应后还要发起下一次请求。HTTP 可以复用底层连接，但每次轮询仍有请求和响应。[RFC 6202 第 2 节](https://www.rfc-editor.org/rfc/rfc6202.html#section-2)

2008 年，HTML5 草案里已有 [TCPConnection](https://www.w3.org/TR/2008/WD-html5-20080610/comms.html) 的早期设计。2009 年 4 月，W3C 发布 [Web Sockets API 首份公开工作草案](https://www.w3.org/TR/2009/WD-websockets-20090423/)。2011 年 12 月，IETF 发布 [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455.html)，规定了握手和数据帧格式。浏览器中 `new WebSocket(url)` 的行为见 [WHATWG WebSockets 标准](https://websockets.spec.whatwg.org/)。

## 谁先连接，谁能发消息

以下是一个渲染任务的设计示例。执行器先建立出站连接，因此通常无需在内网电脑上向公网开放监听端口。网络和代理需要允许这条出站连接。

```mermaid
sequenceDiagram
    participant W as 本地执行器
    participant S as 云端任务服务
    W->>S: 主动发起 WSS 连接
    S-->>W: 握手成功
    W->>S: 任务 7 已完成 60%
    S->>W: 取消任务 7
    W-->>S: 任务 7 已停止
    S->>W: 下发任务 8
```

这里有三层约定。

1. **建立连接。** `wss://` 使用 TLS 加密传输。经典 HTTP/1.1 握手由客户端请求 `Upgrade: websocket`，服务端同意后返回 `101 Switching Protocols`。HTTP/2 和 HTTP/3 另有扩展 CONNECT 机制。[RFC 6455 第 4 节](https://www.rfc-editor.org/rfc/rfc6455.html#section-4) · [RFC 8441](https://www.rfc-editor.org/rfc/rfc8441.html) · [RFC 9220](https://www.rfc-editor.org/rfc/rfc9220.html)
2. **传输消息。** 双方可以发送文本或二进制消息。一条大消息可以拆成多个帧，接收端的 WebSocket 接口会按消息交付。JSON 是常见的文本载荷，协议也允许其他格式。[消息分帧](https://www.rfc-editor.org/rfc/rfc6455.html#section-5)
3. **解释消息。** 「任务 7」「取消」「已停止」都由应用定义。应用还要核实设备身份、操作权限，并约定收到请求和执行完成分别如何确认。

## 心跳正常，为什么还要确认结果

Ping 和 Pong 可以探测对方是否仍能响应。假设每 10 秒发一次心跳，第 11 秒出现的取消指令就能立即发送，无需等到第 20 秒。心跳间隔由应用选定。浏览器 JavaScript 无法直接操作协议级 Ping/Pong 帧，网页也可以和服务端约定自己的心跳消息。[WHATWG 对 Ping 和 Pong 的说明](https://websockets.spec.whatwg.org/#ping-and-pong-frames)

再看一次断线。执行器已经把一行日志写入文件，确认消息却在途中丢失。云端只知道没收到回执，直接重发可能多写一行。**心跳能说明连接是否有响应，写入是否生效要靠业务记录判断。**

可以给每次写入分配稳定的操作 ID，在执行端记录结果并对重试去重。重连后先核对原操作，再决定是否重发。使用浏览器原生 WebSocket 时，应用负责发起重连。异常断开后，可以先随机等待一小段时间，连续失败时逐步延长等待时间，缓解大量客户端同时重连造成的压力。[RFC 6455 第 7.2.3 节](https://www.rfc-editor.org/rfc/rfc6455.html#section-7.2.3)

## WebSocket 和 SSE 怎么选

同一套渲染系统里，两个连接可以各选一种通信方式。

| 问题 | WebSocket | [SSE](什么是%20SSE.md) |
| --- | --- | --- |
| 谁沿这条连接主动发消息 | 客户端和服务端都可以 | 服务端沿 HTTP 响应流推送 |
| 数据格式 | 文本或二进制消息 | UTF-8 文本事件，可以携带 JSON |
| 浏览器断线后怎么办 | 应用建立新连接，恢复订阅和进度 | 原生 `EventSource` 在可恢复的中断后自动重连，服务端决定能否补发 |
| 渲染系统里的用法 | 执行器接任务、报进度、接收取消指令 | 网页订阅进度，偶尔取消时另发 HTTP 请求 |

选型时先问一句，**双方是否都需要在同一条连接上随时发送消息？** 如果页面只是看进度，偶尔点一次按钮，SSE 配合普通 HTTP 请求就很合适。如果要做交互式终端，按键和输出都在持续产生，WebSocket 更自然。

[什么是 SSE](什么是%20SSE.md) · [什么是 SSH](什么是%20SSH.md) · [返回网络分类](README.md)
