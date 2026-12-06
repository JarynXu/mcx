# 按需预安排组呼：始发参与功能什么时候替用户启动隐式组归属？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.1 步骤 6)、7)。为主叫服务的参与 MCPTT 功能收到始发 INVITE，其 MCPTT 信息正文的 `<session-type>` 为 `prearranged`；此前检查未终止流程。

## 条件 A：用户未归属目标组，且这次优先呼叫已经获准

参与功能按 §9.2.2.2.11 判定：该 MCPTT ID 对应的用户未归属来件 `<mcptt-request-uri>` 或 `<associated-group-id>` 所标识的组；并且按 §6.3.2.1.8.1 判定，此次发起优先呼叫的请求已获授权。

两项同时成立，参与功能须执行 §9.2.2.2.12 的隐式归属流程。只知道用户未归属，并不足以满足条件 A。（§10.1.1.3.1.1；始发按需预安排组呼，步骤 6) 引导句和 6)a)）

## 条件 B：来件把远端发起指示设为 true

收到的 SIP INVITE 在 `application/vnd.3gpp.mcptt-info+xml` 正文中包含 `<remotely-initiated-call-request-ind>`，值为 `true`。

参与功能也须执行 §9.2.2.2.12。步骤 6) 用“或”连接 A、B；B 不另要求 A 中的未归属和优先呼叫授权两个条件同时成立。这不是对整通呼叫的授权。（§10.1.1.3.1.1；步骤 6)a) 末尾的 or 及 6)b)）

## 已经尝试归属，并因达到 N2 而失败：回 486，停止后续步骤

步骤 6) 已执行，但用户同时归属的组数已经达到 N2，因而这次归属没有成功。N2 来自对应 MCPTT 用户档 `<Common>` 内的 `<MaxAffiliationsN2>`，表示该用户可同时归属的 MCPTT 组总数。

参与功能须拒绝该始发 INVITE，返回 SIP 486 (Busy Here)，按照 §4.4 在 Warning 头中写 `102 too many simultaneous affiliations`，跳过余下步骤。不能仅凭这条规则把所有归属失败都回成 486/102。（§10.1.1.3.1.1；步骤 7) 及 NOTE 4；与步骤 5) 的并发组呼数区分）

## 优先呼叫可以有例外，不保证一定腾出名额

来件的紧急指示或紧迫险情指示为 `true`，且按 §6.3.2.1.8.1 判定，此次发起优先呼叫的请求已获授权。

注 5 说明，参与功能可按本地策略对该用户的 N2 上限作例外处理；另一种做法是取消该用户的一项较低优先级归属，给新归属留出名额。注释没有要求一定放宽上限或一定取消旧归属。（§10.1.1.3.1.1；步骤 7) 后的 NOTE 5）

## 适用边界

这里判定是否启动隐式归属，以及特定失败如何拒绝组呼。启动不等于归属完成；N2 限制同时归属的组数，不是限制同时进行的组呼数。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查步骤 6)a) 引用的 §9.2.2.2.11：怎样判断用户已归属目标组。](../groups/participating-server-determines-client-affiliation-from-stored-state.md)
- [查步骤 6) 调用的 §9.2.2.2.12：怎样启动隐式归属。](../groups/start-implicit-affiliation-for-sending-mcptt-client.md)
- [区分启动归属和之后对该归属的完成或取消。](../groups/complete-or-cancel-implicit-mcptt-group-affiliation.md)
- [对照进入隐式归属前的请求检查](admit-on-demand-prearranged-group-invite-at-originating-participating-function.md)
- [查通过归属检查后，按哪种组标识构造 INVITE](route-on-demand-prearranged-group-invite-at-originating-participating-function.md)
- [已执行隐式归属时，查收到成功或失败响应后的处理](handle-originating-on-demand-group-invite-response-at-participating-function.md)
