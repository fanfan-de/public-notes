---
title: GEA Wiki 文档
aliases:
  - "gea_get_context_document"
  - "gea_create_context_document"
  - "gea_update_context_document"
  - "gea_patch_context_document"
  - "gea_append_context_document"
  - "gea_apply_context_document_patch"
  - "gea_prepare_context_document_attachment_upload"
tags: [gea, agent, tools, mcp]
updated: 2026-12-14
---

# GEA Wiki 文档

从 [[GEA Wiki 资源#搜索与定位|资源搜索]] 取到文档 ID 后，先读正文。引用原句时保留来源，准备改正文时再保存同一次读取的哈希。

下表的「文档定位」表示 `resourceId`、`path` 二选一。「编辑选项」为 `expectedContentHash?` 和 `dryRun?=false`。全量替换强制要求哈希。编辑结果包含 `resource, markdown, contentHash, changed, dryRun`。`dryRun:true` 时，`changed:true` 表示预演会产生变化，不能证明已落盘。

## 读取与创建

| 操作名 | 主要参数 | 结果与注意事项 |
| --- | --- | --- |
| `gea_get_context_document` | 文档定位，`detail?`、`view?`、`blockId?`、`heading?` | 默认取 `resource, markdown, contentHash`。用 `view:"section"` 和 `blockId` 或 `heading` 读 `section.markdown`，哈希仍针对全文 |
| `gea_create_context_document` | `parentResourceId, title`，`markdown?=""`、`segment?` | `{resource}`，保存 `resource.id` |

## 修改正文

| 操作名 | 主要参数 | 结果与注意事项 |
| --- | --- | --- |
| `gea_update_context_document` | 文档定位，`markdown, expectedContentHash`、`dryRun?` | 全量替换并返回编辑结果。版本冲突要重读 |
| `gea_patch_context_document` | 文档定位，`edits:[{oldText,newText,all?}]`，编辑选项 | 逐项匹配并原子提交。默认必须唯一匹配，明确替换全部时传 `all:true` |
| `gea_append_context_document` | 文档定位，`markdown`，编辑选项 | 追加到末尾，返回编辑结果。回执丢失时先查末尾，避免重复追加 |
| `gea_apply_context_document_patch` | 文档定位，`patch`，编辑选项 | 对 Markdown 应用 unified diff，返回编辑结果 |

## 先预演再写入

例如先试改「预计延期」为「演示延期」，向允许写入的 MCP 入口调用 `gea_patch_context_document`。把占位值换成刚读到的资源 ID 和哈希。

```json
{
  "workspaceSlug": "default",
  "resourceId": "<文档资源 ID>",
  "expectedContentHash": "<读取时的 contentHash>",
  "dryRun": true,
  "edits": [
    { "oldText": "预计延期的是内部演示。", "newText": "演示延期，交付日期不变。" }
  ]
}
```

确认预演结果后，正式写入仍使用**原读取版本**的哈希，改传 `dryRun:false`。若期间有人修改了正文，重读并重新定位。注意 [[editFile]] 同时匹配一份原文，Wiki 的 `edits` 按顺序应用。

本页的 `gea_apply_context_document_patch` 使用 unified diff。[[applyPatch]] 使用另一种补丁格式，目标是 Computer 文件。

## 准备文档附件

| 操作名 | 主要参数 | 结果与注意事项 |
| --- | --- | --- |
| `gea_prepare_context_document_attachment_upload` | 文档定位，`fileName, contentType, size, checksumMd5Base64, checksumSha256Hex`，`alt?` | 文件信息、上传条件和可插入的 `markdown`。上传后按回执确认 |

接下来按 [[GEA Wiki 附件与视图#上传并确认附件|附件流程]] 上传文件并插入返回的 `markdown`。修改后重读文档，核对引用位置和新的 `contentHash`。

通过工作区 MCP 调用时另传 `workspaceSlug`。通过 [[wiki]] 调用时先列出操作，按 [[GEA Wiki 操作索引#工作区和权限|工作区和权限]] 传参，先检查 `isError`，再解析业务结果。

---

**公开资料**　[GEA MCP 文档](https://musegea.com/developers/mcp) · [公开 Context 契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/context.d.ts)

[返回「Wiki 操作索引」](GEA%20Wiki%20操作索引.md)
