# 按功能别名查激活者：别名所属服务器怎样受理 SUBSCRIBE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.3.7。查询从一个功能别名出发，接收方是拥有该别名的 MCPTT 服务器。这里是解析订阅，不是查询一个指定用户是否已激活别名。

## 先看请求发给谁，再看过滤器按谁筛选

别名所属服务器收到 SIP SUBSCRIBE，以下四项须同时成立才进入本节流程。

① Request-URI 含与所请求别名关联的控制 MCPTT 功能的公共服务标识（PSI）；② `P-Asserted-Service` 带 MCPTT 的 ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`（按 TS 24.229 [4] 编码，头字段按 RFC 6050 [9] 使用）；③ `Event` 含 `presence` 事件类型；④ `application/simple-filter+xml` 正文按 §9A.3.2 给出针对功能别名的 presence 通知过滤条件，不是按用户过滤。（§9A.2.2.3.7；收到 SIP SUBSCRIBE 的条件 1)–4)）

## 过滤器选择通知范围，MCPTT 信息正文给出请求的别名 ID

请求已进入别名解析流程。

服务器须从这条 SUBSCRIBE 的 `application/vnd.3gpp.mcptt-info+xml` 正文中读取 `<mcptt-request-uri>`，识别所请求的功能别名 ID。这是处理步骤 1)，并非入口清单另列的第五项。正文中的别名 ID 和 Request-URI 中的控制功能 PSI 用途不同。（§9A.2.2.3.7；入口条件 1)、4)；处理步骤 1)）

## 先查 Expires，再查别名是否存在

识别别名后，服务器检查这条 SUBSCRIBE 的 `Expires`。

若未带该头字段，或值非零且小于 4294967295，须对 SUBSCRIBE 回 423 Interval Too Brief，带 `Min-Expires: 4294967295`，并停止后续步骤。0 和 4294967295 本身均不触发此项拒绝；通过这一步不等于订阅已获准。（§9A.2.2.3.7；处理步骤 2)）

## 别名不存在：403 条文里的两个请求名不一致

有效期检查没有终止流程，但所请求的功能别名在这台 MCPTT 服务器中不存在。

步骤 3) 要求拒绝 SIP SUBSCRIBE 并跳过余下步骤，但把 403 Forbidden 的响应对象写成 SIP PUBLISH。该步引用 TS 24.229 [4]、RFC 3903 [37] 和 RFC 3856 [51]。保留这处请求名差异；它不表示另有一条 PUBLISH 到达。（§9A.2.2.3.7；处理步骤 3)：被拒的请求与 403 的响应对象）

## 200 回给 SUBSCRIBE，变化通知按别名发

前面的检查没有终止流程。

服务器须按 TS 24.229 [4] 和 RFC 6665 [26] 为 SUBSCRIBE 生成 200 OK。在订阅持续期间，须按 §9A.2.2.3.8 将所请求功能别名的信息变化通知订阅者。200 是订阅请求的应答，不是激活者名单，也不能证明通知已送达。（§9A.2.2.3.7；处理步骤 4)；末段 For the duration of the subscription）

## 适用边界

本节只规定受理订阅与通知范围，不规定入口条件不全时一律回什么码。它没有列出 §9A.2.2.3.4 的按用户通知授权步骤，不能据此断言部署时无需授权。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看另一端：服务用户的服务器如何发起别名解析订阅。](resolve-functional-alias-activators-from-owning-mcptt-server.md)
- [看转发：客户端按别名查激活者时，请求怎样到达别名所属服务器。](forward-functional-alias-status-subscription-to-owner.md)
- [区分状态订阅：同一所属端怎样受理按某个用户筛选的 SUBSCRIBE。](receive-functional-alias-user-status-subscription-at-owner.md)
- [查别名反查订阅的 NOTIFY 包含什么](notify-functional-alias-resolution-subscriber-of-activated-users.md)
- [查反查订阅的按别名过滤器格式](encode-functional-alias-presence-filters-by-user-or-alias.md)
