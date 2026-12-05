# 目标用户不归本服务器服务：组归属 PUBLISH 怎么转发，两跳的身份为什么不同？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.2.9。这里的接收方是始发侧，目标 MCPTT 用户不由本服务器服务。它为一次组归属变更生成下一跳的 SIP PUBLISH，不是代替目标用户的服务端决定哪些组已归属。

## 先认五项入口条件，不是任意非本地用户的 PUBLISH 都走这里

服务器收到 SIP PUBLISH，要判断是否使用本条转发流程。

Request-URI 须含为 MCPTT 用户服务的始发参与功能的公共业务标识（PSI）；入站 MCPTT 信息体的 `<mcptt-request-uri>` 须标识本服务器不服务的 MCPTT ID。其余三项也要满足：P-Asserted-Service 含 MCPTT 的 ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`，Event 含 `presence` 类型，还有按 §9.3.1 表示逐用户归属信息的 `application/pidf+xml` 正文。入口条件 2) 把 MCPTT 信息体写作 `application/vnd.3gpp.mcptt-info`，没有 `+xml` 后缀。（§9.2.2.2.9；接收 SIP PUBLISH 的条件 1)–5)）

## 谁发起变更、替谁变更：入站从两处取 ID

入站 PUBLISH 满足五项条件。

从信息体的 `<mcptt-request-uri>` 取目标 MCPTT ID（步骤 1 仍将媒体类型写作 `application/vnd.3gpp.mcptt-info`）；另从 P-Asserted-Identity 头内的公共用户标识识别发起人的 MCPTT ID。目标用户不是从 SIP Request-URI 中读出的。（§9.2.2.2.9；服务器步骤 1)–2)）

## 下一跳寻址目标用户的终接参与功能，不是按组 ID 找组所属服务器

已确定目标用户，服务器要根据收到的 PUBLISH 生成新的 PUBLISH。

把新请求的 Request-URI 设为标识服务该目标 MCPTT ID 的终接参与功能的 PSI。该功能可以在主系统或伙伴系统。若它位于不同信任域的伙伴系统，这个 PSI 可以标识伙伴侧入口网关，主系统也可以经自身出口网关路由请求。注 4、5 没有规定始发参与功能怎样确定终接功能或伙伴入口网关的 PSI，也没有规定主系统怎样经出口网关选路。（§9.2.2.2.9；服务器步骤 3)、3)a)；注 1–5）

## 出站的 P-Asserted-Identity 标识始发参与功能，两个用户 ID 写入正文

服务器根据原 PUBLISH 生成新 PUBLISH，已为目标设置下一跳。

新请求的 P-Asserted-Identity 须携带标识始发参与功能的 PSI，不是照搬入站头里的公共用户标识。出站规定的媒体类型是 `application/vnd.3gpp.mcptt-info+xml`：`<mcptt-request-uri>` 填目标 MCPTT ID，`<mcptt-calling-user-id>` 填刚识别的发起 MCPTT ID。还须包含收到的 PUBLISH 中的其他信令元素；这不是把原请求不加修改地转发。（§9.2.2.2.9；服务器步骤 3)b)、3)c)A)–B)、3)d)）

## 把新 PUBLISH 发出去，再把收到的响应转回

服务器已按本条生成出站 PUBLISH。

须按 TS 24.229 发送新 PUBLISH，并转发收到的针对该 PUBLISH 的 SIP 响应。本条没有要求转发方先自行给原请求生成 200，也没有把这一跳的成功响应定义成目标用户的最终组归属结果。（§9.2.2.2.9；服务器步骤 4)；末段：转发收到的 SIP 响应）

## 适用边界

本条只规定转发。不能从是否跨系统推断一定要经过网关，也不能把转回的 SIP 响应等同于每个组的最终归属。本版条文的入站和出站 MCPTT 信息体媒体类型写法不同；下文保留原样，不据此推断实现如何解析。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查客户端怎样发起归属 PUBLISH、哪些组须写入正文](mcptt-client-publish-group-affiliation-change.md)
- [换到服务目标用户的服务器：它怎样审查 PUBLISH、更新组条目](serving-mcptt-server-processes-client-affiliation-publish.md)
- [对照以组所属服务器为目的端的 PUBLISH](serving-server-publishes-affiliation-to-group-owner.md)
- [对照目标用户服务端怎样授权协商模式的 MESSAGE](authorize-negotiated-affiliation-message-for-served-user.md)
