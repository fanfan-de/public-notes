---
title: GEA Skill 草稿
aliases:
  - "ctx.platform.skills.list"
  - "ctx.platform.skills.get"
  - "ctx.platform.skills.getContent"
  - "ctx.platform.skills.createDraft"
  - "ctx.platform.skills.replaceContent"
  - "ctx.platform.skills.patchFiles"
  - "ctx.platform.skills.pullFile"
  - "ctx.platform.skills.commitFile"
tags: [gea, agent, tools]
updated: 2026-12-14
---

# GEA Skill 草稿

只要读取已开放的技能说明时，使用 [[loadSkill]]。要编辑草稿，先从 `getContent` 取出 `content.serverRevision`。

## 读取和创建

| 方法 | 输入 | 返回与副作用 |
| --- | --- | --- |
| `ctx.platform.skills.list` | `query?` | `skills[]`，含 `id, name, description, canEdit, lifecycle, status, url` |
| `ctx.platform.skills.get` | `skillId` | `{skill, url}`，含文件清单、状态和展示信息 |
| `ctx.platform.skills.getContent` | `skillId` | `{content:{editable, kind, files, serverRevision}, url}`。取这里的 `content.serverRevision` 做更新 |
| `ctx.platform.skills.createDraft` | `files` | `{status:"created", skill, url}`。`skill` 含 `id, name, description, serverRevision`。根目录必须有一份带名称和说明的 `SKILL.md` |

## 改一个文件或替换整个技能包

这里的 `source`、`target` 和返回的 `file` 均为 `{computer, path}`，路径相对所选 Computer 的工作区。拉取时选一个尚未占用的新路径。`files[]` 每项都有包内 `path`，正文用 `content`，从 Computer 取文件时改用 `source`。

| 方法 | 输入 | 返回与副作用 |
| --- | --- | --- |
| `ctx.platform.skills.replaceContent` | `skillId, expectedRevision, files:[{path,content}]` | `{serverRevision, url}`。整体替换所有文件，未带回的文件不会保留 |
| `ctx.platform.skills.patchFiles` | `skillId, expectedRevision, files` | `{serverRevision, url}`。只新增或更新列出的文件，同一路径不能重复 |
| `ctx.platform.skills.pullFile` | `skillId, path, target` | `{file, serverRevision, url}`。把一个已有草稿文件复制到指定位置 |
| `ctx.platform.skills.commitFile` | `skillId, path, source, expectedRevision` | `{serverRevision, url}`。从工作区写回该文件 |

如果只修正 `SKILL.md` 的一句话，选择 `patchFiles`，或用 `pullFile` 取出文件后通过 [[editFile]] 更正，再带原版本 `commitFile`。选择 `replaceContent` 前先检查是否带回所有需要保留的文件。

本页需要 `skill` 组。方法表列出成功时的 `data`，失败时查看 `error`。详见 [[GEA 平台管理#先看调用结果，再取业务字段|系统方法的返回结构]]。

---

**公开资料**　[平台操作契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/platform-operations.js) · [系统调用返回格式](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-system-api.js)

[返回「平台管理」](GEA%20平台管理.md)
