---
title: GEA 平台管理
aliases:
  - "platformSystem"
  - "ctx.platform"
tags: [gea, agent, tools, index]
updated: 2026-12-14
---

# GEA 平台管理

`platformSystem({access, groups})` 是能力声明。公开 SDK 将它限定在平台授权的默认 Chat Agent 运行中。`groups` 选择 `automation, skill, agent, connector, runtime`，`access` 取 `draft` 或 `manage`。这版共定义 28 个平台管理方法，运行时决定其中哪些可用。可以在脚本里用 `await describeNamespace("ctx.platform")` 和 `await describeTool("ctx.platform.skills.getContent")` 查实际签名。

| 要做的事 | 方法表 | 分组与回执 |
| --- | --- | --- |
| 设置触发器与启停 | [自动化管理](GEA%20自动化管理.md) | `automation` · 5 个方法，核对 `revision` 和 `enabled` |
| 读写技能文件 | [Skill 草稿](GEA%20Skill%20草稿.md) | `skill` · 8 个方法，取 `content.serverRevision` |
| 调整 Agent 指令 | [Agent 草稿](GEA%20Agent%20草稿.md) | `agent` · 7 个方法，取 `serverRevision` |
| 维护连接器定义 | [Connector 定义](GEA%20Connector%20定义.md) | `connector` · 7 个方法，复核配置与凭据影响 |
| 发布可浏览的静态站点 | [静态预览](GEA%20静态预览.md) | `runtime` · 1 个方法，返回部署 ID 和 URL |

## 先看调用结果，再取业务字段

这些系统方法和 [[GEA 子任务协作|ctx.runs]] 都用 `{ok:true, data}` 表示成功，失败返回 `{ok:false, error:{code,message,data?}}`。若从 [[executeJavaScript]] 直接 `return` 这份结果，先检查脚本错误，再看 `value.ok`，成功后读取 `value.data`。

各专题的方法表保留完整方法名，返回栏只列成功的 `data`。修改前先读取对象，注意两类版本号的类型不同。自动化使用正整数 `revision`，其余草稿通常使用字符串 `serverRevision`。更新时都传入相应的 `expectedRevision`。

## 在 Computer 和草稿之间传递文件

`pullFile` 把草稿文件取到选定的工作区，`commitFile` 把工作区文件写回草稿。对应的 `target`、`source` 和返回的 `file` 使用 `{computer, path}`。先在 [[GEA 工作区文件与命令]] 确认 Computer 的选择规则。拉取前用 [[listDirectory]] 确认路径，修改后用 [[readFile]] 核对内容，写回时带上读取草稿时的版本。静态预览的 `source` 另有结构，见 [[GEA 静态预览#选择输入方式|预览输入]]。

---

**公开资料**　[平台操作契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/platform-operations.js) · [预览输入与回执](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/platform-preview.js) · [系统调用返回格式](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-system-api.js)

[返回 GEA 工具总览](../GEA%20Agent%20工具设计与调用参考.md)
