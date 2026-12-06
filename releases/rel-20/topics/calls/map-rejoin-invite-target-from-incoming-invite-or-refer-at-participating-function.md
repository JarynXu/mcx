# 重入预安排组呼：参与功能从 INVITE 还是 REFER 的哪个字段取得会话标识？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§§10.1.1.3.5.1、10.1.1.3.5.2。这里看预安排组呼的重入，从始发参与 MCPTT 功能（PF）收件，到它为出站 SIP INVITE 选择会话标识。

## 按需重入：在来件 INVITE 的业务正文中识别预安排组呼

PF 收到标准所称的“SIP INVITE request for originating participating MCPTT function”。

来件须含 `application/vnd.3gpp.mcptt-info+xml` MIME 正文，其中 `<session-type>` 的值为 `prearranged`。满足这一入口条件时，PF 须按 §10.1.1.3.1.1 处理，并应用重入条款对步骤 10) 的说明。（§10.1.1.3.5.1；来件类型、MIME 正文、session-type 和基础流程）

## 按需：用收到的 INVITE 的 Request-URI 查对应会话

按需重入已进入 §10.1.1.3.1.1 的出站 INVITE 处理。

按 §10.1.1.3.5.1 对步骤 10) 的说明，出站 SIP INVITE 的 `Request-URI` 须包含一个 MCPTT 会话标识的 URI；它对应的是收到的 SIP INVITE 的 `Request-URI` 所给出的 MCPTT 会话标识。（§10.1.1.3.5.1；对 §10.1.1.3.1.1 步骤 10) 的说明）

## 预建立：在 REFER 的 Refer-To 内层正文中识别预安排组呼

PF 收到标准所称的“SIP REFER request for a pre-established session”。

从 `Refer-To` 头进入 SIP URI 的 headers 部分，找到 hname 为 `body` 的参数；该处承载 `application/vnd.3gpp.mcptt-info+xml` 内容，其中 `<session-type>` 为 `prearranged`。满足这些条件时，PF 须按 §10.1.1.3.1.2 处理，并应用重入条款对步骤 16) 的说明。（§10.1.1.3.5.2；来件类型、Refer-To 内的 SIP URI 正文参数和基础流程）

## 预建立：用收到的 REFER 的 Refer-To 查对应会话

预建立会话的重入已进入 §10.1.1.3.1.2 的出站 INVITE 处理。

按 §10.1.1.3.5.2 对步骤 16) 的说明，PF 发出的仍是 SIP INVITE。其 `Request-URI` 须包含一个 MCPTT 会话标识的 URI；它对应的是收到的 SIP REFER 的 `Refer-To` 头字段所给出的 MCPTT 会话标识，不是 REFER 自身的 `Request-URI`。（§10.1.1.3.5.2；对 §10.1.1.3.1.2 步骤 16) 的说明）

## 适用边界

两条路径的出站目标都是 MCPTT 会话标识的 URI。规范要求它与来件中的会话标识有映射关系，不要求逐字复制来值。这两款不规定映射的存储方式、网络下一跳或 ACK 的路由。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [回到客户端：按需重入的初始 INVITE 从哪里取得会话标识？](rejoin-on-demand-prearranged-mcptt-group-session-with-initial-invite.md)
- [回到客户端：预建立会话的重入 REFER 怎样填写 Refer-To？](rejoin-prearranged-group-call-with-refer-in-pre-established-session.md)
- [区分响应方向：按需组呼 INVITE 的 200 OK 返回时，参与功能如何映射 Contact 中的会话标识？](handle-originating-on-demand-group-invite-response-at-participating-function.md)
- [若是在离开组呼，查始发侧拆话路径](handle-client-group-call-end-at-originating-participating-function.md)
- [区分重入时的出站 INVITE 与已有组呼的优先重邀](forward-emergency-or-imminent-peril-reinvite-at-terminating-participating-function.md)
