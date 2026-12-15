---
title: writeFile · 创建或覆盖文件
tags: [gea, agent, tools]
updated: 2026-12-14
---

# writeFile · 创建或覆盖文件

完整正文已经确定时，写入工作区中的一个路径。只改一小段时先看 [[editFile]]。

**输入**　`path, content`，`createParents?=false`。

**返回**　`{path, bytesWritten, created}`。整文件写入，已有内容会被覆盖。`bytesWritten` 是 UTF-8 字节数。

多台 Computer 可用时，另传 `computer`。路径在所选环境中解析，默认工作目录为 `/workspace`。

## 保存一份报告

```json
{
  "path": "reports/report.md",
  "content": "访谈第 5–6 行表明，内部演示延期，交付未延期。",
  "createParents": true
}
```

已有文件会被覆盖。若不确定旧内容是否要保留，先用 [[readFile]] 查看。一个汉字通常占多个 UTF-8 字节。在提供 `wc` 的环境中，可以用 [[bash#核对字节数|wc -c]] 核对 `bytesWritten`。

## 交付给用户

保存好 `path`，把纯文件名 `report.md` 传给 [[createUpload]]。上传原始字节后，使用成功响应中的文件 ID 调 [[getArtifact]] 查验。

---

**公开资料**　[Computer 工具声明](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/computer-tools.d.ts) · [Agent Worker 执行实现](https://cdn.jsdelivr.net/npm/@gea-ai/agent-sdk@0.2.261211-alpha.0/dist/agent-worker.js)

[返回「工作区文件与命令」](GEA%20工作区文件与命令.md)
