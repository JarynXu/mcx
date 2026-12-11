# A 让 B 发起 MCPTT 组呼时，MESSAGE 发给谁？A 怎么知道这次请求的结果？

A 要让 B 呼叫 G。[A 的客户端通过本地检查](remote-group-call-request-permission-and-roles.md)后，须按 TS 24.229、RFC 3428 生成 SIP MESSAGE，并按 TS 24.229 向 MCPTT 服务器发送。**A 发的是请求 B 发起组呼的 MESSAGE，不是 A 对组 G 的呼叫 INVITE。**

| 在哪里填 | 填谁或什么 |
|---|---|
| SIP `Request-URI` | **为远端用户 B 服务的参与 MCPTT 功能**的公共业务标识（PSI）。按 B 的服务关系取 PSI，不填 B 的用户标识或 G 的组标识；本条不要求 A、B 由不同的参与功能服务。 |
| `application/resource-lists+xml` 正文 | 按 RFC 5366 放**远端用户 B 的 MCPTT ID**。 |
| `application/vnd.3gpp.mcptt-info+xml` 正文（附录 F.1） | 在 `<mcpttinfo>/<mcptt-Params>` 中，`<mcptt-request-uri>` 填**目标组 G 的 MCPTT 组标识**；同层的 `<anyExt>` 内，`<request-type>` 填 `remotely-initiated-group-call-request`。 |

A 的客户端还须在 `P-Preferred-Service` 中放 MCPTT 的 ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`（TS 24.229 编码、RFC 6050）；在 `Accept-Contact` 中放带同一值的 `g.3gpp.icsi-ref` 标签及 `require`、`explicit` 参数（RFC 3841）。`P-Preferred-Identity` 可带；带时填 TS 24.229 所述的公共用户标识。

**A 是否希望提示 B？** A 指明要通知时，`<anyExt>/<notify-remote-user>` 填 `true`；指明不要时填 `false`。本条没给“未表态”设默认值。A 的选择也不等于 B 已经看到提示，见[B 怎样处理通知和会话](remote-group-call-target-session-and-notification.md)。

**要让 B 请求哪一档应用层优先级？** A 的客户端可在 `<anyExt>` 中带 `<ric-app-level-priority>`。命名空间和优先级取值依据 RFC 8101 与 TS 24.484 的 MCPTT 业务配置文档，供 B 在发起呼叫时**请求**该等级，不是已授予优先级。

**A 看两种不同的消息：**
- 发出的 MESSAGE 得到 SIP **4xx、5xx 或 6xx 响应**：本句用 **should**，客户端宜告知 A 该请求失败，并不再继续余下步骤。
- 收到另外一条**承载结果的 SIP MESSAGE 请求**：客户端须从 MCPTT 信息正文 `<mcpttinfo>/<mcptt-Params>/<anyExt>` 中的呼叫结果元素判定成败，宜告知 A。远端构造该元素时写作 `<remotely-initiated-call-outcome>`；本版 §10.1.5.2.1 的读取句在 `call` 后多排了一个空格。[B 怎样写回结果](remote-group-call-target-outcome-message.md)说明成功和失败各指什么。A 最初的 MESSAGE 得到 SIP 成功响应，不能代替这份业务结果。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.5.2.1 步骤 2（Void）、3–4、SIP 错误响应段及结果 MESSAGE 段步骤 1–2。
