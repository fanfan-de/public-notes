---
title: GEA 记忆工具
aliases:
  - "defineMemory"
  - "compact memory"
  - "legacy memory"
  - "memory__read_memory"
  - "memory__search_memory"
  - "memory__manage_memory"
  - "memory__save_memory"
  - "memory__update_memory"
  - "memory__remove_memory"
  - "memory__capture_memory"
  - "memory__undo_memory"
tags: [gea, agent, tools, memory]
updated: 2026-12-14
---

# GEA 记忆工具

`defineMemory` 默认关闭。启用时，工具名称由 `slot` 加双下划线再加动作组成。默认 `slot="memory"`，若配置 `slot="profile"`，搜索工具就叫 `profile__search_memory`。`scope` 可为 `user` 或 `agent`。`writable:false` 会移除写工具，`capture` 控制自动记录能力。

先看实际工具清单。有 `manage_memory` 时读[[#精简工具集]]，有单独的 `save_memory` 和 `update_memory` 时读[[#默认的分项工具集]]。同名的读取和搜索动作也可能返回不同标识。

## 精简工具集

`toolset:"compact"` 用短期引用标识待修改的事实。下表给出模型可以使用的结果。

| 工具名 | 输入 | 返回与后续操作 |
| --- | --- | --- |
| `<slot>__search_memory` | `topic?`、`query?`，至少给一个。主题可取 `food, communication, workflow, project, other` | `entries:[{entryRef, text}]`。按主题或关键词找当前事实 |
| `<slot>__read_memory` | `purpose?`，普通列表用 `list`，自动记录前用 `capture` | 列表含 `entries` 和可能的 `undo:{undoRef,before,after}`。`capture` 读取版本和已有条目，启用自动记录时还会给出应避免重新记录的内容 |
| `<slot>__manage_memory` | 四种输入任选一种，见下表 | `status` 为 `changed, no_change, stale_reference, conflict` 之一，成功变更可能带 `undoRef` |
| `<slot>__capture_memory` | `text, expectedVersion`，须启用 `capture` 并允许写入 | `{version, status}`，状态为 `changed` 或 `no_change` |

| 用户明确要求 | `manage_memory` 的参数 |
| --- | --- |
| 保存一条偏好 | `{action:"save", text}` |
| 更正某条内容 | `{action:"update", entryRef, text}` |
| 移除一条内容 | `{action:"remove", entryRef}` |
| 撤销最近一次实际变更 | `{action:"undo", undoRef}` |

引用与运行、作用域和读取时的版本有关。出现 `stale_reference` 或 `conflict` 时重新读取，再判断用户指的是哪一条。搜索结果只含当前匹配，不应据此断言用户从未有过别的偏好。

## 默认的分项工具集

`toolset:"legacy"` 使用条目 `index` 和文档 `version`。下表中的「记忆文档」含 `schemaVersion, version, nextIndex, entries:[{index,text}]`。单条文本规范化后上限为 2048 字节，整份文档最多 256 条、65536 字节，还受召回预算限制。

| 工具名 | 输入 | 返回 |
| --- | --- | --- |
| `<slot>__read_memory` | `{}` | 当前记忆文档，启用自动记录时还有相关上下文 |
| `<slot>__search_memory` | `query`。开启 `recall:"index"` 后，也可按上面的主题与关键词规则查 | `{version, entries:[{index,text}]}` |
| `<slot>__save_memory` | `text, expectedVersion?` | 保存后的记忆文档 |
| `<slot>__update_memory` | `index, text, expectedVersion` | 修改后的记忆文档 |
| `<slot>__remove_memory` | `index, expectedVersion?` | 移除后的记忆文档 |
| `<slot>__capture_memory`、`<slot>__undo_memory` | 启用 `capture` 时分别传 `{text,expectedVersion}` 和 `{expectedVersion}` | 自动记录或撤销后的记忆文档 |

## 用户改口时

假设用户先要求报告默认用 PDF，后来更正为 Markdown。先读当前条目，再按本次工具集用 `entryRef` 或 `index` 与 `expectedVersion` 更新。若只是这一次临时改格式，[[askUser]] 的选择就能指导本次交付。

若要追溯用户的原话，用 [[searchConversationHistory]] 查历史。长期记忆的设计取舍见 [[Agent 长期记忆的设计与实现调研]]。

---

**公开资料**　[记忆选项和字段](https://cdn.jsdelivr.net/npm/@gea-ai/contract@0.2.261211-alpha.0/dist/agent-memory.js) · [工具生成](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/memory.js) · [模型可读结果](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/memory-recall.js) · [引用校验](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/memory-management-refs.js)

[返回 GEA 工具总览](../GEA%20Agent%20工具设计与调用参考.md)
