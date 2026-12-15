---
title: GEA 临时连接器与客户端工具
aliases:
  - "connectorCapability"
  - "capabilityTool"
tags: [gea, agent, tools, mcp]
updated: 2026-12-14
---

# GEA 临时连接器与客户端工具

若本轮公布了 `connectorCapability`（选中连接器）或 `capabilityTool`（客户端提供的工具），按以下顺序发现和调用。两个入口都要使用本轮给出的 `sourceId`，客户端可以另行要求用户批准。

| `action` | 除 `action` 以外的输入 | 结果 |
| --- | --- | --- |
| `search` | `sourceId`，`query?`、`cursor?`（非负整数） | 操作摘要 `items:[{toolId, summary}]`、下一页 `nextCursor` 及目录修订标识 `revision` |
| `describe` | `sourceId, toolId, revision` | 操作描述和 `inputSchema`。选中连接器还会说明 `allowedCallers` |
| `invoke` | `sourceId, toolId, revision, input` | 对应操作的结果。修订已变时重新发现，不能套用上次会话的输入定义 |

## 目录版本变了怎么办

从 `search` 取出同一轮的 `toolId` 和 `revision`，传给 `describe`。按返回的 `inputSchema` 构造 `invoke.input`。若修订已变，回到 `search`，重新核对名称、参数和审批要求。长期声明的别名见 [[GEA 连接器操作#已声明的别名|已声明的连接器]]。

## MCP 服务还可能提供哪些内容

若 MCP 服务还开放了内容方法，可按发现的名称查询。`resources/list`、`prompts/list`、`skills/list` 接受 `cursor?` 并返回各自的目录。`resources/read` 和 `skills/get` 接受 `uri`，`prompts/get` 接受 `name, arguments?`（字符串键值对）。这些方法取决于服务端能力。

有关资源、提示与工具的分工，见 [[MCP 协议]]。查工作区文档则可以直接从 [[wiki]] 进入。

---

**公开资料**　[连接器发现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/capability-connector.js) · [客户端调用](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-capability-sources.js) · [MCP 内容方法](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/mcp-content.js)

[返回「技能与连接器」](GEA%20技能与连接器.md)
