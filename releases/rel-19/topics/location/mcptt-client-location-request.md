# 客户端查 MCPTT 位置：哪些请求会被拒绝，200 后才确定谁是目标？

A 用 MCPTT 客户端查询位置。A 的参与 MCPTT 功能须先认出 A、检查请求正文，再判断 **A 有没有权发起查询**。这些检查通过后，它先给这条 SIP MESSAGE 回 200 OK，再确定 A 要查哪些客户端。这条 200 不说明任何目标已同意共享，也不带来目标的坐标。

## 先检查这条查询

| 顺序 | 参与 MCPTT 功能看到什么 | 如何处理 |
| --- | --- | --- |
| 1 | 因资源不足无法处理，或存在拥塞风险 | **可**回 500 Server Internal Error 拒绝；可在 500 中带 `Retry-After`。若拒绝，到此为止。 |
| 2–3 | 从入站 `P-Asserted-Identity` 头中的公共用户标识查请求者 A 的 MCPTT ID | 两者在业务授权时绑定（注 1 指向 §7.3）。找不到绑定，或已有绑定已过有效期，**须**回 404 Not Found，Warning 文本为 `141 user unknown to the participating function`，停止。 |
| 4 | 请求不含 `application/resource-lists+xml` 类型的 MIME 正文 | **须**回 403 Forbidden，Warning 文本为 `192 invalid location request target client list`，停止。这一步判的是缺少该类型的正文，不能只凭正文存在但名单为空就判 192。 |
| 5 | MC 用户 A 没有发位置查询的权限 | **须**回 403 Forbidden，Warning 文本为 `193 user not authorized to request location information`，停止。这查的是 A 的权限，不是目标是否愿意给 A 位置。本规范不规定如何判定 A 的这项权限（注 2）。 |

两个 403 不可互换。即使 A 也没有查询权限，缺少第 4 步的正文时，就在第 4 步返回 192，不再查第 5 步。见 [TS 24.379 V19.4.0 §13.2.3.2 第 1–5 步、注 1–2，印刷页 575](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=576)。

## 先回 200，再确定名单

通过上述检查后，参与功能须按 TS 24.229 生成并发送这条 MESSAGE 的 **200 OK**。接着，第 7 步给出两种确定目标的办法：

- **按名单找人（7a）。** 在 `application/resource-lists+xml` 正文中，按每个 `list/entry` 的 `uri` 属性识别各目标客户端。该步印刷的元素名是单数 `<resource-list>`，MIME 类型名中的 `resource-lists` 是复数。
- **按功能别名找人（7b）。** 在 `application/vnd.3gpp.mcptt-info+xml` 正文的 `mcpttinfo/mcptt-Params/anyExt/location-of-functional-alias-URI` 中读别名，按 §9A.2.2.2.7 使用该别名所属 MCPTT 服务器确定的激活状态。目标是**已激活这个别名的各个客户端**，不是所有获配该别名的人。

例如，A 只带了别名的 MCPTT 信息正文，却没带名单类型的正文。此时第 4 步已要求拒绝，不能跳到 7b。两种正文都有，也不能据这个 “or” 推出名单优先、别名优先或两者取并集。见[同条第 6–7 步，印刷页 575](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=576)。

本页到确定目标为止。如果入站发件人是**另一台 MCPTT 服务器**而非客户端，查[跨服务器位置查询](mcptt-cross-server-location-request.md)；如果收到的内容已经是 **Report**，查[位置报告的验权和转发](mcptt-report-reception.md)。
