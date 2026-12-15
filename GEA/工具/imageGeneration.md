---
title: imageGeneration · 生成图片与追踪任务
tags: [gea, agent, tools]
updated: 2026-12-14
---

# imageGeneration · 生成图片与追踪任务

`imageGeneration` 用必填的 `action` 区分五种操作。除了 `listModels`，其余操作都返回生成任务。下表的输入栏只列 `action` 以外的字段。

| `action` | 其他输入 | 返回或状态含义 |
| --- | --- | --- |
| `listModels` | 无 | 模型数组，含 `id, label, capabilities, defaultAspectRatios, costTier, latencyTier` 等 |
| `create` | `prompt`，`model?`、`size?`、`aspectRatio?`、`idempotencyKey?` | 生成任务。保存任务 `id`，同一请求重试沿用原幂等键 |
| `get` | `id`（任务 UUID） | 当前状态快照 |
| `wait` | `id`，`timeoutMs?`（0–60000） | 有限等待后的状态。若仍在执行，后续沿用同一个 `id` |
| `cancel` | `id` | 取消操作后的任务状态，按实际 `status` 判断 |

生成任务含 `id, kind, generationKind, status, files`，还可能含 `error, markdown, outputPath`。`queued / running / waiting / finalizing` 表示尚在处理。`succeeded` 后查看 `files[]` 的 `contentType` 和实际提供的 `artifactId, downloadUrl, filename, width, height, sha256` 等。`failed` 时读 `error.message`，`cancelled` 表示已取消。任务 ID 用于查进度，文件 ID 用于读产物。

## 跟踪一次生成

先传 `{"action":"listModels"}` 查看支持的模型。用 `{"action":"create","prompt":"绘制一张标出访谈时间线的简洁插图"}` 发起任务，保存返回的 `id`。随后传 `{"action":"wait","id":"<任务 UUID>","timeoutMs":10000}`。

等待结束后仍在运行时，沿用任务 ID 查询。成功后若 `files[]` 给出 `artifactId`，把它传给 [[getArtifact]] 的 `id`。其他异步工具也有类似的区分，见 [[runWait#停止等待后怎么判断|等待结束和任务完成]]。

---

**公开资料**　[模型侧图片工具输入](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-generation.js) · [任务及文件结果](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/generations.d.ts)

[返回「文件交付与图片生成」](GEA%20文件交付与图片生成.md)
