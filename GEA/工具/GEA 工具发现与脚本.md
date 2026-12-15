---
title: GEA 工具发现与脚本
aliases:
  - "programmaticToolCalling"
  - "GEA 脚本执行器"
tags: [gea, agent, tools, index]
updated: 2026-12-14
---

# GEA 工具发现与脚本

先确认工具是否开放，再选执行入口。模型看到的清单和脚本能调用的清单可能不同，具体由 [[GEA 工具声明与调用#一个工具怎样定义|allowedCallers 和加载方式]] 决定。

| 要做的事 | 工具 | 下一步看什么 |
| --- | --- | --- |
| 按需加载或查脚本签名 | [searchTools](searchTools.md) | 模型读 `loaded`，脚本读名称和说明 |
| 筛选 JSON 或编排工具 | [executeJavaScript](executeJavaScript.md) | 用显式 `return` 交回 `value` |
| 在打包环境里计算 | [executePython](executePython.md) | 用最后一个表达式给出计算值 |
| 使用已开放的 `ctx.gea` | [executeCode](executeCode.md) | 传入完整的异步函数表达式 |
| 分段取回长结果 | [readToolOutput](readToolOutput.md) | 用 `nextOffset` 继续，直到得到 `null` |

## 脚本的返回与限制

脚本成功时读取 `value`，日志在 `stdout, stderr`，`truncated` 表示输出截断。若返回 `error:{name,message}`，先处理异常。超时、参数错误等也可能直接使工具调用失败。脚本上限 512 KiB，输入和结果各 256 KiB，两路日志合计 64 KiB。`timeoutMs` 为 1–30000。编程式调用另有 64 次调用、最多 4 次并发、回调结果累计 1 MiB 的限制，工具发现也占预算。

## 该读哪一种结果

[[readToolOutput]] 读取当前会话保留的输出引用。传入工作区路径时用 [[readFile]]，持有文件 UUID 时用 [[getArtifact]]。执行器抛错或超时时，从 [[GEA 工具结果与重试]] 查已产生的副作用。

关于模型选择工具、脚本组合调用之间的分工，可继续读 [[工具契约与代码求值：Schema 与 REPL 的边界]]。

---

**公开资料**　[脚本契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/script-execution.js) · [脚本运行环境](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/code-mode.js)

[返回 GEA 工具总览](../GEA%20Agent%20工具设计与调用参考.md)
