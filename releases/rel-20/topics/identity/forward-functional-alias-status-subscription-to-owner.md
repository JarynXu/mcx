# 按别名查激活者：服务用户的 MCPTT 服务器怎样把 SUBSCRIBE 转给别名所属方？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.2.10。为发起用户服务的 MCPTT 服务器收到按功能别名查激活者的 SIP SUBSCRIBE：先检查用户能否查询，再按别名选择控制 MCPTT 功能。

## 入站请求怎样表明是在“按别名查人”

为用户服务的 MCPTT 服务器收到 SIP SUBSCRIBE，入口五项条件要一起看。

SIP Request-URI 含为该用户服务的始发参与 MCPTT 功能的公共服务标识（PSI）。正文中 `<mcptt-request-uri>` 标识功能别名；`mcpttinfo/mcptt-Params/anyExt` 下的 `<req-type>` 为 `fa-user-status-determination`。P-Asserted-Service 含 MCPTT ICSI（`urn:urn-7:3gpp-service.ims.icsi.mcptt`，按 TS 24.229 编码，见 RFC 6050），Event 含 `presence`。接收条件 2) 把方法拼作 `SUBCRIBE`、媒体类型写作 `application/vnd.3gpp.mcptt-info`；条件 3) 则写 `application/vnd.3gpp.mcptt-info+xml`。本版没有在这里说明两种写法如何协调，不能据此认定它们可互换。（§9A.2.2.2.10；接收 SUBSCRIBE 的条件 1)–5)；核对条件 2) 与 3) 的 MIME 字面差异）

## 先查权限，再分别取出“要查哪个别名”和“谁发起查询”

入站请求符合五项条件。

若 MCPTT 用户配置档的 `<ruleset>` 中没有 `<allow-query-functional-alias-other-user>`，或其值为 `false`，服务器须按 TS 24.229、RFC 3903、RFC 3856 回 403 Forbidden，并跳过余下步骤。继续处理时，须从入站 `application/vnd.3gpp.mcptt-info` 正文的 `<mcptt-request-uri>` 识别目标功能别名，从入站 P-Asserted-Identity 中的公共用户标识识别发起者的 MCPTT ID。两项不能对调。（§9A.2.2.2.10；服务端步骤 1)–3)；配置档内引 TS 24.484）

## Request-URI 指向别名的控制功能，出口网关是另一件事

服务器根据收到的 SUBSCRIBE 生成新的 SUBSCRIBE。

新请求的 Request-URI 须填与该别名 ID 关联的控制 MCPTT 功能的 PSI。控制功能可在主系统，也可在伙伴系统。若它在不同信任域的伙伴系统，该 PSI 可以标识伙伴系统的入口网关；在同一条件下，主系统也可以经自己的出口网关路由请求。前者说地址标识谁，后者说请求怎么走，都不是必经双网关的要求。服务用户的功能如何确定控制功能或伙伴入口网关的 PSI、主系统如何经出口网关路由，本文档不规定。（§9A.2.2.2.10；服务端步骤 4)a) 及注 1–5）

## 出站断言头写参与功能，正文保留发起用户和目标别名

服务器填写发往别名所属方的新 SUBSCRIBE。

P-Asserted-Identity 须含为发起用户服务的始发参与 MCPTT 功能的 PSI，不是照抄入站头里的公共用户标识。须带 `application/vnd.3gpp.mcptt-info+xml` 正文：`<mcptt-request-uri>` 填目标功能别名，`<mcptt-calling-user-id>` 填发起者的 MCPTT ID。还须带入收到的 SUBSCRIBE 的其他信令元素，并按 TS 24.229 发出新请求。（§9A.2.2.2.10；服务端步骤 3)、4)b)–d)、5)）

## 哪些消息必须转回发起者

服务用户的服务器收到这次 SUBSCRIBE 的 SIP 响应，或在订阅期间收到 SIP NOTIFY 请求。

须按 TS 24.229 将收到的 SUBSCRIBE 响应转给发起者的 MCPTT ID；订阅期间收到的 NOTIFY 请求也须转给该 ID。本条末句列出的是这两类消息，未说收到的 NOTIFY 响应也须转给发起者。（§9A.2.2.2.10；条末转发段：SUBSCRIBE 的响应；订阅期间收到的 NOTIFY 请求）

## 适用边界

这是为用户服务的服务器转发订阅，不是服务器自行发起别名解析，也不是别名所属方处理订阅的流程。本文档不规定这里的 PSI 发现或出口网关选路方法。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看客户端最初如何区分“按用户找别名”和“按别名找激活者”。](query-mcptt-functional-alias-status-from-client.md)
- [看为用户服务的服务器与拥有别名的服务器分别是哪种角色。](mcptt-functional-alias-serving-server-roles-and-records.md)
- [对照服务端自行发起的别名解析](resolve-functional-alias-activators-from-owning-mcptt-server.md)
- [对照查另一用户的别名时怎样转给其服务端](forward-functional-alias-subscription-to-target-users-serving-server.md)
