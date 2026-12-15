---
title: 06 持久化层
tags: [gea, index, storage]
---

# 06 持久化层

报告已经能下载，随后助手在生成最后一段说明时出错。页面应该保留文件，还是只显示错误？

[GEA 的文件接口](https://musegea.com/developers/agent-api-artifacts)允许产物保存成功后立即读取。后续步骤失败，已保存的文件仍然存在。用户既需要拿到那份报告，也需要知道整轮任务没有正常完成。

## 五种记录分别能证明什么

| 想知道什么 | 查看哪种记录 | 仍然不能据此断定什么 |
| --- | --- | --- |
| 这轮工作结束了吗 | [Run 状态](https://musegea.com/developers/api-reference/operations/getRun) | 文件内容符合业务要求 |
| 当时用户给了哪些附件 | [消息历史](https://musegea.com/developers/api-reference/operations/listMessages)中的文件片段 | 这些文件都是本轮生成的 |
| 当前能重放哪些输出 | [Run 输出流](https://musegea.com/developers/api-reference/operations/streamRun) | 所有历史都能从该流恢复 |
| 哪份文件属于这次运行 | Session 产物列表及文件的 `run_id` | 同名的另一份文件内容相同 |
| 业务对象有哪些独立状态 | 应用自己维护的 Durable Object | 工作目录和模型上下文也同步更新 |

## 一个文件的三种身份线索

- **ID** 用于读取同一份内容。两次保存同名的 `report.md` 可以得到两个不同 ID。
- **来源** 帮助定位文件怎样产生。用户直接上传的 File 与运行时产生的 Artifact 使用同类文件记录，生成文件可追溯到 Session 和 Run。
- **引用** 表示某条消息把哪个文件当作输入。把上一轮产物作为新一轮输入，复用它的 ID 即可，原来生成它的 Run 不会改变。

因此，想查输入就读消息，想查输出就列会话产物。多轮对话里再按 Run 筛选，避免误拿上一轮留下的同名报告。

## 业务对象如何划分

[Durable Object 的命名规则](https://musegea.com/developers/agents)把对象状态与 Worker、对象类和对象名联系起来。在同一个命名空间里，以报告 ID 命名可以让不同会话继续编辑同一份业务草稿。若按会话 ID 命名，则各会话天然拿到不同对象。这个选择会改变数据的共享范围，应用仍须独立核对访问权。

[SDK 的会话存储接口](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-session.d.ts)还提供事务和事件追加能力。内部记录包含序号，也不能据此推断公开的 SSE 支持任意游标，见[断线重连](../核心流程/断线重连与结果核对.md)。

## 能否从重启中恢复

公开的[本地运行指南](https://musegea.com/developers/agent-api-local)说明本地 API 使用 SQLite 保存会话与 Run 索引，Runtime 保留消息，产物有单独存储。保留项目状态后可以重新读取已保存资源，中断的工作不会自动续跑。这些信息只描述该本地模式，不能据此绘制托管生产数据库拓扑。

[上一层 · 运行环境](../05%20运行环境层/README.md) · [跟一次完整任务](../核心流程/一次%20Agent%20Run%20的完整过程.md) · [GEA 系统架构](../README.md)
