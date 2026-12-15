---
title: bash · 在选定的 Computer 运行命令
tags: [gea, agent, tools]
updated: 2026-12-14
---

# bash · 在选定的 Computer 运行命令

需要调用环境中的程序或查看其标准输出时，先确认选中了存放目标文件的 Computer。

**输入**　`command`，`timeoutMs?` 为正整数，显式超时最多按 120000 毫秒执行。

**返回**　至少含 `exitCode, stdout, stderr`。先看退出码，再解释输出。命令可能已修改文件或外部系统。

多台 Computer 可用时，另传 `computer`。路径在所选环境中解析，默认工作目录为 `/workspace`。

## 核对字节数

例如 `{"command":"wc -c reports/report.md","timeoutMs":5000}`。在提供 `wc` 的环境中，若退出码为零，可将输出的字节数与 [[writeFile]] 的 `bytesWritten` 比较。要核对内容仍需 [[readFile]]。

命令如果发生超时，先确认它是否写入文件或提交了外部请求。按 [[GEA 工具结果与重试]] 检查后，再决定是否补做。

---

**公开资料**　[Computer 工具声明](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/computer-tools.d.ts) · [Agent Worker 执行实现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-worker.js)

[返回「工作区文件与命令」](GEA%20工作区文件与命令.md)
