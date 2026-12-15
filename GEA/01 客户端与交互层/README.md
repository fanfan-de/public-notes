---
title: 01 客户端与交互层
tags: [gea, index, client]
---

# 01 客户端与交互层

研究员看到一段文字、一份附件和一个「停止」按钮。界面上它们挨在一起，分别依赖消息、文件、Run 三种数据。客户端要把这些数据组织成一段连贯的交互，同时保留各自的标识和状态。

## 不同入口发出的请求

| 入口 | 使用者想做的事 | 接入时要分清的边界 |
| --- | --- | --- |
| Agent Builder 的 Playground | 试用一个版本、查看调试记录 | 当前对话使用的版本和新发布的 Preview 可能不同 |
| 自有 Web 应用 | 向用户展示回复与产物 | 应用后端根据当前身份访问 Agents API，浏览器处理展示 |
| CLI | 验证、运行、发布或评测项目 | 先确认命令面向本地源码还是已选择的托管工作区 |

参见 [Builder 概览](https://musegea.com/developers/agent-builder)、[应用接入](https://musegea.com/developers/agent-applications)和 [CLI](https://musegea.com/developers/cli)。截至 2026-12-13，CLI 文档同时说明了 0.2 与 0.3 预览版，命令参数需要按版本阅读。

## 恢复一条被打断的回复

假设用户已经看到「访谈中最常见的三个问题」，随后刷新页面。界面可以按以下顺序重建。

1. **恢复会话。** 用 Session ID 读取已保存的消息。第一页从最近的消息开始，页内按时间正序。加载更早的一页时，把它放到已有内容的前面。
2. **恢复当前执行。** 按 Run ID 查询状态。仍有活动输出时重连该 Run，按重放内容替换这轮的临时展示。否则已显示的前半句话可能重复。
3. **恢复文件。** 用产物 ID 查询或下载报告。把这一步的可用性和 Run 最终结果分别显示。

[消息历史](https://musegea.com/developers/api-reference/operations/listMessages)以 `role` 和 `parts` 表达内容。一个回答可能同时含有文本、工具交互和文件。若只把它拼成一个字符串，刷新后将很难还原用户需要操作的控件。公开的 [Chat UI 组件说明](https://cdn.jsdelivr.net/npm/@gea-ai/chat-ui@0.1.261111-alpha.1/README.md)给出了如何渲染消息和提交工具结果的例子。

## 停止按钮到底停止什么

关闭页面只会结束当前连接。要停止任务，客户端要对具体 Run 发起取消，再查询执行状态。界面可以先显示「正在请求停止」，等服务端给出终态后再更新。详见[取消接口](https://musegea.com/developers/api-reference/operations/cancelRun)和[断线重连与结果核对](../核心流程/断线重连与结果核对.md)。

[GEA 系统架构](../README.md) · 下一层 [应用业务](../02%20应用业务层/README.md)
