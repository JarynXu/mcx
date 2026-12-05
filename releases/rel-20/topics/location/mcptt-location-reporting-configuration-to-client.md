# MCPTT 位置配置怎么下发？SIP 地址、用户身份和 TriggerId 分别填什么？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§13.2.2：参与 MCPTT 功能可以用 SIP MESSAGE 给 MCPTT 客户端配置位置上报。本条讲的是发配置，不是索要一次位置报告。

## 请求发给客户端，正文点名接收配置的用户

参与 MCPTT 功能选用本过程配置客户端时，按 TS 24.229 与 RFC 3428 生成 SIP MESSAGE 请求。

请求行的 `Request-URI` 必须是与目标 MCPTT 客户端身份对应的公共用户身份（PUI）。`application/vnd.3gpp.mcptt-info+xml` 正文中的 `<mcptt-request-uri>` 必须填接收配置的用户的 MCPTT ID。两个字段的名字相似，一个给 SIP 寻址，一个在业务正文中标识用户。（§13.2.2；首段；步骤 1、3：Request-URI 与 mcptt-request-uri）

## 两个头域用同一个 MCPTT 业务标识

组装该 SIP MESSAGE 的业务标识。

`Accept-Contact` 必须包含媒体特性标签 `g.3gpp.icsi-ref`，取值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`，并带 `require` 和 `explicit`（RFC 3841）。`P-Asserted-Service` 也必须填写这个 URN。（§13.2.2；步骤 2、7：媒体特性标签、两个参数和断言的业务标识）

## 配置放在 Configuration；有效的 TriggerId 沿用

参与功能写入预期配置，并处理定义触发条件的子元素。

必须附上 `application/vnd.3gpp.mcptt-location-info+xml` 正文，在根元素 `<location-info>` 内用 `<Configuration>` 承载预期配置。对定义了 `TriggerId` 属性的触发条件子元素，必须带上该属性：已有分配值且仍有效就沿用，否则生成新的唯一值。它标识触发条件，不是整条 SIP MESSAGE 的编号。（§13.2.2；步骤 4、5：location-info / Configuration；TriggerId 的定义位置、原值和生成条件）

## 发件的参与功能必须标明，请求改配置的用户可以另列

要区分谁发送这条 MESSAGE、谁请求配置，以及上文的配置接收人。

`P-Asserted-Identity` 必须填参与 MCPTT 功能自己的公共业务身份（PSI）。若要标明请求配置的用户，可以在 `application/vnd.3gpp.mcptt-info+xml` 正文中把此人的身份写入 `<mcpttinfo>/<mcptt-Params>/<mcptt-calling-user-id>`。可选的是这项请求人信息，不是标明配置接收人的步骤 3。（§13.2.2；步骤 6、8；对照步骤 3：参与功能 PSI、请求配置者、接收配置者）

## 参与功能须发出请求，并保存该客户端的配置

参与功能已经构造好这份配置请求。

步骤 9 要求按 TS 24.229 发送 SIP MESSAGE 请求；步骤 10 要求参与功能保存该 MCPTT 客户端的位置上报配置。这里保存的是配置，不是客户端的位置报告。（§13.2.2；步骤 9、10：发送请求；按客户端保存位置上报配置）

## 按功能别名找用户是可选的前置动作

参与功能需要识别激活了某个功能别名的用户时。

条末注说明，参与功能可以先识别这些用户；也可以通过 §9A.2.2.2.8 所述过程，了解某个 MCPTT ID 激活了哪些功能别名。别名不是步骤 1 与步骤 3 指定的目标身份字段。（§13.2.2；条末 NOTE：功能别名与 MCPTT ID 的查询线索；对照步骤 1、3）

## 适用边界

这里核对参与功能发往客户端的请求。本条不把 SIP 注册成功规定为无条件下发时点，也不说明客户端已收到或应用配置。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [对照 Stage 2：LMS 发给 LMC 的配置信息有哪些项](location-reporting-roles-and-configuration.md)
- [对照 Stage 2：首次提供或更新事件上报规则，与规则触发上报的区别](single-system-event-location-reporting-and-cancellation.md)
- [查启用配置的前提及位置报告的两条路径](mcptt-location-configuration-at-service-authorization-and-reporting-roles.md)
- [查终端如何接收、保存并启用配置](mcptt-client-receive-or-request-reporting-configuration.md)
- [查客户端申请改配置的入口](mcptt-client-request-to-change-location-reporting-configuration.md)
- [查对端服务器申请改配置的入口](handle-mcptt-location-configuration-from-another-server.md)
