# 收到紧急组呼 re-INVITE，控制功能要缓存谁的 MCPTT ID？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.7。控制 MCPTT 功能（CF）收到针对某个 MCPTT 会话标识的 SIP re-INVITE，该标识指向按需预安排组会话。请求已进入步骤 6)：`application/vnd.3gpp.mcptt-info+xml` 正文的 `<emergency-ind>` 为 `true`，且按 §6.3.3.1.13.2 判定有权发起紧急组呼。

发起紧急呼叫和发起紧急告警是两件事。呼叫获授权，并不表示伴随的告警也获授权。

## 缓存紧急呼叫发起人的 ID

CF 须缓存发起本次紧急呼叫的用户的 MCPTT ID。步骤 6)a) 指定的缓存对象是用户标识，不是只记一个组状态布尔值。（§10.1.1.4.7；步骤 6)、6)a)）

## 告警有自己的授权条件

来件的告警指示为 `true`，且发起紧急告警的请求满足 §6.3.3.1.13.1 的授权条件（步骤 6)b)）。

CF 还须缓存发起这次紧急告警的用户的 MCPTT ID。该条件也决定后续紧急通知是否须将 `<alert-ind>` 设为 `true`。（§10.1.1.4.7；步骤 6)b)、6)c)i)D)、6)d)v)D)）

## 适用边界

6)b) 字面写的是收到的 SIP INVITE；条款入口和步骤 6) 写的是收到的 SIP re-INVITE。这里保留用词差异，不据此另设一笔初始 INVITE 事务。

6)a) 在缓存用户 ID 后提到组的进行中紧急状态；把原为 `false` 的组状态设为 `true` 是 6)d)i) 的另一个动作。条款没有规定这些状态应以何种数据结构存储。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查组已紧急、另一用户又发出紧急指示时如何通知](cf-reinvite-another-emergency-initiator.md)
- [查组从非紧急升级时如何通知](cf-reinvite-upgrade-group-to-emergency.md)
- [查客户端如何构造升级请求](upgrade-ongoing-prearranged-mcptt-group-call-to-emergency-or-imminent-peril.md)
