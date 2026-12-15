---
title: createUpload · 申请上传已生成的文件
tags: [gea, agent, tools]
updated: 2026-12-14
---

# createUpload · 申请上传已生成的文件

先用 [[writeFile]] 生成工作文件，确认原始字节数和媒体类型。 需要启用 `artifacts: { tools: true }`。

**输入**　`filename`（纯文件名），`contentType?="application/octet-stream"`、`title?`、`metadata?`（JSON 对象）。

**返回**　`{uploadUrl, method, headers, expiresAt, maxBytes}`。`method` 为 `PUT`。该响应提供临时上传条件。

## 从临时地址到文件 ID

例如上传报告时，`createUpload` 的输入可以是 `{"filename":"report.md","contentType":"text/markdown"}`。执行环境需按回执给出的地址、方法和所有请求头上传原始字节。**上传成功的响应里才有产物，不需要再调一次完成工具。** 核对文件名、类型、大小，有摘要时再核对摘要。如果上传响应丢失，先用 [[listArtifacts]] 找候选并逐个核对。再次上传可能产生新文件。

上传前检查 `expiresAt` 和 `maxBytes`。上传成功后把文件 ID 交给 [[getArtifact]]。完整往返见 [[GEA 文件交付与图片生成#从工作文件到已保存产物|文件交付时序图]]。

工作区文档或表记录的附件使用 [[GEA Wiki 附件与视图#上传并确认附件|Wiki 附件流程]]，另有校验和、确认与引用写入步骤。

---

**公开资料**　[Files 与 Artifacts](https://musegea.com/developers/agent-api-artifacts) · [产物输入与回执](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/builder-artifacts.d.ts) · [文件视图转换](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-http-api-worker.js)

[返回「文件交付与图片生成」](GEA%20文件交付与图片生成.md)
