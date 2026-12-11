# 聊天组呼或预安排组呼的参与者发生变化，非控制功能通知谁？

**通知所有已订阅会议事件包的参与者，不是通知所有组成员。** §10.1.3.5.2 规定了两个触发条件：非控制 MCPTT 功能（NCF）收到预安排或聊天组会话中一名参与者的 SIP BYE 请求；或有新参与者加入这两类会话之一。前一个条件是收到 BYE，不必等到本条未规定的另一次状态确认。

NCF 须按 §6.3.4.3 为所有已订阅该事件包的参与者生成通知包，并按 TS 24.229 向他们发送 SIP NOTIFY。此处没有要求排除触发变化的人，也没有要求另开 SIP 对话。受理订阅时发给客户端的 NOTIFY 见[组成组的会议状态订阅](conference-ncf-subscribe-constituent-group.md)。

本条的注说，组文档可能很大，**控制 MCPTT 功能**可以按 RFC 4483 使用内容间接引用（content-indirection）通知。注中写的是控制功能，不能据此把间接引用列为 NCF 必须采用的发送方式。

从其他入口读这条规则：[客户端加入临时聊天组呼时的 NOTIFY 引用](chat-ncf-joining-client-invite-and-reinvite.md)；[参与功能怎样把通知转给所服务用户](conference-pf-notify-to-served-user.md)；[控制侧的通知触发条件](conference-control-notification-triggers.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.3.5.2 触发项 1–2、发送项 1–2 及注。
