---
title: GEA 共享契约与基础能力
tags: [gea, index, api]
---

# GEA 共享契约与基础能力

一次「生成报告」会留下好几个 ID。排查问题时，先确认手里的标识指向什么，再选择操作。最常见的误用是拿 Session ID 代表本轮任务，或拿文件名代表某一份产物。

## 标识对照

| 标识 | 标识的对象 | 适合用来做什么 |
| --- | --- | --- |
| `agent_id` | 可调用的 Agent | 创建会话。应取自目标环境中的 Agent 列表 |
| `session_id` | 一段会话 | 查历史、追加新任务、列出会话产物 |
| `run_id` | 一次执行 | 查状态、重连流、取消、筛选本轮产物 |
| Message ID | 一条消息 | 区分输入与回复，定位待继续的助手消息 |
| `tool_call_id` | 一次工具调用 | 把外部结果对应到正确的调用 |
| `approval_id` | 一次具体的审批请求 | 对应等待中的决定，按实际等待类型使用 |
| `file_id` | 上传文件或已保存的产物 | 在另一条消息里引用同一份内容 |

同一对象的 ID 在自身响应中常写作 `id`，被其他对象引用时才带上对象名。比如先从 File 响应读取 `id`，再放进 Run 请求的 `input.parts[].file_id`。具体字段见[文件接口](https://musegea.com/developers/agent-api-artifacts)和[等待详情](https://musegea.com/developers/api-reference/operations/getRun)。

## 三种看起来很像的重试

| 发生了什么 | 复用什么 | 托管 API 如何处理 |
| --- | --- | --- |
| 创建 Run 时没有收到响应 | 创建前生成的 UUID 格式 `Idempotency-Key` 和相同输入 | 找回原 Run，改动输入会冲突 |
| 发送排队消息后没有收到回执 | 原消息 ID 及相同载荷 | 识别重复输入，回执可带 `duplicate: true` |
| 收流途中网络中断 | 已有的 Run ID | 重新读取这轮的缓冲输出，按轮次替换展示 |

三条规则分别来自[创建 Run](https://musegea.com/developers/api-reference/operations/createRun)、[向 Session 发送消息](https://musegea.com/developers/api-reference/operations/sendSessionMessage)和[连接输出流](https://musegea.com/developers/api-reference/operations/streamRun)。同一份输入如果表达的是「请再生成一版」，应该有新的请求身份。本地版本另见[云端与本地对照](../云端与本地架构.md)。

## HTTP 资源与包内协议

公开的 [Daemon 控制契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/daemon-control.js)把 Run、队列和接收回执分别建模。[Session 存储接口](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-session.d.ts)又有独立的事务和事件类型。它们帮助读者理解状态怎样分工。外部集成时要按 HTTP 契约选择操作和字段，避免把包内变量名直接拼成请求。

[看完整请求示例](../核心流程/一次%20Agent%20Run%20的完整过程.md) · [查看公开包入口](../代码组织.md) · [GEA 系统架构](../README.md)
