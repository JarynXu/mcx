# 订阅用户的组归属：服务器怎样识别请求人，什么时候回 403？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.2.4。接收方是为目标 MCPTT 用户提供服务的服务器；下面的身份、授权和响应步骤适用于满足本条四项入口条件的 SIP SUBSCRIBE。

## 先匹配四项：服务地址、目标用户、业务标识、事件类型

服务器收到 SIP SUBSCRIBE，要判断是否进入本条流程。

四项须同时满足：① Request-URI 含为用户服务的始发参与功能或终接参与功能的公共业务标识（PSI）；② application/vnd.3gpp.mcptt-info+xml 消息体的 `<mcptt-request-uri>` 标识本服务器服务的 MCPTT ID；③ P-Asserted-Service 头含 MCPTT 的 ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`；④ Event 头含 presence 事件类型。路由地址和被查询用户的 ID 不在同一位置。（§9.2.2.2.4；接收 SIP SUBSCRIBE 的条件 1)–4)）

## 目标用户读同一个元素，发起人按寻址方向分两处读

SUBSCRIBE 已匹配入口条件，要辨认发起人和被查的人。

服务器须从信息体的 `<mcptt-request-uri>` 识别被服务的 MCPTT ID。若 Request-URI 含始发参与功能的 PSI，须从 P-Asserted-Identity 头中的公共用户标识识别发起人的 MCPTT ID；若含终接参与功能的 PSI，则须从信息体的 `<mcptt-calling-user-id>` 识别发起人的 MCPTT ID。（§9.2.2.2.4；服务器步骤 1)–3)）

## 查别人时，本条写的是“修改其归属状态”的权限

发起人的 MCPTT ID 不同于被服务的 MCPTT ID，而且发起人未经授权修改该被服务用户的归属状态。

服务器须发送 403 (Forbidden)，并停止执行后续步骤。两个条件缺一不可。本条虽处理订阅，授权条件原文用 modify，不应换成“获准查询”。这个检查不表示 SUBSCRIBE 会修改归属。（§9.2.2.2.4；服务器步骤 4)：两个条件、403 和停止条件）

## 200 回应订阅；订阅期间另行通知状态变化

SUBSCRIBE 命中本流程，且未在步骤 4) 因未获授权而停止。

服务器须按 TS 24.229 和 RFC 6665 为这条 SUBSCRIBE 生成 200 (OK) 响应。在订阅有效期间，服务器须按 §9.2.2.2.5 向订阅者通知被服务 MCPTT ID 的信息变化。这个 200 不是某个组归属成功的确认。（§9.2.2.2.4；服务器步骤 5)；末段：订阅期间的变化通知，内引 §9.2.2.2.5）

## 适用边界

对象是某个用户的归属状态，不是一个组的动态数据。条文没有指定入口条件不齐时应回哪个状态码，也没有在这里定义授权数据的存储或取得方式。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [看客户端如何订阅某用户的组归属，并从 NOTIFY 读取状态](mcptt-client-determines-user-group-affiliation.md)
- [换个对象：客户端如何订阅某个组的动态数据](subscribe-to-mcptt-group-dynamic-data.md)
- [查用户服务端维护的归属层级和字段](serving-mcptt-server-affiliation-roles-and-stored-state.md)
- [查变更通知的 SIP NOTIFY 正文与过滤规则](serving-server-notifies-per-user-mcptt-group-affiliation.md)
