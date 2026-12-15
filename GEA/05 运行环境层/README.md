---
title: 05 运行环境层
tags: [gea, index, runtime]
---

# 05 运行环境层

研究助手需要读取一份文件并生成报告。这个需求里可能出现三种完全不同的资源。Worker 执行助手代码，Computer 提供可操作的工作环境，File 保存可以被引用和交付的内容。简单的文件读写任务有时只用其中两种。

## Worker 承载哪些能力

[Agent 开发文档](https://musegea.com/developers/agents)描述了从 Agent 定义生成协议处理器和 AgentSession 的方式。Worker Runtime 加载并运行这些代码。应用还可以在同一个 Worker 中注册业务 Context、HTTP 路由或自定义 Durable Object。

这里要分清同一个词的两层用法。Worker deployment 标识发布出来的某一份代码。Worker Runtime 提供让这份代码运行起来的环境。谈「发布了哪个版本」时查前者，谈「本地为什么无法加载」时从后者及其配置入手。

## 什么时候需要 Computer

| 研究助手要做的事 | 优先考虑 | 理由 |
| --- | --- | --- |
| 把上传的访谈稿作为一轮输入 | File 引用 | 已有文件 ID 可以随消息提交 |
| 用命令行程序处理一组临时文件 | Session Computer | 工具要使用目录、命令和可修改的文件 |
| 让下一轮继续改工作目录里的草稿 | 同一 Session 可复用的 Computer | 取决于该环境是否仍然可用 |
| 让用户刷新后还能下载报告 | 显式保存 Artifact | 按稳定的文件 ID 读取 |

[Computer 接口](https://musegea.com/developers/agent-api-computer)允许调用方在启动 Run 前准备工作环境。直接操作 Session Computer 与执行 Run 之间存在互斥约束。遇到 `409` 时，先查同一 Session 是否正在执行其他操作。这个约束针对外部操作，运行中的 Agent 仍可以按获准能力使用工具。

## 为什么上传了文件，工作目录里却找不到

上传得到的是托管 File。需要按路径处理它时，要有明确的步骤把内容放到目标工作目录。反过来，脚本在目录里写出 `report.md` 后，也要明确保存为 Artifact，用户才能从产物列表按 ID 取回它。两种存储之间的移动必须有具体动作。

如果要保存跨请求的业务数据，例如每份报告的修订编号，还可以考虑按对象名称划分的 Durable Object，见[持久化层](../06%20持久化层/README.md)。

[上一层 · Agent 行为与状态](../04%20Agent%20行为与状态层/README.md) · [GEA 系统架构](../README.md) · [下一层 · 持久化](../06%20持久化层/README.md)
