---
title: GEA 文件交付与图片生成
aliases:
  - "GEA Artifacts"
  - "context.artifacts.put"
  - "saveArtifact（自定义示例）"
tags: [gea, agent, tools, index]
updated: 2026-12-14
---

# GEA 文件交付与图片生成

启用 `artifacts: { tools: true }` 后，可通过以下工具查看产物和准备上传。[[writeFile]] 返回的是工作区路径。跨会话引用文件时需要保存成功后得到的文件 ID。

| 要做的事 | 工具 | 下一步看什么 |
| --- | --- | --- |
| 查当前会话已有产物 | [listArtifacts](listArtifacts.md) | 按文件名找候选，保留 `id` |
| 取预览与下载地址 | [getArtifact](getArtifact.md) | 核对大小、类型和摘要 |
| 准备上传一个工作文件 | [createUpload](createUpload.md) | 用回执中的方法、地址和头发送文件字节 |
| 生成图片 | [imageGeneration](imageGeneration.md) | 先按任务 ID 查状态，成功后再取文件 ID |

## 从工作文件到已保存产物

```mermaid
sequenceDiagram
    participant A as Agent
    participant C as Computer
    participant F as 文件服务
    A->>C: writeFile 写入报告
    C-->>A: path 和 bytesWritten
    A->>F: createUpload 申请上传
    F-->>A: uploadUrl、method 和 headers
    A->>C: 指定文件和上传条件
    C->>F: PUT 原始文件字节
    F-->>C: 成功响应含已保存产物
    C-->>A: 取得文件 ID
    A->>F: getArtifact 按 ID 复核
    F-->>A: 文件元数据和临时下载地址
```

[[createUpload]] 返回临时上传条件。文件服务收到原始字节后才会返回文件 ID。若最后一段响应丢失，用 [[listArtifacts]] 找候选，再用 [[getArtifact]] 核对。需要在浏览器里打开整个静态站点时，另见 [[GEA 静态预览]]。

## 自定义文本保存工具的设计示例

Agent 作者也能用 `context.artifacts.put` 直接保存不超过 2 MiB 的文本。SDK 接收 `key, content` 及可选的 `filename, contentType, title, metadata`，返回已保存的产物。作者可以自己生成 `key`，让模型只提供它知道的内容。

| 示例工具名 | 模型输入 | 建议返回 |
| --- | --- | --- |
| `saveArtifact` | `filename, content`（文本），`contentType?` | 从保存结果选取 `{id, filename, contentType, size}`，把 `id` 交给 `getArtifact` 核对 |

这是一个基于公开 SDK 的封装示例。实际 Agent 是否提供同名工具、是否支持其他格式，要看它的具体定义。

如何声明这类封装的输入、返回与执行权限，见 [[GEA 工具声明与调用#一个工具怎样定义|defineTool]]。

---

**公开资料**　[Files 与 Artifacts](https://musegea.com/developers/agent-api-artifacts) · [产物输入与回执](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/builder-artifacts.d.ts) · [文件视图转换](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-http-api-worker.js)

[返回 GEA 工具总览](../GEA%20Agent%20工具设计与调用参考.md)
