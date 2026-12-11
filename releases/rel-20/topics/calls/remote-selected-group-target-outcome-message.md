# 目标客户端怎样回报远程换组结果，MESSAGE 发给谁？

目标 MCPTT 客户端须按 TS 24.229 和 RFC 3428 **生成一条新的 SIP MESSAGE 请求**来回报结果。这里的 `group-selection-change-response` 是请求正文里的业务响应类型，不是对原 MESSAGE 的 SIP 状态码。

**什么算成功？** [目标客户端切换选定组](remote-selected-group-target-affiliation-and-change.md)成功，才把 `<selected-group-change-outcome>` 写为 `success`。如果本次必须先归属而归属失败，或切换选定组的动作失败，则写 `fail`。只完成归属，还不能报换组成功。

这条 MESSAGE 有三个不同的目标，不要把它们写到同一处：

| 位置 | 目标客户端须填写什么 |
|---|---|
| SIP Request-URI | 服务**本机用户**的参与 MCPTT 功能的公共服务标识（PSI）。按 TS 24.229 发送请求。 |
| `application/resource-lists+xml` 正文的 `resource-lists/list/entry` 的 `uri` 属性 | 从**收到的请求**的 MCPTT 信息体中读取 `<mcptt-calling-user-id>`，填入其中的 MCPTT 用户 ID。 |
| `application/vnd.3gpp.mcptt-info+xml` 正文 | 按附录 F.1，在 `mcpttinfo/mcptt-Params` 下把 `<mcptt-request-uri>` 设为要选定的组 ID；在同一层的 `<anyExt>` 内写 `<response-type>`（取值 `group-selection-change-response`）和上述结果。 |

`P-Preferred-Service` 须按 RFC 6050 带上 MCPTT ICSI：`urn:urn-7:3gpp-service.ims.icsi.mcptt`，按 TS 24.229 编码。`Accept-Contact` 须按 RFC 3841 带上同一值的 `g.3gpp.icsi-ref` 标签，以及 `require`、`explicit` 两个头字段参数。客户端**可以**在 `P-Preferred-Identity` 中携带公共用户身份。

给本机 MCPTT 用户提示本次动作成败是标准的建议（should）；生成、寻址并发送结果请求则是要求（shall）。[发起客户端怎样读取业务结果](remote-group-selection-client-request-and-outcome.md)是另一端的处理。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.4.2.2 步骤 3–6。
