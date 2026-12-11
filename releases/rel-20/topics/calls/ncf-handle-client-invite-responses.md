# 客户端对组呼 INVITE 返回 183、200 或 3xx–6xx，非控制 MCPTT 功能分别怎样应答和缓存？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.1.5.1。本页处理组的非控制 MCPTT 功能（NCF）邀请 MCPTT 客户端后，来自受邀客户端的响应。

**183（Session Progress）。** 非控制功能须缓存每条收到的 183。若该 183 还带有选项标签 `100rel`，须按 TS 24.229 向对应客户端方向发送 PRACK。`100rel` 是发 PRACK 的条件，不是缓存条件。（183 响应步骤 1–2）

**200（OK）。** 对每条 200，须按 TS 24.229 向该客户端方向发送 ACK，缓存这条 200，并按 RFC 4028 的规则和过程启动 SIP 会话定时器。若至少有一名参与者订阅了会议事件包，还须按 §10.1.3.5.2 向**所有订阅该事件包的参与者**发送 NOTIFY；这里不要求回 200 的客户端自己订阅。（200 响应步骤 1–4）

**3xx、4xx、5xx 或 6xx。** 须按 TS 24.229 向返回该响应的客户端方向发送 ACK。若缓存中还有来自这个客户端的临时响应，须移除这些临时响应。至于这条最终响应本身，另看流程入口：若因收到 §10.1.1.5.2 所述、发给组的非控制 MCPTT 功能的 SIP INVITE 而启动，须缓存这条 3xx–6xx 响应。（3xx–6xx 响应步骤 1–3）

## 适用边界

本节没有规定各类响应的缓存时长，也没有在 3xx–6xx 分支规定停止或重置会话定时器。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [回看非控制功能发出的客户端邀请](ncf-invite-clients-and-compose-offer.md)
- [对照另一侧：控制功能处理伙伴组返回的 403 或 200](handle-partner-group-invite-response-and-floor-info-at-controlling-function.md)
