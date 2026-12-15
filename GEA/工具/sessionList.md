---
title: sessionList · 列出可访问的会话
tags: [gea, agent, tools]
updated: 2026-12-14
---

# sessionList · 列出可访问的会话

要找已有会话或确认是否有正在进行的 Run，可先列出候选。 需要启用 `sessionTools: true`，身份和环境沿用当前运行的设置。

**输入**　`agentId?`（UUID）、`cursor?`、`limit?=20`（1–100）。

**返回**　`{items, next_cursor}`。从条目取会话 `id` 和 `active_run`。

## 用列表结果继续

例如 `{"limit":10}`。按特定 Agent 查时加 `agentId`，下一页把 `next_cursor` 传给 `cursor`。

从条目取 `id` 作为 [[sessionRead]] 或 [[sessionSend]] 的 `sessionId`。只记得一句话时，可以用 [[searchConversationHistory]] 搜对话。若不确定它出自对话还是文档，先看 [[GEA 检索与原文]]。

---

**公开资料**　[会话工具与消息语义](https://musegea.com/developers/agents)

[返回「会话与用户交互」](GEA%20会话与用户交互.md)
