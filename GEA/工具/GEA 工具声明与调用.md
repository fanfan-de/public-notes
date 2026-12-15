---
title: GEA 工具声明与调用
aliases:
  - "defineTool"
  - "defineToolSet"
  - "allowedCallers"
  - "toModelOutput"
tags: [gea, agent, tools, design]
updated: 2026-12-14
---

# GEA 工具声明与调用

`readFile()` 写在 Agent 定义里，用于选中这个工具。运行时模型调用 [[readFile]]，此时传入的才是 `{"path":"访谈.md","startLine":5}`。类似地，`conversationHistory()` 一次声明会提供两个不同的调用名。读 SDK 文档时要分清声明、调用名和返回值。

## 先确定谁在调用

| 入口 | 谁提供名称和参数 | 调用后拿到什么 |
| --- | --- | --- |
| 模型直接调用 | Agent 声明、功能开关和宿主共同决定。例如 `readFile`、`askUser` | 一次工具结果，交互工具可能先等待用户输入 |
| 脚本调用 | 启用 `programmaticToolCalling` 后，`executeJavaScript` 中可用 `tools` 和获准的 `ctx` 方法 | 脚本先拿到各次结果，模型收到脚本显式返回的值、日志或错误 |
| 二级操作 | `wiki`、Connector 或 MCP 服务公布这一轮可用的操作和输入 schema | 指定操作的业务数据，可能还包着 MCP 的内容块和错误标记 |

直接调用查 [[searchTools#加载模型可用的工具|模型工具清单]]。在 [[executeJavaScript]] 里编排多个操作时查 [[searchTools#在脚本里确认签名|脚本可用的签名]]。通过 [[wiki]] 访问工作区时，还要看每个操作自己的 `inputSchema`。

## 一个工具怎样定义

[`defineTool` 的公开类型](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/index.d.ts)把下面几项分开。自定义工具的名字由作者决定。读者可以用这张表检查一个新工具是否描述完整。

| 定义项 | 设计作用 |
| --- | --- |
| `name`、`description` | 稳定的调用名，以及模型何时使用、能得到什么、是否改变外部状态 |
| `input` | 输入校验规则。SDK 用它生成模型可读的 JSON Schema，并在调用处理函数前解析输入 |
| `execute(input, context)` | 执行业务逻辑。可用资源由运行环境提供。客户端工具由相应客户端接手执行 |
| `outputSchema` | 可选的输出声明与类型提示。这个版本的自定义工具不会据此自动校验真实返回值 |
| `toModelOutput` | 可选的结果转换。例如 `editFile` 原始结果带写入字节数，模型通常只收到替换了几处的短句 |
| `allowedCallers`、`loading` | 前者控制允许模型直接调用、脚本调用或两者。后者控制始终加载或按需加载 |
| `approval`、`permissions`、`connectors` | 声明审批和执行所需能力。实际访问还受本次运行的身份、授权及连接状态约束 |

`allowedCallers` 可列出 `"direct"`、`"programmatic"` 或两者，空数组会关闭这两个入口。脚本权限只对支持编程式调用的工具生效。例如，不能因为模型能直接调用 `readFile`，就在脚本里假定存在 `tools.readFile`。

目录发现模式下，`tools/` 中可导出单个工具或 `defineToolSet`。采用显式 Worker 入口时，要看作者实际挂载了哪些定义。开发时用 `gea agent validate` 查看 `builtinTools` 及其来源，再与目标运行的清单对照。参见 [Agent 开发与发布](https://musegea.com/developers/agents)和[编程式工具调用](https://musegea.com/developers/agent-tool-search)。

## 如何检查一个新工具

以 [[editFile]] 为例，输入要能唯一定位待改的文本，执行层回执要能判断是否写入，模型看到的摘要还要足以决定是否重读。[[Agent 工具设计原则#二、让工具容易选，参数有出处|参数的出处]]和[[Agent 引擎与工具调用#用户看到的历史和模型读到的内容|模型能看到的结果]]分别约束了这两端。需要人工确认时，再看[[工具审批与续接]]。

---

[返回 GEA 工具总览](../GEA%20Agent%20工具设计与调用参考.md)
