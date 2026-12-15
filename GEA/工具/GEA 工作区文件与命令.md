---
title: GEA 工作区文件与命令
aliases:
  - "GEA Computer 工具"
tags: [gea, agent, tools, index]
updated: 2026-12-14
---

# GEA 工作区文件与命令

Agent 开启 Computer 后，还需显式选择以下工具。单一目标一般省略 `computer`。有多个环境或设备时，每次调用都要传本轮枚举中的 `computer` 名。路径属于选中的环境，默认工作目录为 `/workspace`。各工具页列出执行层的返回，目标信息可能同时出现在结果和文件引用中。

| 要做的事 | 工具 | 下一步看什么 |
| --- | --- | --- |
| 看当前目录 | [listDirectory](listDirectory.md) | `entries[].kind` 区分文件和目录 |
| 按文件名定位 | [findFiles](findFiles.md) | `paths` 提供候选路径 |
| 找某句话 | [searchText](searchText.md) | `path` 和 `line` 定位命中 |
| 核对原文 | [readFile](readFile.md) | 把实际行范围与 `totalLines` 对照 |
| 创建或整体覆盖 | [writeFile](writeFile.md) | `bytesWritten` 和 `created` 说明工作区写入情况 |
| 替换唯一片段 | [editFile](editFile.md) | 检查 `ok` 和 `appliedEdits` |
| 用补丁改多个路径 | [applyPatch](applyPatch.md) | 逐项看 `changedPaths`、`results` 和 `conflicts` |
| 运行命令 | [bash](bash.md) | `exitCode`、`stdout` 和 `stderr` |

## 从查找走到交付

先看 [[searchText#定位第 5 行|访谈命中]]，再读 [[readFile#核对问句和回答|第 5–6 行的上下文]]。只看命中会把受访者否认的情况写进报告。写完后，按 [[GEA 文件交付与图片生成#从工作文件到已保存产物|上传时序]]把本地路径对应的文件交给用户。

**查找范围**　`findFiles` 和 `searchText` 跳过 `.git`、`node_modules`。该版 Computer 文本搜索还跳过超过 2,000,000 字节的文件和二进制内容。空数组只说明在本次扫描范围内没有命中。

依据为 [Computer 工具声明](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/computer-tools.d.ts)与 [Agent Worker 执行实现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-worker.js)中的 `createAgentComputerTools` 和 `executeAgentComputerTool`。

---

[返回 GEA 工具总览](../GEA%20Agent%20工具设计与调用参考.md)
