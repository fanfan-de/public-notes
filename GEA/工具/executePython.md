---
title: executePython · 在打包的 Python 环境中计算
tags: [gea, agent, tools]
updated: 2026-12-14
---

# executePython · 在打包的 Python 环境中计算

使用 Agent 作者打包的 Python 环境处理数据。

**输入**　从 `code`、`artifactId`、`skill:{name,path}` 三选一，可带 `input?`（JSON）和 `timeoutMs?=30000`。

**返回**　最后一个表达式是计算值，`print` 进入标准输出，可用依赖由打包内容决定。从 `value` 取计算值，`stdout` 和 `stderr` 分别保留两路日志。

## 计算值和日志

例如传 `{"code":"print('合计')\nsum([2, 3])"}`，计算值为 `5`，文字「合计」出现在标准输出。若把最后一行也改成打印，就要从标准输出找数字。

执行时间和结果大小见 [[GEA 工具发现与脚本#脚本的返回与限制|脚本的返回与限制]]。在脚本里需要调用授权工具时，查 [[executeJavaScript]] 的编程式入口。

---

**公开资料**　[脚本契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/script-execution.js) · [Agent SDK](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/index.d.ts)

[返回「工具发现与脚本」](GEA%20工具发现与脚本.md)
