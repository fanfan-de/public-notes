---
title: editFile · 精确替换文件片段
tags: [gea, agent, tools]
updated: 2026-12-14
---

# editFile · 精确替换文件片段

从 [[readFile]] 取得原文，选择有足够上下文、能唯一定位的片段。

**输入**　`path, edits:[{oldText, newText}]`，至少一项。

**返回**　成功有 `ok:true, path, appliedEdits, bytesWritten`。失败看 `ok:false, reason, message`，写入结果不确定时先重读。

多台 Computer 可用时，另传 `computer`。路径在所选环境中解析，默认工作目录为 `/workspace`。

## 替换一处结论

```json
{
  "path": "reports/report.md",
  "edits": [
    { "oldText": "交付延期。", "newText": "内部演示延期，交付日期不变。" }
  ]
}
```

`editFile` 的每个 `oldText` 都在同一份原文上定位，必须唯一且互不重叠，通过检查后一次写入。后一处依赖前一处的新文本时，分两次调用。

若同一段话出现多次，在 `oldText` 和 `newText` 里保留必要的上下文来消除歧义。[[GEA 工具声明与调用#一个工具怎样定义|toModelOutput]] 可能只向模型展示替换次数。需要跨文件修改时看 [[applyPatch]]，编辑知识库文档时看 [[GEA Wiki 文档#修改正文|Wiki 的顺序编辑]]。

---

**公开资料**　[Computer 工具声明](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/computer-tools.d.ts) · [Agent Worker 执行实现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-worker.js)

[返回「工作区文件与命令」](GEA%20工作区文件与命令.md)
