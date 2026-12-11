# 聊天组呼的 INVITE 已带关联组标识，始发侧参与功能按哪条流程转发？

在按需聊天组呼中，始发侧参与 MCPTT 功能收到 INVITE。如果来件带 `<associated-group-id>`，本条把 **`<mcptt-request-uri>` 里的组标识**判作 TGI（临时组标识）或基于预配置组的重组组标识。`<associated-group-id>` 的存在是分支条件；被判为上述两类之一的是另一个元素中的值。

这个分支规定三个动作：

1. 按 §6.3.2.1.10 生成新的 SIP INVITE。
2. 按 §6.3.2.1.1.1，基于从 MCPTT 客户端收到的 INVITE 中的 SDP offer，在新请求中放入 SDP offer。本项没有写成逐字复制。
3. 按 TS 24.229 转发 SIP INVITE。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.2.3.1.1，有 `<associated-group-id>` 分支开头及第 1–3 项。

相关：没有关联组标识时，另查[请求字段与通用位置正文处理](chat-pf-outgoing-invite-identities-media-and-priority.md)和[隐式话权请求下的位置报告](chat-pf-implicit-floor-location-and-forward.md)。两条路径之后，见[参与功能对响应的处理](chat-pf-response-delivery-and-implicit-affiliation.md)。
