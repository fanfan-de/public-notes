---
title: GEA Wiki 资源
aliases:
  - "gea_search_context"
  - "gea_list_context_tree"
  - "gea_get_context_resource"
  - "gea_rename_context_resource"
  - "gea_move_context_resource"
  - "gea_duplicate_context_resource"
  - "gea_archive_context_resource"
tags: [gea, agent, tools, mcp]
updated: 2026-12-14
---

# GEA Wiki 资源

先找资源，再按类型选读取接口。若手上只有业务关键词，查 `gea_search_context`。需要父级或目录层次时，从资源树开始。

## 搜索与定位

| 操作名 | 主要参数 | 结果与注意事项 |
| --- | --- | --- |
| `gea_search_context` | `q`，`limit?=5`（1–20）、`cursor?` | `{items, nextCursor}`。取 `resourceId`、标题、摘录及可能的 `blockAnchor`。命中摘要后要再读原文 |
| `gea_list_context_tree` | `parentResourceId?`、`depth?`（1–3）、`detail?` | 资源树节点。用 `parentResourceId:null` 找根 Wiki，把所选 Wiki 的 `id` 作为新文档或表的父级 |
| `gea_get_context_resource` | `resourceId` 或 `path` | 资源元数据，例如 `id, kind, path, title, capabilities` |

例如搜索「交付延期」，先看命中的 `resourceId` 和 `blockAnchor`。资源是文档时用 [[GEA Wiki 文档#读取与创建|gea_get_context_document]] 核对原文。若是表，使用 [[GEA Wiki 表格#定位与查询|gea_get_context_table]] 将资源 ID 换成 `tableId`。

## 整理资源

| 操作名 | 主要参数 | 结果与注意事项 |
| --- | --- | --- |
| `gea_rename_context_resource` | `resourceId, title` | 更新后的资源，复核新标题及路径 |
| `gea_move_context_resource` | `resourceId, parentResourceId` | 移动后的资源，复核父级和路径 |
| `gea_duplicate_context_resource` | `resourceId` | 同级副本，后续操作使用新资源的 `id` |
| `gea_archive_context_resource` | `resourceId` | 被归档的资源信息。归档会影响后代资源 |

移动后重新查路径，复制后记下新 ID。归档前用 `gea_list_context_tree` 核对后代范围。需要在某一级新建对象时，把该级资源 `id` 作为新文档或 [[GEA Wiki 原生表#创建表和维护字段|新表]] 的 `parentResourceId`。

通过工作区 MCP 调用时另传 `workspaceSlug`。通过 [[wiki]] 调用时先列出操作，按 [[GEA Wiki 操作索引#工作区和权限|工作区和权限]] 传参，先检查 `isError`，再解析业务结果。

---

**公开资料**　[GEA MCP 文档](https://musegea.com/developers/mcp) · [公开 Context 契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/context.d.ts)

[返回「Wiki 操作索引」](GEA%20Wiki%20操作索引.md)
