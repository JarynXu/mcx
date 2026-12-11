# 非控制功能怎样向控制功能订阅会议状态？发给控制功能和客户端的会话标识相同吗？

组的非控制 MCPTT 功能（NCF）收到**来自 MCPTT 客户端的首份会议事件订阅**时，须向控制 MCPTT 功能（CF）发起订阅。NCF 按 RFC 6665、RFC 4575 和 TS 24.229 生成自己的 SIP SUBSCRIBE，用**新的 SIP 对话**按 TS 24.229 发送。触发这一步的是首份客户端订阅；NCF 怎样[受理客户端的订阅](conference-ncf-subscribe-constituent-group.md)另见 §10.1.3.5.1。

两侧会话标识的来源不同。**发给 CF 的 SUBSCRIBE** 用临时 MCPTT 会话标识作 SIP Request-URI。这个标识是先前发给组的 NCF 的 INVITE 中，`Contact` 所带的 SIP URI。**面向客户端时**，NCF 使用自己在内部生成的 MCPTT 会话标识。不要把客户端一侧的标识抄作这里的 Request-URI。

| 发给 CF 的 SUBSCRIBE | 填什么 |
|---|---|
| `P-Asserted-Service` | 按 RFC 6050 带上 MCPTT 的 ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`，编码按 TS 24.229。 |
| `Accept-Contact` | 按 RFC 3841 带上 `g.3gpp.icsi-ref`，取同一 ICSI 值，并带 `require` 与 `explicit` 两个参数。 |
| `Expires`、`Accept` | 依 RFC 6665 将 `Expires` 设为 `4294967295`（注 2 说明这是 RFC 3261 的字段上限）；`Accept` 包含 `application/conference-info+xml`。 |
| `application/vnd.3gpp.mcptt-info+xml` 正文 | `<mcptt-request-uri>` 填**临时组 ID**，`<mcptt-calling-group-id>` 填**组成组 ID**。正文用的是组标识，不是 SIP Request-URI 中的会话标识。 |

NCF 须按 RFC 6665、RFC 4575 和 TS 24.229 处理这次 SUBSCRIBE 的 **2xx 响应**。收到与此前发出的 SUBSCRIBE 对应的 **NOTIFY 请求**时，NCF 须按 RFC 6665、RFC 4575 处理请求，根据来件内容保存会议信息，再按 §6.3.4.3 修改 NOTIFY，按 TS 24.229 发给**所有已订阅该事件包的 MCPTT 客户端**，不只发给最先触发订阅的那个客户端。

对端[控制功能受理订阅](conference-control-subscription-admission.md)时，§10.1.3.4.1 读的是 `<mcptt-calling-user-id>`；本条步骤 7b 写的是 `<mcptt-calling-group-id>`。这两处没有说明两个元素之间的转换。若查反方向的 SUBSCRIBE，见[控制功能向非控制功能订阅](conference-control-subscribe-to-partner-groups.md)；本方向的订阅何时终止，见[非控制功能退订](conference-ncf-end-last-subscription.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.3.5.3：订阅触发、步骤 1–8 及两条注、2xx 响应段、NOTIFY 步骤 1–4。
