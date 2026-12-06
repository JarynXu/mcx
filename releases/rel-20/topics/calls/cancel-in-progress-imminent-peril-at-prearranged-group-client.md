# 取消预安排组的紧迫险情：何时发 re-INVITE，收到响应后改哪种状态？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.2.1.5，限于 MCPTT 客户端处理用户对预安排组的紧迫险情取消请求。按需会话和预建立会话都适用。

## 先看组呼是否正在进行，再选 SIP 方法

MCPTT 用户请求取消预安排组正在生效的紧迫险情。

正在进行该预安排组呼时，客户端须按 TS 24.229 [4] 和本节细则生成 SIP re-INVITE；否则按 §10.1.6.2.1 的客户端流程生成 SIP MESSAGE。选择依据是有没有正在进行的组呼，不是会话是否预建立。（§10.1.1.2.1.5；入口两段：适用会话、用户请求及 ongoing/otherwise 分支）

## 用户无权取消：宜说明原因，须停止本节后续步骤

客户端按 §6.2.8.1.10 判断该 MCPTT 用户能否取消该组正在生效的紧迫险情状态。

判断为未授权时，客户端宜告诉用户其无此权限，并须跳过本节剩余步骤。提示是建议，停止是要求。（§10.1.1.2.1.5；客户端步骤 1)a)–b)）

## 正文写组标识；发起用户的 MCPTT ID 由参与功能补入

客户端通过权限检查，按本节准备 re-INVITE。

须按 §6.2.8.1.11 填写 `application/vnd.3gpp.mcptt-info+xml` 正文，并携带 Resource-Priority 头、遵循 §6.2.8.1.12。在 `<mcpttinfo>` 内的 `<mcptt-Params>` 中，将 `<session-type>` 设为 `prearranged`，`<mcptt-request-uri>` 设为组标识。客户端不把发起用户的 MCPTT ID 写入正文；注 1 说明，发起侧参与 MCPTT 功能会把该 ID 写入它所发送的 SIP re-INVITE 正文。（§10.1.1.2.1.5；客户端步骤 2)–4)b)、注 1）

## 两种会话都要带 SDP offer，预建立会话以已协商参数为依据

客户端在按需或预建立会话内发送这条 re-INVITE。

Contact 须按 RFC 3840 [16] 带 `g.3gpp.mcptt` 媒体特性标签。两种会话都须带符合 TS 24.229 [4] 的 SDP offer：按需会话另按 §6.2.1 的细则；预建立会话以该会话已协商的参数为依据。注 2 说预建立会话所提供的语音媒体流及发言权控制实体的媒体级描述预期与原先协商的一致，不是要求整份 SDP 逐字相同。最后须按 TS 24.229 [4] 发送 re-INVITE。（§10.1.1.2.1.5；客户端步骤 5)–8)、注 2）

## re-INVITE 收到 2xx：组状态和组呼状态分别更新

客户端收到了该 re-INVITE 的 SIP 2xx 响应。

须按 TS 24.380 [5] 与用户面交互，把该组的紧迫险情组状态设为 `MIG 1: no-imminent-peril`，并把该组的紧迫险情组呼状态设为 `MIGC 1: imminent-peril-gc-capable`。MIGC 1 表示具备紧迫险情组呼能力，不是已经进入紧迫险情组呼。（§10.1.1.2.1.5；2xx 响应步骤 1)–3)）

## re-INVITE 收到 4xx/5xx/6xx：指示为 true 或未带指示才落入此分支

客户端收到了该 re-INVITE 的 SIP 4xx、5xx 或 6xx 响应。

若 `application/vnd.3gpp.mcptt-info+xml` 正文内的 `<imminentperil-ind>` 为 `true`，或者响应不含带该元素的这种正文（缺正文或缺元素），须把该组的紧迫险情组状态设为 `MIG 2: in-progress`。注 3 将其解释为这次取消请求被拒。此处未要求设置 MIGC，也未规定元素存在且显式为 `false` 时的动作。（§10.1.1.2.1.5；4xx/5xx/6xx 响应步骤 1)a)–b)、then、注 3）

## 适用边界

取消的是紧迫险情状态，不等于释放组呼。下述响应规则只针对 re-INVITE；此节没有给出 MESSAGE 的响应处理，也没有指定 4xx/5xx/6xx 中险情指示显式为 false 时该设什么状态。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照：预建立会话如何建立，媒体何时激活？](on-network-pre-established-session-setup-and-media-activation.md)
- [对照：发起端如何处理按需预安排组呼的初始 INVITE 响应？](handle-on-demand-prearranged-group-invite-outcome-at-originator.md)
- [对照撤销紧急状态的请求](request-cancel-in-progress-emergency-on-prearranged-mcptt-group.md)
- [对照撤销紧急状态怎样处理应答](handle-prearranged-group-emergency-cancel-response-at-client.md)
