---
title: 常驻 Agent 系统架构分析：深度解读 Building always-on agents
date: 2026-12-04
tags:
  - agent
  - architecture
  - reading
---

# 常驻 Agent 系统架构分析：深度解读 Building always-on agents

## 来源

[常驻 Agent 系统架构分析：深度解读 Anthropic《Building always-on agents》](https://zhuanlan.zhihu.com/p/2111766336040981178)，riba2534（知乎），发布于 2026-12-02 21:20（北京时间）。

所解读的原文是 [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents)，William Hu，Anthropic，发布于 2026-11-13。仓库里已有对该原文的阅读笔记：[常驻 Agent 的架构与可靠执行](常驻%20Agent%20的架构与可靠执行.md)。本篇只整理解读文相对已有笔记多出的架构拆解、文档核对、作者推断和选型取舍，不再复述五个原语的基本职责。

解读文中的关键数字，作者标注已在官方文档中核对。本笔记整理于 2026-12-04，未再次复核这些文档的当前文本；接口行为、计费、保留策略、分类器指标等时效性事实，以作者核对时的口径为准。

## 核心内容

### 总判断：常驻是体验，难度在外围与接缝

作者的核心判断是：常驻 Agent 的 Agent loop 与普通 Agent 相同，差别全在外围。外围由 event inbox、timers、memory、permissions、outbox 五个原语组成；「常驻」描述的是用户体验，工程上则是事件驱动、状态外置的分布式系统——Agent 大部分时间休眠，被事件唤醒后跑一个短 run，把状态写回外部存储，再休眠。

作者认为最难的两件事是权限和发送量。权限被原文明确为风险最高的环节；发送量（打扰还是漏报）原文只给原则：用 evals 找平衡，先保持安静，再逐步赢得注意力。

另一条贯穿全文的线索是托管接缝。Claude Managed Agents 托管了 session、记忆、权限和固定节奏的定时，但 inbox、follow-up 定时器和 outbox 仍需自建；scheduled deployment 还会绕过 inbox 直接开 session，形成两个入口。

### 成本数字要分口径

原文用「Opus 5.5 每解决一题成本比 Opus 5 低 78%，常规负载低 40%」说明智能变便宜、长周期任务受益最多。作者核对后指出两数不是同一把尺子：

| 数字 | 出处 | 口径 |
| --- | --- | --- |
| 78% | *Optimizing for cost and intelligence* 的升级对比表 | 每解决一题的成本（失败尝试也计费）；基准是 SWE-bench Pro 的内部子集，解出率 91.9% → 92.8%，接近饱和。文档称其中约 69 个百分点按旧价即可算到，主要来自默认 effort 从 high 降到 medium，再加上降价。 |
| 40% | *Introducing Claude Opus 5.5*（2026-09-22） | 默认设置下 typical workloads 的运行成本；文中未定义典型负载，也未给出具体基准。 |

作者的分析是：78% 主要说明「在已经饱和的任务上更便宜」，并不直接证明「长周期任务受益最多」。对常驻 Agent 更相关的，可能是每次 run 都要重新加载的系统提示、工具定义和记忆文件——这部分适合 prompt caching；Opus 5.5 / Sonnet 5.5 的缓存读取价是基础输入价的 0.05 倍（多数模型为 0.1 倍）。发布文也提到，缓存读取占了智能体与编码工作成本的大头。

作者还把常驻 Agent 概括成「外层 workflow、内层 agent」：inbox、worker、scheduler、dispatcher 是预先写好的确定性路径，只有每次 run 内部才把控制权交给模型。可靠性靠外层代码，灵活性靠内层判断。文中列举的 Claude Code routines、Claude Duet、Managed Agents 客户案例，作者注明由调研子任务读取、未逐条复核。

### 短 run：恢复旧 session 还是新开

延续之前工作的事件（例如用户对上一条消息的回复、审批答复）应恢复原 session；新任务、定时任务和无关的 webhook 则新建 session。代价不同：恢复会带回此前全部消息与工具调用，越跑越贵，但连贯性就在 session 里；新建每次只有固定开销加触发事件，连贯性完全依赖记忆。

由此带来三条设计约束：状态必须外置，worker 可随时被替换；每次 run 都可能重放，副作用要能承受重试；休眠不消耗 token。作者补充，Managed Agents 的运行时计费只统计至少有一个线程在运行的时间（每小时 0.08 美元，按 `active_seconds` 计）。

### Event inbox：实现细则与托管接缝

除「先落表、再由唯一 worker 取走」这一原文要点外，解读文把最小实现写成「一张表、一个 handler、一个 worker」，并整理了四条实践：

| 实践 | 原文要求 | 作者补充的实现提示 |
| --- | --- | --- |
| Handler 快速确认 | 只做轻量检查就返回；深度验证放进 run | 写入成功即返回 200；去重靠唯一约束，而不是先查后写。慢响应会被 webhook 提供方当成失败。 |
| Inbox 是唯一事实来源 | worker 被唤醒后先从表里拉最新事件 | 唤醒信号可以丢，表才是依据。 |
| 一个 inbox 只有一个活跃 worker | 防止两个 run 互相覆盖；进行中的新事件可推到下一轮、并入当前 run，或中断后重启 | 用行锁、advisory lock 或带过期时间的租约保证。 |
| 批量处理 | 把待处理事件合并成一次 run | 例如用户连发几条消息只回复一次。 |

关于事件生命周期，原文写到了去重、pending / done，以及崩溃后由新 worker 重试；「认领」「失败」两个状态是作者标出的常见实现补充，并非原文直接给出。

作者进一步指出：这套设计提供的是至少一次（at-least-once）语义。事件不会丢，但同一事件可能被处理两次，因此发消息、合并 PR、写工单等外部副作用仍要按稳定 ID 做幂等。原文没有展开这一点；后面 outbox 一章引用的官方教程给出了可对照的做法。仓库里已有笔记也从故障恢复角度讨论过同一问题，见[常驻 Agent 的架构与可靠执行](常驻%20Agent%20的架构与可靠执行.md)。

托管方案没有内置 inbox。向已有 session 追加事件可用 `POST /v1/sessions/{id}/events` 发送 `user.message`：空闲 session 会被唤醒，运行中的新事件会排队。部分模型支持用 `system.message` 在 run 进行中补充信息。需要特别注意 webhook 的语义：每个事件最多投递 3 次（5–120 秒带抖动的指数退避），不保证顺序，最后一次失败后直接丢弃且没有提示；文档原话是 webhook「aren't a durable log」。完整状态要用 SSE 事件流或列表接口对账。

| 维度 | SSE 事件流 | Webhook |
| --- | --- | --- |
| 内容 | 完整事件，含 `agent.*`、`session.status_*` 等 | 只有 type 和资源 id，详情要再 GET |
| 可靠性 | 只推打开之后的事件；断线后开新流并列出历史事件，按 ID 去重补齐 | 最多 3 次，可能重复，不保序，失败即丢 |
| 适合 | 需要跟踪每一步的消费者 | 唤醒自建的 worker 或 dispatcher |

### Timers：与 inbox 分离，托管 schedule 会形成双入口

定时器放在单独的持久存储里，不直接进入 inbox：inbox 只应存放可以立即处理的事件。scheduler 轮询到期项，follow-up 标记完成、schedule 推到下一次，再往 inbox 写事件并唤醒 worker，从而复用去重、单 worker 和崩溃重试。scheduler 可以自建，也可以交给持久化执行引擎。

Managed Agents 用 scheduled deployment 实现 schedule 类定时，语义与自建 inbox 并不对称：

| 方面 | 行为 |
| --- | --- |
| 触发入口 | 到点直接创建 session，并发送部署里配置的初始事件，不经过 inbox |
| 规则与精度 | POSIX cron + IANA 时区，最细到分钟；实际触发带抖动（间隔的 15%，最少 5 秒、最多 9 分钟） |
| 夏令时 | 按墙钟字面匹配：春季跳过的时刻不触发，秋季重复的时刻触发两次 |
| 暂停与恢复 | 已在运行的 session 继续；恢复从下一次开始，错过的不补跑 |
| 失败 | 每次触发记一条 deployment run；创建 session 被限流时记失败并等下一次；环境或 vault 被归档等不可恢复错误会自动暂停部署 |
| 预算与版本 | budget 是单次 session 上限而非累计上限；部署固定运行 agent 的某个版本，agent 更新后要再更新部署 |
| 规模 | 每个组织最多 1,000 个 scheduled deployment，不适合「每用户一个部署」 |

作者在这里做了一条明确标注为推断的提醒：若同时用自建 inbox 处理用户消息和 follow-up，同一个用户就会有两个启动 run 的入口，「同时只有一个 worker」的保证对定时 session 不再成立，两个 run 可能同时读写同一个可写 memory store。可选做法是让定时部署只往 inbox 写事件，或在自建层加按用户的锁。原文没有讨论这一点。

follow-up 仍需自建。作者结合文档给出的做法是：给 Agent 一个自定义 `set_timer` 工具，调用时写入定时器表并立即确认，本次 run 结束；到期后由 scheduler 向同一个 session 发一条 `user.message`。session 空闲期间不计运行时长。沙箱状态从创建起只保留 30 天，更久的 follow-up 要把必要状态写进记忆，而不是指望沙箱文件还在——这一条同样是作者推断。

### Memory：四类记忆、缓存账本与注入风险

记忆只存以后查不到的东西，别处已有的信息只存指针。解读文把记忆分成四类，并对照了官方实现：

| 类型 | 存什么、何时加载 | 官方实现中的对应 |
| --- | --- | --- |
| 用户指令 | 对 Agent 行为的要求；单独文件，每次 run 开始时加载 | Claude Code 的 `CLAUDE.md`；托管教程里只读的 preferences store |
| 用户笔记 | 角色、偏好、纠正；先用一个文件，变多后拆成小文件，只加载索引、细节按需读 | auto memory 的 user、feedback 类型与 `MEMORY.md` 索引 |
| 已发消息 | 已经告诉过用户的内容，避免重复；单独文件每次加载，或由 worker 载入最近几条 | 作者未找到直接对应的官方实现，托管教程的 ledger 最接近 |
| 任务进度 | 每个进行中的任务一个进度文件；只加载索引，细节按需读 | memory tool 的多 session 进度日志；auto memory 的 project 类型 |

「只存查不到的」和「每个任务一个文件」在 Anthropic 的 agent memory 研究里有实验对照：把屏幕上已能读到的战斗、道具都记成文件，效果反而更差；多个 Agent 同写一个共享页面时，合同事实会丢失，改成每页一个写者后全部保留。更完整的机制讨论见 [Agent 长期记忆的设计与实现调研](../Agent/Agent%20长期记忆的设计与实现调研.md) 和 [Claude 如何通过做梦整理跨会话记忆](../Agent/Claude%20如何通过做梦整理跨会话记忆.md)。

作者强调：原文把「用户指令」也算作记忆，但研究文和 Claude Code 都把人写的指令与 Agent 自写的记忆分开。指令应当只由用户改，实现时宜放进只读存储。

每次 run 都要为系统提示、工具定义和记忆支付固定开销，因此要用 prompt caching，并按两次 run 的间隔选 TTL（价格倍数以 Prompt caching 文档为准，作者已核对）：

| 两次 run 的间隔 | 缓存情况 | 建议 |
| --- | --- | --- |
| 5 分钟以内 | 默认 5 分钟 TTL 命中，命中后免费续期 | 默认设置即可 |
| 5 分钟到 1 小时 | 5 分钟缓存已失效；1 小时 TTL 写入一次为 2 倍，之后按读取价 | 固定前缀改用 1 小时 TTL |
| 超过 1 小时 | 两档都已过期，每次 run 第一次调用按 1.25 倍重写缓存 | 一次 run 内有两次以上模型调用，缓存仍然划算 |

另外两点容易忽略：缓存按 tools → system → messages 的前缀顺序生效，改动工具定义会让所有层失效；前缀短于最小可缓存长度（Opus 5.5、Sonnet 5.5 为 512 token，较早模型 1,024–4,096 token）时不会缓存，也不报错。Managed Agents 默认始终开启压缩，每次触发会发出 `agent.thread_context_compacted` 事件；需要长期保留的内容要在 run 过程中随时写进记忆，不能依赖可能被压缩的聊天历史。

托管的 memory store 是工作区级文本文档集合，挂到沙箱的 `/mnt/memory/` 下。作者整理的约束包括：单条最大 100 KB（约 2.5 万 token），每个 store 最多 1 万条，每个 session 最多挂 8 个；每次修改生成不可变版本，可按时间点恢复；只能在创建 session 时挂载；默认可读写，也可设为只读。文档提醒：处理不可信输入时，提示注入可能把恶意内容写进可写 store，之后的 session 会把它当作可信记忆，参考资料应挂成只读。

Dreams（研究预览）对应原文的 dreaming：输入一个 memory store 和 1–100 个历史 session，输出一个新 store（合并重复、用最新值替换过时或矛盾条目、提炼规律）。原 store 不会被修改，审阅后再挂到后续 session。dream 是异步任务，耗时从几分钟到几小时，按所选模型的标准 token 价计费。

「已发消息」是四类记忆里唯一找不到官方参考实现的一类，却最影响体验：如果每次定时任务都开新 session，它几乎是防重复提醒的唯一手段。托管教程的做法是维护一份 ledger，记录日期、来源、稳定 ID 和状态，发送前对照。

### Permissions：分类器边界、延迟审批与身份模型

每一次工具调用都要在执行、拦截、等待批准之间三选一。Claude Code auto mode 研究文（2026-03）给出的公开数据是：全流水线在 1 万条真实流量上误报率 0.4%；在 52 个真实越权动作上漏报率 17%。分类器只看用户消息和工具调用，不看 Claude 自己的文字和工具输出；两阶段判定先快过滤、再对标记动作做推理；拦截后作为工具结果回给模型，连续 3 次或累计 20 次拒绝后交给人。对照数据是：手动模式下用户会批准 93% 的确认提示。

Managed Agents 的 permission policies 有 `always_allow`、`always_ask` 和 `auto`。默认内置工具集是 `always_allow`，MCP 工具集是 `always_ask`；`auto` 需要显式开启。文档原话是「auto is not a human checkpoint」：判定安全的调用会在任何人看到之前执行。另一个陷阱是：如果把 webhook 或第三方邮件原文包装成 `user.message` 送进 session，这些外部内容会被当作用户意图，可能让本该拒绝的调用被放行。外部事件应作为数据传入，敏感工具设为 `always_ask`。

哪些动作必须由人审？作者引用 Anthropic 企业安全指南的两条同时满足的标准：动作不可逆，且一次出错的代价高于逐条人审的成本。典型例子是生产数据库迁移、IAM 策略修改与凭证轮换、基础设施定义修改。这类动作应当用固定规则锁住，而不是交给概率性的分类器。

常驻场景里用户可能几小时后才看到确认请求，因此要用 deferred tool call：run 结束，session 停在这次调用中途；答复作为新事件回到 inbox 后再恢复。等待期间 worker 可以处理其他事件。Claude Code 通过 PreToolUse hook 返回 `defer`，限制是只在非交互模式且本轮只有一个工具调用时生效；Managed Agents 则在 `always_ask` 或 `auto` 无法判定时让 session 进入 idle，`stop_reason.type` 为 `requires_action`，用 `user.tool_confirmation` 恢复。两边的沙箱或 session 状态都从创建起保留 30 天。MCP Apps 适合做审批卡片的界面，但协议本身没有定义审批语义，「把答复写回 inbox」仍要自己接。

凭证应留在运行环境之外：Agent 发出不带凭证的请求，代理在出站时注入。落地形态包括 Agent SDK 安全部署指南中的边界外代理、Managed Agents 的 vault（`mcp_oauth`、`static_bearer`、`environment_variable`），以及 Claude Code 沙箱的凭证掩码。作者标出两个已知局限：需要在本地用密钥计算签名的客户端（如 AWS SigV4）会失败，因为本地拿到的是占位符；用密钥换来的新令牌（例如 OAuth client-credentials）会明文回到沙箱，这类交换应在边界外完成后再把结果令牌存进 vault。白名单内的域名仍可能被用来外泄数据。

作者还指出原文与 Anthropic 另一篇身份与访问模型文章之间的张力：前者说「run 持有用户的访问权限」；后者主张自治 Agent 应有自己的身份（Slack app、GitHub App、服务账号），权限按频道分隔、能一键吊销。两种模型对常驻 Agent 都成立，但独立身份更适合多人共用、长期运行的场景。设计时应先决定：这个 Agent 是「用户的分身」，还是「一个有自己账号的同事」。相关产品差异也见 [Agent 的事件触发与定时调度调研](../Agent/Agent%20的事件触发与定时调度调研.md)。

### Outbox：何时正式建，以及发送量怎么落地

一次 run 有三种结束方式：往 outbox 发一条消息、判断这次不必发任何东西、或用 deferred tool call 请求许可或补充信息。原文认为大多数常驻 Agent 用一个直接投递的 send 工具就够了；只有需要控制节奏，或要从投递错误中恢复时，才值得建正式的 outbox（出站表 + dispatcher）。dispatcher 独立重试，不占用 Agent 的 run，合并、限频和免打扰也可由确定性代码执行。

关于发送量，官方 scheduled agent 教程（每日简报示例，2026-10）把「先保持安静」落到了几处具体做法：提示词写明「拿不准就不写」；每条发出前回到来源再确认；发送前按当天标题检查是否已有消息，只有渠道返回成功才更新 ledger 和读取位置，运行记录区分「发送中、已发送、可能已发送」；某个来源读取失败时保留读取位置，并在简报中注明这次没读到，不能当成「今天没有新事」。

在 Managed Agents 上，send 通常做成自定义工具：Agent 发出 `agent.custom_tool_use`，外部系统执行发送后再回传 `user.custom_tool_result`。服务端对同一调用的重复回传会接受但不生效，这只保护 session 一侧，外部副作用仍要自己做幂等。

作者建议把「发不发、发哪几条」做成带标签的 eval 样例，用程序判定准确率和召回率，再用 LLM 评审核对内容；数据里要特意放进「平静的日子」和「数据源读取失败的日子」。作者同时注明：Anthropic 的 eval 设计文章并没有直接讨论主动性或发送量，这是迁移方法；Claude Duet 的发布文也承认，何时发消息的判断「仍在调」。

### 五个原语如何咬合

一次完整唤醒可以看成下面这条环。外部 webhook、用户答复、审批结果和到期的 timer，都应先变成 inbox 里的事件，再由唯一 worker 取走。

```mermaid
flowchart TD
    E[外部事件或到期的 timer] --> I[写入 inbox]
    I --> W[唯一 worker 领取并开始 run]
    W --> R[恢复或新建 session]
    R --> M[读记忆，在权限内行动]
    M --> O{run 如何结束}
    O -->|发送或保持安静| X[outbox / dispatcher]
    O -->|等待批准| D[保存 session 并释放 worker]
    O -->|设置 follow-up| T[写入 timers]
    D --> I
    T --> I
    X --> U[用户收到结果]
    U -->|回复或审批| I
```

解读文用「PR 收到新评论 → 申请合并批准 → 恢复 session 完成合并并汇报 → 设置次日检查 CI 的 follow-up」走完这一圈，并按环节对照了故障由谁兜住：webhook 去重与快速确认靠 inbox；并发和崩溃重试靠单 worker；遗忘和重复提醒靠记忆（尤其是已发消息）；误操作和凭证泄露靠权限与代理；长时间等人靠 deferred tool call；投递失败和过吵靠 outbox；忘了跟进靠 timers。

### 托管方案接管了什么

作者把 Managed Agents 的责任边界画成：托管接管 run、记忆、权限与固定节奏的定时；入口和出口仍要自建。

| 原语 | 托管提供 | 仍需自建 |
| --- | --- | --- |
| Run / session | harness、沙箱、session 日志、故障恢复、压缩 | — |
| Event inbox | 运行中事件排队 | handler、事件表、去重、单 worker |
| Timers | scheduled deployments | follow-up 定时器与 scheduler |
| Memory | memory store（版本、只读）、dreams（研究预览） | 记忆结构设计 |
| Permissions | permission policies、vault | 审批界面 |
| Outbox | — | send 工具、出站表、dispatcher |

可靠性来自 brain 与 hands 分离：session 是存在 harness 和沙箱之外、只追加的事件日志；harness 是无状态循环；沙箱按需创建、可替换。凭证不进沙箱，harness 也不接触凭证。研究文 *Scaling Managed Agents* 称，容器改为按需创建后，首 token 延迟 p50 下降约 60%，p95 下降超过 90%。作者认为，这和五个原语是同一思路在不同层次上的体现：状态放在可重放的日志里，执行单元做成可替换、无状态的。

session 只有 `idle`、`running`、`rescheduling`、`terminated` 四种状态。任务正常完成后回到 idle 而不是 terminated；进入 idle 时由 `stop_reason` 说明原因，例如 `end_turn`、`requires_action`、`budget_reached`。作者整理的关键约束包括：接口仍是 beta（需要 `managed-agents-2026-04-01` 头）；不支持 ZDR 与 HIPAA（Legacy ZDR 下的自托管除外）；沙箱状态从创建起保留 30 天，期间有活动也不延长；每个组织的创建类接口每分钟 300 次、读取类（含事件流）每分钟 1,200 次；预算按公开价格计（模型 token、web search、运行时每小时 0.08 美元），在两次模型请求之间检查，可能超出一次请求的费用，且只能在创建时设置。

### 作者的架构评估与选型

作者认为这套设计的长处在于：把问题归约到 inbox、scheduler、outbox 这些已经验证过的消息系统结构；不必为常驻场景另造一套模型框架；每个原语都有可独立测试的不变量；自建与托管共用同一套词汇，责任边界清楚。

文章没有说透、需要自行补上的地方，作者汇总如下：

| 问题 | 说明 | 建议 |
| --- | --- | --- |
| 副作用幂等 | inbox 是至少一次语义，worker 崩溃后 run 会重放 | 发送、合并、写工单前按稳定 ID 检查 |
| 托管 schedule 双入口 | scheduled deployment 绕过 inbox，单 worker 保证可能失效 | 定时只往 inbox 写事件，或按用户加锁 |
| Webhook 语义 | 最多 3 次、不保序、会静默丢弃 | webhook 只唤醒，状态以 API 对账为准 |
| 「已发消息」记忆 | 四类记忆里唯一没有官方参考实现的一类 | 参考教程的 ledger 设计 |
| 缓存与 run 间隔 | 原文建议用缓存，但没提间隔超过 TTL 时如何失效 | 按间隔选 TTL |
| 可写记忆的注入风险 | 处理外部内容的 run 写记忆，会把注入带给后续所有 run | 参考资料挂只读；写入前过滤 |
| 分类器不等于人审 | auto mode 在真实越权动作上漏报 17% | 不可逆且高代价的动作固定走人审 |
| 身份模型 | 「run 持有用户权限」与「Agent 独立身份」有张力 | 多人共用、长期运行时考虑独立身份 |
| 成本口径 | 78% 与 40% 来自不同口径 | 按自己的负载测「每完成一件事的成本」 |

在自建、托管还是混合的问题上，作者根据原文与官方文档整理了一条选型路径（明确不是原文内容）。核心判断有四个：数据能否交给托管服务；触发是否以固定节奏为主；是否需要跨 run 的对话或跟进；是否需要深度定制调度与权限。原图未随正文一并保存，具体分支以原文配图为准。

## 我的理解与疑问

以下为整理者对照解读文与仓库已有笔记后的阅读笔记，不是笔记库主人已确认的个人观点。

解读文和 [常驻 Agent 的架构与可靠执行](常驻%20Agent%20的架构与可靠执行.md) 从不同角度汇合到几条相近的工程判断：inbox 只能保证至少一次投递，外部副作用必须另外做幂等；任务是否完成、是否已通知、外部动作是否成功，不宜只写在给模型看的记忆里；主动检查和通知用户应分开决策。已有笔记把这些写成任务正式状态、`action_id` 与验收场景；解读文则更多从官方教程的 ledger、托管接口语义和分类器公开数据来支撑。两篇一起读，比单独看其中一篇更完整。

「外层 workflow、内层 agent」是一个有用的收束。它解释了为什么五个原语看起来像消息系统而不是模型框架，也提醒：评测常驻 Agent 时，既要测模型判断，也要测外层代码在重放、双入口、迟到批准和数据源失败时的行为。

作者关于 scheduled deployment 与自建 inbox 双入口的推断，依据是文档写明的「到点直接创建 session」。逻辑上说得通，但原文和公开文档是否已给出官方混用指南，本笔记未再核实；若采用混合方案，这一条值得当作待验证的设计风险，而不是已证实的缺陷。身份模型上的张力同样需要产品先站队：「用户的分身」和「有自己账号的同事」会导向不同的凭证、吊销和审计设计。[Agent 的事件触发与定时调度调研](../Agent/Agent%20的事件触发与定时调度调研.md) 把「以谁的身份运行」列为四个产品决策之一，可以对照。

待核实或需要跟进的问题：

- 解读文核对过的接口限制、计费和分类器指标（尤其是 2026-03 研究文中的 17% 漏报率）在当前文档中是否仍然成立。
- 「已发消息」是否仍无官方一等实现；Dreams 是否仍是研究预览。
- 混合使用 scheduled deployment 与自建 inbox 时，官方是否补充了并发与锁的建议。
- 已有笔记里尚未关闭的问题仍然适用：并发隔离按用户、任务还是共享资源划分；任务状态、记忆和 outbox 分处不同存储时如何提交与恢复；怎样衡量无价值通知比例，以及长期指令如何更新和淘汰。

## 关联笔记

- [常驻 Agent 的架构与可靠执行](常驻%20Agent%20的架构与可靠执行.md)：同一篇 Anthropic 原文的阅读笔记，以及任务恢复、幂等、权限和通知的设计建议。
- [持久运行与个人 Agent 的设计实现](../Agent/持久运行与个人%20Agent%20的设计实现.md)：多产品对照与综合设计建议。
- [Agent 的事件触发与定时调度调研](../Agent/Agent%20的事件触发与定时调度调研.md)：启动时机、运行身份、会话路由和恢复语义。
- [Agent 长期记忆的设计与实现调研](../Agent/Agent%20长期记忆的设计与实现调研.md)：写入、召回、作用域与遗忘机制。
- [Claude 如何通过做梦整理跨会话记忆](../Agent/Claude%20如何通过做梦整理跨会话记忆.md)：dreaming 如何对照原始记录修订长期笔记。
- [MCP 协议](../Agent/MCP%20协议.md)：文中提到用 MCP Apps 做审批界面，协议本身不定义审批语义。

[阅读索引](README.md) · [Agent 专题](../Agent/README.md)
