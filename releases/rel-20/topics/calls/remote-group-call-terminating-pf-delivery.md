# 远程发起组呼时，终止侧参与功能如何投递 MESSAGE，SIP 响应又回给谁？

A 要求 B 向组 G 发起组呼。送指令时，收件人是 B；B 发回[组呼发起结果](remote-group-call-target-outcome-message.md)时，收件人换成 A。**终止侧参与 MCPTT 功能（PF）服务的是当前这条 MESSAGE 的收件人。** 它查用户身份，不查组 G。组 ID 在哪一跳换成用户 ID，见[控制功能如何改写正文并选择终止侧 PF](remote-group-call-controlling-function-route-and-reply.md)。

| 收到控制功能发来的 MESSAGE 后 | 终止侧 PF 的处理 |
|---|---|
| 资源不足以处理请求，或有拥塞风险 | 可以用 SIP 500 拒绝并停止处理；500 中可以按 RFC 3261 带 `Retry-After`。 |
| 继续处理 | 须取入站 `application/vnd.3gpp.mcptt-info+xml` 正文里 `<mcptt-request-uri>` 的 MCPTT 用户 ID，查它与公共用户身份（PUI）的绑定。找不到绑定，须回 SIP 404 并停止处理。 |
| 找到绑定 | 须按 §6.3.2.2.11 生成出站 SIP MESSAGE；该通用过程的步骤 2 把收件人的 **PUI** 填入 SIP `Request-URI`。终止侧 PF 按 TS 24.229 发送这条 MESSAGE。 |

**步骤 5 的方法名与相邻两步不一致。** §10.1.5.3.2 步骤 4 生成 MESSAGE，步骤 6 发送 MESSAGE；但步骤 5 要求把按 TS 24.229 编码的 MCPTT ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 放入出站 **INVITE** 的 `P-Asserted-Service`。本版这三步没有要求另发一条 INVITE，也不能把步骤 5 引为对 MESSAGE 头字段的无歧义规定。

客户端对出站 MESSAGE 回 **SIP 2xx** 时，终止侧 PF 须把收到的 2xx 转发给**控制 MCPTT 功能**，不另生成 200。收到 **4xx、5xx 或 6xx** 也须转给控制功能。这与[发起侧 PF 怎样回复客户端](remote-group-call-originating-pf-forward-and-reply.md)是不同的一跳。要判断 B 是否已向 G 发起组呼，A 看[结果 MESSAGE 里的业务结果](remote-group-call-request-addressing-and-result.md)，不能从这次 SIP 2xx 推断。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.5.3.2 步骤 1–6 及末尾两个响应段；出站 MESSAGE 的地址见该节步骤 4 所引的 §6.3.2.2.11 步骤 2。
