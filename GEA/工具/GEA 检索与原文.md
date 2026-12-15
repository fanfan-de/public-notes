---
title: GEA 检索与原文
tags: [gea, agent, tools, index]
updated: 2026-12-14
---

# GEA 检索与原文

同一句「交付延期了吗？」既可能出现在提问中，也可能出现在结论里。先找出资料所在的位置，再用对应的标识去读原文。

| 要做的事 | 工具 | 从命中到原文 |
| --- | --- | --- |
| 公开网页 | [webSearch](webSearch.md) | 从结果的 `url` 回到来源核实上下文和日期 |
| 用户说过的话 | [searchConversationHistory](searchConversationHistory.md)、[readConversationHistory](readConversationHistory.md) | 用命中的 `session_id` 和 `message_id` 取完整消息 |
| 工作区知识库 | [wiki](wiki.md) | 用 `resourceId` 找文档，用 `contentHash` 标记读取版本 |
| Computer 里的文本 | [searchText](searchText.md)、[readFile](readFile.md) | 把 `path` 和 `line` 换成需要核对的行范围 |

## 已经有标识时

- 手上有会话 UUID，想按时间翻阅全部消息，用 [[sessionRead]]。
- 手上有文件 UUID，想看下载地址或文本预览，用 [[getArtifact]]。
- 上次工具调用留下了长输出引用，用 [[readToolOutput]]。
- 要找用户当前仍然有效的偏好，先查 [[GEA 记忆工具]]。若要引用当时的措辞，回到 [[readConversationHistory]]。

知识库的路径、资源和权限关系见 [[Context 与业务知识]]。

---

[返回 GEA 工具总览](../GEA%20Agent%20工具设计与调用参考.md)
