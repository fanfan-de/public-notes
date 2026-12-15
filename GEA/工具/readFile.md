---
title: readFile · 按行读取文本
tags: [gea, agent, tools]
updated: 2026-12-14
---

# readFile · 按行读取文本

用 [[searchText]] 返回的路径和行号读取上下文，或从 [[findFiles]] 选一个文件直接读。

**输入**　`path`，`startLine?=1`、`endLine?`、`maxCharacters?=7000`、`contentMode?="auto"`。

**返回**　`{path, content, contentMode, startLine, endLine, totalLines, truncated}`。行号从 1 开始，含末行。此版支持文本读取，显式 `image` 会失败。

多台 Computer 可用时，另传 `computer`。路径在所选环境中解析，默认工作目录为 `/workspace`。

## 核对问句和回答

[[searchText#定位第 5 行|第 5 行]]只有一句提问。向 `readFile` 传 `{"path":"/workspace/notes/访谈.md","startLine":5,"endLine":6}`，才读到回答。

```json
{
  "path": "/workspace/notes/访谈.md",
  "contentMode": "text",
  "content": "交付延期了吗？\n没有，延期的是内部演示。",
  "startLine": 5,
  "endLine": 6,
  "totalLines": 24,
  "truncated": false
}
```

报告应写「内部演示延期，交付未延期」，并标明第 5–6 行。这里 `truncated:false` 表示请求的两行已读完，文件仍有 18 行。若被字符预算截断，可从实际返回的 `endLine + 1` 继续。

## 读完之后

局部更正时，取原文中的唯一片段给 [[editFile]]。若输入来自消息中的产物 ID，先用 [[getArtifact]]。模型上下文里保存的长输出引用由 [[readToolOutput]] 分页读取。

---

**公开资料**　[Computer 工具声明](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/computer-tools.d.ts) · [Agent Worker 执行实现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-worker.js)

[返回「工作区文件与命令」](GEA%20工作区文件与命令.md)
