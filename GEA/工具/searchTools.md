---
title: searchTools · 发现工具与按需加载
aliases:
  - "toolTiering"
  - "describeTool"
  - "describeNamespace"
  - "ALL_TOOLS"
tags: [gea, agent, tools]
updated: 2026-12-14
---

# searchTools · 发现工具与按需加载

先看调用位置。模型使用按需加载的目录，脚本使用编程式调用的目录。两边的入参和结果都不同。

## 加载模型可用的工具

| 调用位置 | 调用形式 | 返回与作用 |
| --- | --- | --- |
| 模型直接调用，启用了 `toolTiering` | `searchTools({query?, load?})`。`query` 最多 500 字符，`load` 是 1–128 个准确工具名或 `connector:<alias>` | `matches[]` 给名称和说明，`loaded[]` 另含 `inputSchema`。只搜索不会加载，显式加载后下一步才能直接调用 |

例如先传 `{"query":"读取文件"}` 查候选。若匹配项含 `readFile` 且允许加载，再传 `{"load":["readFile"]}`。确认 `loaded` 含对应定义，下一步按实际 schema 调 [[readFile]]。

## 在脚本里确认签名

| 调用位置 | 调用形式 | 返回与作用 |
| --- | --- | --- |
| `executeJavaScript` 脚本内，启用了编程式调用 | `await searchTools(query, {limit?, namespace?})`。关键词最长 512 字符，默认 8 条，最多 20 条 | 按关键词相关性排序的 `{name, description}[]`。说明里含签名。无匹配时返回 `[]`，不会改变直接调用清单 |

脚本里还可以用 `ALL_TOOLS` 看摘要，`await describeTool(name)` 取包含参数 schema、签名和已知输出提示的**字符串**，`await describeNamespace(name)` 取命名空间信息与 `tools[]` 名单。后两个方法找不到时返回 `undefined`。业务工具用 `await tools[name](input)`，系统方法按返回的 `ctx` 路径调用。

调用位置见 [[executeJavaScript]]。发现和加载都受 [[GEA 工具声明与调用#一个工具怎样定义|allowedCallers 和 loading]] 约束，查到名称后仍要确认实际开放的入口。

---

**公开资料**　[按需加载](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/tool-tiering.js) · [脚本内发现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/code-mode-discovery.js)

[返回「工具发现与脚本」](GEA%20工具发现与脚本.md)
