# 控制功能没有对临时聊天组会话的 INVITE 回 2xx 时，非控制功能怎么处理？受邀范围会变吗？

聊天组会话尚未开始，参与 MCPTT 功能向该组的非控制 MCPTT 功能（NCF）发来 INVITE。NCF 通过[准入检查](chat-ncf-temporary-session-authorization-and-forwarding.md)后向控制 MCPTT 功能发出另一条 INVITE。这里看的是**后一条 INVITE 的最终响应**。

**收到 2xx 以外的最终响应。** NCF 须按 TS 24.229 向控制功能发送 ACK，再执行 [§10.1.1.5.2.4 的处理](ncf-split-ongoing-group-call.md)。这条引用指向的是 §10.1.1.5.2.4，不是聊天组呼收到 BYE 的 §10.1.2.5.1.4。原文在此处写 `SIP ACK response`；[同条的 2xx 分支](chat-ncf-temporary-session-2xx-response.md)写 `SIP ACK request`。前一个字样不能单独作为 SIP 报文类型的定义。

**控制功能接受或拒绝，都不改变注 4 的邀请范围。** 聊天组会话继续发起，受邀者限于归属该 NCF 的那个组的成员。归属修饰的是组；本注没有给每个成员另设归属网条件。继续发起也不等于成员已经应答或加入。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.5.1.8「其他最终响应」段步骤 1–2、注 4；ACK 字样对照同条 2xx 段步骤 1。
