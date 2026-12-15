---
title: GEA Agent 草稿
aliases:
  - "ctx.platform.agents.list"
  - "ctx.platform.agents.get"
  - "ctx.platform.agents.createDraft"
  - "ctx.platform.agents.updateDraft"
  - "ctx.platform.agents.pullFile"
  - "ctx.platform.agents.createDraftFromFile"
  - "ctx.platform.agents.commitFile"
tags: [gea, agent, tools]
updated: 2026-12-14
---

# GEA Agent 草稿

需要编辑 Agent 的定义时用本组方法。要把当前任务交给已发布的 Agent，转到 [[GEA 子任务协作#选择目标|ctx.workspace.listAgents]]。

## 读取与更新指令

`instructions` 代表完整的 `AGENTS.md`，可用字符串、`{content}` 或 `{source}`。`pullFile` 和 `commitFile` 使用 [[GEA 平台管理#在 Computer 和草稿之间传递文件|Computer 文件引用]]。

| 方法 | 输入 | 返回与副作用 |
| --- | --- | --- |
| `ctx.platform.agents.list` | `query?` | `agents[]`，含 `id, name, description, kind, status, url`。用于管理定义。要委派任务则查 `ctx.workspace.listAgents` |
| `ctx.platform.agents.get` | `agentId` | `{agent, instructions, serverRevision, url}` |
| `ctx.platform.agents.createDraft` | `name, instructions, description?` | `{agent:{id,name}, status:"created", serverRevision, url}`。仍需独立发布 |
| `ctx.platform.agents.updateDraft` | `agentId, expectedRevision, instructions?` | `{serverRevision, url}`。传入指令时替换完整正文 |

## 用工作区文件维护指令

| 方法 | 输入 | 返回与副作用 |
| --- | --- | --- |
| `ctx.platform.agents.pullFile` | `agentId, target` | `{file, serverRevision, url}`，把指令复制到工作区 |
| `ctx.platform.agents.createDraftFromFile` | `name, source, description?` | 与 `createDraft` 相同，从 UTF-8 文件建立草稿 |
| `ctx.platform.agents.commitFile` | `agentId, source, expectedRevision` | `{serverRevision, url}`，保存工作区编辑后的指令 |

更新前从 `get` 取得 `serverRevision`，把它传入 `expectedRevision`。保存后再次读取并核对完整的 `instructions`。从草稿到可使用的版本，见 [[Agent Builder 与版本发布]]。

本页需要 `agent` 组。方法表列出成功时的 `data`，失败时查看 `error`。详见 [[GEA 平台管理#先看调用结果，再取业务字段|系统方法的返回结构]]。

---

**公开资料**　[平台操作契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/platform-operations.js) · [系统调用返回格式](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-system-api.js)

[返回「平台管理」](GEA%20平台管理.md)
