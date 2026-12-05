# 订阅非本端组的动态数据：谁查权限，SUBSCRIBE 发给哪个功能？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.2.16。为用户服务的 MCPTT 服务器收到一条针对本服务器不服务的 MCPTT 组的 SUBSCRIBE。本条的目标是组，不是另一名用户。

## 先认出组动态数据订阅：四个入口条件要同时成立

用户服务端收到 SIP SUBSCRIBE。

Request-URI 含标识服务该用户的始发参与 MCPTT 功能的公共业务标识（PSI）；信息体中的 `<mcptt-request-uri>` 标识本服务器不服务的 MCPTT 组 ID；P-Asserted-Service 头带 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`；Event 头含 presence 事件类型。入口条件 2) 把信息体写作 `application/vnd.3gpp.mcptt-info`，没有 +xml 后缀。入口条件不满足，不等于本条规定必须回 403。（§9.2.2.2.16；接收 SUBSCRIBE 的条件 1)–4)）

## 目标看组 ID，授权看发起用户；不允许这项订阅，就回 403 并停止

请求命中上述四个入口条件。

从入站信息体的 `<mcptt-request-uri>` 取目标 MCPTT 组 ID，根据入站 P-Asserted-Identity 头中的公共用户标识确定发起人的 MCPTT ID。若该发起 ID 未获这项订阅的授权，服务器须回复 SIP 403 (Forbidden)，不再执行后续步骤。这里查的是这名用户能否订阅组动态数据，不是能否替另一用户修改组归属。（§9.2.2.2.16；服务器步骤 1)–3)；步骤 1) 同样使用不带 +xml 的 MIME 类型名）

## 目的地是服务目标组的控制功能；跨信任域才有这里的网关选项

服务器未因订阅未获授权而停止，按收到的 SUBSCRIBE 生成新的 SIP SUBSCRIBE。

出站 Request-URI 须设为标识服务目标组 ID 的控制 MCPTT 功能的 PSI。该功能可在主系统或伙伴系统。若它在不同信任域的伙伴系统，PSI 可标识伙伴侧入口网关，主系统也可经自己的出口网关路由；条文没有要求两个网关必经。如何确定控制功能或伙伴网关的 PSI，以及如何经主系统出口网关选路，不在本文档范围内。（§9.2.2.2.16；生成请求的步骤 4)a) 及注 1–5）

## 出站身份头放始发功能标识，正文分别放目标组和发起用户

服务器组装发往目标组控制端的 SUBSCRIBE。

P-Asserted-Identity 头须包含标识服务本端用户的始发参与 MCPTT 功能的 PSI，不是原样照抄入站用户身份。出站信息体明确写作 `application/vnd.3gpp.mcptt-info+xml`：`<mcptt-request-uri>` 填目标组 ID，`<mcptt-calling-user-id>` 填发起用户的 MCPTT ID。须纳入收到的 SUBSCRIBE 的其他信令元素，再按 TS 24.229 发送生成的请求。（§9.2.2.2.16；生成请求的步骤 4)b)、c)A)–B)、d)；随后发送步骤原文也标为 4)）

## 转发三类后续信令，不只是订阅响应

这项订阅的后续 SIP 消息到达用户服务端。

服务器须转发收到的 SUBSCRIBE 响应、收到的 NOTIFY 请求，以及收到的 NOTIFY 响应。它在这条路径上转发通知，并不代替组控制端产生组动态数据。（§9.2.2.2.16；末段：SUBSCRIBE 的响应、NOTIFY 请求及其响应）

## 适用边界

本条规定用户服务端的授权检查与信令转发，不规定组动态数据的实际值，也不保证组控制端最终接受订阅。入站、出站的 MIME 类型按本版本的写法分别说明，不能据此推定两种写法可以互换。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [先看客户端怎样指定组并订阅动态数据](subscribe-to-mcptt-group-dynamic-data.md)
- [对比订阅对象是另一名用户时，目标标识和下一跳如何改变](forward-affiliation-subscription-to-another-mcptt-user.md)
