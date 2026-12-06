# 预安排组呼：受邀用户回 183 或 200 后，控制功能何时发 PRACK、通知谁？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.1.1。控制 MCPTT 功能（CF）已向受邀用户发出 SIP INVITE。本页区分受邀侧回给 CF 的响应、CF 发给订阅者的通知，以及 CF 给邀请方的响应。

## 183 回 PRACK：查 Require 和 P-Answer-State 两个头

CF 收到对这次 INVITE 的 SIP 183 (Session Progress)；其 `Require` 头含 `100rel` 选项标签，且 `P-Answer-State` 的值为 `Unconfirmed`。

CF 须按 TS 24.229 朝受邀 MCPTT 客户端发送 SIP PRACK 请求。这一分支检查的是 183 上的两个字段，不是只看响应码。（§10.1.1.4.1.1；183 响应段引导句与步骤 1)）

## 200 到达：处理媒体面，通知所有已订阅者

CF 收到对这次 INVITE 的 SIP 200 (OK)。

CF 须按 TS 24.380 §6.3 与媒体面交互，并按本规范 §10.1.3.4 向所有已订阅会议事件包的参与者发送 SIP NOTIFY。接收范围是订阅者，不是组成员全体。（§10.1.1.4.1.1；200 响应段引导句与步骤 1)、2)）

## 本地计数加一：数的是受邀成员回的 200

CF 正在处理受邀侧对上述 INVITE 返回的 200 (OK)。

CF 须将本地“已收到的受邀成员 SIP 200 (OK) 响应数”加 1。计数对象是收到的响应，不是刚刚发出的 NOTIFY。（§10.1.1.4.1.1；200 响应段步骤 3)）

## 先收到 NOTIFY，不代表整场组呼已建立

CF 因上述 200 向已订阅的参与者发送会议事件通知。

这些通知可能早于 CF 向邀请方客户端发送的 200 (OK)。组成员客户端收到通知，不能据此断定组会话一定会建立成功。（§10.1.1.4.1.1；200 响应段 NOTE 7；NOTE 8 指向邀请方响应前的流程）

## 适用边界

本页只讲向 MCPTT 用户发出 INVITE 后的处理，不是邀请伙伴组非控制功能的流程。CF 给邀请方回响应之前执行哪些流程，注 8 指向 §10.1.1.4.2。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [从受邀端看：发送 200 时，客户端可以订阅会议事件包。](receive-on-demand-prearranged-mcptt-group-call-at-client.md)
- [从邀请方看：始发客户端收到 2xx 后如何处理，不同于 CF 收到受邀侧的 200。](handle-on-demand-prearranged-group-invite-outcome-at-originator.md)
- [回看发给用户的邀请字段](address-prearranged-group-invite-to-user-at-controlling-function.md)
- [回看邀请上的紧急或迫近危险标记条件](set-priority-and-alert-in-user-invite-at-controlling-mcptt-function.md)
