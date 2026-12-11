# 控制功能何时向伙伴组的非控制功能订阅会议状态？收到 NOTIFY 又转给谁？

**组呼的 INVITE 成功，与有人需要会议状态，是两件事。** 控制 MCPTT 功能（CF）在以下任一种情况下检查要向哪些非控制 MCPTT 功能（NCF）订阅：

- CF 收到某个 NCF 对组呼 INVITE 的 **200 (OK)**，而且至少一个参与者已按 §10.1.3.4.1 在 CF 订阅会议事件包。
- CF 收到 §10.1.3.4.1 所指的**首个 SUBSCRIBE**，而且组会话已有至少一个参与者是 NCF。

无论由哪个事件触发，CF 都要逐个选目标：**已收到该 NCF 对组呼 INVITE 的 200，且 CF 尚未向它发出 SUBSCRIBE**。因此，一次首订阅可能选中多个 NCF；筛选看 SUBSCRIBE 是否已发出，不以收到成功响应为条件。

**发往每个合格 NCF 的请求。** CF 须按 RFC 6665、RFC 4575 和 TS 24.229 生成 SIP SUBSCRIBE，在新 SIP 对话中按 TS 24.229 发送。头字段和正文分工如下：

| 放在哪里 | 填什么 |
|---|---|
| Request-URI；P-Asserted-Identity | 前者填服务伙伴 MCPTT 系统所属组的 NCF 的公共业务标识；后者填发起订阅的 CF 自身的公共业务标识。 |
| P-Preferred-Service；Accept-Contact | 前者按 RFC 6050 携带 ICSI 值 `urn:urn-7:3gpp-service.ims.icsi.mcptt`（按 TS 24.229 编码）；后者按 RFC 3841 携带 `g.3gpp.mcptt` 及 `require`、`explicit` 参数。 |
| Expires；Accept | Expires 按 RFC 6665 设为 `4294967295`，即 RFC 3261 定义的上限；Accept 包含 `application/conference-info+xml`。 |
| `application/vnd.3gpp.mcptt-info+xml` 正文 | `<mcptt-request-uri>` 填**组成组**的 MCPTT 组 ID；`<mcptt-calling-group-id>` 填**临时组**的 MCPTT 组 ID。这里的正文元素不是 SIP Request-URI。 |

**响应和通知。** CF 须按 RFC 6665、RFC 4575 和 TS 24.229 处理 SUBSCRIBE 的响应。收到与此前这次订阅对应的 NOTIFY 后，CF 须按 RFC 6665 和 RFC 4575 处理来件，按 §6.3.3.4 修改 NOTIFY，再按 TS 24.229 将修改后的请求转给**所有其他已订阅会议事件包的参与者**。临时组会话中，组的 NCF 也算参与者；仅凭参与者身份还不满足转发条件。

相关入口：[CF 怎样处理首个入站订阅](conference-control-subscription-admission.md)；[预安排组呼](handle-partner-group-invite-response-and-floor-info-at-controlling-function.md)和[聊天组呼](chat-control-constituent-invite-200-and-floor-info.md)中 INVITE 成功后的订阅条件。对端的[组成组订阅准入](conference-ncf-subscribe-constituent-group.md)检查哪些字段，另见 §10.1.3.5.1；两条不能拼成自动改写 XML 字段的规则。最后一份订阅结束时见[CF 的终止流程](conference-control-end-last-subscription.md)。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.3.4.3，触发条件 1–2、逐目标条件、请求步骤 1–9 及注、响应段、NOTIFY 步骤 1–3 及注。
