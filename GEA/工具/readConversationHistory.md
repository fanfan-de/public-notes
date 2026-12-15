---
title: readConversationHistory · 按消息定位原文
tags: [gea, agent, tools]
updated: 2026-12-14
---

# readConversationHistory · 按消息定位原文

读取 [[searchConversationHistory]] 命中的完整消息。引用时保留会话、消息和来源信息。

**输入**　`session_id`，`message_id?` 或 `cursor?`，`limit?=20`（1–100）。

**返回**　来源信息、`items[]` 和 `next_cursor`。每条含 `id, created_at, run_id, message`，可核对完整消息。

## 定位与翻页

先按命中的 `message_id` 定位原文，往前翻页时改传 `cursor`，两者不能同传。`next_cursor` 为空时停止。搜索列表和消息列表各自分页，分别保管两份游标。

例如先传 `{"session_id":"<会话 ID>","message_id":"<命中的消息 ID>"}`。若这一条只问了「交付延期了吗？」，还应查看回答，再判断延期对象。按会话从最新一页开始读的入口是 [[sessionRead]]，它的参数写作 `sessionId`。

---

**公开资料**　[历史检索](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/conversation-history.d.ts)

[返回「检索与原文」](GEA%20检索与原文.md)
