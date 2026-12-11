# 组从非紧急升级为紧急时，CF 向谁发 re-INVITE，向谁发 MESSAGE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.7。控制 MCPTT 功能（CF）收到针对某个 MCPTT 会话标识的 SIP re-INVITE，该标识指向按需预安排组会话。请求已进入步骤 6)：`application/vnd.3gpp.mcptt-info+xml` 正文的 `<emergency-ind>` 为 `true`，且按 §6.3.3.1.13.2 判定有权发起紧急组呼。

进入步骤 6)d) 时，该组的进行中紧急状态为 `false`。

CF 向其他通话参与者发 re-INVITE，向组内其他已附属但未参加本次通话的成员发 MESSAGE。

## 将组状态置为紧急并启动 TNG2

CF 须把组的进行中紧急状态设为 `true`，启动进行中紧急组呼定时器 TNG2，并按 §6.3.3.1.16 处理其超时。注 2 将 TNG2 与组呼定时器 TNG3 的相互作用指向 §6.3.3.5.2。（§10.1.1.4.7；步骤 6)d)i)–ii)、注 2）

## 给本次组呼的其他参与者发 re-INVITE

CF 须按 §6.3.3.1.6 为紧急组呼生成 SIP re-INVITE，再发给本次组呼的其他参与者。（§10.1.1.4.7；步骤 6)d)iii)–iv)）

## 给其他已附属但未参加本次通话的成员发 MESSAGE

CF 须按 §6.3.3.1.11 为组内其他每名已附属但未参加本次通话的成员生成 SIP MESSAGE，通知该用户的紧急指示，并按 TS 24.229 发送。通知的 `application/vnd.3gpp.mcptt-info+xml` 正文中，`<mcpttinfo>/<mcptt-Params>/<mcptt-calling-user-id>` 取自收到的 re-INVITE 的同名字段；`<emergency-ind>` 设为 `true`。（§10.1.1.4.7；步骤 6)d)v)A)–C)、E)）

## 告警指示按告警授权加入通知

来件的告警指示为 `true`，且发起紧急告警的请求满足 §6.3.3.1.13.1 的授权条件（步骤 6)b)）。

CF 须把发给其他已附属且未参加本次通话的成员的 SIP MESSAGE 正文中的 `<alert-ind>` 设为 `true`。（§10.1.1.4.7；步骤 6)b)、6)d)v)D)）

## 收到 re-INVITE 的 200 OK 后与媒体面交互

CF 收到针对 SIP re-INVITE 的 SIP 200 (OK) 响应。

CF 须按 TS 24.380 与媒体面交互。触发这一步的是对 re-INVITE 的成功响应，不是对 MESSAGE 的响应。（§10.1.1.4.7；步骤 6)d)vi)）

## 适用边界

6)d)vi) 没有要求等齐所有通话参与者的 200 OK，也没有在本步展开 TS 24.380 的媒体面操作。

6)d) 没有给未参加通话的成员发送 re-INVITE 的要求。原有紧迫险情状态置为 `false` 写在 6)c)iii)，不是 6)d) 的动作。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查升级前对发起人和告警的记录](cf-reinvite-emergency-initiator-and-alert-cache.md)
- [对照组已经处于紧急状态时的通知范围](cf-reinvite-another-emergency-initiator.md)
- [区分初始 INVITE 和本页的 re-INVITE](cf-ongoing-group-call-emergency-signalling.md)
