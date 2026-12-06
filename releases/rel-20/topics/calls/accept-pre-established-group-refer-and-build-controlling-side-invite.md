# 预建立组呼：参与功能何时回 REFER 的 200，怎样生成给控制侧的 INVITE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.2 步骤 11)–18)。主叫侧参与 MCPTT 功能（PF）处理预建立会话中的预安排组呼请求；来件是本节入口所述的 SIP REFER，此前检查未终止流程。

## 用户未归属且优先请求获准，或远端发起标志为 true：启动隐式归属

第一种：按 §9.2.2.2.11 判断，用户未归属 REFER 指明的目标组，且按 §6.3.2.1.8.1 判定用户获准发起这次优先呼叫。第二种：收到的 REFER 的 `application/vnd.3gpp.mcptt-info+xml` 正文中，`<remotely-initiated-call-request-ind>` 为 `true`。

两种条件任一成立，PF 须执行 §9.2.2.2.12。第一种自身的两个条件必须同时成立；第二种是独立入口。这里启动的是组归属，不等于建立 REFER 的隐式事件订阅。（§10.1.1.3.1.2；步骤 11)、11)a) 与 11)b)）

## 隐式归属因名额已满而失败：对 REFER 回 486/102，停止后续步骤

步骤 11) 已执行，但因该 MCPTT 用户已有 N2 项同时归属而失败。N2 是可同时归属的 MCPTT 组总数，取自对应用户配置档 `<Common>` 内的 `<MaxAffiliationsN2>`；不是同时通话数。

PF 须拒绝 REFER，回 SIP 486 (Busy Here)，按 §4.4 在 Warning 头写 `102 too many simultaneous affiliations`，跳过余下步骤，因而不发后面的 200。这个拒绝条件不是泛指一切归属失败。（§10.1.1.3.1.2；步骤 12) 和注 9）

## 已获授权的优先呼叫，N2 上限可以有例外

REFER 中的紧急或紧迫险情指示为 `true`，且按 §6.3.2.1.8.1 判定这次优先呼叫的始发请求已获授权。

注 10 说明，PF 可以按本地策略为该用户放宽 N2 限制；另一种做法是取消该用户的一项较低优先级归属，为新归属腾出名额。注释没有要求一定放宽或一定取消。（§10.1.1.3.1.2；步骤 12) 后的注 10）

## 先回 REFER 的最终 200，再构造 INVITE

前述拒绝条件没有终止这次 REFER 流程，PF 走到步骤 13)。

PF 须按 TS 24.229 生成最终 SIP 200 (OK)，并向 MCPTT 客户端发送。注 11 说明：按 RFC 4488，响应里的 `Refer-Sub: false` 表明 PF 没有创建隐式订阅。这里回应的是客户端的 REFER；控制侧的 INVITE 到下一步才生成。（§10.1.1.3.1.2；步骤 13)、注 11、步骤 14)；与步骤 15) 的先后关系）

## INVITE 的 Request-URI 是控制侧服务标识，正文才填目标组标识

PF 已向客户端发送 REFER 的响应，开始构造出向 INVITE。

PF 须按 §6.3.2.1.4 生成 INVITE，将 Request-URI 设为步骤 10) 确定的公共服务标识（PSI）。另外，沿入站 REFER 的 Refer-To 中的 `cid` URL 找到 `application/resource-lists+xml` 正文，取 `<resource-lists>` → `<list>` → `<entry>` 的 `uri` 属性所载的组标识，复制到 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文的 `<mcptt-request-uri>`。这两处填写的对象不同。（§10.1.1.3.1.2；步骤 15)–17)；PSI 引自同节步骤 10)）

## 入站 REFER 带 Resource-Priority 时，出站 INVITE 沿用其值

从 MCPTT 客户端收到的 REFER 中含 `Resource-Priority` 头字段。

PF 须按 TS 24.229 在 INVITE 中加入该头字段，取入站 REFER 中的值。注 12 说明，PF 把这个头字段的核验留给控制 MCPTT 功能；原值被转交，不表示它已通过控制侧核验。（§10.1.1.3.1.2；步骤 18) 和注 12）

## 适用边界

REFER 的最终响应与后续 INVITE 的响应属于不同请求。这里的 200 不证明控制侧已接受 INVITE、隐式归属已完成或组呼媒体已经建立。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [从客户端一侧看，REFER 的 cid 和资源清单中的组标识怎样填写。](originate-prearranged-group-call-over-pre-established-session-at-client.md)
- [若满足步骤 11)，转到被引用的 §9.2.2.2.12 看隐式归属怎样启动。](../groups/start-implicit-affiliation-for-sending-mcptt-client.md)
- [对照按需组呼：来件是初始 INVITE，不是预建立会话的 REFER。](trigger-implicit-affiliation-for-originating-on-demand-prearranged-group-call.md)
- [回看组标识与控制功能 PSI 的来源](validate-priority-and-find-group-control-for-pre-established-refer.md)
- [看出站 INVITE 的位置填写和 302 分支](forward-location-and-handle-provisional-or-302-for-pre-established-group-call.md)
- [区分早先的 REFER 200 与后续 INVITE 的响应](handle-pre-established-group-invite-response-and-priority-info-at-participating-function.md)
