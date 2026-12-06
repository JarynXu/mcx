# 解绑功能别名与组：客户端把哪个别名、哪些组写进 SIP MESSAGE？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.4.2.1.3。在网 MCPTT 用户请求将一个功能别名与一个组或一组指定的组解绑；本页讲客户端到服务该用户的参与 MCPTT 功能这一跳。

## 先查用户配置档；缺字段和明确写 false 都要停止

客户端收到 MCPTT 用户的解绑请求。

若 MCPTT 用户配置档（见 TS 24.484 [50]）的 `<ruleset>` 中没有 `<allow-functional-alias-binding-with-group>`，或它的值为 `false`，客户端须告知该用户并退出本流程，不继续构造解绑 MESSAGE。未被这一步拦下时，客户端须依 TS 24.229 [4]、RFC 3428 [33] 生成 SIP MESSAGE；能发请求不等于解绑成功。（§9A.4.2.1.3；开头两段：用户请求、配置档检查及退出；生成 SIP MESSAGE）

## 请求发给参与功能，而不是发给别名或组的 URI

客户端构造解绑 MESSAGE 的请求行与头字段。

Request-URI 须为标识服务该用户的参与 MCPTT 功能的公共服务标识（PSI）。`P-Preferred-Service` 须带 ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`。须有两项 `Accept-Contact`：一项带 `g.3gpp.mcptt`，一项带 `g.3gpp.icsi-ref` 且值为同一 ICSI；两项都带 `require` 和 `explicit`。客户端可另带 `P-Preferred-Identity`，填公共用户标识；它不是必填项。（§9A.4.2.1.3；客户端步骤 1)–5)：TS 24.229 [4]、RFC 6050 [9]、RFC 3841 [6]）

## 同一个请求类型靠 false 表示解绑，另用 unbinding-fa-uri 指明目标

客户端填写 §F.1 的 `application/vnd.3gpp.mcptt-info+xml` 正文，在 `<mcpttinfo>` 下放 `<mcptt-Params>`。

`<request-type>` 须为 `fa-group-binding-req`，`<binding-ind>` 须为 `false`。`<unbinding-fa-uri>` 是要与所列组解绑的功能别名 URI；`<mcptt-client-id>` 是始发 MCPTT 客户端 ID。仅当客户端需要随请求携带正在使用的已激活别名时，才要求在 `<anyExt>` 下用 `<functional-alias-URI>` 写该别名 URI。后者不是解绑目标字段；本节也没有把“已激活”写成解绑目标的前提。（§9A.4.2.1.3；客户端步骤 6) 与 6)a)–e)：请求、解绑标志、目标、客户端及条件扩展）

## 第二个正文列组；每个条目填一个组 ID

客户端已在 MCPTT 信息正文中指定待解绑别名。

还须携带 `application/resource-lists+xml` 正文：`<resource-lists>` 下有 `<list>`，列表含一个或多个 `<entry>`，每个条目的 `uri` 属性填一个 MCPTT 组 ID。这份清单与第一个正文里的待解绑别名共同指定解绑对象。客户端须按 TS 24.229 [4] 发送该 MESSAGE。（§9A.4.2.1.3；客户端步骤 6)c)、7)、8)：别名对应的组清单、各条目及发送）

## 收到应答后才向用户报告结果

客户端收到了对该 MESSAGE 的 SIP 应答。

收到 2xx，须告知 MCPTT 用户别名与指定组或组清单解绑成功；收到 4xx、5xx 或 6xx，须告知解绑失败，并可参考 `Warning` 头字段中的失败原因。本节没有为 3xx 指定同样的结果。（§9A.4.2.1.3；末两段：SIP 2xx 与 SIP 4xx、5xx、6xx 应答）

## 适用边界

解绑的对象是别名与指定组的绑定，不是停用别名或取消用户的组归属。这里规定客户端的请求与结果通知，不规定服务器怎样存储绑定。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查 TS 24.484：用户档中的许可控制什么，不等于什么。](functional-alias-user-profile-group-binding.md)
- [对照 Stage 2：解绑请求列哪些业务信息。](functional-alias-group-binding-information-flows.md)
- [区分另一个操作：别名所属服务器怎样对目标用户停用别名。](deactivate-functional-alias-for-one-target-user-at-owner.md)
- [对照客户端怎样绑定](bind-activated-functional-alias-to-mcptt-groups-from-client.md)
- [查参与功能收到解除绑定请求后怎样处理](route-functional-alias-group-binding-through-participating-mcptt-function.md)
