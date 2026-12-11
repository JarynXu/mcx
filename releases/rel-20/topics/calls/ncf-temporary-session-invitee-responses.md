# 临时组会话中，受邀成员回复 INVITE 后，NCF 何时发 ACK 并与媒体面交互？

Rel‑20，TS 24.379 V20.1.0（Stage 3）§10.1.1.5.5。本过程开始时没有正在进行的预安排组会话，参与 MCPTT 功能向组的非控制 MCPTT 功能（NCF）发来 INVITE。NCF 已向受邀成员发出 INVITE；本页只看这些 INVITE 的响应。

如果受邀成员回的是 SIP 2xx，NCF 须按 TS 24.229 发 ACK 请求，并按 TS 24.380 与媒体面交互（成员 2xx 段步骤 1–2）。

对于受邀成员的其他 SIP 响应，本段要求按 TS 24.229 处理。原文说的是“2xx 以外的响应”，并没有加上“最终”这个限制。这个条件与前一段不同：前一段决定 NCF 是否改做控制功能，看的是**控制功能**回复的非 2xx **最终**响应，不是某个受邀成员的响应。

## 适用边界

本段没有列出对每种非 2xx 响应的缓存、重试或拒绝策略，也没有规定成员回复后要切换控制角色。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.5。

## 相关主题

- [对照控制功能的应答与后续角色](ncf-temporary-session-role-and-members.md)
- [另查 §10.1.1.5.1 中 NCF 邀请客户端的始发流程](ncf-handle-client-invite-responses.md)
