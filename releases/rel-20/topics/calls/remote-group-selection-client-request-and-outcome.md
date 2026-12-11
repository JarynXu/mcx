# 发起远程改选组时，SIP MESSAGE 的收件人、目标用户和新组分别填在哪里？结果怎么看？

A 要把 B 的已选组改成 G。[本地两项检查](remote-group-selection-client-authorization.md)均未要求停止时，A 的 MCPTT 客户端须按 TS 24.229、RFC 3428 生成 SIP MESSAGE，并按 TS 24.229 发送。

| 位置 | 取值或用途 |
|---|---|
| SIP `Request-URI` | 填**为发起用户 A 服务的参与 MCPTT 功能**的公共业务标识（PSI）。不直接填 B 或 G。 |
| `application/resource-lists+xml` 正文 | 按 RFC 5366 放**目标用户 B 的 MCPTT ID**。 |
| `application/vnd.3gpp.mcptt-info+xml` 正文 | 按附录 F.1，在 `<mcpttinfo>/<mcptt-Params>` 内把 `<mcptt-request-uri>` 设成**要让 B 选用的组 G 的 MCPTT 组标识**，把 `<request-type>` 设为 `group-selection-change-request`。 |

服务标识也有两处：`P-Preferred-Service` 须按 RFC 6050 带 MCPTT 的 ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`（按 TS 24.229 编码）；`Accept-Contact` 须按 RFC 3841 带取该值的 `g.3gpp.icsi-ref` 标签，并带 `require` 和 `explicit` 参数。`P-Preferred-Identity` 则是可选头；使用时放 TS 24.229 所述的公共用户标识。

**发出的 MESSAGE 收到 SIP 4xx、5xx 或 6xx 响应时，**客户端宜向 A 提示改选请求失败，并不再继续余下步骤。**收到承载改选结果的另一条 SIP MESSAGE 请求时，**客户端须从其 MCPTT 信息正文的 `<mcpttinfo>/<mcptt-Params>/<anyExt>/<selected-group-change-outcome>` 判定成败，并宜把结果告知 A。这里读的是一条新请求的正文，不是最初 MESSAGE 的 SIP 成功响应；仅凭后者不能判定 B 已换组。

对照目标侧：[B 何时需要先归属 G](remote-selected-group-target-affiliation-and-change.md)，以及[B 怎样生成改选结果 MESSAGE](remote-selected-group-target-outcome-message.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.4.2.1 步骤 2–4、SIP 错误响应段及改选结果 MESSAGE 段步骤 1–2。
