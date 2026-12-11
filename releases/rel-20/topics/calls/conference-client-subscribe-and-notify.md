# MCPTT 客户端怎样只查一次组呼参与者状态，或继续收通知？

客户端参与的组呼正在进行，而且**不是以广播组呼方式发起的**，就可以发送 SIP SUBSCRIBE 查询参与者状态。区别在请求的 `Expires`：**只取当前状态填 `0`；要当前状态及后续通知，填 `4294967295`**。后者是 RFC 3261 为该字段规定的最大值（2³²−1），不是服务器承诺的订阅时长。

客户端须使用**新 SIP 对话**生成并发送这条 SUBSCRIBE。生成请求遵循 RFC 6665、RFC 4575 和 TS 24.229，发送按 TS 24.229。构造请求时，先分清两个标识、三个头字段的用途：

| 位置 | 必须填写的内容 |
|---|---|
| SIP Request-URI | 这场组会话的 **MCPTT 会话标识**。 |
| 请求正文 | 使用 `application/vnd.3gpp.mcptt-info+xml`，把**这场会话的 MCPTT 组 ID** 放入 `<mcptt-request-uri>`。这不是上面那个 SIP Request-URI。 |
| `P-Preferred-Service` | 按 RFC 6050 携带 MCPTT 的 ICSI：`urn:urn-7:3gpp-service.ims.icsi.mcptt`，编码遵循 TS 24.229。 |
| `Accept-Contact` | 按 RFC 3841 携带标签 `g.3gpp.icsi-ref`，取上列 ICSI 值，并带 `require` 和 `explicit` 两个头字段参数。 |
| `Accept` | 包含 `application/conference-info+xml`。这是声明接受的内容类型，不是这条 SUBSCRIBE 自身的正文类型。 |

**收到通知不等于必须显示名单。** SUBSCRIBE 的响应须按 RFC 6665、RFC 4575 和 TS 24.229 处理；收到与先前订阅对应的 SIP NOTIFY 时，须按 RFC 6665 和 RFC 4575 处理请求。客户端**可以**根据 NOTIFY 正文处理当前状态，也**可以**向本机用户显示参与者的 MCPTT ID，以及参与者绑定到该组的功能别名（若有）。通知正文内容见 §6.3.3.4。需要终止时，客户端须按 RFC 6665 终止订阅，并指明订阅已终止。

[各角色怎样分工](conference-event-subscription-roles.md) · [参与功能怎样处理客户端的订阅](conference-pf-subscribe-session-mapping.md) · [参与功能向用户转发通知](conference-pf-notify-to-served-user.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.3.1–2，特别是 §10.1.3.2 的 SUBSCRIBE 步骤 1–9、响应处理、NOTIFY 步骤 1–2、终止段和注 1–2。
