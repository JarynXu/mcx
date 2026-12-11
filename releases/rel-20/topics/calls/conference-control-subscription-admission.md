# 组呼的控制功能收到会议事件订阅，什么时候回 403，什么时候回 480？

**广播组呼回 480；符合非广播分支入口、但组文档不允许订阅，才回这里的 403。** 判断广播看该呼叫**发起时**是不是广播组呼。控制 MCPTT 功能收到这类广播组呼的会议事件 SUBSCRIBE，须按 TS 24.229 生成并发送 SIP 480 (Temporarily Unavailable)，在 Warning 头里按 §4.4 写入 `105 subscription not allowed in a broadcast group call`。

**非广播分支怎样进入？** [参与功能转来的 SUBSCRIBE](conference-pf-subscribe-session-mapping.md) 是一种来路。控制功能按 §10.1.3.4.1 检查的入站条件如下，须同时满足：

- 组呼不是以广播组呼发起的。请求带 `application/vnd.3gpp.mcptt-info+xml` 正文，`<mcptt-request-uri>` 是这场组会话的组标识。另一个元素 `<mcptt-calling-user-id>` 可以是**本会话参与者的 MCPTT ID**，也可以是**临时组会话中某非控制 MCPTT 功能的组成组 ID**。
- `P-Asserted-Service` 含 MCPTT ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`（RFC 6050，按 TS 24.229 编码），`Accept` 含 `application/conference-info+xml`。

控制功能随后查 TS 24.481 组文档中的 `<on-network-allow-conference-state>`，核对它是否允许 **`<mcptt-calling-user-id>` 对应的用户或组成组**订阅。如果不允许，须以 SIP 403 (Forbidden) 拒绝，按 §4.4 给出 Warning 文本 `138 subscription of conference events not allowed`，不再处理余下步骤。本条没把“请求缺少入口字段”也归为这个 403。

允许订阅时，控制功能须按 RFC 6665、RFC 4575 处理请求，缓存订阅信息，并[发送会议状态通知](conference-control-notification-triggers.md)。如果这还是**临时组会话中首次收到参与者的 SUBSCRIBE**，控制功能还须[向该会话中的所有非控制 MCPTT 功能订阅会议事件包](conference-control-subscribe-to-partner-groups.md)。另一侧收到订阅时，见[非控制功能怎样核对组成组](conference-ncf-subscribe-constituent-group.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.3.4.1 非广播分支入站条件 1–4、处理步骤 1–5；广播分支步骤 1–3。
