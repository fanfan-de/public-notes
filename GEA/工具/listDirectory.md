---
title: listDirectory · 查看一层目录
tags: [gea, agent, tools]
updated: 2026-12-14
---

# listDirectory · 查看一层目录

先确认工作区里有哪些目录和文件，再决定从哪里开始查找。

**输入**　`path`，`maxEntries?=200`。

**返回**　`{path, entries:[{name, path, kind}], totalEntries, truncated}`。只看一层。

多台 Computer 可用时，另传 `computer`。路径在所选环境中解析，默认工作目录为 `/workspace`。

## 读一页目录

例如 `{"path":".","maxEntries":50}`。用 `totalEntries` 对照拿到的条目数。如果 `truncated:true`，不能据此排除某个文件存在。

发现 `notes` 目录后，可用返回的目录路径继续列下一层。已知文件扩展名时，直接用 [[findFiles]] 按路径模式查找。已知原话时，用 [[searchText]] 搜正文。

---

**公开资料**　[Computer 工具声明](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/computer-tools.d.ts) · [Agent Worker 执行实现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-worker.js)

[返回「工作区文件与命令」](GEA%20工作区文件与命令.md)
