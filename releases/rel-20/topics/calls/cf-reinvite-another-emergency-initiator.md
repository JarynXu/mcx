# 组已处于紧急状态，另一名用户又发出紧急指示，控制功能通知谁？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.7。控制 MCPTT 功能（CF）收到针对某个 MCPTT 会话标识的 SIP re-INVITE，该标识指向按需预安排组会话。请求已进入步骤 6)：`application/vnd.3gpp.mcptt-info+xml` 正文的 `<emergency-ind>` 为 `true`，且按 §6.3.3.1.13.2 判定有权发起紧急组呼。

步骤 6)c) 的两个条件同时成立：组的进行中紧急状态已经是 `true`，另一名 MCPTT 用户又发出新的紧急指示。

这一分支按组附属关系选收件人，不要求收件人正在参加通话。

## 其他每名已附属成员都在通知范围内

CF 须按 §6.3.3.1.11 为组内其他每名已附属成员生成 SIP MESSAGE，通知该用户的紧急指示，并按 TS 24.229 发送。通知的 `application/vnd.3gpp.mcptt-info+xml` 正文中，`<emergency-ind>` 为 `true`；`<mcpttinfo>/<mcptt-Params>/<mcptt-calling-user-id>` 取自收到的 re-INVITE 的同名字段。（§10.1.1.4.7；步骤 6)c)i)A)–C)、6)c)ii)）

## 通知何时还带紧急告警

来件的告警指示为 `true`，且发起紧急告警的请求满足 §6.3.3.1.13.1 的授权条件（步骤 6)b)）。

CF 须将发给组内其他已附属成员的 SIP MESSAGE 正文中的 `<alert-ind>` 设为 `true`。（§10.1.1.4.7；步骤 6)b)、6)c)i)D)）

## 组原有紧迫险情状态时将其清除

该组的进行中紧迫险情状态（imminent peril）为 `true`。

CF 须把这个紧迫险情状态设为 `false`。这里清除的是紧迫险情，不是进行中的紧急状态。（§10.1.1.4.7；步骤 6)c)iii)）

## 适用边界

6)c) 写的是另一用户的新紧急指示，没有给出同一用户重复发送时的处理规则。此分支没有要求重启 TNG2，也没有要求向通话参与者再发 re-INVITE。

6)c)i)D) 规定何时把告警字段设为 `true`，没有规定在条件不成立时必须显式填 `false`。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查紧急呼叫与告警发起人的缓存条件](cf-reinvite-emergency-initiator-and-alert-cache.md)
- [对照组此前不处于紧急状态时的两类收件人](cf-reinvite-upgrade-group-to-emergency.md)
- [对照来件为初始 INVITE 时的组呼处理](cf-ongoing-group-call-emergency-signalling.md)
