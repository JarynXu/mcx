# 紧迫险情获准撤销后，哪些成员收 re-INVITE，哪些成员收 MESSAGE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.8。控制 MCPTT 功能（CF）处理预安排组呼的 SIP re-INVITE；收到的 `application/vnd.3gpp.mcptt-info+xml` 消息体把 `<imminentperil-ind>` 设为 `false`。 按 §6.3.3.1.13.6 判定，撤销紧迫险情呼叫的请求已获授权，且该组进行中的紧迫险情状态为 `true`。

## 向其余参话者逐一发送 re-INVITE

对象是本次 MCPTT 组呼中的其他参与者。 CF 须按 §6.3.3.1.15 生成 SIP re-INVITE，再按 TS 24.229 向每个其他参与者的 MCPTT 客户端发送。（§10.1.1.4.8；步骤 3)c)、c)i)）

## 收到自己所发 re-INVITE 的 200 后与媒体面交互

CF 收到对上述出站 re-INVITE 的 SIP 200 (OK) 响应。 CF 按 TS 24.380 与媒体面交互。这里的 200 是对参话者那一侧 re-INVITE 的响应，不是 CF 发给原撤销请求方的响应。（§10.1.1.4.8；步骤 3)c)ii)）

## 向已附属但未参话的成员逐一发送 MESSAGE

对象是已附属到该组、但没有参加本次通话的成员。 CF 须为每个这样的成员按 §6.3.3.1.11 生成 SIP MESSAGE，通知该 MCPTT 用户的紧迫险情呼叫已撤销。在 MESSAGE 的 `application/vnd.3gpp.mcptt-info+xml` 消息体中，`<imminentperil-ind>` 须设为 `false`；CF 按 TS 24.229 发送。（§10.1.1.4.8；步骤 3)d)i)–iii)）

## 注 2 的用词

步骤 3)a) 清除的是紧迫险情状态（imminent peril），3)d) 通知的也是紧迫险情呼叫撤销。但紧接 3)c) 的注 2 写的是紧急状态（emergency）和适用时的紧急告警（emergency alert）。不能据这条注释认定 CF 在这里还撤销了紧急告警。

## 适用边界

这些步骤没有证明对端已经收到通知或完成状态转换，也没有要求在发给未参话成员的 MESSAGE 中写入告警撤销字段。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查撤销权限、组状态和用户缓存](cf-imminent-peril-cancel-authorization-and-state.md)
- [对照紧急组呼撤销的收件人及告警字段](cf-reinvite-emergency-cancel-delivery.md)
