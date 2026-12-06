# 按用户查功能别名：目标用户不归本服务器服务，SUBSCRIBE 怎么转？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.2.2.9。这里是按目标用户的 MCPTT ID 转到为该用户服务的终接参与功能，不是按功能别名 ID 去找别名所属方。

## 四项同时满足，才进入这条转发流程

为请求用户服务的 MCPTT 服务器收到 SIP SUBSCRIBE。

① SIP Request-URI 含为请求用户服务的始发参与功能的公共业务标识（PSI）；② 信息体的 `<mcptt-request-uri>` 标识一个不由本服务器服务的 MCPTT ID；③ P-Asserted-Service 含按 TS 24.229 编码的 MCPTT ICSI，值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`，该头按 RFC 6050 使用；④ Event 含 `presence` 事件类型。“不由本服务器服务”是对目标归属的判断，不是比较两名用户的 ID。接收条件 2) 原文把方法拼作 `SUBCRIBE`，引导句和后续步骤写作 `SUBSCRIBE`；这不是第二种方法。（§9A.2.2.2.9；接收 SUBSCRIBE 的四项条件 1)–4)；条件 2) 的原文拼写）

## 目标是谁看正文；谁发起订阅看入站身份头

入站请求满足四项条件，服务器识别两名角色。

目标 MCPTT ID 取自入站信息体的 `<mcptt-request-uri>`；发起者 MCPTT ID 须根据入站 P-Asserted-Identity 中的公共用户标识识别。条件 2) 和识别步骤 1) 对入站信息体都写作 `application/vnd.3gpp.mcptt-info`，不带 `+xml`；出站步骤 3)c) 则明确写作 `application/vnd.3gpp.mcptt-info+xml`。这处字面差异不能作为接收端必须兼容两种媒体类型的依据。（§9A.2.2.2.9；接收条件 2)；服务器步骤 1)、2)、3)c)）

## 新请求发给目标用户的终接参与功能；跨信任域时区分入口和出口

服务器根据收到的 SUBSCRIBE 生成新的 SIP SUBSCRIBE。

新 Request-URI 须填服务目标 MCPTT ID 的终接参与功能的 PSI。该功能可在主系统或伙伴系统。若位于不同信任域的伙伴系统，PSI 可以标识伙伴系统的入口网关；在这一条件下，主系统也可以经自己的出口网关转送请求。前者是地址标识谁，后者是消息经哪里走，两者都不是必经网关要求。怎样确定终接参与功能或伙伴网关的 PSI，以及主系统怎样经出口网关路由，不在本文档范围内。（§9A.2.2.2.9；服务器步骤 3)、3)a)；注 1–5）

## 出站身份头放始发参与功能，正文仍保留两个用户 ID

服务器填写并发送发往终接侧的新 SUBSCRIBE。

P-Asserted-Identity 须含为请求用户服务的始发参与功能的 PSI，不是照抄入站头里的公共用户标识。在 `application/vnd.3gpp.mcptt-info+xml` 正文中，`<mcptt-request-uri>` 填目标 MCPTT ID，`<mcptt-calling-user-id>` 填发起者 MCPTT ID。其余信令元素取自收到的 SUBSCRIBE；生成的请求须按 TS 24.229 发出。（§9A.2.2.2.9；服务器步骤 2)、3)b)、3)c)A)–B)、3)d)、4)）

## SUBSCRIBE 响应回发起者；条末还单列了 NOTIFY 及其响应

服务器已发送生成的 SUBSCRIBE，随后收到与该订阅有关的消息。

按条末文字，服务器须依 TS 24.229 向发起者 MCPTT ID 转发收到的该 SUBSCRIBE 的任何 SIP 响应；在订阅存续期间，还须向该发起者转发收到的任何 SIP NOTIFY 请求及收到的该 NOTIFY 的任何 SIP 响应。存续期限定紧跟后两项；条末写的是转发收到的消息，不是由此服务器自行产生别名状态通知。（§9A.2.2.2.9；服务器步骤 4) 之后的条末转发段；指向 originating MCPTT ID 的三类消息）

## 适用边界

本条没有规定转发前检查某项修改权限，也没有规定本转发方生成 200 或 403。目标服务方如何处理订阅是另一个流程；已转发不等于订阅已获准。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看客户端如何区分“按用户查别名”和“按别名查激活者”。](query-mcptt-functional-alias-status-from-client.md)
- [目标用户归本服务器服务时，再看订阅授权、403 条件与逐用户 NOTIFY。](serve-mcptt-user-functional-alias-subscription-and-notify.md)
- [对照转发到别名所属服务器时的目的和标识](forward-functional-alias-status-subscription-to-owner.md)
