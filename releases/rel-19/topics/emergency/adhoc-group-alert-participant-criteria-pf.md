# MCPTT 临时组告警：PF 怎样转发参与者条件修改，两个方向的 404 有何区别？

参与 MCPTT 功能（PF）处理两条 SIP MESSAGE。**客户端提交修改时，PF 先确认“谁在申请”，把请求送到控制功能（CF）；CF 发来修改结果时，PF 要查“结果给谁”，再送到客户端。** 后一条虽然叫 *modification response*，仍是一条新请求，不是前一条的 SIP 200。

## 客户端 → PF → CF：谁在申请，转发什么？

1. **查申请人。** PF 从入站 `P-Asserted-Identity` 里的公共用户身份（PUI）查请求用户的 MCPTT ID。这一绑定在业务授权时建立。找不到绑定**或绑定已过期**，PF 须回 **404**，在 `Warning` 里写 `141 user unknown to the participating function`，停止处理。
2. **查权限和目的地。** PF 先确定 CF 的公共服务身份（PSI），再检查用户是否获准修改条件。§12.1A.2.7 第 5 项要求检查，没写检查不通过时回什么码，不能填成 403，也不能据此断言放行。生成发往 CF 的 MESSAGE 时，请求行 `Request-URI` 写 **CF 的 PSI**；出站 `P-Asserted-Identity` 写 **PF 自己的 PSI**。
3. **复制正文，再按字段处理。** PF 复制入站 `application/vnd.3gpp.mcptt-info+xml`。它可按本地策略修改 `mcpttinfo/mcptt-Params/anyExt/call-participants-criterias`。若带 `functional-alias-URI`，PF 须按第 1 步查出的用户检查别名：已激活便保留收到的值，未激活则删去。PF 须把 `mcptt-Params/mcptt-calling-user-id` 写成查出的 MCPTT ID。若收到独立的 `application/vnd.3gpp.mcptt-location-info+xml` 位置正文，须复制。PF 按 TS 24.229 与 RFC 3428 生成请求，并按 TS 24.229 发出。
4. **答复客户端的原请求。** 发往 CF 的 MESSAGE **收到 2xx 后**，PF 须另行生成 **SIP 200 (OK)**，`P-Asserted-Identity` 写 PF 的 PSI，发给客户端；不是原样转发该 2xx。若收到 **4xx、5xx 或 6xx**，则须把错误响应转给客户端。这个 200 不是修改后的条件或成员名单。

## CF → PF → 客户端：结果要交给谁？

PF 从 CF 发来的结果 MESSAGE 的 **XML 正文** `mcptt-request-uri` 取目标用户的 **MCPTT ID**，查与它绑定的 PUI。这里不是从 SIP 请求行取地址，也不是去找临时组 ID。**无绑定须回 404。** §12.1A.2.8 没有像去程那样单列“绑定已过期”或规定 Warning 141。

有绑定时，PF 按 §6.3.2.2.11 生成发给终端的 MESSAGE：请求行 `Request-URI` 是该目标用户绑定的 **PUI**，`P-Asserted-Identity` 是 **PF 的 PSI**。PF 须复制入站的 `application/vnd.3gpp.mcptt-info+xml`，按 TS 24.229 发往该 MCPTT ID 标识的客户端。对此出站请求收到 2xx，PF **按 TS 24.229 处理**；§12.1A.2.8 没有另写“给 CF 生成 200”或“把 4xx–6xx 转给 CF”。客户端从哪儿保存组 ID 和条件，见[客户端收发](adhoc-group-alert-participant-criteria-client.md)。

**两条消息都允许因负荷拒绝。** 若资源不足导致无法处理，或存在拥塞风险，PF **可**回 500，**可**带 `Retry-After`，走拒绝分支后不再执行余下步骤。若紧急指示或告警指示为 `true`，也可选择接收，不是必须放行：§12.1A.2.7 注 1 说按本地策略，§12.1A.2.8 注把选择办法留在规范范围外。

要查 CF 怎样选人、回原请求 200 和另发结果，见[CF 的条件修改处理](adhoc-group-alert-participant-criteria-cf.md)。

如果收的是临时组告警原请求或面向终端的告警通知，而不是条件修改，查[告警转发的两段 PF 处理](adhoc-group-alert-pf-forwarding.md)。

依据：TS 24.379 V19.4.0 [§12.1A.2.7，修改转给 CF](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=563)（印刷页 562–563）、[§12.1A.2.8，修改结果转给客户端](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=564)（印刷页 563）。[§6.3.2.2.11](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=126)（印刷页 125–126）是后一方向引用的构造条款。这里不涉及 CF 怎样决定最终条件或重新确定成员。[结构化条件](adhoc-group-alert-participant-criteria-pf.json)。
