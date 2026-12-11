# 组呼中，非控制 MCPTT 功能何时发起客户端邀请，SDP offer 来自哪一侧？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.1.5.1。本页的发送方是 MCPTT 组的非控制功能（NCF），受邀方是 MCPTT 客户端。

§10.1.1.5.2 或 §10.1.1.5.5 中的动作会触发本过程。此时是组的**非控制 MCPTT 功能**按 §6.3.4.1.2 邀请客户端；这里的“始发”指它发出这些邀请，不是说它发起了整场组呼。（引导段、邀请步骤 1）

每条发往客户端的 SIP INVITE 都须携带 SDP offer。非控制功能按 §6.3.4.1.1 编制该 offer，依据的是**从控制 MCPTT 功能收到的 INVITE 中的 offer**。然后，它按 TS 24.229 把每条 INVITE 发往终接网络方向。（邀请步骤 2–3）

## 适用边界

本节没有规定将控制功能来件的 SDP 逐字复制到各条出站 INVITE，也未在这三步中列出每个客户端的具体地址。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [非控制功能收到各客户端的 INVITE 响应后怎样处理](ncf-handle-client-invite-responses.md)
- [对照上游：控制功能怎样邀请由伙伴系统托管的组](invite-partner-hosted-mcptt-group-at-controlling-function.md)
