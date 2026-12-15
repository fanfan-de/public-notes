---
title: executeCode · 用完整函数访问上下文
tags: [gea, agent, tools]
updated: 2026-12-14
---

# executeCode · 用完整函数访问上下文

宿主开放 `ctx.gea` 时，用完整函数接收运行上下文。先按 [[GEA 工具声明与调用]] 确认可用能力。

**输入**　`code` 是完整的 `async (ctx) => …` 函数表达式，可带 `input?`。

**返回**　这版 SDK 在开放 `ctx.gea` 能力时额外注册。可从 `ctx.input`、`ctx.tools`、`ctx.search`、`ctx.gea` 取值或调用，结果沿用 JavaScript 执行器格式。

## 函数的边界

例如 `{"code":"async (ctx) => ctx.input.rows.length","input":{"rows":[1,2]}}`。成功时从 `value` 读到 `2`。日志、截断和错误字段见 [[GEA 工具发现与脚本#脚本的返回与限制|执行结果]]。

[[executeJavaScript]] 接受异步函数体。两种入口对 `code` 的要求不同，复用示例时先确认最外层的函数和输入位置。要发布静态页面，还需满足 [[GEA 静态预览]] 的权限要求。

---

**公开资料**　[Agent SDK](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/index.d.ts) · [脚本运行环境](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/code-mode.js)

[返回「工具发现与脚本」](GEA%20工具发现与脚本.md)
