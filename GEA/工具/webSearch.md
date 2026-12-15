---
title: webSearch · 搜索公开网页和新闻
tags: [gea, agent, tools]
updated: 2026-12-14
---

# webSearch · 搜索公开网页和新闻

查公开网页或新闻。需要精确引用时，保留结果的标题和 URL，回到来源核实原句。

**输入**　`query`，`topic?` 取 `general`（默认）或 `news`，`days?` 或 `dateRange?: {startDate, endDate}`。

**返回**　直接返回结果数组，每条有 `title, url, content, publishedDate`。日期可能为空。需要精确引用时再核对来源。

## 限定发布时间

`webSearch` 的相对日期 `days` 为含当天的 1–366 个 UTC 自然日。绝对日期用两个 `YYYY-MM-DD`，含首尾。两种限制互斥，指定后会排除日期未知的结果。

例如 `{"query":"项目交付进度","topic":"news","days":7}` 只找最近七个 UTC 自然日内有明确发布日期的新闻。若不希望遗漏无日期的来源，可去掉日期条件再查。

工作区的访谈文档用 [[wiki]] 查，用户在往期会话里的原话用 [[searchConversationHistory]] 查。

---

**公开资料**　[网页搜索](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/web-search.d.ts)

[返回「检索与原文」](GEA%20检索与原文.md)
