---
title: GEA 自动化管理
aliases:
  - "ctx.platform.automations.list"
  - "ctx.platform.automations.get"
  - "ctx.platform.automations.createDraft"
  - "ctx.platform.automations.update"
  - "ctx.platform.automations.setEnabled"
tags: [gea, agent, tools]
updated: 2026-12-14
---

# GEA 自动化管理

创建草稿后，先读取触发器和校验结果，再确认自动化是否已经启用。更新要用正整数 `revision`。

## 查询、创建与更新

| 方法 | 输入 | 返回与副作用 |
| --- | --- | --- |
| `ctx.platform.automations.list` | `query?`、`scope?`（`personal` 或 `team`） | `workflows[]`，含 `id, name, scope, revision, enabled, visibility, canEdit, canPublish, url` 等 |
| `ctx.platform.automations.get` | `workflowId` | `{workflow, url}`，详情含步骤、触发器、权限、`publishValidation` |
| `ctx.platform.automations.createDraft` | `name, idempotencyKey`，`scope?="team"`、`description?`、`steps?`、`triggers?` | `{workflow, url, status}`，`status` 为 `created` 或 `existing`。新建时停用 |
| `ctx.platform.automations.update` | `workflowId, expectedRevision`，`name?`、`description?`、`steps?`、`triggers?` | `{workflow, url}`。传入的步骤或触发器会替换整个对应列表，保留仍要沿用的 ID |

## 发布与启停

| 方法 | 输入 | 返回与副作用 |
| --- | --- | --- |
| `ctx.platform.automations.setEnabled` | `workflowId, enabled`（布尔值） | `{workflow, url}`。需要 `manage`。启用团队草稿时会先发布，个人自动化独立启停 |

`steps[]` 的基本字段为 `{name, position, type, config}`。`triggers[]` 最多一项，字段为 `{triggerType, config}`。例如定时触发器用 `triggerType:"schedule"`，在 `config` 中提供 `cronExpression` 与 `timezone`。配置错误时检查校验问题，不能根据草稿已创建就断定它会按时运行。

如果 `createDraft` 在返回前断线，保留原 `idempotencyKey`，核对 `created` 和 `existing`。启停后用 `get` 复查 `enabled`。相关判断见 [[GEA 工具结果与重试]]。

本页需要 `automation` 组。方法表列出成功时的 `data`，失败时查看 `error`。详见 [[GEA 平台管理#先看调用结果，再取业务字段|系统方法的返回结构]]。

---

**公开资料**　[平台操作契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/platform-operations.js) · [系统调用返回格式](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-system-api.js)

[返回「平台管理」](GEA%20平台管理.md)
