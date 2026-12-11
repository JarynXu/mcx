# 按需聊天组呼中，客户端如何区分初始 INVITE 的应答和会话内的 INFO 请求？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.2.2.1.1。MCPTT 客户端按本条发起或加入按需聊天组呼。应答段针对客户端发出的初始 SIP INVITE；本条末段另有接收 SIP INFO 请求的条件。

**初始 INVITE 收到 2xx。** 客户端须按 TS 24.380 与用户面交互，也可以按 §10.1.3.1 订阅会议事件包。前者必须做，后者可选（2xx 段步骤 1、3）。

成功或失败响应还可能触发一项与组呼状态有关的动作。两条分支看的都是以下任一状态：

- 紧急组呼：MEGC 2（emergency-call-requested）或 MEGC 3（emergency-call-granted）；
- 紧迫险情组呼：MIGC 2（imminent-peril-call-requested）或 MIGC 3（imminent-peril-call-granted）。

命中任一状态时，若收到的是 **2xx**，客户端须执行 §6.2.8.1.4（2xx 段步骤 2）；若收到的是 **4xx、5xx 或 6xx**，则须执行 §6.2.8.1.5。这里看的是 MEGC／MIGC 组呼状态，不是构造邀请时检查的 MEG／MIG 组状态。

**另外收到 SIP INFO 请求。** 如果它的 Request-URI 含有标识某个正在进行的组会话的 MCPTT 会话 ID，客户端须按 §6.2.8.1.13 处理（本条末段）。INFO 是收到的新请求，不是 INVITE 的响应。

## 适用边界

本段仅把指定条件指向相应子条款，不能据此断定会话已经取得话权，也不能从 2xx 断定客户端已订阅会议事件。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.2.2.1.1。

相关：[按需聊天组呼的 SDP、隐式话权请求与位置报告](chat-invite-sdp-implicit-floor-and-location.md)；[对照：预安排组呼的始发客户端如何处理应答](handle-on-demand-prearranged-group-invite-outcome-at-originator.md)。
