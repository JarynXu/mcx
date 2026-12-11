# 按需预安排组呼中，控制功能怎样处理 re-INVITE 的 200、后续 ACK 和 MESSAGE 的应答？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.7。以下是按需预安排 MCPTT 组会话中控制 MCPTT 功能（CF）的处理。先区分消息方向：对一条 re-INVITE 收到的 200，与 CF 生成并发往客户端的 200，在本节有不同的要求。

## 收到对 re-INVITE 的 200：与媒体面交互

CF 收到对一条 SIP re-INVITE 请求的 SIP 200 (OK)。

CF 须按 TS 24.380 与媒体面交互。这是条文在请求处理第 9) 步之后另起一段规定的接收动作。（§10.1.1.4.7；请求处理步骤 9) 与应答步骤 1) 之间的收 200 段）

## 发往客户端的 200：须带 SDP answer

CF 进入生成 SIP 200 (OK) 的步骤。

CF 须按 TS 24.229 生成 200，并在响应中放入按 TS 24.229 编制的 SDP answer；SDP answer 还须符合本规范 §6.3.3.2.1 的补充规定。（§10.1.1.4.7；200 应答步骤 1)–2)）

## Supported 头须同时包含 norefersub 和 tdialog

CF 进入生成 SIP 200 (OK) 的步骤。

CF 须按 RFC 4488 在 Supported 头中列出 `norefersub`，并按 RFC 4538 在 Supported 头中列出 `tdialog`。（§10.1.1.4.7；200 应答步骤 3)–4)）

## 与媒体面交互，再朝客户端发送该 200

CF 走到发送 SIP 200 (OK) 的步骤。

CF 须按 TS 24.380 与媒体面交互，再按 TS 24.229 朝 MCPTT 客户端发送该 200。（§10.1.1.4.7；200 应答步骤 8)–9)）

## ACK 对应的 200 带 149，才转入后续过程

CF 收到针对发往邀请方 MCPTT 客户端的 SIP 200 (OK) 的 SIP ACK，且该 200 的 Warning 头按 §4.4 带有警告文本 `149 SIP INFO request pending`。

CF 须执行 §6.3.3.1.18。检查警告文本的是先前发送的 200，不是刚收到的 ACK。（§10.1.1.4.7；200 应答步骤 9) 后的 ACK 段）

## 收到对外发 MESSAGE 的 2xx，按 TS 24.229 处理

CF 收到对一条外发 SIP MESSAGE 请求的 SIP 2xx 响应。

CF 须按 TS 24.229 处理该响应。这里指 MESSAGE 的任一 2xx，并不限于 200；上述 ACK 条件针对的是 re-INVITE 的 200。（§10.1.1.4.7；条末关于外发 SIP MESSAGE 的 2xx 响应段）

## 适用边界

原文先用独立段落规定“收到 re-INVITE 的 200”时与媒体面交互，随后从 1) 重新编号，规定生成 200，并在 8) 再提媒体面。该段没有把收到的 200 和发出的 200 指定为同一条消息，也没有据此规定某一条 SIP 消息必须触发两次媒体处理。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [检查三个 Warning 149 条件和紧迫险情分流](cf-reinvite-imminent-peril-routing-and-warning-149.md)
- [区分客户端收到优先级变更 re-INVITE 的处理](receive-prearranged-group-call-priority-reinvite-at-mcptt-client.md)
