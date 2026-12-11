# 加入已有组呼时，200 OK 怎么回答 SDP，为什么有了 123 还可能带 149？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.2。预安排 MCPTT 组呼已在进行，控制 MCPTT 功能（CF）处理加入请求，未在前面的步骤拒绝请求。

## 用 SDP answer 回答来件里的 offer，并标明会话已存在

CF 须按 §6.3.3.2.3.2 生成 SIP 200 (OK)，按 §6.3.3.2.1 在响应里放入对入站 SIP INVITE 中 SDP offer 的 SDP answer。响应还须按 §4.4 带上警告文本 `123 MCPTT session already exists`。123 是警告码，响应状态仍是 200。（§10.1.1.4.2；步骤 15)h)–j)）

## 紧急告警请求未获授权时附加 149

收到的 SIP re-INVITE 带有值为 true 的 alert indication，且按 §6.3.3.1.13.1 判定，该 MCPTT 紧急告警请求未获授权。

CF 须按 §4.4 在同一个 200 OK 的 Warning 头中写入 `149 SIP INFO request pending`。此处判定的是紧急告警请求的授权。（§10.1.1.4.2；步骤 15)k)）

## 请求紧迫险情，但组内已有紧急呼叫时也附加 149

收到的 SIP re-INVITE 中，`application/vnd.3gpp.mcptt-info+xml` 消息体的 `<imminentperil-ind>` 为 true，同时该组的 in-progress emergency state 为 true。

CF 须按 §4.4 在同一个 200 OK 的 Warning 头中写入 `149 SIP INFO request pending`。注 8 解释：组里正在进行优先级更高的紧急呼叫，拒绝的是请求中的紧迫险情呼叫诉求；请求本身按紧急级别的优先级获准。（§10.1.1.4.2；步骤 15)l)、注 8）

## 适用边界

15)i) 的原文写的是收到的 INVITE，15)k)、l) 写的是收到的 re-INVITE。不能据这两项把 149 作为所有首次 INVITE 的 200 响应必带的警告。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查看 200 OK 要发给谁，以及带 149 时收到 ACK 后怎么处理](cf-ongoing-call-response-delivery.md)
