---
title: GEA Connector 定义
aliases:
  - "ctx.platform.connectors.list"
  - "ctx.platform.connectors.getDefinition"
  - "ctx.platform.connectors.createDefinition"
  - "ctx.platform.connectors.updateDefinition"
  - "ctx.platform.connectors.pullDefinitionFile"
  - "ctx.platform.connectors.createDefinitionFromFile"
  - "ctx.platform.connectors.commitDefinitionFile"
tags: [gea, agent, tools]
updated: 2026-12-14
---

# GEA Connector 定义

维护连接器时使用 `connectorKey`。本轮要调用已有业务操作时，按 [[GEA 连接器操作]] 取资源 ID 或声明别名。

## 读取、创建与更新

`definition` 可以是自定义 API 或 MCP 定义对象、`{content}` 或 `{source}`。下表中的「定义回执」含 `connectorKey, resourceId, serverRevision, url, setup, credentialImpact`。`setup` 为 `ready` 或 `configuration_required`，`credentialImpact` 为 `none, preserved, cleared`。定义里不要放密钥。

| 方法 | 输入 | 返回与副作用 |
| --- | --- | --- |
| `ctx.platform.connectors.list` | `query?` | `connectors[]`，含 `connectorKey, name, source, custom, status, url?` |
| `ctx.platform.connectors.getDefinition` | `connectorKey` | `{connectorKey, serverRevision, definition}`，可编辑定义含 `kind, name, description, preserve` |
| `ctx.platform.connectors.createDefinition` | `definition` | 定义回执。根据 `setup` 判断是否还要配置 |
| `ctx.platform.connectors.updateDefinition` | `connectorKey, definition, expectedRevision` | 定义回执。只改名称和说明时保留 `preserve`。整份替换可能清除凭据 |

## 从文件维护定义

| 方法 | 输入 | 返回与副作用 |
| --- | --- | --- |
| `ctx.platform.connectors.pullDefinitionFile` | `connectorKey, target` | `{file, serverRevision, url}`，把可编辑的 JSON 写到新路径 |
| `ctx.platform.connectors.createDefinitionFromFile` | `source` | 读取工作区的 UTF-8 JSON 文件，返回定义回执 |
| `ctx.platform.connectors.commitDefinitionFile` | `connectorKey, source, expectedRevision` | 定义回执。复核 `credentialImpact` 后再使用连接 |

`source`、`target` 的结构见 [[GEA 平台管理#在 Computer 和草稿之间传递文件|文件引用]]。保存后同时核对 `setup` 和 `credentialImpact`。若账号需要重新授权，运行时按 [[requestConnection]] 的来源规则选取资源。

本页需要 `connector` 组。方法表列出成功时的 `data`，失败时查看 `error`。详见 [[GEA 平台管理#先看调用结果，再取业务字段|系统方法的返回结构]]。

---

**公开资料**　[平台操作契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/platform-operations.js) · [系统调用返回格式](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-system-api.js)

[返回「平台管理」](GEA%20平台管理.md)
