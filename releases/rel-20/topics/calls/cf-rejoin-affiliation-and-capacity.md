# 重入预安排组呼时，未归属与满员分别怎样处理？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.5.1。控制 MCPTT 功能（CF）收到重入用的 SIP INVITE；其 Request-URI 含有一个进行中的 MCPTT 会话的标识。以下判断适用于请求已处理到相应步骤时。

## 403 / 120：查的是会话标识关联的组

若依 §6.3.6，MCPTT ID 所标识的用户未归属于该会话标识关联的 MCPTT 组，CF 须返回 SIP 403 (Forbidden)，按 §4.4 将 Warning 头的警告文本设为 `120 user is not affiliated to this group`。重入步骤 8) 没有另列隐式归属资格条件。（§10.1.1.4.5.1；步骤 8)）

## 检查 Resource-Priority，不等于给予优待

处理重入 INVITE 的步骤 9) 时，CF 须检查请求是否带有 `Resource-Priority` 头；是否按 TS 24.229 对该 SIP 请求给予优待，则由 CF 决定。（§10.1.1.4.5.1；步骤 9)）

## 满员时，能否让出一个名额？

已达到 TS 24.481 规定的 `<on-network-max-participant-count>`，且本地策略认定 INVITE 中 MCPTT ID 所标识的用户比会话中某个现有用户优先级高。CF 可以按 §10.1.1.4.4.3 移出一名参与者，步骤 10)a) 随后指示跳过 10)b)。条款没有规定一定移出优先级最低的人。（§10.1.1.4.5.1；步骤 10) 和 10)a)）

## 策略可以看哪些信息？

决定是否让用户重入已满员的会话时，本地策略可参考 TS 24.481 组文档中该用户的 `<user-priority>`、`<participant-type>` 和其他用户信息，也可考虑 INVITE 是否带紧迫险情或紧急指示。注 2 没有指定这些输入的权重。（§10.1.1.4.5.1；步骤 10)a) 后的注 2）

## 486 / 122：返回给始发网络

处理重入 INVITE 的步骤 10) 时，若已达到 `<on-network-max-participant-count>` 且处理进入 10)b)（未被 10)a) 跳过），CF 须按 §4.4 向始发网络返回 SIP 486 (Busy Here)，警告文本为 `122 too many participants`。未达到上限时，继续后续步骤。（§10.1.1.4.5.1；步骤 10) 和 10)b)）

## 适用边界

不能从 Resource-Priority 头或紧急指示推断重入一定获准；本段不规定人数上限的具体值。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照另一种入口：已有组呼收到预安排组呼邀请时，步骤 15 怎样判断隐式归属？](cf-ongoing-call-admission-affiliation-and-authorization.md)
- [对照已在进行的组呼收到预安排组呼邀请时的容量处理](cf-ongoing-call-admission-capacity-and-priority.md)
