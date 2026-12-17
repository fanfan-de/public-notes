---
title: 什么是 SSE
date: 2026-12-17
tags:
  - 网络
  - 实时通信
  - sse
---

# 什么是 SSE

视频渲染要等几分钟，网页怎样才能在进度变化时马上更新？可以让浏览器先发一次请求，服务端保持这次 HTTP 响应打开，每有新进度就写入一条事件。**SSE（Server-Sent Events，服务器发送事件）让服务端沿同一个 HTTP 响应持续推送文本事件。**

W3C 在 2009 年 4 月就发布了 [Server-Sent Events 工作草案](https://www.w3.org/TR/2009/WD-eventsource-20090423/)。如今的事件流格式与浏览器 `EventSource` 接口由 [WHATWG HTML 标准](https://html.spec.whatwg.org/multipage/server-sent-events.html)定义。

## 一条事件长什么样

假设网页订阅任务 7 的进度。服务端返回 `200 OK` 和 `Content-Type: text/event-stream`，随后分几次写入下面的 UTF-8 文本。事件名、百分比和编号都属于示例应用的约定。

```text
retry: 3000
id: 41
event: progress
data: {"percent":40}

id: 42
event: progress
data: {"percent":80}

id: 43
event: done
data: {"percent":100}

```

**空行标记一条事件的结束。** 如果流结束时最后一条事件仍缺少结尾空行，浏览器会丢弃它。解析时也要留意，一次网络读取可能只有半条事件，也可能包含好几条。[事件流解析规则](https://html.spec.whatwg.org/multipage/server-sent-events.html#parsing-an-event-stream)

| 字段 | 含义 |
| --- | --- |
| `data` | 事件内容。多行 `data` 会用换行符拼接，JSON 需要应用自己解析 |
| `event` | 事件类型。省略时使用 `message`，自定义名称要单独监听 |
| `id` | 更新最近的事件 ID，供同一个 `EventSource` 重连时使用 |
| `retry` | 以毫秒指定重连等待时间，示例中的 `3000` 表示 3 秒 |

以 `:` 开头的行是注释。服务端可以在空闲时定期写入注释来维持连接，页面不会收到业务事件。[MDN 的 SSE 用法](https://developer.mozilla.org/zh-CN/docs/Web/API/Server-sent_events/Using_server-sent_events)

## 浏览器怎样接收

假设同源服务提供 `/jobs/7/events`，页面可以按事件名处理。下面的示例只观察已有任务。

```js
const stream = new EventSource("/jobs/7/events");

stream.addEventListener("progress", (event) => {
  const { percent } = JSON.parse(event.data);
  console.log("渲染进度", percent + "%");
});

stream.addEventListener("done", () => {
  stream.close();
  console.log("渲染完成");
});
```

浏览器并不了解 `done` 的业务含义，所以示例在收到它时调用 `close()`。关闭订阅只表示页面停止接收消息。要取消渲染，页面可以另外发送 `POST /jobs/7/cancel`，由任务服务确认是否停止。

## 重连后，漏掉的事件还能收到吗

假设浏览器处理完第 41 条事件后断网，服务端在此期间记录了第 42 条。下面的恢复流程要求服务端保存可回放的事件，并支持按 ID 查询。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 任务服务
    B->>S: GET /jobs/7/events
    S-->>B: 事件 41，进度 40%
    Note over B,S: 网络中断
    S->>S: 保存事件 42，进度 80%
    B->>S: 重连，携带 Last-Event-ID 41
    S-->>B: 补发事件 42
    S-->>B: 事件 43，渲染完成
    B->>B: 关闭订阅
```

原生 `EventSource` 遇到可恢复的中断会尝试重连。若记住了非空 ID，它会在请求中带上 `Last-Event-ID`。服务端可以在重连请求上返回 `204 No Content`，让浏览器停止重试。[WHATWG 重连与事件 ID](https://html.spec.whatwg.org/multipage/server-sent-events.html#the-last-event-id-header)

**浏览器负责重连，服务端决定能补发哪些事件。** 如果用户只关心当前百分比，重连时返回最新进度就够了。如果每条日志都要保留，就需要事件记录、补发范围和去重规则。刷新页面后，新建的 `EventSource` 也不会自动继承旧对象的 ID。

在一次本地 HTTP 测试中，服务端发完事件 41 就结束了第一次响应。Chrome 156 随后的 GET 请求带上了 `Last-Event-ID: 41`。测试服务按预设顺序返回事件 42 和 43，页面依次打印了 40%、80% 和「渲染完成」。这次测试验证了浏览器的重连行为，实际服务能回放多久仍取决于它的存储策略。

## AI 回答逐字出现，就一定是 SSE 吗

逐字显示只是界面效果。判断传输方式，可以看响应类型是否为 `text/event-stream`，再看正文是否按事件流格式分隔。

- **先创建任务，再订阅进度**。可以用 HTTP POST 创建任务，再用原生 `EventSource` 对任务地址发起 GET 订阅。
- **一次 POST 提交问题并流式接收回答**。可以用 `fetch()` 读取响应流。如果响应采用 SSE 格式，客户端要按格式解析事件，自行处理重连与恢复，尤其要避免重复提交同一个生成任务。[MDN 流式读取响应体](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#streaming_the_response_body)

如果浏览器和服务端都要沿同一条连接持续主动发送消息，例如远程终端中的按键与输出，可以看[《什么是 WebSocket》](什么是%20WebSocket.md)末尾的选型对照。

[返回网络分类](README.md)
