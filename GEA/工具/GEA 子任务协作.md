---
title: GEA 子任务协作
aliases:
  - "ctx.workspace.listAgents"
  - "ctx.runs.start"
  - "GEA 委派任务"
tags: [gea, agent, tools, index]
updated: 2026-12-14
---

# GEA 子任务协作

[开发指南](https://musegea.com/developers/agents)中还可见 `agent`、`runCancel` 的直接调用示例。这里按本版 SDK 新构建的 Agent 说明。子任务能力需要启用编程式调用并获得宿主支持，脚本负责提交和管理，模型可在脚本返回后直接调用 [[runWait]]。

## 选择目标

`ctx.runs.*` 和[[GEA 平台管理]]中的系统方法，成功返回 `{ok:true, data}`，失败返回 `{ok:false, error:{code,message,data?}}`。下面列的是成功的 `data`。`ctx.workspace.listAgents` 和直接调用的 `runWait` 单独返回结果。

| 工具或方法                      | 输入                                                                  | 结果与适用范围                                                                              |
| -------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `ctx.workspace.listAgents` | `environment?`（`production` 或 `preview`）、`cursor?`、`limit?`（1–1000） | 可调用的工作区 Agent 目录。使用返回的完整 `id`，保留安装与环境信息                                              |
| `ctx.runs.start`           | `message` 加下表的一种目标。若开放覆盖，可加 `model?`、`effort?`                      | `{runId, sessionId, relation?, requestId?}`，表明已提交。等待时用 `runId`，继续同一段对话时用 `sessionId` |

| `ctx.runs.start` 目标 | 如何指定 |
| --- | --- |
| 声明的子 Agent | `target` 用已声明的名称。仅在宿主明确开放复制能力时，才可省略目标新建副本 |
| 已知会话 | `sessionId` 继续原会话。工作区引用续接要带 `relation:"reference"` 和 `completion` |
| 工作区 Agent | 目录 `id` 和 `completion:{delivery}`。`wait` 登记等待，`follow_up` 将结果送回收件箱，`detached` 不订阅结果。部分入口只允许 `follow_up` |

## 提交一条校对任务

`message` 可以是文本，也可以是 `{role:"user", parts:[…]}`。支持附件时，文件项用 `{type:"file", file_id}`。下面演示在 [[executeJavaScript]] 的 `code` 中提交给一个**假设已声明**的校对助手。

```js
const receipt = await ctx.runs.start({
  target: "reviewer",
  message: "只核对这一处引文。原话为「没有，延期的是内部演示。」报告能否写成交付延期？"
})
return receipt
```

先检查执行器的 `error`，再检查 `value.ok`。成功时把 `value.data.runId` 放入 [[runWait]] 的 `runIds` 数组。保留 `sessionId` 供后续追问。这里核对的原句来自 [[readFile#核对问句和回答|第 5–6 行的访谈记录]]。

## 提交以后

| 要做的事 | 工具 | 下一步看什么 |
| --- | --- | --- |
| 等这一轮的结果 | [runWait](runWait.md) | 按每个 `runId` 看终态、正文和待处理输入 |
| 查快照、追问或取消 | [子任务跟进与取消](GEA%20子任务跟进与取消.md) | 查状态用 `runId`，追问用 `sessionId` |

选择 `follow_up` 时，可沿 [[Inbox 与消息队列]] 追踪结果如何返回。需要修改 Agent 本身的指令，见 [[GEA Agent 草稿]]。

---

**公开资料**　[系统方法注册](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/system-context.js) · [委派参数](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-call.js)

[返回 GEA 工具总览](../GEA%20Agent%20工具设计与调用参考.md)
