# 预安排组呼已在进行：紧迫险情指示何时触发 re-INVITE，何时发 MESSAGE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。控制 MCPTT 功能（CF）处理预安排组呼的入站 SIP INVITE，已进入组呼正在进行的步骤 15)g)。此时该组的进行中紧急状态为 `false`，且来件的紧迫险情指示为 `true`。

## 记下发起紧迫险情呼叫的用户

CF 须缓存该 MCPTT 用户已发起紧迫险情呼叫这一事实。缓存不以组的紧迫险情状态为 `false` 或 `true` 中的某个取值为前提。（§10.1.1.4.2，步骤 15)g)、g)i)）

## 组状态为 false：改为 true，向其他通话参与者发 re-INVITE

按 15)g)ii) 检查时，该组的进行中紧迫险情状态为 `false`。CF 须把组的进行中紧迫险情状态设为 `true`，按 §6.3.3.1.15 为这次紧迫险情组呼生成 SIP re-INVITE，并发给组呼的其他通话参与者。（§10.1.1.4.2，步骤 15)g)ii)A)–C)）

## 收到对上述 re-INVITE 的 200 后与媒体面交互

按 15)g)ii) 检查时，该组的进行中紧迫险情状态为 `false`。CF 收到针对 15)g)ii) 所发 SIP re-INVITE 的 SIP 200 (OK) 响应。CF 须按 TS 24.380 与媒体面交互。这里的 200 是其他参与者一侧对 re-INVITE 的响应，不是 CF 对最初入站 INVITE 的答复。（§10.1.1.4.2，步骤 15)g)ii)D)）

## 组状态为 true：向其他已附属成员逐人发通知

按 15)g)iii) 检查时，该组的进行中紧迫险情状态为 `true`。CF 须按 §6.3.3.1.11 为组内其他每一名已附属成员生成 SIP MESSAGE，通知该用户的紧迫险情指示。在 `application/vnd.3gpp.mcptt-info+xml` 正文中将 `<imminentperil-ind>` 设为 `true`，并按 TS 24.229 发送。（§10.1.1.4.2，步骤 15)g)iii)A)、B)）

## 适用边界

ii) 和 iii) 在原文各写一个 if，不是明写的 else。条款没有说明 ii) 把值改为 `true` 后是否为 iii) 重读状态，因此不能断言同一来件必然发两种请求，也不能仅凭这里断言二者互斥。

re-INVITE 的对象是其他通话参与者；MESSAGE 的对象是组内其他已附属成员。条款没有把这两份名单视为相同，也没有说 re-INVITE 的 200 表示其他成员均已收到通知。

[规范原文：TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [CF 怎样判断组呼是否已经在进行？](cf-incoming-admission-group-session.md)
- [接收端收到带优先级指示的 re-INVITE 后怎样更新状态？](receive-prearranged-group-call-priority-reinvite-at-mcptt-client.md)
