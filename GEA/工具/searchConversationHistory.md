---
title: searchConversationHistory · 搜索历史消息
tags: [gea, agent, tools]
updated: 2026-12-14
---

# searchConversationHistory · 搜索历史消息

在可访问的会话中查找关键词。`conversationHistory()` 同时提供本工具和 [[readConversationHistory]]。

**输入**　`q`（1–256 字符），`session_id?`、`workspace_id?`、`from?`、`to?`、`limit?=10`（1–50）、`cursor?`。

**返回**　`{items, next_cursor}`。命中含 `session_id, message_id, workspace_id, workspace_slug, title, url, excerpt, created_at`。

## 从摘录取回原话

`from` 和 `to` 是 ISO 时间戳。例如 `{"q":"交付延期","limit":5}` 先取五条候选，继续搜索时带回 `next_cursor` 作为 `cursor`。

从同一条命中取 `session_id` 和 `message_id`，交给 [[readConversationHistory]] 核对上下文。若要查看某个会话的最新动态，可直接用 [[sessionRead]]。

---

**公开资料**　[历史检索](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/conversation-history.d.ts)

[返回「检索与原文」](GEA%20检索与原文.md)
