# 预建立会话发起组呼：参与功能怎样识别 REFER，什么时候拒绝？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.2。为主叫服务的参与 MCPTT 功能（PF）收到用于预建立会话的 SIP REFER。先看三个入口条件，再区分资源、身份、权限和组呼数量检查。

## 从 Refer-To 找清单，从清单条目找组和会话类型

判断收到的 REFER 是否匹配本节所述预建立会话中的预安排组呼。

三项须同时匹配：① Refer-To 含 RFC 2392 的 Content-ID（`cid`）URL，指向 RFC 5366 的 `application/resource-lists+xml` 正文；其中 `<entry>` 的 `uri` 属性含标识预安排组的 SIP URI。② 该 SIP URI 的 headers 部分有 hname 为 `body` 的参数，其业务正文中 `<session-type>` 为 `prearranged`。本节入口把这份内嵌正文的 MIME 类型写成 `application/vnd.3gpp.mcptt-info`，不带 `+xml`。③ Content-ID 头字段设为该 `cid` URL。Refer-To 引用清单，不是直接把组标识写在 Refer-To。（§10.1.1.3.1.2；接收 REFER 的引导句及条件 1)–3)）

## 资源不足或有拥塞风险：500 与 Retry-After 各有自己的条件

PF 因资源不足无法处理请求，或存在拥塞风险。

PF 可用 SIP 500 拒绝 REFER。若拒绝，可按 RFC 3261 在 500 中带 Retry-After；随后须停止本节余下步骤。注 1 说明：若上述内嵌业务正文中 `<emergency-ind>` 或 `<imminentperil-ind>` 为 `true`，且按 §6.3.2.1.8.1 属于获准发起的优先呼叫，PF 可依本地策略选择接受，不是必须放行。（§10.1.1.3.1.2；步骤 1)、注 1）

## 用来件 P-Asserted-Identity 确定主叫；绑定缺失或过期回 404

PF 检查主叫身份。

PF 须从 REFER 的 P-Asserted-Identity 中的公共用户身份确定主叫 MCPTT ID；两者在服务授权时绑定（注 2，§7.3）。找不到该绑定，或已有绑定的有效期已过，须拒绝 REFER，回 SIP 404；Warning 文本为 `141 user unknown to the participating function`，并停止后续步骤。（§10.1.1.3.1.2；步骤 2)、注 2、步骤 3)；Warning 见 §4.4）

## 查得到用户但不准发起预安排组呼：回 403

PF 的本地策略不授权该 MCPTT ID 对应的用户发起预安排组呼。

PF 须拒绝该 REFER，回 SIP 403，并在 Warning 头填写 `109 user not authorised to make prearranged group calls`。这与身份绑定不可用时的 404/141 是两种拒绝原因。（§10.1.1.3.1.2；步骤 4)；Warning 见 §4.4）

## 同时组呼数超限：486/103；优先呼叫有本地策略例外

PF 须检查该用户同时支持的 MCPTT 组呼数上限是否已被超过；上限取自用户配置档 `<MCPTT-group-call>` 的 `<MaxSimultaneousCallsN6>`（TS 24.484）。

按步骤 5)，已超限须回 SIP 486，Warning 文本为 `103 maximum simultaneous MCPTT group calls reached`，并停止余下步骤。注 3 说明：若紧急指示或紧迫险情指示为 `true`，且按 §6.3.2.1.8.1 属于获准发起的优先呼叫，PF 可按本地策略允许这次对同时会话数上限作例外处理；不是所有紧急指示都能突破上限。（§10.1.1.3.1.2；步骤 5)、注 3；Warning 见 §4.4）

## 适用边界

这里解释的是 PF 对入站 REFER 的前五项检查，不是后来发出的 INVITE 的结果。不能把按需 INVITE 的编解码器检查当作此处的 REFER 入口步骤；也不能从优先呼叫的两条例外推断身份或权限检查可省略。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看主叫客户端如何构造这条对话外 REFER 和资源清单。](originate-prearranged-group-call-over-pre-established-session-at-client.md)
- [对照按需组呼：同一参与功能收到的请求是 INVITE 时，入口检查有何不同。](admit-on-demand-prearranged-group-invite-at-originating-participating-function.md)
- [再查优先授权和目标组寻址](validate-priority-and-find-group-control-for-pre-established-refer.md)
