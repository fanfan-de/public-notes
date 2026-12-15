---
title: searchText · 按字面量搜索文本
tags: [gea, agent, tools]
updated: 2026-12-14
---

# searchText · 按字面量搜索文本

在文件内容中查一句话，结果给出文件和行号。用 [[findFiles]] 找文件名，用本工具找正文。

**输入**　`pattern`，`path?="."`、`glob?`、`caseSensitive?=false`、`maxResults?=100`。

**返回**　`{matches:[{path, line, text}], truncated}`。按字面量找文本，不能把 `pattern` 当正则表达式。

多台 Computer 可用时，另传 `computer`。路径在所选环境中解析，默认工作目录为 `/workspace`。

## 定位第 5 行

先向 `searchText` 传 `{"path":"notes","glob":"*.md","pattern":"交付延期"}`。假设结果是下面这条命中。

```json
{
  "matches": [
    { "path": "/workspace/notes/访谈.md", "line": 5, "text": "交付延期了吗？" }
  ],
  "truncated": false
}
```

这条命中是问句。把 `matches[0].path` 和 `matches[0].line` 交给 [[readFile#核对问句和回答|readFile]]，连下一行一起读，才能确定交付有没有延期。

## 搜索范围

`findFiles` 和 `searchText` 跳过 `.git`、`node_modules`。该版 Computer 文本搜索还跳过超过 2,000,000 字节的文件和二进制内容。空数组只说明在本次扫描范围内没有命中。

---

**公开资料**　[Computer 工具声明](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/computer-tools.d.ts) · [Agent Worker 执行实现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-worker.js)

[返回「工作区文件与命令」](GEA%20工作区文件与命令.md)
