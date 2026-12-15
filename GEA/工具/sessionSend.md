---
title: sessionSend · 给已有会话追加消息
tags: [gea, agent, tools]
updated: 2026-12-14
---

# sessionSend · 给已有会话追加消息

确定目标会话后，选择排队跟进或在执行中补充指令。 需要启用 `sessionTools: true`，身份和环境沿用当前运行的设置。

**输入**　`sessionId, message`（非空文本），`mode?="follow_up"`。

**返回**　`{id, session_id, duplicate}`。`id` 指收件消息，`duplicate` 标明是否重复接收。要找本轮回答，继续查运行状态和消息。

## 什么时候交付消息

`follow_up` 通常等当前 Run 结束再启动下一轮。`steering` 在安全的模型执行边界交付，也可能中断等待。已初始化的空闲会话可以启动新一轮，从未运行过的空会话要先启动首轮。接口里的 `sessionId` 和回执里的 `session_id` 拼写不同。

例如 `{"sessionId":"<会话 UUID>","message":"请补上访谈第 5–6 行的来源。","mode":"follow_up"}`。收到回执后用 [[sessionRead]] 检查后续消息。若中途断线，先按 [[Inbox 与消息队列]] 核对是否已收件，再决定是否补发。

---

**公开资料**　[会话工具与消息语义](https://musegea.com/developers/agents)

[返回「会话与用户交互」](GEA%20会话与用户交互.md)
