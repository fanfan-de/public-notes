---
title: wiki · 发现并调用工作区知识操作
tags: [gea, agent, tools, mcp]
updated: 2026-12-14
---

# wiki · 发现并调用工作区知识操作

工作区知识库的统一入口。先查当前有哪些操作，再把操作名和它要求的参数交给 `wiki`。[[GEA Wiki 操作索引]]按资源、正文、表格和记录列出具体调用名。

| 工具名 | 输入 | 返回与下一步 |
| --- | --- | --- |
| `wiki` | `action="list"`，可带 `group?`、`query?` | 返回可用操作及各自的 `name, description, inputSchema`。`query` 在这里筛选工具说明 |
| `wiki` | `action="call"`、`tool`，按该操作传 `arguments?` | 返回该操作的 MCP 结果。先查 `isError`，再读 `content` 内的 JSON 文本。只读检索可用 `source.title`、`source.url` 标明出处 |

`list` 的 `query` 查的是操作说明。搜索文档内容要把关键词放进 [[GEA Wiki 资源#搜索与定位|gea_search_context]] 的 `arguments.q`。

## 查找延期的原话

在 `wiki({ access: "workspace-read" })` 下，工作区已绑定，省略 `workspaceSlug`。第一步用 `{"action":"list","group":"search"}` 确认搜索操作，再向同一个 `wiki` 工具传入以下对象。

```json
{
  "action": "call",
  "tool": "gea_search_context",
  "arguments": { "q": "交付延期", "limit": 5 }
}
```

从命中取出 `resourceId`。再用 `action="list"` 和 `group="document"` 确认读取参数，把该 ID 传给 [[GEA Wiki 文档#读取与创建|gea_get_context_document]]。下面的 ID 仅作占位。

```json
{
  "action": "call",
  "tool": "gea_get_context_document",
  "arguments": { "resourceId": "<搜索命中的资源 ID>" }
}
```

用返回的 `markdown` 核对原句，记录来源。若下一步还要修改，保留同一次读取的 `contentHash`，并确认目录里有相应的写工具。只读模式不会因改传参数而取得写权限。

需要更正文档时，按 [[GEA Wiki 文档#先预演再写入|编辑预演示例]]复核变更。直接走工作区 MCP 时，先查 [[GEA Wiki 操作索引#工作区和权限|工作区参数和权限]]。

---

**公开资料**　[Wiki 入口](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/wiki.d.ts) · [GEA MCP 目录](https://musegea.com/developers/mcp)

[返回「检索与原文」](GEA%20检索与原文.md)
