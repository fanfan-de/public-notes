---
title: requestConnection · 等待业务账号连接
tags: [gea, agent, tools]
updated: 2026-12-14
---

# requestConnection · 等待业务账号连接

[[GEA 连接器操作|查询连接器]] 时若返回 `connection_required`，先确认此次连接来自工作区资源还是 Agent 的声明。

**输入**　`source, connector`，`reason?`（最多 500 字符）。

**返回**　授权就绪时返回 `{status:"connected"}`。`source="workspace"` 传资源 UUID，`source="agent"` 传已声明别名。授权后重新检查连接和业务前置条件。

## 确定 connector 的取值

- 由 `ctx.workspace.listConnectors` 找到的资源，用 `{"source":"workspace","connector":"<资源 UUID>"}`。
- 若 Agent 声明了别名 `archive`，可用 `{"source":"agent","connector":"archive","reason":"读取访谈原文"}`。

收到 `connected` 后重新检查 [[GEA 连接器操作#工作区资源|describeConnector]]，再按当前的 `inputSchema` 调用。需要用户明确选择操作时用 [[askUser]]，涉及写入审批时按 [[工具审批与续接]] 处理。

---

**公开资料**　[连接等待契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-connection-wait.js) · [运行时资源](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/runtime-context.js)

[返回「会话与用户交互」](GEA%20会话与用户交互.md)
