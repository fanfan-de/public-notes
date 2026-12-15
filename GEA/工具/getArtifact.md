---
title: getArtifact · 按文件 ID 取回产物
tags: [gea, agent, tools]
updated: 2026-12-14
---

# getArtifact · 按文件 ID 取回产物

从上传成功的回执、[[listArtifacts]] 或 [[imageGeneration]] 的文件条目拿到文件 ID。 需要启用 `artifacts: { tools: true }`。

**输入**　`id`（文件 UUID）。

**返回**　`{artifact, downloadUrl}`。可按 ID 读有权访问的文件。小文本还可能有 `text, truncated`，预览失败可带 `previewError`。

## 哪些字段能确认是同一个文件

`artifact` 和列表项采用文件视图，常用字段是 `id, filename, media_type, size, sha256, session_id, run_id`。`sha256` 可为空。上传入参叫 `contentType`，读取时查看 `media_type`。文本或 JSON 文件不超过 2 MiB 时，预览最多给 8000 个字符。图片可作为本轮模型输入。`downloadUrl` 是临时地址。

例如 `{"id":"<文件 UUID>"}`。先核对文件名和字节数，能取得摘要时再比对摘要。若返回 `previewError`，应分别判断文件元数据和预览是否可用。重新获取临时地址时保留原文件 ID。

工作区文件路径可用 [[readFile]]，会话工具输出引用可用 [[readToolOutput]]。这两类值都不能填入这里的 `id`。

---

**公开资料**　[Files 与 Artifacts](https://musegea.com/developers/agent-api-artifacts) · [产物输入与回执](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/builder-artifacts.d.ts) · [文件视图转换](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-http-api-worker.js)

[返回「文件交付与图片生成」](GEA%20文件交付与图片生成.md)
