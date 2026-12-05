# 查询另一名用户的组归属：目标不由本服务器服务时，SUBSCRIBE 如何转发？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.2.10。处理方是始发侧的 MCPTT 服务器；订阅针对它不服务的一个 MCPTT 用户，不是向组所属服务器查询某个组。

## 进入转发流程要同时看服务地址、目标用户、业务标识和事件

服务器收到 SIP SUBSCRIBE，判断是否属于本条的转发情形。

Request-URI 须含服务本端用户的始发参与 MCPTT 功能的公共业务标识（PSI）。信息体的 `<mcptt-request-uri>` 标识本服务器不服务的 MCPTT ID；P-Asserted-Service 头含 MCPTT 的 ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`，Event 头含 presence 事件类型。入口条件 2 将信息体写作 `application/vnd.3gpp.mcptt-info`，其中方法名拼成 SUBCRIBE；引导句和后续流程处理的都是 SUBSCRIBE。（§9.2.2.2.10；接收 SIP SUBSCRIBE 的条件 1)–4)）

## 从接收的请求中识别两个人：目标看正文，发起人看头字段

入站 SUBSCRIBE 命中转发条件。

目标 MCPTT ID 从信息体的 `<mcptt-request-uri>` 取得。发起 MCPTT ID 根据 P-Asserted-Identity 头中的公共用户标识确定。这里的入站身份头用来识别请求人；不要把其中的用户标识原样当作出站的服务标识。（§9.2.2.2.10；服务器步骤 1)–2)；步骤 1) 再次使用不带 +xml 的 MIME 类型名）

## 出站寻址到服务目标用户的终接功能；跨信任域的网关是可选路径

服务器根据收到的 SUBSCRIBE 生成新的 SIP SUBSCRIBE。

新请求的 Request-URI 须设为标识目标 MCPTT ID 所在终接参与功能的 PSI；终接功能可在主系统或伙伴系统。若它在不同信任域的伙伴系统，该 PSI 可以标识伙伴系统的入口网关；主系统也可以让请求经过自己的出口网关。如何确定终接功能或伙伴入口网关的 PSI，以及主系统怎样经出口网关选路，不在本文档范围内。（§9.2.2.2.10；步骤 3) 引导句、3)a) 及注 1–5）

## 出站身份头标识始发服务功能，两个用户 ID 写入正文

服务器组装发给终接侧的 SUBSCRIBE。

P-Asserted-Identity 头须包含标识服务本端用户的始发参与 MCPTT 功能的 PSI。出站 `application/vnd.3gpp.mcptt-info+xml` 体中，`<mcptt-request-uri>` 填目标 MCPTT ID，`<mcptt-calling-user-id>` 填发起 MCPTT ID。还须纳入收到的 SUBSCRIBE 的其他信令元素，再按 TS 24.229 发送生成的请求。入站类型名没有 +xml，出站步骤却明确写有 +xml；这不是允许任选的声明。（§9.2.2.2.10；步骤 3)b)、3)c)A)–B)、3)d)、4)；类型名对照入口条件 2) 和步骤 1)）

## 后续转发不止 SUBSCRIBE 的响应，还包括 NOTIFY 及其响应

这项订阅的后续 SIP 信令到达处理服务器。

服务器须转发收到的这条 SUBSCRIBE 的任何 SIP 响应、收到的任何 SIP NOTIFY 请求，以及收到的这些 NOTIFY 的任何 SIP 响应。这里说的是收到后转发，不是由始发服务器代替目标侧生成归属状态或保证请求获准。（§9.2.2.2.10；末段：received SIP responses、SIP NOTIFY request 及其 responses）

## 适用边界

本条规定如何生成和转发信令，不给出 PSI 的发现算法，不在转发步骤判定目标用户归属了哪些组。入口文字与出站步骤的 MIME 类型按原文分别列出，不据此推定实现应接受哪种替代写法。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [换到服务目标用户的一侧：怎样识别发起人、检查权限并回应订阅](serving-mcptt-server-receives-user-affiliation-subscription.md)
- [回到客户端：查谁的归属、Expires 怎么填、怎样读 NOTIFY](mcptt-client-determines-user-group-affiliation.md)
- [对照向组所属服务器判定当前归属状态的 SUBSCRIBE](serving-server-checks-user-affiliation-with-group-owner.md)
