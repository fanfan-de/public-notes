---
title: runWait · 等待子任务和核对终态
tags: [gea, agent, tools]
updated: 2026-12-14
---

# runWait · 等待子任务和核对终态

[[GEA 子任务协作#提交一条校对任务|ctx.runs.start]] 提交成功后，取回执的 `runId`。用本工具等待一个或多个已经登记的任务。

**输入**　`runIds`（1–128 个不重复的 UUID），`timeoutMs?`（0–86400000）。

**返回**　`{reason, runs, pendingRunIds}`。每项含 `runId, sessionId, status, text`，可能带 `input, textTruncated`。

## 停止等待后怎么判断

例如 `{"runIds":["<任务 UUID>"],"timeoutMs":10000}`。`reason` 可能是 `completed`、`input_required`、`steering`、`timeout` 或 `cancelled`。

`reason` 解释为什么停止等待，`runs[].status` 才说明每个任务的状态。`finished` 时取 `text` 并检查 `textTruncated`。`waiting` 时查看是否有 `input` 需要处理，再对仍需等待的任务调用 `runWait`。`error`、`aborted`、`interrupted` 都不能按正常完成处理。等待超时不会自动取消任务。

还有 `pendingRunIds` 时，保留它们以便后续等待。需要主动终止或补发消息时，转到 [[GEA 子任务跟进与取消]]。追踪整轮运行的时序见 [[一次 Agent Run 的完整过程]]。

---

**公开资料**　[委派参数](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-call.js) · [等待结果](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-session-inbox.js)

[返回「子任务协作」](GEA%20子任务协作.md)
