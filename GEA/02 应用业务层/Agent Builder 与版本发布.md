---
title: Agent Builder 与版本发布
tags: [gea, agent-builder, deployment]
---

# Agent Builder 与版本发布

研究助手原来只生成摘要，现在增加了逐段引用。开发者把新代码推到 Preview 后，产品用户为什么仍然拿到旧格式？

## 发布时保留什么，切换什么

[Agent Builder](https://musegea.com/developers/agent-builder)将 Project、Worker 和具体版本分开管理。可以把 Worker 理解为一条长期维护的应用线，把 deployment 理解为这条线上某次构建形成的完整版本。Agent 版本可以追溯到确切的 Worker deployment。

```mermaid
flowchart LR
    P["Production"] -->|仍指向| D1["部署 A"]
    W["同一 Worker"] -->|第一次发布| D1
    W -->|再次发布| D2["部署 B"]
    T["Preview"] -->|已指向| D2
```

图中展示刚推送 B、尚未晋级的时刻。将 B 部署到生产环境会改变生产选择。旧部署 A 仍可作为历史版本被识别。不同环境的配置和数据要单独核对，参见[概念与环境边界](https://musegea.com/developers/concepts)。

## 一个 Worker 里放多少东西

假设报告工具依赖新增加的「访谈段落」类型。如果工具和提供该类型的 Context 必须同时更新，可以把两者放进同一个 Worker，随一次部署一起切换。代价是回退工具时也要考虑领域代码。

如果多个助手共用一套稳定的访谈数据接口，而各自的提示词更新很频繁，可以在同一 Project 里拆成独立 Worker。这样每个应用可以单独发布，但维护者需要同时考虑接口兼容性。两种部署方式见[开发与发布中的 Worker 组织方式](https://musegea.com/developers/agents)。

## 复盘时至少记录哪几项

- **实际环境与部署版本。** 给出可定位的版本，避免只写「最新」。
- **会话和本次执行。** 旧对话可能保有先前的选择。Playground 需要核对当前对话固定的版本。
- **输入、配置与结果。** 同一份代码依赖的模型、授权和外部数据仍有可能变化。

接下来可以用[相同题集比较两个版本](评测与生产反馈.md)，或看[为什么发布时刻和执行目标的确定时刻不同](../03%20执行控制层/执行目标与版本绑定.md)。

[返回应用业务层](README.md) · [GEA 系统架构](../README.md)
