---
title: 一次 Agent Run 的完整过程
tags: [gea, agent, api]
---

# 一次 Agent Run 的完整过程

研究员上传一份访谈稿，要求按主题整理成 Markdown 报告，每条结论附上原文段落。下面走一遍托管 Agents API 的异步调用路径。假设应用后端已经取得用户授权，研究助手已启用文件能力，且有保存报告的工具。

## 先看交互顺序

```mermaid
sequenceDiagram
    participant App as 接入应用后端
    participant API as Agents API
    participant W as Agent Worker
    participant F as 文件服务
    App->>API: 创建空 Session
    API-->>App: 返回会话 ID
    App->>F: 上传访谈稿
    F-->>App: 返回输入文件 ID
    App->>API: 提交问题与文件引用
    API-->>App: 返回 202 和 Run ID
    API->>W: 推进任务
    W->>F: 显式保存报告
    F-->>W: 返回产物 ID
    App->>API: 查询 Run 与消息
    App->>F: 按会话和 Run 查询产物
```

图中把文件操作单列，方便跟踪两个 File ID。调用方通过 GEA 的文件接口操作它们。图示是一种可能的顺序，后台执行与接收响应的时刻可以交错。

## 1. 准备会话和输入

从目标工作区可用的 Agent 中选出研究助手，调用 `POST /api/v1/sessions`，传入 `agent_id`，先省略 `input`。服务返回 `201` 和会话 ID。这时可以准备资料，还没有要求助手开始写作。若不需要准备阶段，也可以在[创建会话](https://musegea.com/developers/api-reference/operations/createSession)时一并传入首条输入。

把访谈稿上传至 `POST /api/v1/files`，选择与会话对应的工作区和环境，保存响应中的 `id`。上传只完成了文件保存。要让助手知道本轮该读哪份材料，还要在消息里引用它。

## 2. 启动一次 Run

后端为本次提交生成一个 UUID 作为 `Idempotency-Key` 并保留它，向 `POST /api/v1/sessions/{session_id}/runs` 发送下列请求体。示例 UUID 仅用于展示格式，实际值取上一步返回的文件 ID。

```json
{
  "input": {
    "role": "user",
    "parts": [
      {
        "type": "text",
        "text": "按主题整理访谈，每条结论标注原文段落，保存为 report.md。"
      },
      {
        "type": "file",
        "file_id": "00000000-0000-4000-8000-000000000001"
      }
    ]
  },
  "stream": false
}
```

这个请求体已按 2026-12-13 取得的 [GEA OpenAPI 文档](https://musegea.com/api-reference/zh-CN/openapi.json)中 `createRun` 的 `RunInput` 结构校验。实际调用还需要当前用户有权访问的会话和文件。

[创建 Run](https://musegea.com/developers/api-reference/operations/createRun)返回 `202` 时，保存 Run ID 和 Session ID。后续查询本轮进展要用前者，读整段会话要用后者。若没有收到响应，按[断线恢复](断线重连与结果核对.md)处理。

## 3. 执行过程中发生了什么

[业务层](../02%20应用业务层/README.md)确定可用目标和资料范围。[执行控制](../03%20执行控制层/README.md)将任务交给运行环境，[AgentSession](../04%20Agent%20行为与状态层/AgentSession/README.md)协调输入与执行状态。研究助手在[模型与工具循环](../04%20Agent%20行为与状态层/Agent%20引擎与工具调用.md)中读取原文、提取主题、检查出处。具体用几次模型、是否调用额外查询工具，取决于这个助手的实现。

如果引擎需要用户确认某个动作，Run 可能进入 `waiting`。此时要处理原来的等待项。若本轮仅处理托管文件，整个例子也可以不使用 Computer。

## 4. 核对结果

- 用 `GET /api/v1/runs/{run_id}` 观察进展。若进入等待，读取等待详情。若进入终态，保留具体状态。
- 用 `GET /api/v1/sessions/{session_id}/messages` 获取已保存的回复和原始请求，核对是否明确说明了统计范围。
- 用 `GET /api/v1/sessions/{session_id}/artifacts?run_id={run_id}` 找到本轮报告，再按返回的 ID 获取内容。参见[文件和产物](https://musegea.com/developers/agent-api-artifacts)。

最后抽查一个结论是否真能在所标段落找到。只有这个检查能回答「证据是否支持结论」。接口成功和文件存在都无法替它作答。

如果下一轮要翻译初稿，可以在同一会话创建新的 Run，用新返回的产物 ID 作为 `file_id`。这样，原始访谈稿和生成报告都有清晰的来源。

[返回核心流程](README.md) · [下一篇 · 断线重连与结果核对](断线重连与结果核对.md) · [GEA 系统架构](../README.md)
