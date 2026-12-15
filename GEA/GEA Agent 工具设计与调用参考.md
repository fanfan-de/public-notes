---
title: GEA Agent 工具设计与调用参考
aliases:
  - "GEA 工具总览"
  - "GEA 工具索引"
tags: [gea, agent, tools, index]
updated: 2026-12-14
---

# GEA Agent 工具设计与调用参考

假设用户说「找出访谈里提到交付延期的原话，整理成报告，给我一个能下载的文件」。同一句话里有三个可以分别验证的结果。检索命中告诉我们**去哪里读**，原文告诉我们**能引用什么**，上传回执和文件 ID 才能让我们**核对交付物**。

## 跟着一份访谈报告走

1. **找证据**　访谈在工作区文件中，用 [[searchText]] 找到行号，再用 [[readFile#核对问句和回答|readFile 读前后两行]]。访谈在知识库中，走 [[wiki#查找延期的原话|Wiki 搜索和读取]]。
2. **校对结论**　用 [[GEA 子任务协作#提交一条校对任务|ctx.runs.start]] 提交原话和判断，把回执里的 `runId` 交给 [[runWait]]。等到有校对结果，再写报告。
3. **交付文件**　[[writeFile]] 写出报告，[[createUpload]] 返回上传条件。上传成功后用文件 ID 调 [[getArtifact]]。遇到断线，按 [[GEA 工具结果与重试|回执和状态]] 决定从哪一步继续。

## 按任务查工具

| 要做的事           | 专题                                   | 常用名称或字段                                               |
| -------------- | ------------------------------------ | ----------------------------------------------------- |
| 判断工具能否直接调用     | [工具声明与调用](工具/GEA%20工具声明与调用.md)       | `defineTool`、`allowedCallers`、`toModelOutput`         |
| 找网页、旧对话或工作区原文  | [检索与原文](工具/GEA%20检索与原文.md)           | `webSearch`、`searchConversationHistory`、`wiki`        |
| 查找、读写文件或运行命令   | [工作区文件与命令](工具/GEA%20工作区文件与命令.md)     | `findFiles`、`readFile`、`editFile`、`bash`              |
| 交付文件、追踪图片任务    | [文件交付与图片生成](工具/GEA%20文件交付与图片生成.md)   | `createUpload`、`getArtifact`、`imageGeneration`        |
| 查会话、发消息、请用户选择  | [会话与用户交互](工具/GEA%20会话与用户交互.md)       | `sessionRead`、`sessionSend`、`askUser`                 |
| 发现工具、执行计算、读长输出 | [工具发现与脚本](工具/GEA%20工具发现与脚本.md)       | `searchTools`、`executeJavaScript`、`readToolOutput`    |
| 读技能、查业务操作、连接账号 | [技能与连接器](工具/GEA%20技能与连接器.md)         | `loadSkill`、`ctx.workspace`、`requestConnection`       |
| 委派、等待、取消       | [子任务协作](工具/GEA%20子任务协作.md)           | `ctx.runs.start`、`runWait`、`ctx.runs.cancel`          |
| 查询、更新或撤销偏好     | [记忆工具](工具/GEA%20记忆工具.md)             | `<slot>__search_memory`、`<slot>__manage_memory`       |
| 改自动化或草稿、发布静态预览 | [平台管理](工具/GEA%20平台管理.md)             | `ctx.platform`、`ctx.gea.runtime.deployPreview`        |
| 查知识库的文档、表格和记录  | [Wiki 操作索引](工具/GEA%20Wiki%20操作索引.md) | `gea_get_context_document`、`gea_browse_context_table` |
| 判断完成、部分成功与重试   | [工具结果与重试](工具/GEA%20工具结果与重试.md)       | `truncated`、`status`、`isError`、回执与版本                  |

## 读表约定

输入栏列出同一个 JSON 对象里的字段。`?` 表示可省略，`=` 后是默认值，`[]` 表示数组，`{…}` 表示嵌套对象。路径、名称、正文、ID 和游标通常是字符串，计数和毫秒数是整数，`true` / `false` 是布尔值。标识和游标直接取自上一步，保留大小写。表中列关键返回字段，省略的元数据以对应版本的 schema 为准。

在 Obsidian 快速切换器里输入调用名，例如 `readFile`、`ctx.platform.skills.patchFiles` 或 `gea_get_context_document`，可以进入对应笔记。查参数时先确认 [[GEA 工具声明与调用|调用入口]]，同名的 [[searchTools]] 在模型和脚本里有两套签名。

## 版本与范围

核对日期为 2026-12-14，依据 [GEA 开发者文档](https://musegea.com/developers/agents)、[Agent SDK](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/index.d.ts) 和 [共享契约](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-worker-tools-worker.d.ts)，两个包均为 `0.2.261211-alpha.0`。覆盖公开 SDK 的内建工具、脚本方法和工作区 Wiki 操作。**某个会话能用哪些工具，要看该次运行实际提供的清单。** 本专题中的文件、内容和回执都是示例，未在真实租户执行。

相关笔记有[Agent 引擎与工具调用](04%20Agent%20行为与状态层/Agent%20引擎与工具调用.md)、[工具审批与续接](04%20Agent%20行为与状态层/AgentSession/工具审批与续接.md)、[共享契约与标识对照](共享契约与基础能力/README.md)和[Agent 工具设计原则](../Agent/Agent%20工具设计原则.md)。

[返回 GEA 专题](README.md)
