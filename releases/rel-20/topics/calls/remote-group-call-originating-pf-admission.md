# 远程发起组呼时，发起侧参与功能何时拒绝 MESSAGE？

A 请 B 呼叫组 G。A 的请求和 B 报告成败用的是两条 **SIP MESSAGE 请求**。发起侧参与 MCPTT 功能（PF）收到其中一条，在继续转发前须确定**发送这条 MESSAGE 的用户**是谁；只有收到 A 的组呼请求，才查 A 能不能让别人发起组呼。

怎样区分两条 MESSAGE？§6.3.1.3 的识别项要求，SIP `Request-URI` 是参与功能的公共业务标识（PSI），`Content-Type` 是 `application/vnd.3gpp.mcptt-info+xml`。看这份正文中 `<mcpttinfo>/<mcptt-Params>/<anyExt>` 里的类型：

- `<request-type>` 为 `remotely-initiated-group-call-request`：A 请求 B 发起组呼。
- `<response-type>` 为 `remotely-initiated-group-call-response`：B 回报发起结果。它仍是一条新的 MESSAGE，不是 SIP 响应码。

| 检查 | 发起侧 PF 的处理 |
|---|---|
| 资源不足以处理消息，或有拥塞风险 | **可**用 SIP 500 拒绝。拒绝时可按 RFC 3261 附 `Retry-After` 并跳过余下步骤；不要求每次都发 500 或都附此头。 |
| 从入站 `P-Asserted-Identity` 中的公共用户标识查发送用户的 MCPTT ID | 该绑定在业务授权时建立。找不到绑定或已有绑定过期，**须**回 SIP 404，`Warning` 含 `141 user unknown to the participating function`，不再继续。两种 MESSAGE 都要检查。 |
| **仅对请求型 MESSAGE**，查看请求方 A 的 MCPTT 用户配置档 | `<ruleset>` 下的 `<allow-request-remote-init-group-call>` 缺失或为 `false`，**须**回 SIP 403，`Warning` 含 `157 user not authorised to request a remotely initiated group call`，不再继续。这一步不用于 B 发来的结果 MESSAGE。 |

发送前，[A 的客户端也会检查权限](remote-group-call-request-permission-and-roles.md)。那是客户端决定发不发包；这里是 PF 收到包后决定是否拒绝。通过本节检查后，见[发起侧 PF 如何按组寻址、构造下一条 MESSAGE](remote-group-call-originating-pf-forward-and-reply.md)。[B 的结果正文](remote-group-call-target-outcome-message.md)说明业务上的“成功”指什么。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.5.3.1 角色定义、步骤 1–3a、注 1；消息识别见 §6.3.1.3。用户配置档引用 TS 24.484，本页核对的是 TS 24.379 对该字段的处理。
