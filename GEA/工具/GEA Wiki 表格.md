---
title: GEA Wiki 表格
aliases:
  - "gea_get_context_table"
  - "gea_describe_context_table"
  - "gea_browse_context_table"
  - "gea_query_context_table"
  - "gea_mutate_context_table_rows"
  - "gea_mutate_context_table_schema"
  - "gea_create_context_table_export"
  - "gea_get_context_table_export"
tags: [gea, agent, tools, mcp]
updated: 2026-12-14
---

# GEA Wiki 表格

先用 `gea_get_context_table` 确认 `tableId`，再查 `gea_describe_context_table` 的 `capabilities`。在 `relations` 中查找 `id === defaultRelationId` 的项。需要操作数据行时，从浏览结果取 `rowId` 和 `version`，从关系描述取列 ID。

## 定位与查询

| 操作名 | 主要参数 | 结果与注意事项 |
| --- | --- | --- |
| `gea_get_context_table` | `tableId`、`resourceId`、`path` 任选一个，`selectValueMode?` | 表的 `id, resourceId, title, path, fields` 及可能的 `views`。`id` 用作后续的 `tableId` |
| `gea_describe_context_table` | `tableId` | 返回表能力、来源、`relations, defaultRelationId`。据此决定可以浏览、查询、修改或导出哪些数据 |
| `gea_browse_context_table` | `tableId`，`relationId?`、`columns?`、`filters?`、`sorts?`、`offset?=0`、`limit?=100`（最多 500）、`selectValueMode?`、`detail?` | `{items, nextOffset, schemaVersion}`。行含 `rowId, version, values`。按 `nextOffset` 继续 |
| `gea_query_context_table` | `tableId, dialect, sql`，`maxRows?=10000`、`detail?` | 开放查询时用对应的 `duckdb` 或 `sqlite` 方言。返回 `columns:[{name,type}], rows, dialect, truncated` 等，按列顺序解释每行 |

`resourceId` 可从 [[GEA Wiki 资源]] 取得。需要分批读行时，照 `nextOffset` 翻页，直到读完所需范围。查询结果有 `truncated` 时先核对返回范围。

## 批量修改行和列

| 操作名 | 主要参数 | 结果与注意事项 |
| --- | --- | --- |
| `gea_mutate_context_table_rows` | `tableId, mutationId, operations[]`，`relationId?`、`expectedDataGeneration?` | 返回 `mutationId, dataGeneration, schemaVersion, rows:[{kind,rowId,version}]`。一次 1–100 个操作 |
| `gea_mutate_context_table_schema` | `tableId, mutationId, operation`，`relationId?`、`expectedDataGeneration?` | 返回 `mutationId, dataGeneration, schemaVersion, relation`，用新关系描述继续 |

`mutationId` 为这次变更的 UUID。插入用 `{kind:"insert", values}`。更新用 `{kind:"update", rowId, expectedVersion, values}`。删除用 `{kind:"delete", rowId, expectedVersion}`。列操作只有一个 `operation`，添加列需 `kind:"addColumn", name, logicalType`，改名需 `kind:"renameColumn", columnId, name`，删除需 `kind:"deleteColumn", columnId`。

若要用 `recordId` 和字段 `key` 改业务记录，看 [[GEA Wiki 原生表#读写记录|原生表记录]]。需要调整展示配置时，见 [[GEA Wiki 附件与视图#管理表视图|表视图]]。

## 导出文件

| 操作名 | 主要参数 | 结果与注意事项 |
| --- | --- | --- |
| `gea_create_context_table_export` | `tableId, format`（`csv` 或 `parquet`），`relationId?` | 导出任务，保留 `exportId`。该操作还要求目标表开放导出能力 |
| `gea_get_context_table_export` | `tableId, exportId` | `status` 为 `queued, processing, ready, failed` 之一。就绪取 `downloadUrl`，失败读 `error` |

拿到 `exportId` 后继续查同一任务。等到 `ready` 才能使用下载地址。排查等待或失败时参考 [[GEA 工具结果与重试]]。

通过工作区 MCP 调用时另传 `workspaceSlug`。通过 [[wiki]] 调用时先列出操作，按 [[GEA Wiki 操作索引#工作区和权限|工作区和权限]] 传参，先检查 `isError`，再解析业务结果。

---

**公开资料**　[GEA MCP 文档](https://musegea.com/developers/mcp) · [公开 Context 契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/context.d.ts)

[返回「Wiki 操作索引」](GEA%20Wiki%20操作索引.md)
