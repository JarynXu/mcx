# 聊天组呼中，客户端发出紧急状态撤销请求后，怎样按响应更新组、组呼和告警状态？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.3。按需会话和预建立会话均适用。客户端在聊天组呼中发出撤销进行中紧急状态的 SIP re-INVITE。MEG 是组的紧急状态，MEGC 是组呼的紧急状态，MEA 是紧急告警状态。

**收到 2xx（响应段步骤 1–3）。** 客户端须把该组设为 MEG 1（no-emergency）、把该组的组呼设为 MEGC 1（emergency-gc-capable）。这两项不取决于告警是否撤销。要把告警设为 MEA 1（no-alert），本段还要求三项同时成立：

- 当前告警为 MEA 4（Emergency-alert-cancel-pending）；
- 已发 re-INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文不含 `<originated-by>`；
- 对优先组呼请求的 2xx 响应中，没有 §4.4 所述、警告文本中 `mcptt-warn-code` 为 `149` 的 `Warning` 头字段。这里排除的是指定警告，不是所有 `Warning`。

**收到 4xx、5xx 或 6xx（响应段步骤 1–3）。** 客户端须把该组设为 MEG 2（in-progress）。注 3 说明撤销请求被拒时会话状态不变，会话仍按 MCPTT 紧急组呼级优先级继续。告警状态要分开判断：

- **设为 MEA 3（emergency-alert-initiated）：** 响应的 `application/vnd.3gpp.mcptt-info+xml` 正文中 `<alert-ind>` 为 `true`，且**已发请求**的该类型正文中没有 `<originated-by>`。
- **恢复进入本流程前的 MEA 值：** **响应本身**既不含带 `<alert-ind>` 的上述类型正文，也不含 `<originated-by>`。这里两项都查响应；有 `<alert-ind>` 但值为 `false` 不属于元素缺失。

**另收到 SIP INFO（本条末段）。** 如果请求的 `Request-URI` 含有标识正在进行的组会话的 MCPTT 会话 ID，客户端须按 §6.2.8.1.13 处理。INFO 是另一个请求，不是撤销响应。

## 适用边界

这里没有给 3xx 指定状态变更，也没有为拒绝响应另指定 MEGC 值。不能从组退出紧急状态推断告警一定已清除。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.3。

相关：[对照预安排组呼的紧急撤销响应](handle-prearranged-group-emergency-cancel-response-at-client.md)；[对照聊天组呼初始 INVITE 的响应](chat-invite-responses-and-session-info.md)。
