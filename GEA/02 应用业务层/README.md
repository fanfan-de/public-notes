---
title: 02 应用业务层
tags: [gea, index, architecture]
---

# 02 应用业务层

在研究助手可以读一份访谈之前，应用要先回答三个问题。谁在发起请求？哪个环境中的助手可以处理它？当前用户可以给它哪些资料？

## 从一次请求看权限范围

以用户通过第三方应用访问托管 GEA 为例。应用后端用获得授权的用户身份查询可用 Agent，按工作区和环境选择目标，再创建 Session。用户允许应用调用 Agent 后，实际访问范围仍受用户已有权限和授权范围共同限制。具体条件见 [OAuth 应用与用户调用](https://musegea.com/developers/agent-applications)。

现在假设同事也能使用这个助手。他可能仍然看不到本次调研的原始记录。调用助手、读取领域数据和读取另一位用户的历史会话，分别有自己的访问条件。即使一份产物被共享，来源会话仍可以保持私有，见[文件与共享范围](https://musegea.com/developers/agent-api-artifacts)。

## 把需求放回对应模块

| 需求 | 负责的对象 | 继续阅读 |
| --- | --- | --- |
| 给预览环境上线新版助手 | Project、Worker、Deployment | [Agent Builder 与版本发布](Agent%20Builder%20与版本发布.md) |
| 查询产品、访谈和反馈的关联 | Context、数据角色、MCP | [Context 与业务知识](Context%20与业务知识.md) |
| 查看为什么漏掉了一条证据 | Trace、Case、Judge、Eval | [评测与生产反馈](评测与生产反馈.md) |
| 访问第三方档案服务 | Connector、Connection、Tool | [Agent 引擎与工具调用](../04%20Agent%20行为与状态层/Agent%20引擎与工具调用.md) |
| 让一次已获准的任务开始执行 | Session、Run 和执行目标 | [执行控制层](../03%20执行控制层/README.md) |

## 一个排查例子

Preview 可以查到档案，Production 却只给出泛泛的回答。先核对这两次究竟用了哪个 Worker 版本，再确认生产环境有没有对应的外部连接、业务领域和数据权限。如果工具根本没有读到资料，修改写作指令通常解决不了问题。核对入口见[项目配置](https://musegea.com/developers/agent-builder-configuration)与[连接状态](https://musegea.com/developers/agent-api-connections)。

[上一层 · 客户端与交互](../01%20客户端与交互层/README.md) · [GEA 系统架构](../README.md) · [下一层 · 执行控制](../03%20执行控制层/README.md)
