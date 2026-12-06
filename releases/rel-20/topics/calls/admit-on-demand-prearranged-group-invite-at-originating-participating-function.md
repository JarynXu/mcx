# 主叫侧参与功能收到按需预安排组呼 INVITE：哪些条件会导致拒绝？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.1。主叫侧参与 MCPTT 功能收到供其处理的 SIP INVITE，且 application/vnd.3gpp.mcptt-info+xml 正文的 `<session-type>` 为 `prearranged`。这里是按需预安排组呼入口，不是被叫端的接听流程。

## 从业务正文取组标识和两种优先指示

主叫侧参与功能解释这条 INVITE 中的组标识、紧急指示或紧迫险情指示。

组标识取自业务正文的 `<mcptt-request-uri>`，不是 SIP 请求行的 Request-URI。紧急指示取自同一类正文的 `<emergency-ind>`，紧迫险情指示取自 `<imminentperil-ind>`。这三项定义本身不构成优先呼叫授权。（§10.1.1.3.1.1；开头的术语 1)–3) 及接收 INVITE 的条件）

## 资源不足或有拥塞风险：可拒绝，Retry-After 也可选

参与功能因资源不足而无法处理请求，或存在拥塞风险。

参与功能可回 SIP 500，也可在该 500 中带 Retry-After；不在这一步拒绝则继续。注 1 说明：若紧急或紧迫险情指示为 true，且按 §6.3.2.1.8.1 判定为获准发起的优先呼叫，参与功能可按本地策略选择接受，并非必须放行。（§10.1.1.3.1.1；步骤 1)、注 1）

## P-Asserted-Identity 用来查主叫绑定；不存在或已过期回 404

参与功能处理发起者身份。

须由 INVITE 的 P-Asserted-Identity 中的公共用户身份确定主叫的 MCPTT ID。两者在服务授权时绑定（注 2 指向 §7.3）。若查不到绑定或已有绑定过期，须回 SIP 404，Warning 文本为 `141 user unknown to the participating function`（参与功能不认识该用户），并停止本节余下步骤。（§10.1.1.3.1.1；步骤 2)、注 2、步骤 2a)；Warning 见 §4.4）

## 已识别主叫，但不准发起此类组呼：回 403

参与功能的本地策略不授权该 MCPTT ID 对应的用户发起预安排组呼。

须拒绝该 INVITE，回 SIP 403，Warning 文本为 `109 user not authorised to make prearranged group calls`（用户无权发起预安排组呼）。此处是发起权限不符，不是查不到主叫身份。（§10.1.1.3.1.1；步骤 3)；Warning 见 §4.4）

## 未提供 MCPTT 话音编解码器：回 488

参与功能须校验媒体参数。

若收到的 INVITE 没有提供 MCPTT 话音编解码器，须拒绝并回 SIP 488；否则继续后续步骤。（§10.1.1.3.1.1；步骤 4)）

## 同时组呼数超限：通常回 486；优先呼叫另看本地策略

参与功能检查该用户同时参与的 MCPTT 组呼数是否超过用户配置档 `<MCPTT-group-call>` 中 `<MaxSimultaneousCallsN6>` 指定的上限（TS 24.484）。

按步骤 5)，超限须回 SIP 486，Warning 文本为 `103 maximum simultaneous MCPTT group calls reached`（达到同时组呼数上限）；未超限则继续。注 3 允许本地策略例外：紧急或紧迫险情指示为 true，且按 §6.3.2.1.8.1 获准发起优先呼叫时，可放宽该用户的同时会话数限制，不是免检或保证建呼。（§10.1.1.3.1.1；步骤 5)、注 3；Warning 见 §4.4）

## 适用边界

通过这些入口检查不等于组呼已建立。资源检查和同时组呼数超限各有一条优先呼叫注释；不能把它们解释为紧急呼叫可跳过身份、授权或编解码器检查。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照客户端构造 INVITE 时，组标识放在正文哪里。](compose-on-demand-prearranged-group-invite-body-at-client.md)
- [对照客户端收到响应后怎么处理；并非每种 403 都触发重新归属。](handle-on-demand-prearranged-group-invite-outcome-at-originator.md)
- [通过入口检查后，查何时执行隐式归属](trigger-implicit-affiliation-for-originating-on-demand-prearranged-group-call.md)
