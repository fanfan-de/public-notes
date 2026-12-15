---
title: applyPatch · 按顺序应用多文件补丁
tags: [gea, agent, tools]
updated: 2026-12-14
---

# applyPatch · 按顺序应用多文件补丁

需要一起创建、修改、移动或删除多个路径时，提交一段补丁。

**输入**　`patch`，一个 Codex 补丁字符串。

**返回**　`{ok, changedPaths, results, conflicts}`。`results[]` 含 `operation, path`。可创建、更新、移动或删除。失败时先看哪些路径已经变动。

多台 Computer 可用时，另传 `computer`。路径在所选环境中解析，默认工作目录为 `/workspace`。

## 先确定补丁格式

`applyPatch` 使用 `*** Begin Patch` 和 `*** End Patch` 包围的补丁，按顺序执行，遇错停止。[[GEA Wiki 文档#修改正文|Wiki 的 gea_apply_context_document_patch]] 则接收 unified diff，两种格式不能互换。

## 中途发生冲突

例如第一处创建报告、第二处修改目录。若第二处失败，先核对 `changedPaths` 和 `conflicts`，用 [[readFile]] 查看实际内容，再针对剩余变更构造新补丁。单个文件只改一处时，[[editFile]] 可以直接按原文定位。

---

**公开资料**　[Computer 工具声明](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/computer-tools.d.ts) · [Agent Worker 执行实现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-worker.js)

[返回「工作区文件与命令」](GEA%20工作区文件与命令.md)
