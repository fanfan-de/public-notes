---
title: readToolOutput · 分段读取会话工具输出
tags: [gea, agent, tools]
updated: 2026-12-14
---

# readToolOutput · 分段读取会话工具输出

`readToolOutput({id, offset?, limit?})` 读取当前 Session 保存的工具输出。`id` 是引用里的 64 位小写十六进制 SHA-256，`offset` 从 0 开始，`limit` 默认 4000、最大 7000，单位都是字符。返回 `{content, nextOffset, totalCharacters}`。把 `nextOffset` 原样传回，直到它为 `null`。

## 用返回的偏移量读下一段

例如第一段返回 `nextOffset:4000`，下一次输入为 `{"id":"<同一条输出引用>","offset":4000}`。需要读多少段由实际 `nextOffset` 决定。不要把它当成行号或字节数。

## 为什么界面里能看到全文

默认配置下，结果达到 4000 个模型可见字符会保存原文，达到 8000 个字符就立即换成引用，两者之间的结果可在最近 5 组消息中保留。界面仍可能显示完整内容。这个 ID 只适用于会话工具输出，不能传给 [[readFile]] 或 [[getArtifact]]。

[[Agent 引擎与工具调用#用户看到的历史和模型读到的内容|用户历史与模型上下文]]可能展示同一次调用的不同部分。若要查的是会话中的消息顺序，使用 [[sessionRead]]。

---

**公开资料**　[长输出配置](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-context.js) · [分段读取](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-session-worker.js)

[返回「工具发现与脚本」](GEA%20工具发现与脚本.md)
