# 客户端查 MCPTT 位置：何时拒绝、何时转发查询，位置报告发给谁？

A 用 MCPTT 客户端[查询位置](mcptt-client-send-location-query.md)。A 的参与 MCPTT 功能须先认出 A、检查请求正文，再判断 **A 有没有权发起查询**。这些检查通过后，它先给这条 SIP MESSAGE 回 200 OK，再确定 A 要查哪些客户端。这条 200 不说明任何目标已同意共享，也不带来目标的坐标。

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

## 目标的位置归谁管？

A 查 B。第 7 步选出 B 后，先看 **B 的位置信息归哪个参与 MCPTT 功能管理**。第 7A 步对已选出的每个目标作这个判断。

| B 的位置归谁管 | 当前参与功能发什么 | 出站 MESSAGE 的 `Request-URI` |
| --- | --- | --- |
| 另一个参与功能 | 复制入站查询，把 `application/resource-lists+xml` 名单改为只列 B，再按 TS 24.229 发出。 | 管理 **B 的位置**的参与功能的公共业务标识（PSI）。注 3 未规定怎么找到这个 PSI。 |
| 当前参与功能 | 先查 B 是否准许向 A 共享，再处理位置更新和区域条件。走到报告步骤时，另发一条位置报告。 | 与 **A 的 MCPTT ID** 绑定的公共用户标识（PUI）。 |

转发查询后，第 7A(a)(iv) 项写的是跳过“本过程”的剩余步骤。第 7A(b)(i) 项对共享被拒则明确写成“对该目标客户端”。下文的区域过滤又用了“本过程”。不要据这两处较宽的措辞推定其他名单项全部中止或一定继续。[第 7A(a) 项、注 3，印刷页 575–576](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=576)。

## 如果 B 的位置由当前参与功能管理

1. **共享看 B 的授权。** 参与功能检查 B 是否准许把自己的位置给 A。未获准就静默忽略，对 B 不再执行本条后续步骤；不给 A 补发一个 403。A 通过第 5 步只取得了发起查询的资格。B 如何授权不在这份规范范围内（注 4）。
2. **更新看两个条件。** 第 7A(b)(ii) 项：没有 B 的已存位置，**或**入站位置正文的 `Request.refresh="true"`。第 (iii) 项另查：已有 B 的位置，但已老于实现设定的阈值。各项条件成立时，按 [§13.2.3.1 的终端请求格式](mcptt-location-request-to-client.md)向 B 请求即时更新，等待由实现决定的一段时间；收到报告才保存或更新该报告的位置。新鲜度阈值和等待时长是两回事。两项同时命中时，本段没给发包次数；等不到报告时，也没指定回旧位置还是返回错误。
3. **区域不符就跳过后续步骤。** 若请求的 `Request` 含第 (iv) 项所述的 `LocationFilter`（原文同时指向 `location-info` 的 `anyExt`），按 `AreaIdentifier` 中的 `TriggerId` 内容识别区域。`AreaIn=true` 而 B 在区外，或 `AreaIn=false` 而 B 在区内，都跳过本过程剩余步骤，走不到给 B 生成报告的 (v) 项。

[第 7A(b)(i)–(iv) 项及注 4，印刷页 576](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=577)。

走到第 7A(b)(v) 项时，参与功能按 TS 24.229 和 RFC 3428 生成新的 SIP MESSAGE，按 TS 24.229 发给 **A 的 PUI**。在 `application/vnd.3gpp.mcptt-location-info+xml` 正文的 `location-info/Report` 中：

- `ReportID` 属性复制这次入站查询的 `RequestID` 属性。
- `CurrentLocation` 放 **B 的当前位置**。位置形式取决于配置和实现，可以是小区标识，不保证有经纬度。
- `mcptt-reporting-uri` 放 **B 的 MCPTT ID**。它标明报告说的是谁，不是报告的收件地址。

这是报告的发送步骤，不证明 A 已收到报告或 B 刚提供过新测量。[第 7A(b)(v) 项及注 5，印刷页 576–577](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=577)。若入站查询来自[另一台 MCPTT 服务器](mcptt-cross-server-location-request.md)，该入口发报告时用的是 **A 所属参与功能的 PSI**。若入站内容已经是报告，则查[位置报告的验权和转发](mcptt-report-reception.md)。
