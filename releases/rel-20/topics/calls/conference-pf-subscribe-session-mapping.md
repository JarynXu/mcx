# 参与功能转发会议事件 SUBSCRIBE 时，怎样映射会话标识？什么时候回 404？

参与 MCPTT 功能（PF）收到所服务客户端的 SUBSCRIBE。进入 §10.1.3.3 这段处理有三个条件：`P-Asserted-Service` 带有按 TS 24.229 编码的 MCPTT ICSI（`urn:urn-7:3gpp-service.ims.icsi.mcptt`，见 RFC 6050）；`Accept` 包含 `application/conference-info+xml`；`application/vnd.3gpp.mcptt-info+xml` 正文的 `<mcptt-request-uri>` 是 MCPTT 组 ID。这里检查的是 PF **收到的**服务标识头；[客户端构造 SUBSCRIBE](conference-client-subscribe-and-notify.md) 的条款另有自己的字段要求。

**查会话看 SIP Request-URI，不是拿正文的组 ID 当会话标识。** PF 须尝试将收到的 Request-URI 解析到已有 MCPTT 会话。解析不到，须回 404 (Not Found)，按 §4.4 使用 Warning 文本 `137 the indicated group call does not exist`，并停止后续步骤。本版此处把被拒绝对象写成 `SIP SUBSCRIBE response`；条款的触发条件仍是收到 SUBSCRIBE 请求。不要把任一来件字段不符合条件都判成这个 404。

能解析时，PF 须按 TS 24.229 生成新的 SUBSCRIBE：

| 出站位置 | 写入什么 |
|---|---|
| Request-URI | 用 SIP URI 表示与入站 Request-URI 中会话标识相映射的 MCPTT 会话标识。 |
| MCPTT 信息正文的 `<mcptt-calling-user-id>` | 所服务用户的 MCPTT ID。 |
| Record-Route | 插入标识 PF 自身地址的 URI。 |

PF 按 TS 24.229 发送。收到对该 SUBSCRIBE 的响应时，PF 须把来件内容复制到出站响应，再按 TS 24.229 转发。**若是 200 (OK)，出站 Contact 须带与入站 200 的 Contact 所给会话标识相映射的 MCPTT 会话标识。** 条款未规定如何生成或存储映射。

要查接收订阅的一侧，分别见[控制功能的准入](conference-control-subscription-admission.md)和[非控制功能的准入](conference-ncf-subscribe-constituent-group.md)。同一订阅对话中发往客户端的消息另见[PF 如何转交 NOTIFY](conference-pf-notify-to-served-user.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.3.3，接收 SUBSCRIBE 的条件 1–3、处理步骤 1–7 及 SUBSCRIBE 响应处理步骤 1–3。
