# 转发按需预安排组呼 INVITE：别名、资源优先级和位置各按什么条件填写？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§10.1.1.3.1.1。以下是始发侧参与 MCPTT 功能（PF）处理按需预安排组呼的分支：入站 SIP INVITE 的业务正文中 `<session-type>` 为 `prearranged`，且未携带 `<associated-group-id>`。操作对象是发往下游的 INVITE。

## 功能别名：查它是否为这名用户激活，再决定是否转发

入站请求的 `application/vnd.3gpp.mcptt-info+xml` 正文含 `<functional-alias-URI>`。

PF 检查该功能别名对相应 MCPTT ID 的状态。状态为已激活，出站 INVITE 的同类正文中该字段取收到的值；状态不为已激活，不放该字段。注 11 指向 §9A.2.2.2.7，说明服务侧怎样获知别名状态。（§10.1.1.3.1.1；无 associated-group-id 分支，步骤 6a)、注 11）

## 已有 F.3 位置正文：尚未复制时，复制其内容

入站 INVITE 含附录 F.3 所述 `application/vnd.3gpp.mcptt-location-info+xml` 正文，且其内容尚未复制。

PF 须将收到的内容复制到出站请求同一 MIME 类型的正文。步骤 7 本身不以隐式话权请求为前提；步骤 9 另有自己的判断条件。（§10.1.1.3.1.1；无 associated-group-id 分支，步骤 7)）

## Resource-Priority：参与功能带原值，控制功能核验

从 MCPTT 客户端收到的 INVITE 含 `Resource-Priority` 头字段。

PF 须按 TS 24.229 的规则在出站 INVITE 中加入 `Resource-Priority`，取入站值。注 12 明确，这个头字段由控制 MCPTT 功能核验；PF 转发原值不是核验结果。（§10.1.1.3.1.1；无 associated-group-id 分支，步骤 8)、注 12）

## 隐式请求话权：有终端报告且用户配置允许，复制收到的正文

按 §6.4，此 INVITE 被视为携带为始发客户端申请话权的隐式请求。入站位置正文的 `<location-info>` 根元素内有 `<Report>`，且按主叫 MCPTT ID 找到的用户配置中 `<ruleset>` 下的 `<allow-location-info-when-talking>` 为 `true`（TS 24.484）。

两个内层条件均满足，PF 须把收到的 `application/vnd.3gpp.mcptt-location-info+xml` 正文复制到出站 INVITE。这里检查的是主叫用户的配置，不是组文档的开关。（§10.1.1.3.1.1；无 associated-group-id 分支，步骤 9) 外层条件，首个 if 的 a)、b) 与 then）

## 同一话权分支：上项不成立，再看 PF 是否已有始发终端的位置

仍在步骤 9 的隐式话权分支内。若上一个“入站含报告且配置为 true”的组合不成立，再检查两个条件：PF 已掌握始发客户端的位置，且同一主叫用户配置的 `<allow-location-info-when-talking>` 为 `true`。

这两个条件也都要满足，PF 才须在出站 INVITE 加入 `application/vnd.3gpp.mcptt-location-info+xml` 正文，在 `<location-info>` 根元素内含 `<Report>`。仅有位置不够；配置不为 `true`，不能触发这个补入分支。此处没有要求 PF 另发位置查询。（§10.1.1.3.1.1；无 associated-group-id 分支，步骤 9) 的 otherwise、第二个 if 的 a)、b) 与 then）

## 字段处理完毕，转发 INVITE

PF 在无 `<associated-group-id>` 的分支走到步骤 10)。

PF 须按 TS 24.229 转发该 SIP INVITE。步骤 10 不嵌套在步骤 9 的话权条件中：没有隐式话权请求，并不因此跳过转发。（§10.1.1.3.1.1；无 associated-group-id 分支，步骤 10)）

## 适用边界

步骤 7 与步骤 9 的位置条件不同，不能用其中一项取代另一项，也不能据此要求重复附加两份正文。转发 INVITE 不等于优先级已获认可、话权已授予或组呼已建立。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [回查注 11 所引流程：服务侧如何向别名所属方核实用户是否激活该别名。](../identity/subscribe-to-verify-mcptt-user-activation-at-alias-owner.md)
- [对照终端发出的初始 INVITE：它在什么时候附位置报告？](compose-on-demand-prearranged-group-invite-body-at-client.md)
- [查哪种组标识进入这个字段处理分支](route-on-demand-prearranged-group-invite-at-originating-participating-function.md)
