# 预建立组呼 REFER：何时不建订阅、拒绝优先请求或查找控制功能？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.2 步骤 6)–10)。为主叫服务的参与 MCPTT 功能（PF）正在处理预建立会话中的预安排组呼 REFER，已通过本节此前的入口检查。

## 两个头条件同时满足：处理 REFER，但不建立隐式订阅

收到的 REFER 中，`Refer-Sub` 头含 `false`，并且 `Supported` 头含 `norefersub`。

PF 须按 TS 24.229、RFC 3515（经 RFC 6665 更新）和 RFC 4488 处理这条 REFER，不建立隐式订阅。仅看到其中一个头，不足以由本步骤得出相同结论。（§10.1.1.3.1.2；步骤 6) 的两个头字段条件及处理规则）

## 紧急或紧迫险情元素只要出现，就须按引用条款校验

收到的 REFER 含 `application/vnd.3gpp.mcptt-info+xml` 正文，其中有 `<emergency-ind>` 或 `<imminentperil-ind>`。

PF 须按 §6.3.2.1.8.3 校验请求。步骤 7) 查的是元素是否存在，不要求其值为 true；它也没有把单独出现的 `<alert-ind>` 列作触发条件。校验不等于拒绝。（§10.1.1.3.1.2；步骤 7) 的正文、元素与校验条款）

## 哪三种“指示为 true 且未获授权”会拒绝 REFER？

步骤 8) 检查 REFER 的 `application/vnd.3gpp.mcptt-info+xml` 正文。

三种情况任一成立，PF 须回 SIP 403 (Forbidden)，跳过余下步骤：① `<emergency-ind>` 为 true 且按 §6.3.2.1.8.1 判定无权发起紧急组呼；② `<alert-ind>` 为 true 且按 §6.3.2.1.8.2 判定无权发起紧急告警；③ `<imminentperil-ind>` 为 true 且按 §6.3.2.1.8.1 判定无权发起紧迫险情组呼。不要用组呼授权代替告警授权。（§10.1.1.3.1.2；步骤 8)a)–c) 及其共同的拒绝和停止结果）

## Refer-To 用 cid 指向正文；组标识取自清单条目的 uri

PF 已走到步骤 9)，收到的 Refer-To 头含 `cid` URL，该 URL 引用 `application/resource-lists+xml` 正文。

PF 须沿引用找到 `<resource-lists>` → `<list>` → `<entry>`，从条目的 `uri` 属性取出组标识。用来定位清单的 cid 不是这个组的标识。（§10.1.1.3.1.2；步骤 9)，以及步骤 10) 再次指定的组标识位置）

## 按组标识找控制功能；找不到回 404/142 并停止

PF 已取出与此 REFER 相对应的组标识。

PF 须确定与该组标识关联的控制 MCPTT 功能（CF）的公共服务标识（PSI）。无法识别该 CF 时，须以 SIP 404 (Not Found) 拒绝 REFER，按 §4.4 在 Warning 头写入 `142 unable to determine the controlling function`，不再处理余下步骤。（§10.1.1.3.1.2；步骤 10) 的 PSI 确定及失败分支）

## 跨信任域：伙伴入口可由 PSI 标识，本系统可经出口路由

判断该 PSI 可以标识谁，以及主 MCPTT 系统如何对接伙伴系统。

注 4–6 区分控制功能与网关：PSI 可以标识主系统或伙伴系统的 CF。如果 CF 在不同信任域的伙伴系统，PSI 可以标识伙伴一侧的入口 MCPTT 网关；主系统也可以经本侧出口 MCPTT 网关路由该请求。两处“可以”都不要求每次必经网关。注 7、8 把 CF 或伙伴网关 PSI 的确定方法、主系统经出口网关的路由方法留在本规范范围之外。（§10.1.1.3.1.2；步骤 10) 后的注 4–8）

## 适用边界

这里的隐式订阅由 SIP REFER 引起，不是用户对 MCPTT 组的隐式归属。定位控制功能得到的是公共服务标识，不是下一物理跳或已建立组呼的证明。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照主叫客户端怎样填写初始 REFER 的 cid、清单条目和内嵌业务正文。](originate-prearranged-group-call-over-pre-established-session-at-client.md)
- [比较按需 INVITE 的组标识来源与控制功能寻址；不要将两条路径的字段互换。](route-on-demand-prearranged-group-invite-at-originating-participating-function.md)
- [回看 REFER 到达后先检查哪些字段和身份](admit-pre-established-group-call-refer-at-originating-participating-function.md)
- [找到控制功能后，查归属、回 REFER 以及后续 INVITE](accept-pre-established-group-refer-and-build-controlling-side-invite.md)
