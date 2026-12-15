---
title: sessionRead · 按时间翻阅会话消息
tags: [gea, agent, tools]
updated: 2026-12-14
---

# sessionRead · 按时间翻阅会话消息

从 [[sessionList]] 取会话 `id`，查看消息正文、附件和工具记录。 需要启用 `sessionTools: true`，身份和环境沿用当前运行的设置。

**输入**　`sessionId`（UUID），`cursor?`、`limit?=20`（1–100）。

**返回**　`{items, next_cursor}`。第一页是最新一页，页内从早到晚。继续读取的旧页应拼到前面。消息 `parts` 可含文本、文件及工具输入输出。

## 如何拼回时间顺序

假设第一页是消息 21–40，沿 `next_cursor` 读到第二页 1–20。把第二页放到第一页前面，每页内部保持原顺序。按内容定位某条历史消息可看 [[readConversationHistory]]。

核对 [[sessionSend]] 发来的工作是否得到回答时，要找到后续运行的回复。遇到工具输出只剩引用的情况，查看 [[readToolOutput]] 的适用范围。

---

**公开资料**　[会话工具与消息语义](https://musegea.com/developers/agents)

[返回「会话与用户交互」](GEA%20会话与用户交互.md)
