# 别名所属服务器收到按用户筛选的状态订阅，怎样检查并应答？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.3.4。这里是拥有功能别名的 MCPTT 服务器接收 SIP SUBSCRIBE：指明别名，按一个 MCPTT 用户筛选其状态通知。

## 哪条 SUBSCRIBE 交给这个流程？

服务器收到 SIP SUBSCRIBE，要判断是否进入本节流程。

Request-URI 须包含与所服务功能别名关联的控制 MCPTT 功能的公共服务标识（PSI）；`P-Asserted-Service` 须带 MCPTT 的 ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`（按 TS 24.229 [4] 编码，头字段按 RFC 6050 [9] 使用）；`Event` 须含 `presence` 事件类型。还须同时满足下述两个正文条件。按本节开头的注，即使几个用户由同一台 MCPTT 服务器服务，本版也不支持用一条 SUBSCRIBE 订阅这些用户的功能别名状态变化通知。（§9A.2.2.3.4；开头注；收到 SUBSCRIBE 的条件 1)–5)，其中 1)、3)、4) 为请求行与头字段条件）

## 正文给出两个标识，过滤器必须指向同一个用户

服务器检查 SUBSCRIBE 的 MCPTT 信息正文和按用户筛选的 presence 事件过滤器。

`application/vnd.3gpp.mcptt-info+xml` 须同时含 `<mcptt-request-uri>` 和 `<mcptt-calling-user-id>`。按 §9A.3.2 编码的 `application/simple-filter+xml` 须给出按用户限制的通知信息，指明的 MCPTT ID 必须与 `<mcptt-calling-user-id>` 相同。进入处理后，服务器从 `<mcptt-request-uri>` 识别所服务的功能别名 ID，从 `<mcptt-calling-user-id>` 识别所处理的 MCPTT ID；别把 Request-URI 里的控制功能地址当作正文里的别名。（§9A.2.2.3.4；收到 SUBSCRIBE 的条件 1)、2)、5)；服务器步骤 1)、2)）

## 先查 Expires：缺失或非零且低于上限，回 423

服务器已识别别名和用户，检查该 SUBSCRIBE 的 Expires 头字段。

若没有 `Expires`，或其值非零且小于 4294967295，须回 423 Interval Too Brief，令 `Min-Expires` 为 4294967295，并停止后续步骤。0 和 4294967295 本身都不触发这一条 423；这不表示请求已获准。（§9A.2.2.3.4；服务器步骤 3)）

## 别名不存在：本版把要拒绝的请求写成 PUBLISH

请求通过有效期检查，但服务器中不存在该功能别名。

步骤 4) 要求回 403 Forbidden 并跳过余下步骤，所引依据为 TS 24.229 [4]、RFC 3903 [37] 和 RFC 3856 [51]。这里的原文两次写的是 SIP PUBLISH 请求，与本节入口的 SUBSCRIBE 不一致；不能把它改写成规范明确要求对 SUBSCRIBE 回这条 403，也不能因此推定另收过一条 PUBLISH。（§9A.2.2.3.4；入口“Upon receiving a SIP SUBSCRIBE request”；服务器步骤 4) 的请求名与响应对象）

## 用户无权接收该别名的通知：明确对 SUBSCRIBE 回 403

流程走到步骤 5)，按本地策略，所处理的 MCPTT ID 无权接收所服务功能别名 ID 所标识别名的通知。

服务器须对这条 SIP SUBSCRIBE 回 403 Forbidden 并停止后续步骤（TS 24.229 [4]、RFC 3903 [37]、RFC 3856 [51]）。检查的是收取该别名通知的权限，不是用户能否激活或接管别名。（§9A.2.2.3.4；服务器步骤 1)、2)、5)；与步骤 4) 对照）

## 接受后回 200，订阅期间的通知另有规则

前面的步骤没有终止处理。

服务器须按 TS 24.229 [4]、RFC 6665 [26] 为 SUBSCRIBE 生成 200 OK。在订阅持续期间，须按 §9A.2.2.3.5 将信息变化通知订阅者。本节末句将变化对象写作 `served MCPTT ID`；步骤 2) 写的是 `handled MCPTT ID`，步骤 1) 写的是 `served functional alias ID`。本节没有说明前两种用户标识措辞等同，也不把 200 当作通知已送达。（§9A.2.2.3.4；服务器步骤 1)、2)、6)；末段 For the duration of the subscription）

## 适用边界

这是功能别名状态订阅，不是请求激活、接管或按别名解析全部激活者。接收条件不满足时如何处理，不能从本节的六步应答流程反推。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照发起侧：服务用户的服务器怎样向别名所属方确认一个用户的激活状态。](subscribe-to-verify-mcptt-user-activation-at-alias-owner.md)
- [换一个接收角色：服务用户的服务器怎样处理“查一个用户的别名”。](serve-mcptt-user-functional-alias-subscription-and-notify.md)
- [区分另一种查询：从一个别名反向查找激活它的用户。](resolve-functional-alias-activators-from-owning-mcptt-server.md)
- [查订阅获准后怎样生成状态通知](notify-mcptt-subscriber-of-functional-alias-status-at-owner.md)
