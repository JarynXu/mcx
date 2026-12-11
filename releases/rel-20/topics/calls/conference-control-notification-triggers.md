# 组呼的控制功能何时发送会议状态 NOTIFY？发给所有参会者吗？

**发给已订阅的参与者，不是全体参会者。** §10.1.3.4.2 列出三个触发点：

- 控制 MCPTT 功能收到 §10.1.3.4.1 所述的 SUBSCRIBE。[收到后是否进入通知步骤](conference-control-subscription-admission.md)，取决于该条的订阅处理结果。
- 在预安排、聊天或 ad hoc 组会话中，控制功能收到一名参与者的 SIP BYE。
- 同样在这三类会话中，有新参与者加入。

发送时分两步：控制功能须按 §6.3.3.4 为所有**已订阅会议事件包的 MCPTT 客户端**生成通知包，再按 TS 24.229 向所有**已订阅的参与者**发送 SIP NOTIFY。组文档可能很大，条文注释允许使用 RFC 4483 的内容间接引用（content indirection）；没有规定必用的大小门槛。

[参与功能怎样把 NOTIFY 转给客户端](conference-pf-notify-to-served-user.md)和[客户端怎样处理通知](conference-client-subscribe-and-notify.md)属于另外两个角色的流程。若发通知的是组的非控制功能，见[非控制侧的通知条件](conference-ncf-notify-membership-change.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.3.4.2 触发项 1–3、发送步骤 1–2 及注。
