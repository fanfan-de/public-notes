---
title: GEA 连接器操作
aliases:
  - "ctx.workspace.listConnectors"
  - "ctx.workspace.describeConnector"
  - "ctx.workspace.connectors[id][operation]"
  - "ctx.connectors[alias][operation]"
  - "<alias>__connect"
  - "<alias>__<operation>"
tags: [gea, agent, tools]
updated: 2026-12-14
---

# GEA 连接器操作

先确认手上的是工作区资源 ID、Agent 配置的别名，还是用户在本轮选择的 `sourceId`。第三种走 [[GEA 临时连接器与客户端工具]]。

## 工作区资源

| 入口 | 输入 | 返回与用法 |
| --- | --- | --- |
| `ctx.workspace.listConnectors` | `query?`、`cursor?`（UUID）、`limit?=20`（1–100） | `{items, next_cursor}`。每项有 `id, name, description`，可带 `kind, connectionStatus` |
| `ctx.workspace.describeConnector` | `{id}`，使用连接器资源 ID | 就绪时返回 `{status:"ready", id, name, operations}`，逐项查看 `name, inputSchema, signature`。缺授权时返回 `{status:"connection_required", id, connectUrl, message}` |
| `ctx.workspace.connectors[id][operation]` | 先调用上面的描述方法，再传匹配该操作 schema 的输入对象 | 业务结果或需要连接的提示。失效后重新检查账号，不重复执行已完成的写操作 |

`ctx.workspace` 需要当前 Agent 和运行均允许访问工作区资源。若描述返回 `connection_required`，按 [[requestConnection]] 请求连接，随后再读描述。只有 `ready` 分支给出的 `operations` 能说明本轮可以调用什么。

## 已声明的别名

| 入口 | 输入 | 返回与用法 |
| --- | --- | --- |
| `<alias>__<operation>` 或 `ctx.connectors[alias][operation]` | 已声明的 Connector 按操作 schema 传参。前者是直接调用名，后者是获准时的脚本入口 | 普通操作按其返回定义读取。MCP 操作在脚本里保留 `content, structuredContent?, isError?` |
| `<alias>__connect` | `{}`，仅直接调用 | 请求首次连接或换账号，按回执进入授权流程。`configured` 只说明已保存配置，服务端仍可能拒绝 |

脚本入口见 [[executeJavaScript]]。需要先确认 Skill、Connector 和 Connection 各自的作用时，见 [[GEA 技能与连接器]]。若接入 MCP，先看 `isError`，再按对应操作读取 `content` 或 `structuredContent`。需要更改定义时查 [[GEA Connector 定义]]，用回执的 `credentialImpact` 判断是否需要重新配置。

---

**公开资料**　[运行时资源](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/runtime-context.js) · [连接器发现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/capability-connector.js)

[返回「技能与连接器」](GEA%20技能与连接器.md)
