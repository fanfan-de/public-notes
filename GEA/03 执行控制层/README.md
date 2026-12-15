---
title: 03 执行控制层
tags: [gea, index, runtime]
---

# 03 执行控制层

用户点下「生成报告」，接口很快返回一个 Run ID。此时只能确认任务已经有了可查询的身份。它可能仍在排队，也可能稍后需要用户补充信息。

执行控制这一层负责把用户意图变成有明确目标的操作，再把操作进展交还给调用方。[Agent 行为与状态层](../04%20Agent%20行为与状态层/README.md)处理模型接下来要做什么，以及当前会话能否继续。

## 看懂六种操作

下表以托管 Agents API 为例，路径省略 `/api/v1`。花括号里的标识取自服务端返回值。

| 想做什么 | 请求 | 需要继续确认的事 |
| --- | --- | --- |
| 只准备会话 | [POST /sessions](https://musegea.com/developers/api-reference/operations/createSession)，省略 `input` | `201` 返回 Session，此时没有启动首轮 |
| 提交任务 | [POST /sessions/{id}/runs](https://musegea.com/developers/api-reference/operations/createRun) | `stream: false` 时 `202` 返回已接收的 Run |
| 查进度 | [GET /runs/{id}](https://musegea.com/developers/api-reference/operations/getRun) | 进入等待时可加 `?include=waiting_for` |
| 给已有会话补充内容 | [POST /sessions/{id}/messages](https://musegea.com/developers/api-reference/operations/sendSessionMessage) | 回执确认收到输入，消费时机取决于模式 |
| 恢复观看 | [GET /runs/{id}/stream](https://musegea.com/developers/api-reference/operations/streamRun) | 流可能重放，也可能已没有活动输出 |
| 请求停止 | [POST /runs/{id}/cancel](https://musegea.com/developers/api-reference/operations/cancelRun) | 收到 `abort_requested` 后继续查询 Run 终态 |

### 收到取消请求后，队列怎么办

研究助手正在写初稿，另有一条「补充出处」在排队。用户想停止初稿时，有两种合理意图。只停当前执行，可以保留尚未领取的后续输入。若整件事都不做了，取消接口还提供 `cancel_pending: true`，同时清理取消时仍未领取的输入。这个差别值得在客户端明确表达。

## 执行内核与会话怎样分工

这里把负责启动、续接、传递取消请求的部分称为执行内核。以一次工具审批为例，应用先确定当前用户可以操作这个会话，执行内核把续接请求交给对应的会话。AgentSession 要核对正在等待的任务和消息。等待条件满足后，执行才能继续，工具是否成功还要看后续结果。具体例子见[工具审批与续接](../04%20Agent%20行为与状态层/AgentSession/工具审批与续接.md)。

公开的[控制协议定义](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/daemon-control.js)中，`run.start`、`run.approve`、`run.cancel` 面向执行，`queue.enqueue`、`queue.revoke`、`queue.resume` 面向输入队列。这解释了为什么「停止当前工作」和「撤回排队输入」是可以分开的操作。

协议名用于阅读对应版本的控制契约。外部应用调用上表中的 HTTP 接口，具体入口怎样转发要按各自实现核对。

[执行目标与版本绑定](执行目标与版本绑定.md) · [Run 状态表](../04%20Agent%20行为与状态层/AgentSession/README.md) · [GEA 系统架构](../README.md)
