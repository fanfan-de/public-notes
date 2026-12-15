---
title: GEA Wiki 原生表
aliases:
  - "gea_create_context_table"
  - "gea_add_context_table_field"
  - "gea_update_context_table_field"
  - "gea_reorder_context_table_field"
  - "gea_list_context_records"
  - "gea_get_context_record"
  - "gea_create_context_record"
  - "gea_update_context_record"
  - "gea_archive_context_record"
  - "gea_reorder_context_records"
  - "gea_prepare_context_table_file_upload"
tags: [gea, agent, tools, mcp]
updated: 2026-12-14
---

# GEA Wiki 原生表

原生表的记录用 `recordId` 定位，`data` 按字段 `key` 组织。记录中的 `id` 与[[GEA Wiki 表格#定位与查询|表格浏览]]返回的 `rowId` 各有自己的调用入口。选择字段按操作支持情况传 `selectValueMode`，`label` 表示显示名称，`value` 表示选项 ID，读取和写入要保持一致。

## 创建表和维护字段

新表的 `parentResourceId` 来自 [[GEA Wiki 资源#搜索与定位|资源树]]。保存字段定义时，同时记下字段 `id` 和 `key`，修改字段定义与填写记录分别需要这两个值。

| 操作名 | 主要参数 | 结果与注意事项 |
| --- | --- | --- |
| `gea_create_context_table` | `parentResourceId, name`，`fields?`、`description?`、`icon?`、`segment?`、`selectValueMode?` | 表对象，保存表 `id`、资源 `resourceId` 与字段定义 |
| `gea_add_context_table_field` | `tableId, field`，`selectValueMode?` | 新字段，含 `id, key, name, fieldType` 等。`field` 至少给 `key, name, fieldType` |
| `gea_update_context_table_field` | `fieldId`，按需传 `name?`、`config?`、`selectOption?`、`selectValueMode?` | 更新后的字段。用 `selectOption` 编辑选项时省略 `config` |
| `gea_reorder_context_table_field` | `movedFieldId`，`beforeFieldId?`、`afterFieldId?` | 返回移动字段的标识，可复读表结构检查顺序 |

## 读写记录

| 操作名 | 主要参数 | 结果与注意事项 |
| --- | --- | --- |
| `gea_list_context_records` | `tableId`，`scopeResourceId?`、`selectValueMode?` | `{items, nextOffset}`。大量数据优先用 `gea_browse_context_table` 明确分页 |
| `gea_get_context_record` | `recordId`，`selectValueMode?` | 单条记录，含 `id, data, version, relations` 等 |
| `gea_create_context_record` | `tableId, data`，`scopeResourceId?`、`selectValueMode?` | 创建后的记录，后续按返回的 `id` 更新 |
| `gea_update_context_record` | 单条传 `recordId, data`，批量改传 `updates:[{recordId,data}]`（最多 100 条）。可带 `scopeResourceId?`、`selectValueMode?` | 单条返回记录，批量返回 `results[]`。逐条检查 `ok` 和 `record` 或 `error`，部分成功时只处理失败行 |
| `gea_archive_context_record` | `recordId` | `{recordId}`，确认目标记录 |
| `gea_reorder_context_records` | `movedRecordIds[]`，`beforeRecordId?`、`afterRecordId?` | `{movedRecordIds}` |

批量修改后逐项查看 `results[]`，保留成功项，只核对和处理失败项。需要按列筛选或明确翻页时，用 [[GEA Wiki 表格#定位与查询|gea_browse_context_table]]。

## 准备文件字段

| 操作名 | 主要参数 | 结果与注意事项 |
| --- | --- | --- |
| `gea_prepare_context_table_file_upload` | `tableId, fieldKey, fileName, contentType, size, checksumMd5Base64, checksumSha256Hex` | 文件对象和临时上传条件。完成附件上传后把 `file` 写进记录的文件字段 |

按 [[GEA Wiki 附件与视图#上传并确认附件|附件流程]] 发送原始字节，完成必要的确认，再把 `file` 写入目标记录。

通过工作区 MCP 调用时另传 `workspaceSlug`。通过 [[wiki]] 调用时先列出操作，按 [[GEA Wiki 操作索引#工作区和权限|工作区和权限]] 传参，先检查 `isError`，再解析业务结果。

---

**公开资料**　[GEA MCP 文档](https://musegea.com/developers/mcp) · [公开 Context 契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/context.d.ts)

[返回「Wiki 操作索引」](GEA%20Wiki%20操作索引.md)
