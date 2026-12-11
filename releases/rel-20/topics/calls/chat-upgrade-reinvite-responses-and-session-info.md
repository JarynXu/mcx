# 客户端请求把聊天组呼升级为紧急或紧迫险情后，怎样处理 re-INVITE 的响应和会话内 INFO？

在受限聊天组呼的按需会话或预建立会话中，MCPTT 客户端用 SIP re-INVITE 请求把组呼升级为紧急或紧迫险情。收到该请求的响应时，客户端按响应类别处理：

| 收到的响应 | 客户端须执行的动作 |
|---|---|
| SIP 2xx | 按 TS 24.380 与用户面交互，并执行 TS 24.379 §6.2.8.1.4 的动作。两项都要做。 |
| SIP 4xx、5xx 或 6xx | 执行 TS 24.379 §6.2.8.1.5 的动作。本段没有给 3xx 指定同一处理。 |

SIP INFO 是另一个请求。若其 `Request-URI` 含有 MCPTT 会话 ID，且该 ID 标识一个正在进行的组会话，客户端须按 §6.2.8.1.13 处理。该规则不以先收到某类 re-INVITE 响应为条件。

本条末段给的是处理入口，没有列出具体用户面消息或状态机赋值。依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.2.1.4 的 2xx 响应段、4xx/5xx/6xx 响应段与末段。

要查客户端发出的请求怎样携带 SDP 和位置，见[升级 re-INVITE 的内容与发送](chat-upgrade-reinvite-sdp-floor-location-and-send.md)。若客户端是[收到重邀、需要发 200 OK 的一方](chat-reinvite-client-ok-contact-and-sdp.md)，应查接收端流程。
