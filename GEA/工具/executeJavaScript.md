---
title: executeJavaScript · 计算与编排工具
tags: [gea, agent, tools]
updated: 2026-12-14
---

# executeJavaScript · 计算与编排工具

脚本可单独处理输入数据。选用 Python 运行环境时，见 [[executePython#计算值和日志|计算值和日志的区别]]。需要组合已授权的工具时，用 [[searchTools#在脚本里确认签名|脚本目录]]确认当前可用的名称和签名。

**输入**　从 `code`、`artifactId`、`skill:{name,path}` 三选一，另有 `input?`（JSON）、`timeoutMs?=30000`。

**返回**　`code` 是异步函数体，显式 `return` 返回 JSON。独立执行器用于计算，开启编程式调用后才有授权的工具和上下文。

## 一次输入与输出

下面是完整的 `executeJavaScript` 工具输入。它只处理传入的数据，不依赖任何业务连接。

```json
{
  "code": "return input.rows.filter(row => row.confirmed).map(row => row.id)",
  "input": {
    "rows": [
      { "id": "访谈一", "confirmed": true },
      { "id": "访谈二", "confirmed": false }
    ]
  }
}
```

对应的成功结果如下。

```json
{
  "value": ["访谈一"],
  "stdout": "",
  "stderr": "",
  "truncated": false
}
```

## 为什么没有拿到预期的值

如果去掉最外层 `return`，脚本可能已经执行，`value` 却是 `null`。对写操作，先查业务回执再决定是否重试。脚本后续报错不会撤销已经完成的写入。独立脚本没有隐式文件系统或凭据。此版编程式执行器另提供受限的 `fetch(url, {method?})` 读取公开 HTTPS 资源（GET 或 HEAD），以及 `fetch(path, {connector: alias})` 通过已开放的 API Connector 做相对路径 GET。可用能力以当前宿主为准。

脚本结果还要检查 `stdout`、`stderr`、`truncated` 和 `error`，详见 [[GEA 工具发现与脚本#脚本的返回与限制|执行限额]]。需要提交校对任务时，见 [[GEA 子任务协作#提交一条校对任务|ctx.runs.start 示例]]。需要 `async (ctx) => …` 形式时，查看 [[executeCode]] 的启用条件。

---

**公开资料**　[脚本契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/script-execution.js) · [脚本运行环境](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/code-mode.js)

[返回「工具发现与脚本」](GEA%20工具发现与脚本.md)
