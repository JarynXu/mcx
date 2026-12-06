# 客户端要把一个功能别名绑到多个 MCPTT 组，MESSAGE 怎么写？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.4.2.1.2。场景是 MCPTT 用户要求客户端为自己把一个功能别名绑定到一个或多个 MCPTT 组。请求发往为该用户服务的参与 MCPTT 功能。

## 先查用户配置档，再查目标别名是否已在本客户端激活

用户要求绑定一个或多个 MCPTT 组。

如果 MCPTT 用户配置档的 `<ruleset>` 下没有 `<allow-functional-alias-binding-with-group>`，或其值为 false，客户端须告知用户并退出。即使通过配置检查，若目标别名没有被该用户在此客户端激活，也须告知用户并退出。这是两条独立的本地退出条件，不是等待服务器拒绝。（§9A.4.2.1.2；收到用户请求后的前两段：用户配置档（TS 24.484 [50]）及目标别名的激活状态）

## 请求寻址到参与功能；服务选择、特征匹配和用户身份各用各的头字段

通过本地检查后，客户端须按 TS 24.229 [4] 与 RFC 3428 [33] 生成 SIP MESSAGE。

Request-URI 设为为该用户服务的参与 MCPTT 功能的公共服务标识。P-Preferred-Service 须带 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`（编码依 TS 24.229 [4]，头字段依 RFC 6050 [9]）。两项 Accept-Contact 分别带 `g.3gpp.mcptt` 和取上述 ICSI 值的 `g.3gpp.icsi-ref`，两项均带 `require` 和 `explicit`（RFC 3841 [6]）。另可用 P-Preferred-Identity 携带公共用户标识；这不是必带项。（§9A.4.2.1.2；生成 MESSAGE 的引导段；步骤 1)–5)）

## MCPTT 信息正文指定绑定动作、目标别名和发起客户端

构造 `application/vnd.3gpp.mcptt-info+xml` 正文（附录 F.1）；在 `<mcpttinfo>` 的 `<mcptt-Params>` 下填写参数。

`<request-type>` 为 `fa-group-binding-req`，`<binding-ind>` 为 `true`。`<binding-fa-uri>` 填要与组清单建立绑定的已激活别名 URI；`<mcptt-client-id>` 填发起客户端的 MCPTT client ID。只有客户端需要在此 MESSAGE 中带一个活动别名时，才用 `<anyExt>` 下的 `<functional-alias-URI>` 写所用别名的 URI。这一扩展不是绑定目标字段的替代品；本节没有要求两个 URI 必须相同或必须不同。（§9A.4.2.1.2；步骤 6) 引导句及 6)a)–e)）

## 组号另列在资源清单中，每个 entry 填一个组 ID

要指定这个别名绑定到哪些 MCPTT 组。

MESSAGE 还须带 `application/resource-lists+xml` 正文。`<resource-lists>` 下的 `<list>` 含一个或多个 `<entry>`；每个条目的 `uri` 属性填一个 MCPTT group ID。因此同一个请求可列多个组，目标别名仍在另一正文的 `<binding-fa-uri>` 中。客户端按 TS 24.229 [4] 发送 MESSAGE。（§9A.4.2.1.2；步骤 6)c)、7)、8)）

## 用户看到的绑定结果取决于收到的响应类别

客户端收到对这条 SIP MESSAGE 的响应。

收到 2xx，须告知用户对所列组的绑定成功；收到 4xx、5xx 或 6xx，须告知用户绑定失败。给出失败原因时可以考虑 Warning 头字段的信息，不是每次失败都必须依赖 Warning。（§9A.4.2.1.2；步骤 8) 后两段：接收 SIP 2xx；接收 SIP 4xx、5xx 或 6xx）

## 适用边界

这条 SIP MESSAGE 请求创建绑定，不替用户激活别名，也不证明服务器已建立绑定。本节没有规定收到 3xx 或未收到响应时怎样通知用户。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查配置档：允许请求绑定由哪个配置项控制？](functional-alias-user-profile-group-binding.md)
- [查绑定之前的另一项操作：客户端怎样请求激活别名？](publish-mcptt-functional-alias-status-change.md)
- [对照 Stage 2：绑定、解绑信息流表达什么？](functional-alias-group-binding-information-flows.md)
- [查同一用户的别名与组有何数量限制](start-on-network-mcptt-functional-alias-to-group-binding.md)
- [对照客户端怎样解绑](send-mcptt-functional-alias-group-unbinding-from-client.md)
- [查参与功能收到绑定请求后怎样处理](route-functional-alias-group-binding-through-participating-mcptt-function.md)
