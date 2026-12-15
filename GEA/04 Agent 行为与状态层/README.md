---
title: 04 Agent 行为与状态层
tags: [gea, index, agent]
---

# 04 Agent 行为与状态层

同一个问题可以触发多次模型调用、若干工具操作和一次人工确认。要让研究助手在确认之后接着工作，需要同时保留两类信息。第一类是「当前有哪些证据，还差什么」，第二类是「这次任务现在允许做什么」。

## 分开看行为和状态

```mermaid
flowchart TB
    Input["用户任务"] --> Session["AgentSession"]
    Session -->|接收输入并允许执行| Engine["Agent 引擎"]
    Engine -->|带上可用工具与上下文| Model["模型"]
    Model -->|调用建议或回复| Engine
    Engine -->|按需调用| Tool["工具"]
    Tool -->|返回证据| Engine
    Engine -->|记录进展或等待| Session
```

这是一个带工具的回合示意。模型给出调用建议，引擎根据工具声明和实际可用能力执行。模型也可能直接生成回复。

| 阅读入口 | 核心问题 |
| --- | --- |
| [Agent SDK 与代码组织](../代码组织.md) | 怎样描述一个助手的行为和可用能力？ |
| [Agent 引擎与工具调用](Agent%20引擎与工具调用.md) | 模型拿到工具结果后，怎样决定还要做什么？ |
| [AgentSession](AgentSession/README.md) | 运行、消息、等待和结束怎样关联？ |
| [Inbox 与消息队列](AgentSession/Inbox%20与消息队列.md) | 忙碌时又收到一句话，什么时候处理？ |
| [工具审批与续接](AgentSession/工具审批与续接.md) | 用户的回答能继续哪次工具调用？ |

## 为什么要分别理解这两块

同一句「继续」，在不同位置意思不同。用户读完报告后让助手继续展开第二节，通常需要一次新的生成。若当前工具正等待结构化审批，就必须找到原来的等待项。单凭这两个字，无法知道用户同意的是哪一次操作。

进一步核对可读 [Agent 能力声明](https://musegea.com/developers/agents)、[查询 Run 的等待信息](https://musegea.com/developers/api-reference/operations/getRun)和[会话收件箱类型](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-session-inbox.d.ts)。

[上一层 · 执行控制](../03%20执行控制层/README.md) · [GEA 系统架构](../README.md) · [下一层 · 运行环境](../05%20运行环境层/README.md)
