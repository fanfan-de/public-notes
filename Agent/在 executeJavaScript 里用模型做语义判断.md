---
title: 在 executeJavaScript 里用模型做语义判断
tags: [agent, tool-use, code-mode]
---

# 在 executeJavaScript 里用模型做语义判断

**主 Agent 能提前写好每个分支要做什么，却未必能用代码写出该走哪个分支。** 如果它能用自然语言说清判断标准，就可以把这个问题写进脚本，等上一步的结果出来，再请模型回答。脚本拿到答案后，接着执行原来的计划。

这是一个待验证的设计构想。下文的 `tools.decide` 是拟议接口，示例用来说明它如何工作。

## 「周五能发」意味着周五能送到吗？

假设要检查一批订单。最晚本周五要送到，明确赶不上的就查备用库存，时间说不准的单独列出来。

如果订单有预计送达日期，脚本可以直接比较日期。如果上一步读到的是供应商的回复，三句话里都有「周五」，后续动作却各不相同。

| 供应商回复 | 希望模型返回的判断 | 脚本接下来做什么 |
| --- | --- | --- |
| 「周四发车，最晚周五送到。」 | 按时 | 跳过这笔订单 |
| 「周五能发，最快下周一到。」 | 延迟 | 查询备用库存 |
| 「周五能发，哪天到还得看物流。」 | 不确定 | 保留原话，列入待确认清单 |

这里最容易漏掉的是第三种情况。把问题写成「能否确认按时送达」并只允许返回布尔值，后两条都会得到 `false`。**需要几个答案，取决于脚本接下来要区分几种处理方式。**

## 把判断放进同一次工具调用

主 Agent 调用一次 `executeJavaScript`，在脚本中指定要判断的材料、问题和允许返回的答案。每次执行到 `await tools.decide(...)`，判断模型只读这次传入的材料，选出一个答案。脚本用这个值做分支判断，模型无需生成下一段代码，也无需获得业务工具的调用权限。

```js
const delayed = []
const needsReview = []

for (const order of input.orders) {
  const reply = await tools.readSupplierReply({ orderId: order.id })
  const verdict = await tools.decide({
    material: reply.text,
    question: "这批货最晚本周五能送到吗？只提发货时间或说法含糊时选「不确定」。",
    choices: ["按时", "延迟", "不确定"],
  })

  if (verdict === "按时") continue
  if (verdict === "延迟") {
    const stock = await tools.lookupBackupStock({ sku: order.sku })
    delayed.push({ id: order.id, stock })
  } else {
    needsReview.push({ id: order.id, reply: reply.text })
  }
}

return { delayed, needsReview }
```

以第二条回复为例，判断模型返回「延迟」后，脚本直接查询备用库存。主 Agent 可以等整批处理完再看结果。

```mermaid
sequenceDiagram
    participant A as 主 Agent
    participant S as 脚本
    participant T as 业务工具
    participant M as 判断模型
    A->>S: 调用 executeJavaScript
    S->>T: 读取供应商回复
    T-->>S: 周五能发，最快下周一到
    S->>M: 根据原话判断能否按时送到
    M-->>S: 延迟
    S->>T: 查询备用库存
    T-->>S: 可用数量
    S-->>A: 返回整批结果
```

## 什么时候交回主 Agent

一个简单的判断方法是，**在读到结果之前，能不能先写出要问的问题，以及每种答案对应的动作？**

如果可以，脚本就能保留循环和分支，把理解文本的那一步交给模型。输入也可以是多条消息或几份相互矛盾的记录。遇到证据不足，允许模型回答「不确定」。模型调用失败或返回了选项以外的内容，工具应明确报错，和材料本身含糊分开处理。

如果供应商回复「原型号已停产，可以换另一款吗」，判断能否按时送到已经不够了。是否允许换型号、要核对哪些规格，可能需要重新规划。这时应把原话和已完成的查询交回主 Agent。

## 值得验证的假设

这个设计希望减少主 Agent 读完中间结果、再生成下一次工具调用的往返。脚本内部依然要调用模型。逐条判断一百条回复，可能就要做一百次推理。

可以用同一批标好答案的回复，对比「主 Agent 一次读完整批再决定查哪些库存」和「脚本内逐条判断」两种做法。先检查漏掉多少延迟订单、误查多少库存、多少含糊回复被当成确定结论，再比较主 Agent 的轮数、全部模型的总 token 和端到端耗时。这样才能知道少跑几轮有没有带来实际收益。

相关笔记可读 [Agent 工具设计原则](Agent%20工具设计原则.md) 和 [Schema 与 REPL 的边界](工具契约与代码求值：Schema%20与%20REPL%20的边界.md)。
