# 按需聊天组呼的初始 INVITE 正文写哪些 ID，始发用户的 ID 由谁补入？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.1：用户请求发起或加入按需聊天组呼，MCPTT 客户端进入构造初始 SIP INVITE 的步骤 13)。

**客户端先写组和客户端 ID，始发用户的 ID 由参与功能补入。** 初始 INVITE 须含 `application/vnd.3gpp.mcptt-info+xml` 正文。以下三个字段都在 `<mcpttinfo>` 内的 `<mcptt-Params>` 中（步骤 13a–c）：

| XML 字段 | 客户端填写的值 |
|---|---|
| `<session-type>` | `chat` |
| `<mcptt-request-uri>` | 用户要发起或加入呼叫的聊天组标识 |
| `<mcptt-client-id>` | 始发 MCPTT 客户端的 ID |

客户端不在这份正文中放入**始发用户的 MCPTT ID**。始发侧参与 MCPTT 功能（PF）在自己发出的 INVITE 正文中补入这个 ID（注 4）。所以在客户端发出的 INVITE 中看到 `<mcptt-client-id>`，不能把它当作始发用户的 MCPTT ID。

## 适用边界

步骤 13) 说的是 MCPTT 业务正文；其中的 `<mcptt-request-uri>` 不是 SIP 请求行的 Request-URI。注 4 未在这里指定参与功能出站请求的下一跳。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.1 步骤 13) 引导句、a)–c) 和注 4。

相关：[如果目标是重组，关联组 ID 取哪个组成组？](chat-ondemand-invite-regroup-constituent.md)；[功能别名和用户请求的优先级何时进入正文？](chat-ondemand-invite-alias-and-priority.md)。
