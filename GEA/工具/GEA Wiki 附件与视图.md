---
title: GEA Wiki 附件与视图
aliases:
  - "materializationToken"
  - "GEA Wiki 表视图"
tags: [gea, agent, tools, mcp]
updated: 2026-12-14
---

# GEA Wiki 附件与视图

[公开 MCP 指南](https://musegea.com/developers/mcp)列出了准备上传的操作。[Context 契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/context.js)还定义了上传确认和表视图相关输入。遇到这些功能时，用 `document_attachment`、`table_file` 或 `table_metadata` 分组查询实际开放的名称和 schema。

## 上传并确认附件

文档从 [[GEA Wiki 文档#准备文档附件|gea_prepare_context_document_attachment_upload]] 开始。记录的文件字段从 [[GEA Wiki 原生表#准备文件字段|gea_prepare_context_table_file_upload]] 开始。

1. 文档附件或表文件都先按原始字节计算 `size`、Base64 编码的 MD5 和小写十六进制 SHA-256。用准备操作返回的 `upload.method, upload.url, upload.headers` 发送原始字节。
2. 如果准备结果含 `materializationToken`，按目录中的确认操作提交 `relativePath, materializationToken`，文档另传 `resourceId`，表文件另传 `tableId`。确认返回 `acceptedAt` 后，文档插入 `markdown`，表记录写入 `file`。临时上传地址和令牌都不能存进正文或单元格。

要交付一份独立的会话产物，用 [[createUpload]] 并在上传后按文件 ID 核对。这里还需要检查文档或记录是否真正保存了引用。

## 管理表视图

若开放表视图管理，列出视图需要 `tableId`，返回视图数组。新建传 `tableId, name, type, config?`，更新传 `viewId, name?, config?, position?`，返回视图对象。视图配置调整展示方式，修改底层值仍需使用记录或行操作。

查看可用表结构时，从 [[GEA Wiki 表格#定位与查询|表描述]] 开始。要修改一条业务记录时，按 [[GEA Wiki 原生表#读写记录|字段 key 与记录 ID]] 写入。

---

[返回「Wiki 操作索引」](GEA%20Wiki%20操作索引.md)
