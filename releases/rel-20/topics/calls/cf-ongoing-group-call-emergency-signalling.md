# 预安排组呼已在进行，控制功能收到紧急指示后，谁收到 re-INVITE，谁收到 MESSAGE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2 步骤 15)f)。控制 MCPTT 功能（CF）已将来件处理至步骤 15)f)：预安排组呼正在进行，收到的 SIP INVITE 在 `application/vnd.3gpp.mcptt-info+xml` 正文中将 `<emergency-ind>` 设为 `true`。

要区分三件事：谁发起了紧急呼叫、组是否已处于紧急状态，以及收到消息的是通话参与者还是已附属成员。

## 记录是谁发起了紧急呼叫

CF 须缓存“该 MCPTT 用户已发起紧急呼叫”这一事实。（§10.1.1.4.2，步骤 15)f)i)）

## 何时还要记录紧急告警

若同一 INVITE 的告警指示为 `true`，且该紧急告警请求满足 §6.3.3.1.13.1 的授权条件，CF 须另行缓存“该 MCPTT 用户已发起紧急告警”这一事实。只有紧急呼叫指示，不足以作出这条告警记录。（§10.1.1.4.2，步骤 15)f)ii)）

## 组紧急状态从 false 变为 true 时启动 TNG2

若该组的进行中紧急状态为 `false`，CF 须把该状态设为 `true`，启动进行中紧急组呼定时器 TNG2，并按 §6.3.3.1.16 处理超时。（§10.1.1.4.2，步骤 15)f)iii)A)–B)）

## 向组呼的其他参与者发送 re-INVITE

若进入 15)f)iii) 时组紧急状态为 `false`，CF 须按 §6.3.3.1.6 为紧急组呼生成 SIP re-INVITE，并发向该组呼的其他参与者。（§10.1.1.4.2，步骤 15)f)iii)C)–D)）

## 组紧急状态为 true 时，向其他已附属成员逐人通知

当该组的进行中紧急状态为 `true`，CF 按 §6.3.3.1.11 为该组其他每名已附属成员生成 SIP MESSAGE，通知该 MCPTT 用户的紧急指示；MESSAGE 的 `application/vnd.3gpp.mcptt-info+xml` 正文中 `<emergency-ind>` 为 `true`。CF 按 TS 24.229 发送该请求。（§10.1.1.4.2，步骤 15)f)iv)A)–B)）

## 收到 re-INVITE 的 SIP 200 (OK) 后与媒体面交互

CF 收到针对 SIP re-INVITE 的 SIP 200 (OK) 时，须按 TS 24.380 与媒体面交互。这个 200 是对 re-INVITE 的响应，并非对最初来件 INVITE 或通知 MESSAGE 的响应。（§10.1.1.4.2，步骤 15)f)v)）

## 适用边界

15)f)iii) 检查组紧急状态是否为 `false`，并将其改为 `true`；紧随其后的 iv) 另写了一个判断是否为 `true` 的条件，没有写 `else`，也没有限定必须在收到 INVITE 之前就已为 `true`。

re-INVITE 的收件人按是否正在参加组呼来选，MESSAGE 的收件人按是否已附属于组来选。两者可能重合，本条不要求两份名单相同。本页不展开转引的媒体面程序。

[规范原文：TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [组呼尚未开始时，用户和组的紧急状态如何记录？](cf-new-call-priority-user-and-group-state.md)
- [来件的紧急请求在哪一步核对授权和优先级？](cf-incoming-admission-priority-and-location.md)
