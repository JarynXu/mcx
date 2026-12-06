# 用户真的激活了这个功能别名吗？服务用户的 MCPTT 服务器怎样向别名所属方查询

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.2.7：服务用户的 MCPTT 服务器向功能别名所属方查询。覆盖初始 SIP SUBSCRIBE 及续订、退订用的对话内 SIP SUBSCRIBE。

## 查的是一个用户在别名所属方的激活结果

服务用户的 MCPTT 服务器要判断：它服务的这名用户，是否已在别名所属的 MCPTT 服务器成功激活所处理的功能别名。

服务用户的服务器须按 TS 24.229、RFC 3856 和 RFC 6665 生成初始 SIP SUBSCRIBE。这是查激活结果，不是请求激活。本版不支持同一台 MCPTT 服务器用一条 SUBSCRIBE 同时订阅它所服务的多名用户的功能别名状态变化通知。注 1 限定的是这种多用户合订，不是禁止一个别名由多人激活。（§9A.2.2.2.7；注 1；初始 SUBSCRIBE 引导段）

## Request-URI 是服务地址：别名控制功能的 PSI

服务器为初始 SUBSCRIBE 选择目的地址。

Request-URI 须填与所处理的功能别名关联的控制 MCPTT 功能的公共服务标识（PSI）。该功能可以在主系统，也可以在伙伴系统。若在不同信任域的伙伴系统，PSI 可以标识伙伴系统的入口网关，主系统也可以通过自己的出口网关转发请求。入口是地址可以标识谁，出口是消息可以怎么走，并非规定必须经过两个网关。本文档不规定服务用户的功能如何确定控制功能或伙伴网关的 PSI，也不规定主系统如何经出口网关路由。（§9A.2.2.2.7；初始 SUBSCRIBE 1)；注 2–6）

## 两个正文分工：查哪个别名，通知只关心哪个用户

服务器构造初始 SUBSCRIBE 的请求正文。

须带 `application/vnd.3gpp.mcptt-info+xml` 正文：`<mcptt-request-uri>` 填所处理的功能别名 ID，`<mcptt-calling-user-id>` 填所服务用户的 MCPTT ID。还须带 `application/simple-filter+xml` 正文，按 §9A.3.2 指定同一服务对象的 MCPTT ID，逐用户限制 presence 事件包的通知内容。请求行里的服务地址、正文里的别名 ID 和用户 ID 不能互换。（§9A.2.2.2.7；初始 SUBSCRIBE 1)、2)a)–b)、8)（内引 §9A.3.2））

## 服务标识、事件名、可接受的通知正文类型不是一回事

区分初始请求单列的服务头，以及初始和对话内请求都列出的头。

初始请求须在 P-Asserted-Service 中携带 MCPTT 的 ICSI：`urn:urn-7:3gpp-service.ims.icsi.mcptt`，按 TS 24.229 编码，头按 RFC 6050 使用。初始和对话内请求都要求事件值为 `presence`，且 Accept 包含 `application/pidf+xml`。本条两处原文都把事件头写作 `Events`。Accept 表示能接收的类型，不是说 SUBSCRIBE 自己携带 PIDF 正文。（§9A.2.2.2.7；初始 SUBSCRIBE 3)、6)–7)；对话内 SUBSCRIBE 3)–4)）

## 同样是 Expires=0：初始只取当前状态，对话内取消订阅

先判断是否已有订阅对话，再看服务器是否需要后续通知。

初始 SUBSCRIBE：要当前状态和后续通知，Expires 须设为 4294967295；只取当前状态，须设为 0。续订或退订须按 TS 24.229、RFC 3856 和 RFC 6665 在已有对话内发 SUBSCRIBE：要当前状态和后续通知，Expires 仍须设为 4294967295；要退订，须设为 0。这两组取值按 RFC 6665 使用，4294967295 是 RFC 3261 定义的 Expires 最大值，不是对服务器永久保留订阅的保证。（§9A.2.2.2.7；初始 SUBSCRIBE 4)–5)、注 7；对话内 SUBSCRIBE 引导段、1)–2)、注 8）

## 适用边界

本页到对话内请求步骤 4) 为止。发起查询不代表激活成功；收到 NOTIFY 后如何判读别名状态，不在本页。也不是客户端查询某个别名的全部激活者。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照同一发送方向的 PUBLISH：它请求改变别名状态；本页的 SUBSCRIBE 查询状态。](route-functional-alias-publish-from-serving-mcptt-server.md)
- [另看客户端发起的查询：按用户查别名或按别名查激活者，目的地址和正文与本页不同。](query-mcptt-functional-alias-status-from-client.md)
- [查收到别名所属端的 NOTIFY 后怎样改本地状态](update-serving-mcptt-functional-alias-records-after-owner-notify.md)
- [对照按别名解析激活者的请求](resolve-functional-alias-activators-from-owning-mcptt-server.md)
