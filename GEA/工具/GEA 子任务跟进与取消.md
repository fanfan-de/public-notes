---
title: GEA 子任务跟进与取消
aliases:
  - "ctx.runs.get"
  - "ctx.runs.followUp"
  - "ctx.runs.cancel"
tags: [gea, agent, tools]
updated: 2026-12-14
---

# GEA 子任务跟进与取消

从 [[GEA 子任务协作#提交一条校对任务|提交回执]] 保留两个标识。`runId` 指定某一次运行，`sessionId` 指定一段可继续的对话。先检查 `ok`，下表只列成功时的 `data`，失败时读取 `error.code` 和 `error.message`。

| 工具或方法 | 输入 | 结果与适用范围 |
| --- | --- | --- |
| `ctx.runs.get` | `{runId}` | 查看有权访问的工作区引用任务快照，含 `id, session_id, status`，可有 `result, error` |
| `ctx.runs.followUp` | `{sessionId, message}`，消息为非空文本 | 向工作区引用会话追加消息，回执含 `id, session_id, duplicate`，可带 `request_id, run_id` |
| `ctx.runs.cancel` | `runId`，对工作区引用可带 `relation:"reference"` | `{id, session_id, status}`，状态为 `abort_requested` 或 `not_running`。取消请求被接受后仍需核对终态 |

## 取消后如何确认

收到 `abort_requested` 后，再核对实际运行状态。对已经登记等待的任务，用 [[runWait]] 观察每项终态。收到 `not_running` 时，仍要查明它是已经完成、报错还是中断。

需要处理普通会话的追加消息时，看 [[sessionSend]] 的 `follow_up` 和 `steering`。断线后，先按 [[断线重连与结果核对]] 查收件和任务状态。

---

**公开资料**　[系统方法注册](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/system-context.js) · [委派参数](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-call.js) · [等待结果](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-session-inbox.js)

[返回「子任务协作」](GEA%20子任务协作.md)
