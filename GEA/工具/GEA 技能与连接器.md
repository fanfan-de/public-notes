---
title: GEA 技能与连接器
aliases:
  - "GEA Connector"
  - "GEA Skill"
tags: [gea, agent, tools, index]
updated: 2026-12-14
---

# GEA 技能与连接器

**Skill 提供做事的说明，Connector 提供可调用的操作，Connection 表示实际连接的账号。** 读完一篇 Skill 并不会自动安装依赖、执行脚本或授予其中提到的工具权限。

| 要做的事 | 工具 | 下一步看什么 |
| --- | --- | --- |
| 查说明、读技能文件 | [loadSkill](loadSkill.md) | 取 `content`，工作区技能另有版本和哈希 |
| 调用已声明或工作区内的连接器 | [连接器操作](GEA%20连接器操作.md) | 确认资源 ID 或别名，读取操作签名 |
| 处理账号尚未授权 | [requestConnection](requestConnection.md) | `connected` 后重新检查可用操作 |
| 查询本轮选中的来源或客户端工具 | [临时连接器与客户端工具](GEA%20临时连接器与客户端工具.md) | 沿用 `sourceId`、`toolId` 和 `revision` |

## 加载、调用与管理

`ctx.workspace` 需要 Agent 开放工作区资源并且当前运行仍允许使用。`id` 取资源清单中的值，`alias` 取工具声明中的别名。二者不能靠显示名称推测。

要改变可复用的定义，转到 [[GEA Skill 草稿]] 或 [[GEA Connector 定义]]。只需在本轮使用已有能力时，从 [[loadSkill]] 和 [[GEA 连接器操作]] 取得说明与操作清单。需要知道谁负责运行与授权，参见 [[Agent 引擎与工具调用#一次工具调用里有四个角色|工具、连接器与实际账号]]。

---

**公开资料**　[运行时资源](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/runtime-context.js)

[返回 GEA 工具总览](../GEA%20Agent%20工具设计与调用参考.md)
