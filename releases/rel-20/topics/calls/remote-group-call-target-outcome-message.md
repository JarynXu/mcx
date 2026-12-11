# 远程发起组呼后，目标客户端把什么结果发给谁？

目标客户端完成[按需或预建立会话的组呼发起流程](remote-group-call-target-session-and-notification.md)后，须按 TS 24.229 和 RFC 3428 生成一条**新的 SIP MESSAGE 请求**。它报告的是“这个客户端有没有成功向指定组发起组呼”，不是原 MESSAGE 的 SIP 状态码，也不是各组成员是否都接听。

| 结果 MESSAGE 里的位置 | 填入的值 |
|---|---|
| SIP `Request-URI` | **服务请求方用户**的参与 MCPTT 功能的公共服务标识（PSI）。客户端按 TS 24.229 发送。这与[远程换组的结果 MESSAGE](remote-selected-group-target-outcome-message.md)写服务本机用户的参与功能不同。 |
| `application/resource-lists+xml` 正文的 `resource-lists/list/entry` 的 `uri` 属性 | **收到的请求**的 MCPTT 信息体里，`<mcptt-calling-user-id>` 所载的 MCPTT 用户 ID。 |
| `application/vnd.3gpp.mcptt-info+xml` 正文的 `mcpttinfo/mcptt-Params` 下的 `<mcptt-request-uri>` | **远端用户呼叫的组**的 MCPTT 组标识。它不是外层 SIP `Request-URI`。 |

按附录 F.1 构造 MCPTT 信息体，在同一个 `mcptt-Params` 的 `<anyExt>` 内写入：

- `<response-type>` 固定为 `remotely-initiated-group-call-response`。
- `<remotely-initiated-call-outcome>`：上述流程成功向目标组发起组呼，须填 `success`；未能成功发起，须填 `fail`。这不是给“本地策略选预建立会话但无会话可用”补的默认结果。

这条 MESSAGE 须在 `P-Preferred-Service` 中携带按 TS 24.229 编码的 MCPTT ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`（RFC 6050）。`Accept-Contact` 须带取同一值的 `g.3gpp.icsi-ref`，以及 `require`、`explicit` 两个参数（RFC 3841）。客户端可在 `P-Preferred-Identity` 中携带 TS 24.229 规定的公共用户身份。收到业务结果后，转看[请求方怎样判断本次请求的成败](remote-group-call-request-addressing-and-result.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.5.2.2 发起流程完成后的步骤 1a–e、2、3。
