# 撤销紧急组呼时，为什么有权限也可能收到 403？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.4.7。控制 MCPTT 功能（CF）收到针对按需预安排 MCPTT 组会话的 SIP re-INVITE。请求的 `application/vnd.3gpp.mcptt-info+xml` 消息体含有值为 `false` 的 `<emergency-ind>`。以下是两个会终止此次处理的拒绝分支。

## 未获准撤销紧急组呼，必须拒绝

按 §6.3.3.1.13.4 判定请求无权撤销 MCPTT 紧急组呼。CF 必须用 SIP 403 (Forbidden) 拒绝该 re-INVITE，按 TS 24.229 发出响应并跳过余下步骤。（§10.1.1.4.7；步骤 7)、7)a)、d)）

## 请求已获准，另一名紧急用户正在发送媒体时也必须拒绝

请求按 §6.3.3.1.13.4 获准。CF 按 TS 24.380 与媒体面交互，判定另一名用户既处于紧急状态，又正在发送媒体。CF 仍须用 SIP 403 (Forbidden) 拒绝该 re-INVITE，按 TS 24.229 发出响应并跳过余下步骤。授权结果不同，响应码相同。（§10.1.1.4.7；步骤 7a)、7a)a)、d)）

## 两种拒绝都在响应中返回 emergency-ind=true

步骤 7) 或 7a) 的拒绝条件成立。CF 必须按附录 F.1 在 403 响应中加入 `application/vnd.3gpp.mcptt-info+xml` 消息体，把 `<emergency-ind>` 设为 `true`。这不是照抄请求中的 `false`。（§10.1.1.4.7；步骤 7)b)、7a)b)）

## 何时还要在 403 中写 alert-ind=true？

步骤 7) 或 7a) 的拒绝条件成立。来件明确带有值为 `false` 的 `<alert-ind>`，且该 MCPTT 用户仍有未撤销的紧急告警。CF 必须在 403 的同一类型消息体中加入值为 `true` 的 `<alert-ind>`。仅凭紧急呼叫撤销被拒，不能推出响应必带此告警字段。（§10.1.1.4.7；步骤 7)c)、7a)c)）

## 适用边界

7a) 检查的是同一名其他用户是否同时满足两个条件。不能把另有用户处于紧急状态单独当成 7a) 的拒绝依据，也不能单凭 403 就断定请求方无权撤销。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查通过拒绝检查后如何更新状态和缓存](cf-reinvite-emergency-cancel-state-and-cache.md)
- [查客户端收到撤销请求的响应后如何处理](handle-prearranged-group-emergency-cancel-response-at-client.md)
