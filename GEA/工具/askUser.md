---
title: askUser · 等待用户提供选择
tags: [gea, agent, tools]
updated: 2026-12-14
---

# askUser · 等待用户提供选择

下一步取决于用户选择时，向当前用户提问。需要给另一个会话发消息时，查看 [[GEA 会话与用户交互]]。

**输入**　`question, mode, options`，`allowFreeInput?=false`、`defaultValues?`、`timeoutMs?`。

**返回**　`{status, selectedValues, freeText?}`。`status` 为 `answered`、`cancelled` 或 `timed_out`。只在宿主支持用户交互时可用。

## 让用户选交付格式

`askUser` 一次问一个问题，`mode` 为 `single` 或 `multiple`。提供 2–20 个选项，每个有 `label, value` 和可选的 `description`。`value` 必须唯一。`defaultValues` 只负责预选，单选最多预选一项。`timeoutMs` 可为空，指定整数时范围是 1000–86400000。

```json
{
  "question": "报告用哪种格式交付？",
  "mode": "single",
  "options": [
    { "label": "可继续编辑的 Markdown", "value": "md" },
    { "label": "便于打印的 PDF", "value": "pdf" }
  ],
  "defaultValues": ["md"]
}
```

用户明确选择 PDF 时，结果为 `{"status":"answered","selectedValues":["pdf"]}`。用户取消时是 `{"status":"cancelled","selectedValues":[]}`。不能把默认项当成已经提交的选择，也不能把完成账号连接当成用户批准了外部发送。

选择会影响 [[writeFile]] 保存的内容和 [[createUpload]] 传入的文件名及类型。需要连接业务账号时看 [[requestConnection]]，工具需要审批时看 [[工具审批与续接]]。

---

**公开资料**　[用户问答校验](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-user-input.js)

[返回「会话与用户交互」](GEA%20会话与用户交互.md)
