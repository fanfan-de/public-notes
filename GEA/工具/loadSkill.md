---
title: loadSkill · 读取包内或工作区技能
aliases:
  - "ctx.workspace.listSkills"
  - "ctx.skills[name].load"
  - "ctx.workspace.skills[id].load"
tags: [gea, agent, tools]
updated: 2026-12-14
---

# loadSkill · 读取包内或工作区技能

读取包内或工作区 Skill 的说明和附带文件。默认从 `SKILL.md` 开始，核对目标和所需权限后，再决定是否执行其中的步骤。

| 入口 | 输入 | 返回与用法 |
| --- | --- | --- |
| `loadSkill` | 包内传 `{skill, path?}`，工作区传 `{source:"workspace", id, path?}`。`path` 相对技能根目录，默认 `SKILL.md` | 包内返回 `{skill, path, content}`，已挂载时可有执行目录。工作区返回 `{resource_id, version_id, content_hash, path, content}` |
| `ctx.workspace.listSkills` | `query?`、`cursor?`（UUID）、`limit?=20`（1–100） | `{items, next_cursor}`，每项有 `id, name, description, version_id, content_hash` |
| `ctx.skills[name].load`、`ctx.workspace.skills[id].load` | `{path?}` | 分别读取包内或工作区的技能文本，结果同对应的 `loadSkill` |

## 同一技能的两种定位方式

- 已随 Agent 打包、名称为 `report` 的技能，可用 `{"skill":"report"}` 读取。
- 查工作区技能时，先用 `ctx.workspace.listSkills` 取条目 ID，再传 `{"source":"workspace","id":"<技能资源 ID>"}`。下一次读其他文件时补上相对路径 `path`。

要检查某个操作是否可用，查 [[searchTools]] 或 [[GEA 连接器操作]]。要修改技能包的文件，进入 [[GEA Skill 草稿]]，核对草稿自身的版本。

---

**公开资料**　[运行时资源](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/runtime-context.js)

[返回「技能与连接器」](GEA%20技能与连接器.md)
