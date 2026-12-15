---
title: GEA 会话与用户交互
aliases:
  - "sessionTools"
tags: [gea, agent, tools, index]
updated: 2026-12-14
---

# GEA 会话与用户交互

`sessionTools: true` 开启三个会话工具，默认关闭。它们沿用当前运行的身份和环境。只记得一句原话时，可以先用 [[searchConversationHistory]] 找出是哪次对话。

| 要做的事 | 工具 | 下一步看什么 |
| --- | --- | --- |
| 找一个会话 | [sessionList](sessionList.md) | 保留 `id`，查看 `active_run` |
| 翻阅会话消息 | [sessionRead](sessionRead.md) | 按页拼接 `items`，读取消息中的 `parts` |
| 向另一个会话追加工作 | [sessionSend](sessionSend.md) | 用收件回执查后续运行与回答 |
| 请用户选择交付格式 | [askUser](askUser.md) | 先判断 `status`，再用 `selectedValues` 或 `freeText` |
| 等待业务账号授权 | [requestConnection](requestConnection.md) | 重新检查 Connector 状态和可用操作 |

## 选择和授权各解决什么问题

[[askUser]] 能确认「报告用 Markdown 还是 PDF」。[[requestConnection]] 处理「哪个账号能够访问归档系统」。如果写入需要审批，还要走 [[工具审批与续接]]。三步各自保留结果。

给另一个会话发消息以后，查看 [[Inbox 与消息队列]] 理解它何时生效。需要明确追踪一项委派工作时，转到 [[GEA 子任务协作]]。

---

[返回 GEA 工具总览](../GEA%20Agent%20工具设计与调用参考.md)
