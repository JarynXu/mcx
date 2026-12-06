# 取消预安排组的紧急状态：客户端发 re-INVITE 还是 MESSAGE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.1.4。这里说的是客户端收到用户请求后，如何请求取消预安排组的进行中紧急状态；按需会话和预建立会话都适用。

## 有没有正在进行的预安排组呼，决定用哪种 SIP 请求

MCPTT 用户要求取消预安排组的进行中紧急状态。

若客户端正处于该预安排组呼中，须按 TS 24.229 [4] 的 UE 始发会话流程和本条补充规则生成 SIP re-INVITE；否则须按 §12.1.1.5 的客户端流程生成 SIP MESSAGE。分支看的是有没有正在进行的组呼，不是会话按需建立还是预先建立。（§10.1.1.2.1.4；条首适用范围和 Upon receiving a request 段）

## 无权取消：宜提示用户，必须停止本条后续步骤

按 §6.2.8.1.7 判定，该用户无权取消目标组的进行中紧急状态。

客户端宜告诉用户其无权取消（should）；必须跳过本条剩余步骤（shall）。两者的约束强度不同。这里没有规定客户端发送某个 SIP 错误码。（§10.1.1.2.1.4；步骤 1)、1)a)–b)）

## 取消紧急状态时，按是否一并取消他人的告警选择正文规则

客户端生成取消请求的 re-INVITE，走到正文构造步骤。

只取消组紧急状态，或顺带取消自己发起的 MCPTT 紧急告警，须按 §6.2.8.1.3 填写 `application/vnd.3gpp.mcptt-info+xml` 正文。若同时取消另一名 MCPTT 用户发起的紧急告警，仍用同一种 MIME 类型，但须按 §6.2.8.1.14 填写。可选的是是否连自己的告警一起取消，不是要不要带正文。（§10.1.1.2.1.4；步骤 2)、3)）

## 客户端正文标明预安排组及组标识，不填始发用户的 MCPTT ID

客户端填写此 re-INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文。

在 `<mcpttinfo>` 内的 `<mcptt-Params>` 中，须把 `<session-type>` 设为 `prearranged`，把 `<mcptt-request-uri>` 设为组标识。注 1 说明：客户端正文不含始发用户的 MCPTT ID；始发侧参与 MCPTT 功能会把它加进自己发出的 SIP INVITE 正文。注中写的是 INVITE，不是说客户端此时另发一条初始 INVITE。（§10.1.1.2.1.4；步骤 4)、4)a)–b) 与注 1）

## 两种会话都带 SDP offer；预建立会话以先前协商的参数为基础

要在按需会话或预建立会话内发送取消紧急状态的 SIP re-INVITE。

两者都须按 TS 24.229 [4] 带 SDP offer。按需会话还遵循 §6.2.1 的补充规则；预建立会话则以该会话已协商的参数为基础。注 2 说，预建立会话中，所提议的 MCPTT 语音流和媒体话权控制实体这两个媒体级描述段预期与先前协商的一样；不是要求整个 SDP 必须不变。（§10.1.1.2.1.4；步骤 6)、7) 与注 2）

## re-INVITE：Contact 带 MCPTT 特性标签，还要带 Resource-Priority

客户端按本条构造并发送取消紧急状态的 re-INVITE。

须按 RFC 3840 [16] 在 `Contact` 头字段中包含 `g.3gpp.mcptt` 媒体特性标签；须包含 `Resource-Priority` 头字段并遵循 §6.2.8.1.2；再按 TS 24.229 [4] 发送该 SIP re-INVITE。（§10.1.1.2.1.4；步骤 5)、8)、9)）

## 适用边界

取消组的紧急状态不等于释放组呼，也不等于一并取消所有紧急告警。本页只到发出请求，不据此判定取消成功。没有正在进行的预安排组呼时，MESSAGE 的具体构造见 §12.1.1.5，不照搬 re-INVITE。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照按需预安排组呼的初始 INVITE。](start-on-demand-prearranged-group-invite-at-originating-mcptt-client.md)
- [看用户配置中哪些紧急组呼动作需要授权。](../identity/mcptt-mcvideo-user-profile-group-emergency-action-permissions.md)
- [单看在网组紧急告警的取消，区别于本页的组紧急状态。](on-network-group-emergency-alert-cancellation.md)
- [查客户端怎样处理紧急状态撤销的响应](handle-prearranged-group-emergency-cancel-response-at-client.md)
- [对照撤销紧迫险情的请求和应答](cancel-in-progress-imminent-peril-at-prearranged-group-client.md)
