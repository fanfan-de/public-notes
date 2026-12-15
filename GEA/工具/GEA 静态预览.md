---
title: GEA 静态预览
aliases:
  - "ctx.gea.runtime.deployPreview"
tags: [gea, agent, tools]
updated: 2026-12-14
---

# GEA 静态预览

把静态文件发布成可以打开的预览页。这个方法位于 `ctx.gea.runtime`，调用前核对 [[executeCode]] 和实际开放的命名空间。

| 方法 | 输入 | 返回与副作用 |
| --- | --- | --- |
| `ctx.gea.runtime.deployPreview` | `source?`、`files?` 二选一，`idempotencyKey?` | 发布静态快照，返回 `deploymentId, bundleId, url, fileCount, sizeBytes` |

需要 `runtime` 组和 `manage` 权限。发布根目录需要 `index.html`。同一请求重试时沿用原来的幂等键。

## 选择输入方式

| 输入方式 | 结构 |
| --- | --- |
| 已挂载目录 | `source:{computer?, path}` |
| 内联文本 | `source:{type:"inline", files:{"index.html":"…"}}`，最多 100 个文件，共 256 KiB |
| 已上传的包 | `source:{type:"bundle", bundleId}` |
| 逐文件指定 | `files:[{path, source:{computer?,path}}]`，外层路径是站点内的目标路径 |

若目标是让用户下载报告，按 [[GEA 文件交付与图片生成#从工作文件到已保存产物|文件交付流程]] 获取文件 ID。部署结果里的 `deploymentId`、`bundleId` 用来识别这次预览和所用的包。

本页需要 `runtime` 组。方法表列出成功时的 `data`，失败时查看 `error`。详见 [[GEA 平台管理#先看调用结果，再取业务字段|系统方法的返回结构]]。

---

**公开资料**　[预览输入与回执](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/platform-preview.js) · [系统调用返回格式](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-system-api.js)

[返回「平台管理」](GEA%20平台管理.md)
