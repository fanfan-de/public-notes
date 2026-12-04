---
title: MCP 协议
date: 2026-12-03
tags:
  - agent
  - mcp
  - protocol
---

# MCP 协议

Model Context Protocol（MCP，模型上下文协议）是一套开放协议，用来把 AI 应用接到外部数据源、工具和工作流。官方把它类比为 AI 应用的 USB-C：设备之间不再各自发明接口，而是共用一种标准连接方式。协议设计也借鉴了 Language Server Protocol（LSP）的思路——LSP 让编辑器以统一方式接入各种语言服务，MCP 则让 AI 应用以统一方式接入上下文与工具。[协议是什么](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) · [规范概述](https://modelcontextprotocol.io/specification/2026-07-28)

本文依据官方文档与规范整理，核对该规范的日期为 **2026-12-03（亚洲/上海）**。当时的当前协议版本是 **`2026-07-28`**，状态为 Current：可以正式使用，并可能继续接收向后兼容的修订。此前的修订（如 `2025-11-25` 及更早版本）仍可作为 Final 规范查阅，但其中不少机制已被替换或标为弃用。下文如无另外标明，均指 `2026-07-28`。[版本说明](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning) · [相对上一版的变更](https://modelcontextprotocol.io/specification/2026-07-28/changelog)

## 想回答的问题

MCP 要解决什么问题，为什么不只在每个应用里自定义一套工具接口？Host、Client、Server 如何分工，消息怎样在 stdio 或 HTTP 上传输？能力如何发现、协商和调用？规范对授权、安全与信任边界有哪些明确要求？什么场景适合采用 MCP，什么情况不必用，或需要额外注意。

## 核心解释

### 用白话理解协议约定

MCP 是 Client 和 Server 共同遵守的通信约定。规范用自然语言规定双方什么时候发消息、收到后要做什么，并用类型定义描述消息字段。读规范时，`MUST` 表示必须遵守，`SHOULD` 表示通常应遵守，有充分理由时可以偏离，`MAY` 表示可以自行选择。[基础协议](https://modelcontextprotocol.io/specification/2026-07-28/basic) · [消息类型参考](https://modelcontextprotocol.io/specification/2026-07-28/schema)

1. **双方使用兼容的传输方式和统一的消息格式。** Client 用 JSON-RPC 2.0 发送带请求编号、方法名和必要参数的请求。Server 用对应的编号返回结果或协议错误。标准传输包括本地进程的 `stdio` 和远程服务常用的 Streamable HTTP。[基础协议](https://modelcontextprotocol.io/specification/2026-07-28/basic) · [传输规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)
2. **Server 必须能回答「你支持什么」，Client 可以决定是否先问。** 在 `2026-07-28` 版中，Client 在每次请求中声明协议版本和该请求可用的 Client 能力。Server 必须实现 `server/discover`，用它报告支持的版本和能力。Client 可以先发现，也可以直接发已知的业务请求。`2025-11-25` 及更早版本通过 `initialize` 握手交换版本与能力。[新版版本约定](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) · [旧版握手](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)
3. **功能可选，选了就要兑现对应的协议。** Server 可以按需提供工具、资源或提示模板。选择提供工具时，就必须声明 `tools` 能力，响应 `tools/list` 并按 `tools/call` 的约定处理调用。Client 也可以声明可选能力，比如支持在调用过程中向用户收集补充信息。[工具规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) · [补充输入规范](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)

以天气工具为例。Client 用 `tools/list` 问「有哪些工具？」，Server 回答「有 `get_weather`，它需要一个字符串参数 `city`」，并在 `inputSchema` 中给出这项参数约定。Client 随后用 `tools/call` 请求「调用 `get_weather`，`city` 填杭州」，Server 查询天气后按规定的格式返回结果。**MCP 规定如何列出和调用工具，Server 定义具体工具的名称、参数和业务行为。** Client 因此可以在运行时才认识这个工具，再按它给出的参数规则调用。[工具发现与调用](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

### 它要解决的问题

官方把 MCP 的范围限定为**上下文交换协议**。它标准化三件事：如何向模型提供上下文，如何向 AI 系统暴露工具与能力，以及如何把这些集成组合成可组合的工作流。规范明确指出：MCP 不规定 AI 应用如何调用语言模型，也不规定主机如何管理拿到的上下文。[规范概述](https://modelcontextprotocol.io/specification/2026-07-28) · [架构说明](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)

在没有共享协议时，每个 AI 应用往往会自己定义工具列表、调用格式和鉴权方式；每个数据系统或内部服务也要为 Cursor、Claude Desktop、VS Code 等主机分别做适配。MCP 把发现、调用、资源读取和提示词模板放到同一套 JSON-RPC 消息里，使得一份 Server 实现可以被多个 Host 复用，一份 Client 实现也可以接入多种 Server。这是官方“一次构建、多处集成”的目标，也是对“为什么还要多一层协议”的直接回答。[协议是什么](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)

> 解读：若应用与外部系统是一对一、接口不会被其他 Host 复用，也不需要加入现有 MCP 生态，直接使用该系统已有的 API 往往更简单。MCP 的价值主要出现在需要互通、组合多个数据源，或希望被已有 MCP 客户端直接使用的时候。

### 角色与架构

MCP 采用 **Host–Client–Server** 结构。三者职责不同，不能混为一谈：[架构规范](https://modelcontextprotocol.io/specification/2026-07-28/architecture)

- **Host** 是用户面对的 AI 应用，例如 VS Code、Claude Desktop 或 Claude Code。它创建并管理多个 Client，决定能否连接、如何征求用户同意，并把来自不同 Server 的上下文汇总后交给模型。
- **Client** 是 Host 内部的协议组件。每个 Client **只连接一个 Server**，在每条请求上附带协议版本与自身能力，转发消息，并维护订阅。
- **Server** 是提供上下文与能力的程序。它可以是本机进程，也可以是远程服务。Server 通过工具、资源和提示词等原语对外暴露能力；需要向用户补问信息时，不会另开一条 Server 发起的 JSON-RPC 请求，而是在对原请求的回复里使用 `InputRequiredResult`。

本地 Server 常用 stdio，通常服务单个 Client；远程 Server 常用 Streamable HTTP，通常同时服务多个 Client。例如，Host 可以一边通过 stdio 启动本机文件系统 Server，一边通过 HTTP 连接远程的 Sentry Server。所谓“MCP Server”指的是提供上下文的那套程序，与它运行在哪台机器无关。[架构概述](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)

架构上还有一条明确的隔离原则：**Server 不应读到完整对话，也不应“看到”其他 Server**。完整会话历史留在 Host；各 Server 只获得完成当前请求所需的上下文；跨 Server 的组合由 Host 控制。[架构规范](https://modelcontextprotocol.io/specification/2026-07-28/architecture)

```mermaid
flowchart LR
  subgraph host [MCP Host]
    C1[Client 1]
    C2[Client 2]
    C3[Client 3]
  end
  S1[本地 Server / stdio]
  S2[远程 Server / HTTP]
  C1 --- S1
  C2 --- S2
  C3 --- S2
```

协议本身分成两层。**数据层**规定 JSON-RPC 消息、版本与能力发现，以及工具、资源、提示词和通知等原语；**传输层**只规定消息如何装帧、投递、取消和结束。传输是绑定（binding），不改变消息含义。官方还提供 SDK、Inspector 等开发工具和若干参考 Server，但这些是生态项目，不是协议本文。[架构概述](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) · [传输总览](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)

### 传输：stdio 与 Streamable HTTP

`2026-07-28` 的标准传输有两种，也可以自行实现自定义传输。[传输总览](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)

**stdio**：Client 把 Server 拉起为子进程，双方用进程的标准流交换**一行一条**、UTF-8 编码的 JSON-RPC 消息；消息里不得内嵌换行。Server 只允许把合法 MCP 消息写到 `stdout`，日志等可写到 `stderr`。Client 不应把 `stderr` 自动当成错误。取消进行中的请求时，Client 发送 `notifications/cancelled`。这种按行分隔的帧格式，也可以用在 Unix 域套接字或 TCP 等可靠双向字节流上；自定义传输若走这类通道，规范建议复用同一套帧，只把进程生命周期相关的规则换成对应通道的等价物。[stdio 传输](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)

**Streamable HTTP**：Server 作为可独立运行的进程，对外提供**一个**接受 POST 的 MCP 端点。Client 把每一条 JSON-RPC 请求或通知作为一次 HTTP POST 发出；Server 以单个 JSON 对象，或以**仅属于该请求**的 SSE（Server-Sent Events）流作答。SSE 流上可以先推与该请求相关的通知（如进度），再给出最终响应。取消的方式是关闭该响应流，不再发送 `notifications/cancelled`。Client 的 `Accept` 头需同时声明 `application/json` 和 `text/event-stream`。POST 还要携带规范要求的请求头（包括 `MCP-Protocol-Version`、`Mcp-Method`，以及适用时的 `Mcp-Name`）。[Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)

这一修订里，Streamable HTTP **不再使用协议级会话**（已去掉 `Mcp-Session-Id`），也去掉了原来的 HTTP GET 流，以及 SSE 的断线续传与重投（`Last-Event-ID`）。响应流一旦中断，进行中的请求即丢失，Client 必须以**新的请求 ID** 重新发出。早期协议里的 **HTTP+SSE 传输**（`2024-11-05`）自 `2025-03-26` 起已被替代，并在本修订中按特性生命周期标为 Deprecated，新实现不应再采用。[变更说明](https://modelcontextprotocol.io/specification/2026-07-28/changelog) · [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)

### 无会话之后，请求怎样自己携带上下文

`2026-07-28` 把协议核心改成**无状态、请求自包含**。以前版本用 `initialize` / `notifications/initialized` 握手建立连接级会话；这一修订删除了该握手。每条请求都在 `_meta` 中携带：

- `io.modelcontextprotocol/protocolVersion`：本次请求使用的协议版本
- `io.modelcontextprotocol/clientCapabilities`：本次请求声明的 Client 能力
- `io.modelcontextprotocol/clientInfo`：Client 身份（规范写的是 SHOULD）

Server 宜在结果的 `_meta` 里回送 `io.modelcontextprotocol/serverInfo`。版本不匹配时，Server 返回 `UnsupportedProtocolVersionError`（错误码 `-32022`）。[变更说明](https://modelcontextprotocol.io/specification/2026-07-28/changelog) · [版本协商](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning)

Server **必须**实现 `server/discover`，用于一次性公布所支持的协议版本、能力和身份。Client **可以**先调用它再发其他请求，也可以直接发业务请求，遇到版本错误再改试。在 stdio 上，它还被用作与旧版握手协议互通时的探测手段。发现结果以及 `tools/list`、`resources/list`、`prompts/list` 等列表类结果带有 `ttlMs` 和 `cacheScope`（`public` 或 `private`），作为缓存新鲜度与共享缓存范围的提示。[Discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover)

需要跨多次调用保存状态时（购物车、打开的浏览器上下文、数据库事务等），不能再依赖“这一条连接上的隐式会话”。规范建议 Server 在某次工具结果里返回显式 handle，并在后续调用的普通参数里带回该 handle。对已鉴权的 Server，handle 是名称而不是能力凭证，每次调用仍要校验调用者权限。[工具中的跨调用状态](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

### 消息以 JSON-RPC 2.0 为基础

Client 与 Server 之间的消息必须遵循 [JSON-RPC 2.0](https://www.jsonrpc.org/specification)。规范在此之上补充了若干约束：[基础协议](https://modelcontextprotocol.io/specification/2026-07-28/basic)

- **请求**由 Client 发给 Server，必须带字符串或整数 ID，且 ID 不得为 `null`，也不得与尚未收到响应的其他请求重复。
- **结果**必须带与请求相同的 ID，并包含 `resultType`。`"complete"` 表示最终结果；`"input_required"` 表示还要补信息。扩展可以增加新的 `resultType`，但必须通过能力声明。遇到旧版 Server 省略该字段时，Client 必须按 `"complete"` 处理。
- **错误**使用 JSON-RPC 错误对象。规范把 `-32020` 到 `-32099` 保留给 MCP 自身，`-32000` 到 `-32019` 仍留给实现自定义（既有 SDK 用法被保留）。
- **通知**没有 ID，也不期望响应。

在当前规范的消息方向里，**Server 不再发起 JSON-RPC 请求，Client 也不发送 JSON-RPC 响应**。以前由 Server 主动发出的 `roots/list`、`sampling/createMessage`、`elicitation/create` 等，改为 Multi Round-Trip Requests（MRTR，多轮往返请求）：Server 先返回 `InputRequiredResult`，在 `inputRequests` 里说明还需要什么；Client 向用户或 Host 收集信息后，**用新的请求 ID 重试原来的方法**，并附上 `inputResponses` 以及 Server 给出的 `requestState`。[变更说明](https://modelcontextprotocol.io/specification/2026-07-28/changelog) · [基础协议](https://modelcontextprotocol.io/specification/2026-07-28/basic)

列表变化、资源更新这类**跨请求**的变更通知，不再走 HTTP GET，也不再使用已删除的 `resources/subscribe` / `resources/unsubscribe`。Client 打开一条 `subscriptions/listen` 长响应流，并声明关心的类型（如 `toolsListChanged`、`promptsListChanged`、`resourcesListChanged`、`resourceSubscriptions`）。Server 确认后，在通知的 `_meta` 里带上 `io.modelcontextprotocol/subscriptionId`。进度（`notifications/progress`）和日志消息（`notifications/message`）仍附在**引发它们的那条请求**的响应流上，不进入订阅流。日志级别改为在请求 `_meta` 的 `io.modelcontextprotocol/logLevel` 中按次声明；请求未带该字段时，Server 不得对它发送 `notifications/message`。`ping`、`logging/setLevel` 和 `notifications/roots/list_changed` 已从本修订中移除。[变更说明](https://modelcontextprotocol.io/specification/2026-07-28/changelog)

```mermaid
sequenceDiagram
  participant Host
  participant Client
  participant Server
  Client->>Server: server/discover
  Server-->>Client: 支持的版本与能力
  Client->>Server: tools/call（_meta 中带版本和能力）
  Server-->>Client: InputRequiredResult
  Client->>Host: 请用户补充信息
  Host-->>Client: 用户答复
  Client->>Server: 重试 tools/call（附 inputResponses）
  Server-->>Client: resultType 为 complete
```

### 主要能力：工具、资源、提示词与询问

Server 可以按需提供三类核心能力，并在 `server/discover` 中声明。Client 当前向 Server 提供的主要能力是 **elicitation**（询问用户）。根目录列表（Roots）和采样（Sampling）仍在规范中，但自 `2026-07-28` 起已弃用，新实现不应再添加。[规范概述](https://modelcontextprotocol.io/specification/2026-07-28) · [Client 概念](https://modelcontextprotocol.io/docs/2026-07-28/learn/client-concepts)

**工具（Tools）**面向模型：由模型根据用户任务决定何时调用，用于查询、写入或触发外部动作。主要方法是 `tools/list` 和 `tools/call`。每个工具有唯一 `name`，并用 JSON Schema 描述输入（`inputSchema`）和可选的输出（`outputSchema`）。列表结果宜使用稳定顺序，便于 Client 缓存，也有利于把工具定义放进模型上下文时命中提示缓存。工具调用有两类错误：协议错误（未知工具、请求不合 schema 等）以 JSON-RPC 错误返回；工具执行或业务错误则在结果里设 `isError: true`，便于模型根据反馈调整后重试。规范建议工具调用保留人工确认：Host 应让用户看清将要暴露和调用的工具，并能够拒绝。[工具规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) · [Server 概念](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts)

**资源（Resources）**面向应用：提供只读上下文，例如文件内容、数据库 schema 或文档。每条资源用 URI 标识。主要方法是 `resources/list`、`resources/read`，以及用 URI 模板描述参数化资源的 `resources/templates/list`。资源能力还可以声明 `listChanged` 和 `subscribe`。后者表示 Client 可在 `subscriptions/listen` 中关注特定资源，并接收 `notifications/resources/updated`。资源不存在时，当前规范要求返回 `-32602`（Invalid Params）；为兼容旧实现，Client 仍宜接受过去使用的 `-32002`。[资源规范](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)

**提示词（Prompts）**面向用户：Server 提供可发现的消息模板，通常由用户在界面中显式选择（例如斜杠命令），而不是由模型自行触发。主要方法是 `prompts/list` 和 `prompts/get`。提示词可以带参数，返回的消息里可以嵌入文本、图像、音频，或资源链接与内嵌资源。[提示词规范](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts)

谁来“做决定”，是这三类能力最需要记住的差别：工具默认由模型选择，资源默认由应用决定如何纳入上下文，提示词默认由用户挑选。规范并不强制某种 UI，但这一分工帮助避免把只读资料做成可执行工具，或把应经用户确认的模板交给模型自行触发。[Server 概念](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts)

**Elicitation** 让 Server 在处理请求的中途向用户补问信息，走 MRTR。它有两种模式：

- **表单模式（form）**：Client 按 Server 给出的 schema 收集结构化输入。空对象 `{}` 的 elicitation 能力只表示支持表单模式。
- **URL 模式（url）**：Server 给出一个供用户打开的 URL，交互在 Client 之外完成，敏感数据不经过 Client。规范要求：密码、API 密钥、访问令牌、支付凭证等敏感信息不得用表单模式收集，应走 URL 模式；Client 在打开 URL 前要展示完整地址并取得明确同意，且不得自动抓取该 URL。

用户可以对询问选择接受、拒绝或取消（`accept` / `decline` / `cancel`）。[Client 概念](https://modelcontextprotocol.io/docs/2026-07-28/learn/client-concepts)

此外还有一批横切工具：进度跟踪、取消、订阅、补全（completion）、分页、缓存和错误报告。Tasks（长时间异步任务）、Skills over MCP、MCP Apps（在对话中渲染交互界面）等被放在**可选扩展**里，必须双方都声明支持才能使用，不属于核心协议的必选能力。[规范概述](https://modelcontextprotocol.io/specification/2026-07-28)

### 授权、安全与信任边界

规范把安全原则写成三条，并强调协议本身无法在消息格式上强制执行它们，需要 Host 与实现者落到产品里：[规范中的安全原则](https://modelcontextprotocol.io/specification/2026-07-28)

1. **用户同意与控制**。用户应明确了解并同意数据访问与操作，且保持对“分享什么、执行什么”的控制；实现者应提供可审查、可授权的界面。
2. **数据隐私**。Host 在向 Server 暴露用户数据之前必须取得明确同意；未经同意不得把资源数据转送别处；用户数据应配有适当的访问控制。
3. **工具安全**。工具意味着任意代码执行路径。工具的描述与 **annotations（行为注解）在不可信时必须被当成不可信输入**，除非来自受信任的 Server。Host 在调用任何工具前必须取得明确同意，并让用户理解该工具会做什么。[工具规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

信任边界与架构原则是对齐的：完整对话和跨 Server 的视野留在 Host；每个 Server 只看到必要上下文。工具注解、图标 URI、提示词内容等来自 Server 的元数据，规范都要求按不可信输入处理（例如图标只接受 HTTPS 或 `data:` URI，不带凭证抓取，并防范恶意方案和过大图像）。[基础协议中的图标要求](https://modelcontextprotocol.io/specification/2026-07-28/basic)

**传输层授权是可选的。** 当实现选择支持时：[授权规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)

- 使用 HTTP 类传输的实现，应遵循该授权规范，以 **OAuth 2.1** 为基础。受保护的 MCP Server 扮演资源服务器，只校验、不签发访问令牌；MCP Client 扮演 OAuth 客户端，代表资源所有者访问；授权服务器负责认证用户并签发令牌，可以与 MCP Server 部署在一起，也可以独立。
- 使用 **stdio** 的实现**不应**走这套 OAuth HTTP 流程，而应从环境中读取凭证。
- 其他自定义传输必须遵循该传输既有的安全实践。

HTTP 授权的典型步骤是：Client 在无令牌或令牌无效时收到 `401 Unauthorized`，并依据 `WWW-Authenticate` 或已知的 Protected Resource Metadata（RFC 9728）发现授权服务器；再拉取授权服务器元数据（RFC 8414 或 OpenID Connect Discovery）；Client 以预注册标识或 Client ID Metadata Documents 表明身份；随后用带 **PKCE** 和 **resource** 参数（RFC 8707，指向该 MCP Server 的规范 URI）的授权码流程取得令牌；若授权响应带有 `iss`，Client 必须先校验再兑换授权码（RFC 9207）；之后在每次 HTTP 请求的 `Authorization: Bearer` 头中携带令牌，且不得把令牌放进 URL 查询串。Server 必须校验令牌是签发给**自己**的，受众不匹配或令牌无效时应返回 `401`。Client 不得把其他授权服务器签发的令牌送给该 MCP Server。[授权规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) · [授权导览](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/authorization)

在客户端注册方式上，规范建议优先使用 **Client ID Metadata Documents**（以 HTTPS URL 作为 Client ID）；**OAuth 2.0 Dynamic Client Registration（RFC 7591）已弃用**，仅为兼容尚未支持前者的授权服务器而保留。[授权规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) · [变更说明](https://modelcontextprotocol.io/specification/2026-07-28/changelog)

官方《Security Best Practices》还讨论了实现中需要单独防范的问题，包括代理场景下的 Confused Deputy、令牌透传（Token Passthrough）、SSRF、跨调用状态 handle 被冒用、本地 MCP Server 被攻破后的数据外带与提权、OAuth 授权 URL 校验、stdio 代理场景、Mix-Up，以及范围最小化等。这些是规范配套的安全考虑，不是协议消息的一部分；实现授权流或对外暴露 Server 时应以该文档和授权规范为准，而不是只依赖“已经接上了 OAuth”。[安全实践](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)

```mermaid
sequenceDiagram
  participant Client
  participant Server
  participant Auth as 授权服务器
  participant User as 用户浏览器
  Client->>Server: 无令牌的请求
  Server-->>Client: 401 与资源元数据
  Client->>User: 打开授权页（含 PKCE）
  User-->>Client: 授权码
  Client->>Auth: 兑换访问令牌
  Auth-->>Client: 访问令牌
  Client->>Server: 带 Bearer 令牌的请求
  Server-->>Client: MCP 响应
```

上图仅描述 HTTP 传输上的授权轮次，省略了元数据发现等细节；stdio 不使用这一流程。

### 典型使用方式

常见用法可以分成三条路径，它们可以同时出现在同一个 Host 里。[架构概述](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) · [Server 概念](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts)

1. **连接本机能力**：Host 用 stdio 启动文件系统、仓库或本地数据库 Server，把目录、文件或查询结果作为资源或工具暴露给当前任务。凭证放在环境或本机配置中，而不是走浏览器 OAuth。
2. **连接远程服务**：Host 用 Streamable HTTP 访问由服务方托管的 Server（官方示例之一是 Sentry）。若该 Server 保护用户数据，则按 OAuth 2.1 让用户授权后再调用。
3. **在一次任务中组合多个 Server**：例如旅行规划里，日历 Server 提供空闲时间，旅行 Server 提供历史偏好和预订工具，天气 Server 提供预报；Host 把各 Server 的工具同时交给模型，必要时用提示词引导步骤，并在预订等写操作上做确认。Server 若还缺座位偏好或确认信息，可通过 elicitation 暂停并补问。

扩展（Tasks、Skills、MCP Apps 等）只有在双方都声明支持时才应启用。[规范概述](https://modelcontextprotocol.io/specification/2026-07-28)

### 官方 Client 与 Server SDK

官方 SDK 把协议约定实现成可复用的代码。Client SDK 负责发起发现、列表和调用请求，并解析响应。Server SDK 负责接收请求、按方法分发并封装响应。Host 决定如何把工具交给模型，Server 开发者实现工具的业务逻辑。官方 SDK 目录收录 TypeScript、Python、C#、Go、Rust、Java 等实现，各 SDK 有自己的协议版本支持进度。[官方 SDK 目录](https://modelcontextprotocol.io/docs/2026-07-28/sdk) · [架构规范](https://modelcontextprotocol.io/specification/2026-07-28/architecture)

- **TypeScript v2** 的 Client 包是 `@modelcontextprotocol/client`，入口类是 `Client`。Server 包是 `@modelcontextprotocol/server`，入口类是 `McpServer`。v1 把两端放在同一个 `@modelcontextprotocol/sdk` 包中。[TypeScript SDK](https://ts.sdk.modelcontextprotocol.io/v2/) · [v1 服务端文档](https://ts.sdk.modelcontextprotocol.io/server)
- **Python v2** 的 `mcp` 包含两端，入口分别是 `mcp.Client` 和 `mcp.server.MCPServer`。v1 示例中常见的服务端高层类名是 `FastMCP`。[Python SDK](https://py.sdk.modelcontextprotocol.io/v2/) · [Python SDK 迁移说明](https://py.sdk.modelcontextprotocol.io/v2/migration/)

官方还维护可运行的参考 Server。Filesystem 把文件和目录操作注册为工具，Everything 同时演示工具、资源和提示模板。MCP Inspector 可以连接 Server，查看和调用其工具。[Filesystem 源码](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) · [Everything 源码](https://github.com/modelcontextprotocol/servers/tree/main/src/everything) · [MCP Inspector](https://github.com/modelcontextprotocol/inspector)

### 模型如何按需选用 MCP 服务

Client 通过 MCP 取得工具定义和结果。Host 决定把哪些定义交给模型、何时提供服务说明，以及把模型的工具调用路由到哪个 Client。Host 可以预先注册已授权的工具，也可以先提供简短目录，在模型选中服务后按需提供工具定义。工具较多时，后者可以减少初始上下文的占用。 [MCP 架构](https://modelcontextprotocol.io/specification/2026-07-28/architecture) · [Client 最佳实践](https://modelcontextprotocol.io/docs/2026-07-28/develop/clients/client-best-practices)

服务简介和使用说明有两个来源。可选的 `serverInfo.description` 是服务自报的简介，Host 也可以使用连接配置中的简介。`server/discover` 可返回 `instructions`，帮助模型理解怎样使用这个服务。Agent Skills 的 `name` 和 `description` 是发现阶段加载的必填元数据。MCP Host 可以借鉴这个顺序，决定何时给模型简介、使用说明和工具定义。 [MCP Schema](https://modelcontextprotocol.io/specification/2026-07-28/schema#implementation) · [`DiscoverResult`](https://modelcontextprotocol.io/specification/2026-07-28/schema#discoverresult) · [Agent Skills 的渐进披露](https://agentskills.io/specification#progressive-disclosure)

下面是一种按需发现的设计。假设文档服务 `docs` 和问题跟踪服务 `issues` 都提供 `search`。初始目录为每项服务提供 Host 管理的 `id`、名称和简介。模型通过简介选中 `docs`，Host 向该服务请求 `tools/list`，再将相关工具的描述和 `inputSchema` 交给模型。模型带同一个服务 `id` 调用 `search`，Host 向对应 Server 发出 `tools/call`。 [MCP 工具规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

```mermaid
sequenceDiagram
  participant Model as 模型
  participant Host as Host（经 MCP Client）
  participant Server as 文档 MCP Server
  Host->>Model: 提供服务目录（ID、名称、简介）
  Model->>Host: 查看 docs 的工具
  Host->>Server: tools/list
  Server-->>Host: 返回工具定义
  Host-->>Model: 提供相关工具定义
  Model->>Host: 调用 docs 的 search（附参数）
  Host->>Server: tools/call
  Server-->>Host: 返回工具结果
  Host-->>Model: 交付本次调用结果
```

服务目录 `id` 由 Host 分配，用来定位已配置的服务。JSON-RPC 消息里的 `id` 用来关联单次请求和响应。Host 根据目录条目和当前调用权限解析端点及已授权账号，因此两个用户可以选中同一个服务条目，并各自使用自己的账号连接。对模型而言，`服务 ID + 工具名` 足以区分来自不同 Server 的同名工具。 [MCP 基础协议](https://modelcontextprotocol.io/specification/2026-07-28/basic) · [MCP 授权规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)

## 适用范围与局限

**较适合使用 MCP 的情况**（综合官方定位，后两句是解读）：

- 希望一份工具或数据集成被多种 AI 应用复用，或希望应用接入已经存在的 MCP Server 生态。[协议是什么](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)
- 需要同时提供“模型可调用的动作”“应用可选取的只读上下文”和“用户可点选的提示词模板”，并希望用同一套发现、调用和订阅机制。
- 解读：Host 需要把多个来源的能力组合到同一次对话里，同时又要保持 Server 之间的隔离和用户对调用的确认。

**协议明确的边界与限制**：

- MCP 只规定上下文如何交换，不规定模型选型、提示词拼装、会话存储或 Agent 调度。[架构概述](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
- 授权是可选的；即使启用 OAuth，Server 仍要在每次调用时做自己的对象级授权，令牌里出现某个 scope 并不自动等于“这个 handle 或这条资源可以被操作”。[授权规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) · [工具中的跨调用状态](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- 当前版本取消了协议级会话。依赖“连上之后服务端记得上一步”的设计需要改成显式 handle，或把状态放到外部存储。
- Roots、Sampling、Logging 以及旧的 HTTP+SSE 传输已经弃用。弃用特性在生命周期政策下至少保留十二个月（加速移除情形最短九十天）才会进入可被删除的窗口；新实现应使用规范给出的替代途径：目录和文件改经工具参数、资源 URI 或 Server 配置传递；模型补全改与模型提供方 API 直接集成；日志改写 `stderr`（stdio）或使用 OpenTelemetry。[变更说明](https://modelcontextprotocol.io/specification/2026-07-28/changelog) · [特性生命周期](https://modelcontextprotocol.io/community/feature-lifecycle)
- 规范仍在演进。`2026-07-28` 是 Current，不是冻结的 Final；与 `2025-11-25` 及更早的握手式修订并存，互操作需要按官方的向后兼容说明处理。

**解读与待验证**：

- 解读：若集成对象只有一个内部系统、不会对其他 Host 开放，也不需要 MCP 的资源/提示词/订阅模型，维持现有专用 API 通常更直接，不必仅仅为了“使用协议”而包一层。
- 解读：stdio 把 Server 变成本机进程，能力更强，攻击面也更大。官方安全文档把本地 Server 被攻破后的数据外带和提权列为需要单独考虑的风险；本机是否运行某个 Server、给予什么文件系统或网络权限，是 Host 和用户的产品决策，不是协议自动保证的安全属性。[安全实践](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
- 待验证：各 Host、官方 SDK 和第三方 Server 对 `2026-07-28` 的实现进度并不一致。接入前应核对该实现声明支持的协议版本，以及它是否仍在使用 `initialize` 握手、协议级会话或已弃用的传输。本文不记录具体产品在某一天的兼容矩阵。

## 参考与关联

下列链接均按 **2026-12-03（亚洲/上海）** 核对，以当时的当前规范 `2026-07-28` 为准：

- [MCP 官方文档](https://modelcontextprotocol.io/)
- [当前规范 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
- [规范仓库](https://github.com/modelcontextprotocol/modelcontextprotocol)
- [版本说明](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning) · [变更说明](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [架构规范](https://modelcontextprotocol.io/specification/2026-07-28/architecture) · [架构概述](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
- [传输](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports) · [stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio) · [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- [基础协议](https://modelcontextprotocol.io/specification/2026-07-28/basic) · [Discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover)
- [工具](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) · [资源](https://modelcontextprotocol.io/specification/2026-07-28/server/resources) · [提示词](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts)
- [Client 概念](https://modelcontextprotocol.io/docs/2026-07-28/learn/client-concepts) · [Server 概念](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts)
- [授权规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) · [授权导览](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/authorization)
- [Security Best Practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
- [2026-07-28 发布说明](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- [JSON-RPC 2.0](https://www.jsonrpc.org/specification)

仓库内相关笔记：

- [Agent 专题](README.md)
- [Agent 长期记忆的设计与实现调研](Agent%20长期记忆的设计与实现调研.md) 中提到 DeepSeek Harness 可通过 MCP 接入外部记忆服务。
- [持久运行与个人 Agent 的设计实现](持久运行与个人%20Agent%20的设计实现.md)
- [Anybox 的逻辑架构、代码组织与运行时架构](../Anybox/Anybox%20的逻辑架构、代码组织与运行时架构.md) 记录 Claude Agent 路径上的 MCP 交互。
- [Anybox Harness 运行时架构](../Anybox/Anybox%20Harness%20运行时架构.md) 说明其当前环境装配不使用 MCP。
