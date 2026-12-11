# 紧迫险情组呼的 re-INVITE 怎么回 200？外发 MESSAGE 的 2xx 怎么处理？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.8，适用于控制 MCPTT 功能（CF）处理紧迫险情组会话的 re-INVITE。 先分清方向：CF 向客户端发的是对来向 re-INVITE 的应答；CF 收到的另一条成功响应，对应的是它自己发出的 MESSAGE。

## 回复 re-INVITE

流程进入成功应答步骤后，CF 须在 SIP 200 (OK) 中带上 SDP answer。SDP answer 要符合 TS 24.229 和本规范 §6.3.3.2.1 的补充规定（步骤 4）。还须在 Supported 头中列出 `norefersub`（RFC 4488）和 `tdialog`（RFC 4538）（步骤 5、6）。

顺序是先按 TS 24.380 与媒体面交互，再按 TS 24.229 朝 MCPTT 客户端发送这条 200（步骤 7、8）。本段没有规定具体媒体资源如何调整。

## 收到外发 MESSAGE 的响应

如果 CF 收到了对外发 SIP MESSAGE 的任一 2xx 响应，须按 TS 24.229 处理。这个条件写在步骤 8 之后的独立段落中，不是说 CF 要等 MESSAGE 收到应答才能给 re-INVITE 回 200。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.4.8 步骤 4)–8) 及其后的 MESSAGE 响应段。

相关：[何时从一般 re-INVITE 处理转入紧迫险情流程](cf-reinvite-imminent-peril-routing-and-warning-149.md)；[一般流程中 200、ACK 和 MESSAGE 的方向](cf-reinvite-ok-media-and-follow-up.md)。
