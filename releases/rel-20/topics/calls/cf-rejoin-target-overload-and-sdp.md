# 重入组呼的 INVITE 已带会话标识，控制功能何时回 500、404 或 488？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.5.1。控制 MCPTT 功能（CF）收到重入预安排组呼的 SIP INVITE。来件用 Request-URI 中的 MCPTT 会话标识指向要重新加入的会话；各项检查按步骤执行。

## 资源不足或有拥塞风险时，500 和 Retry-After 都是可选的

CF 因资源不足而无法处理请求，或存在拥塞风险。CF 可以用 SIP 500 (Server Internal Error) 拒绝该 INVITE；选择返回 500 时，还可以按 RFC 3261 在响应中加入 Retry-After。未在此步拒绝时，继续余下步骤。（§10.1.1.4.5.1；引导句、步骤 1)）

## 带紧急或紧迫险情指示时，为什么仍要看授权？

若 INVITE 的紧急指示为 true，且按 §6.3.3.1.13.2 已认定这是获准发起 MCPTT 紧急组呼的请求；或者紧迫险情指示为 true，且按 §6.3.3.1.13.5 已认定这是获准发起 MCPTT 紧迫险情组呼的请求。注 1 说明 CF 可以按本地策略选择接受。仅有指示不等于已经获准，也不产生必须接受的义务。（§10.1.1.4.5.1；步骤 1) 后注 1）

## 会话标识所指的组呼不存在，返回 404

处理到步骤 2)，Request-URI 内的 MCPTT 会话标识所代表的 MCPTT 组呼不存在。CF 必须用 SIP 404 (Not Found) 拒绝请求。这里检查的是标识所指的组呼，不是在判断来件有没有携带标识。（§10.1.1.4.5.1；引导句、步骤 2)）

## 媒体参数不被接受，或未提供 MCPTT 语音编解码器，返回 488

处理到步骤 3)。CF 必须同时检查媒体参数是否可接受，以及 SDP offer 是否提供 MCPTT 语音编解码器。任一项不满足，就用 SIP 488 (Not Acceptable Here) 拒绝；两项都满足，才继续后续检查。（§10.1.1.4.5.1；步骤 3)）

## 适用边界

此段没有给出 Retry-After 的固定时长，也不能从 Request-URI 带有会话标识推断该组呼存在或用户已获准加入。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [通过会话与媒体检查后，哪些情况触发 403](cf-rejoin-feature-tags-and-join-authorization.md)
- [查客户端如何构造按需重入的初始 INVITE](rejoin-on-demand-prearranged-mcptt-group-session-with-initial-invite.md)
- [查参与功能如何取得并映射重入会话标识](map-rejoin-invite-target-from-incoming-invite-or-refer-at-participating-function.md)
