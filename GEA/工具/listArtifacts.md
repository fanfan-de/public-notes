---
title: listArtifacts · 查找当前会话的产物
tags: [gea, agent, tools]
updated: 2026-12-14
---

# listArtifacts · 查找当前会话的产物

想确认刚才的报告有没有保存成功时，先在当前会话查找。 需要启用 `artifacts: { tools: true }`。

**输入**　`query?=""`、`cursor?`（UUID）、`limit?=50`（1–100）。

**返回**　`{items, nextCursor}`。仅列当前会话产物，按文件名片段匹配，忽略大小写。用户上传的输入文件从消息附件取得。

## 按文件名查找

例如 `{"query":"report.md","limit":10}`。返回中还有 `nextCursor` 时，把它作为下一次请求的 `cursor`。可能有多个同名文件，用 `id` 区分它们。

如果 [[createUpload]] 之后发送了文件，但没有收到最终回执，逐个把候选 ID 传给 [[getArtifact]]，按大小、摘要和来源核对，避免重复上传。已知文件 ID 时可以直接读取。

---

**公开资料**　[Files 与 Artifacts](https://musegea.com/developers/agent-api-artifacts) · [产物输入与回执](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/builder-artifacts.d.ts) · [文件视图转换](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-http-api-worker.js)

[返回「文件交付与图片生成」](GEA%20文件交付与图片生成.md)
