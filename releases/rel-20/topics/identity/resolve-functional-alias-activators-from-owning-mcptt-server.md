# 哪个 MCPTT 用户激活了这个功能别名？服务侧怎样向别名所属方发起查询？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.2.8。为用户服务的 MCPTT 服务器发起查询；查询对象是在别名所属服务器上成功激活指定别名的 MCPTT 用户。

## 按别名找激活者，不是按用户找别名

服务用户的 MCPTT 服务器要找出哪些 MCPTT 用户在别名所属服务器上成功激活了它所处理的某个功能别名。

服务用户的服务器须按 TS 24.229 [4]、RFC 3856 [51] 和 RFC 6665 [26] 生成初始 SIP SUBSCRIBE。输入是已知的功能别名，要找的是激活它的用户；并非查询某个用户可用的别名，也不是让归属方激活别名。（§9A.2.2.2.8；标题与引导段；初始 SUBSCRIBE 步骤前导语）

## Request-URI 是控制功能的业务地址，不是待查别名

服务器为这个别名构造初始 SUBSCRIBE 的请求行。

Request-URI 须填与该别名关联的控制 MCPTT 功能的公共服务标识（PSI）。控制功能可以在主系统或伙伴系统。若在不同信任域的伙伴系统，PSI 可以标识伙伴系统的入口网关；主系统也可以经自己的出口网关转发请求。入口说的是地址标识谁，出口说的是请求怎么走。服务侧如何确定控制功能或伙伴入口网关的 PSI、主系统如何经出口网关路由，本文档不规定。（§9A.2.2.2.8；初始 SUBSCRIBE 1)；注 1–5）

## 两个正文分别说明查哪个别名、通知要筛什么

服务器填写初始 SUBSCRIBE 的两个 MIME 正文。

须有 `application/vnd.3gpp.mcptt-info+xml` 正文，其中 `<mcptt-request-uri>` 填所处理的功能别名 ID，不是控制功能的 PSI。还须有 `application/simple-filter+xml` 正文，指明所服务的功能别名，按功能别名限制 presence 事件包的通知内容。这个过滤器不是查询结果。（§9A.2.2.2.8；初始 SUBSCRIBE 2)、7)）

## 用 P-Asserted-Service 标识 MCPTT，Accept 声明 PIDF 类型

服务器填初始 SUBSCRIBE 的服务标识、接收类型与事件包。

`P-Asserted-Service` 须带 ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`；值按 TS 24.229 [4] 编码，头字段按 RFC 6050 [9] 使用。`Accept` 须含 `application/pidf+xml`。步骤 6) 将头字段写作 `Events`（复数），值为 `presence`；这里保留本版原文，不把该拼写当成通用 SIP 头名的依据。（§9A.2.2.2.8；初始 SUBSCRIBE 3)、5)、6) 的原文字段名）

## 只取当前状态和还想收后续通知，Expires 有何不同？

服务器设置初始 SUBSCRIBE 的有效期。

步骤 4) 要求按 RFC 6665 [26] 把 `Expires` 设为 0。注 6 另说明：如果既要当前状态又要后续通知，服务器可以把它设为 4294967295；这是 RFC 3261 [24] 给出的 Expires 最大值，不是所有解析请求的必填值。（§9A.2.2.2.8；初始 SUBSCRIBE 4) 与注 6）

## 适用边界

本节规定初始请求的构造，不规定归属方如何查找用户、以哪些字段返回用户清单，也不能据此断言已收到通知或解析成功。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照客户端发给始发参与功能的 SUBSCRIBE：它不是本页服务器发往别名所属方的请求。](query-mcptt-functional-alias-status-from-client.md)
- [看 Stage 2 的按别名查询激活用户业务流程；不要用它补写本节的 SIP 响应字段。](active-functional-alias-usage-query-procedure.md)
- [先分清服务用户的服务器和拥有别名的服务器。](mcptt-functional-alias-serving-server-roles-and-records.md)
- [对照确认特定受服务用户是否激活别名](subscribe-to-verify-mcptt-user-activation-at-alias-owner.md)
- [对照把客户端的按别名查询转给所属端](forward-functional-alias-status-subscription-to-owner.md)
