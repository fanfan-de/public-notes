---
title: AgentSession 与 Run 生命周期
tags: [gea, index, session]
---

# AgentSession 与 Run 生命周期

一段调研对话可以先生成报告，再补充原文，最后改成英文。用户看到一条连续的对话，系统却需要分别记录每次工作用了什么输入、是否在等人、以什么结果结束。

**Session 给这些工作一个共同的归属，Run 标识其中一次执行。** SDK 里的 AgentSession 还负责协调待处理输入、会话消息和执行进展。对外的 Session 资源与内部负责协调的代码可以分开阅读。

## 从外部看一轮执行

[Run 查询接口](https://musegea.com/developers/api-reference/operations/getRun)列出七种状态。判断下一步动作时，先区分终态和非终态。

| 状态 | 已结束 | 如何理解 |
| --- | --- | --- |
| `queued` | 否 | 已登记，尚在排队 |
| `running` | 否 | 执行正在推进，可继续观察输出 |
| `waiting` | 否 | 等待外部输入、子任务等条件，查看 `waiting_for` |
| `finished` | 是 | 正常结束，交付质量仍需另行核对 |
| `error` | 是 | 执行失败，检查错误和已保存的中间结果 |
| `aborted` | 是 | 执行已中止，可核对先前发出的取消操作 |
| `interrupted` | 是 | 本次执行以中断结束，不能当成仍在等待 |

下面只画正常完成和一次等待。某些查询可能跳过中间状态，其他终态列在表中。

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running
    running --> waiting : 等待
    waiting --> running : 续接
    running --> finished
    finished --> [*]
```

## 从实现看会话要保存什么

公开 SDK `0.2.261211-alpha.0` 将几个容易混淆的问题交给不同的记录处理。

- **历史消息**让用户能重新打开对话。消息 ID 和内容用于还原当时的请求、回答和工具交互。
- **收件箱与执行记录**用来判断有哪些输入待处理、当前执行能否继续、结果属于哪一轮。参见[Inbox 与消息队列](Inbox%20与消息队列.md)。
- **等待信息**把一个需要外部输入的调用留在确定的位置。参见[工具审批与续接](工具审批与续接.md)。
- **事件记录**描述执行过程中发生的事。按序保存的事件与对外 SSE 连接有不同的读取规则，详见[持久化层](../../06%20持久化层/README.md)。

代码入口为[会话请求处理](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-session.js)、[收件箱实现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-session-inbox.js)与[存储接口](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-session.d.ts)。

## 一次刷新之后还缺什么

只加载对话历史，可以恢复用户看过的内容，却无法单凭最后一条消息确定是否还要等待。反过来，拿到 `finished` 也无法直接画出完整对话。客户端需要把执行状态、消息历史和本轮产物对到同一个任务上。

[返回 Agent 行为与状态层](../README.md) · [按 Run 恢复结果](../../核心流程/断线重连与结果核对.md) · [GEA 系统架构](../../README.md)
