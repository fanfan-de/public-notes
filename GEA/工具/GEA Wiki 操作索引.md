---
title: GEA Wiki 操作索引
aliases:
  - "GEA MCP 操作索引"
  - "GEA 知识库工具"
tags: [gea, agent, tools, index, mcp]
updated: 2026-12-14
---

# GEA Wiki 操作索引

下面按 [GEA MCP 文档](https://musegea.com/developers/mcp)列出的 33 个操作名整理，包括文档编辑段落中的追加操作。字段与返回类型可对照[公开 Context 契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/context.d.ts)。不同版本与权限下目录会有增减，执行前查看 [[wiki]] 的 `action="list"` 或对应 MCP 服务的 `tools/list`。各操作页列出解析 JSON 后的业务结果。

| 要做的事 | 操作表 | 重点标识 |
| --- | --- | --- |
| 找文档、列树、移动或归档 | [Wiki 资源](GEA%20Wiki%20资源.md) | 7 个操作 · `resourceId`、`parentResourceId` 和路径 |
| 读章节、改正文、准备附件 | [Wiki 文档](GEA%20Wiki%20文档.md) | 7 个操作 · `markdown` 和 `contentHash` |
| 分页、查询、改行列或导出 | [Wiki 表格](GEA%20Wiki%20表格.md) | 8 个操作 · `tableId`、`relationId`、`rowId` 和版本 |
| 定义字段、编辑记录、准备表文件 | [Wiki 原生表](GEA%20Wiki%20原生表.md) | 11 个操作 · `fieldId`、`recordId` 和字段 `key` |
| 确认上传、管理表视图 | [Wiki 附件与视图](GEA%20Wiki%20附件与视图.md) | 补充说明 · 以当前目录公布的操作为准 |

## 工作区和权限

- **通过工作区 MCP 调用**　`/api/mcp` 下每个操作都另传必填的 `workspaceSlug`。读取使用 `context:read`，写入使用 `context:write`，有些按路径写入的操作还需要读取权限。上下文系统的本体端点有自己的领域工具目录。
- **通过 Agent 调用**　把各表第一列的操作名放进 `wiki.tool`，把参数放进 `wiki.arguments`，外层传 `action:"call"`。以 `workspace-read` 方式开放时只使用本轮列出的读取操作，工作区由宿主绑定。其他模式看该操作的实际 schema。
- **缩小目录**　`group` 可选 `search`、`resource`、`document`、`document_attachment`、`table_metadata`、`table_data`、`table_file`、`native_schema`、`native_record`。需要查具体名称时还能传 `query`。

## 沿着一个资源往下查

查公开报道时用 [[webSearch]]。在知识库里只记得关键词时，从 [[wiki#查找延期的原话|只读搜索示例]] 取得 `resourceId`。接着查 [[GEA Wiki 资源#搜索与定位|资源类型]]。文档用 [[GEA Wiki 文档#读取与创建|文档读取]]，数据表用 [[GEA Wiki 表格#定位与查询|表描述]]。授权范围和工作区之间的关系见 [[Context 与业务知识]]，协议字段见 [[MCP 协议]]。

---

[返回 GEA 工具总览](../GEA%20Agent%20工具设计与调用参考.md)
