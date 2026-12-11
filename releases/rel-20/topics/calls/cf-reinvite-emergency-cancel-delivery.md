# 紧急组呼撤销后，CF 向谁发 re-INVITE，向谁发 MESSAGE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.7。控制 MCPTT 功能（CF）收到针对按需预安排 MCPTT 组会话的 SIP re-INVITE。请求的 `application/vnd.3gpp.mcptt-info+xml` 消息体含有值为 `false` 的 `<emergency-ind>`。此处的请求已获准撤销紧急呼叫（§6.3.3.1.13.4），未在此前步骤被拒，且该组进行中的紧急状态为 `true`，因而进入步骤 8)。

## 向其余通话参与者逐一发 re-INVITE

目标是组呼中的其他参与者。CF 须按 §6.3.3.1.6 为组呼参与者生成 SIP re-INVITE，并按 TS 24.229 向每个其他参与者的 MCPTT 客户端发送。注 3 说明，这一过程告知参与者该组进行中的紧急状态已撤销；适用时也告知紧急告警已撤销。（§10.1.1.4.7；步骤 8)d)、d)i) 及注 3）

## 参与者的 re-INVITE 返回 200，CF 再与媒体面交互

CF 收到针对上述出站 re-INVITE 的 SIP 200 (OK)。CF 必须按 TS 24.380 与媒体面交互。这里的 200 是对 CF 发出的 re-INVITE 的响应，不是对原始撤销请求的响应。（§10.1.1.4.7；步骤 8)d)i)–ii)）

## CF 向已附属但没参加通话的成员发 MESSAGE

目标是已附属到该组、但没有参加本次通话的成员。CF 必须为每位这样的成员按 §6.3.3.1.11 生成 SIP MESSAGE，通知 MCPTT 用户的紧急呼叫已撤销，并按 TS 24.229 发送。通知的 `application/vnd.3gpp.mcptt-info+xml` 消息体把 `<emergency-ind>` 设为 `false`。（§10.1.1.4.7；步骤 8)f)、f)i)、ii)、iv)）

## 给未参话成员的 MESSAGE 何时还要写 alert-ind=false？

收件人是已附属但未参话的组成员。请求的 `<alert-ind>` 存在且为 `false`，告警撤销按 §6.3.3.1.13.3 获准，且该 MCPTT 用户仍有未撤销的紧急告警。8)f) 引用 8)c) 的告警撤销条件；该条件成立，CF 才须把这份 MESSAGE 中的 `<alert-ind>` 设为 `false`。紧急呼叫已撤销本身不是告警已撤销的证据。（§10.1.1.4.7；步骤 8)c)、8)f)iii)）

## 适用边界

通知分流取决于是否参加本次通话。8)f) 的收件人还必须已附属到该组，不能扩大为所有不在通话中的人。发送请求不证明对方已收到或已完成状态转换。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查组状态和个人告警缓存更新条件](cf-reinvite-emergency-cancel-state-and-cache.md)
- [查发起客户端何时以 re-INVITE 请求撤销](request-cancel-in-progress-emergency-on-prearranged-mcptt-group.md)
