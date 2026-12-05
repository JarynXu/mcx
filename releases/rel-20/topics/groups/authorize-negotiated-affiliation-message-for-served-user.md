# 协商变更他人的组归属：目标侧服务器查谁的权限，通过后将 MESSAGE 发往哪里？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9.2.2.2.8。为目标用户服务的 MCPTT 服务器收到协商变更请求，判断发起人是否有权向该用户提出请求，再决定拒绝还是转发。

## 入口：终接功能的地址、身份信息体、业务标记和归属命令体

收到 SIP MESSAGE，需要判断是否适用本条。

四项须同时满足：Request-URI 含服务该用户的终接参与 MCPTT 功能的公共业务标识（PSI）；`application/vnd.3gpp.mcptt-info+xml` 体同时含 `<mcptt-request-uri>` 与 `<mcptt-calling-user-id>`；P-Asserted-Service 头含 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`；另有 `application/vnd.3gpp.mcptt-affiliation-command+xml` 命令体。（§9.2.2.2.8；收到 MESSAGE 的条件 1)–4)）

## 从同一份信息体识别目标用户和发起人

MESSAGE 命中本条的入口条件。

服务器须从 MCPTT 信息体的 `<mcptt-request-uri>` 识别被服务的 MCPTT ID，从 `<mcptt-calling-user-id>` 识别发起人的 MCPTT ID。SIP Request-URI 在入口处标识终接参与功能，不是这一步读取目标用户 ID 的位置。（§9.2.2.2.8；服务器步骤 1)–2)：served MCPTT ID、originating MCPTT ID）

## 无权向该用户发送协商变更请求：返回 403，停止处理

发起 MCPTT ID 未获授权，不能向这个被服务 MCPTT ID 发送协商模式的归属状态变更请求。

服务器须发送 403 (Forbidden)，不再执行余下步骤。这一步判断的是该发起人对该目标用户的请求权限，不是询问目标用户是否同意这一次变更。（§9.2.2.2.8；服务器步骤 3)：权限条件、403、停止）

## 获准转发：改为用户地址，并带上 MCPTT 的联系点筛选条件

入口条件满足，服务器未因发起人无权发送请求而停止。

继续转发该 SIP MESSAGE 前，服务器须将 Request-URI 改为本服务器中与被服务 MCPTT ID 绑定的公共用户标识（PUI）；在 Accept-Contact 头中带 `g.3gpp.icsi-ref` 媒体特性标签，值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`，并同时带上 `require` 和 `explicit` 两个头字段参数（RFC 3841）。此处的目的地址是绑定的 PUI，不再是入站时的功能 PSI。（§9.2.2.2.8；服务器步骤 4)–5) 与末句：before forwarding）

## 适用边界

这里授权的是发送协商请求，不是替目标用户同意入组或退组。条文没有把转发当作送达或归属变更成功，也没有规定入口不匹配时一定返回 403。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查协商请求两端的客户端：送达、用户同意和归属变更分别在哪一步](mcptt-negotiated-affiliation-message-and-consent.md)
- [区分另一种消息：服务器如何处理变更归属的 PUBLISH](serving-mcptt-server-processes-client-affiliation-publish.md)
- [对照另一条路径：怎样转发目标用户不由本端服务的 PUBLISH](forward-affiliation-publish-for-a-user-served-elsewhere.md)
