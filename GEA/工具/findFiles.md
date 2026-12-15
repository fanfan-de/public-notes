---
title: findFiles · 按路径模式找文件
tags: [gea, agent, tools]
updated: 2026-12-14
---

# findFiles · 按路径模式找文件

知道文件名或扩展名时，用相对路径模式缩小范围。

**输入**　`glob`，`path?="."`、`maxResults?=100`。

**返回**　`{paths, truncated}`，挂载环境还可能带 `files[]`。按相对路径模式找文件，例如 `**/*.md`。

多台 Computer 可用时，另传 `computer`。路径在所选环境中解析，默认工作目录为 `/workspace`。

## 找出候选访谈

例如 `{"path":"notes","glob":"**/*.md"}`。该工具跳过 `.git`、`node_modules`。若 `truncated:true`，可先用 [[listDirectory]] 确认子目录，再缩小 `path`。

拿到候选路径后，知道要读的文件就交给 [[readFile]]，只记得关键词时改用 [[searchText]]。

---

**公开资料**　[Computer 工具声明](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/computer-tools.d.ts) · [Agent Worker 执行实现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-worker.js)

[返回「工作区文件与命令」](GEA%20工作区文件与命令.md)
