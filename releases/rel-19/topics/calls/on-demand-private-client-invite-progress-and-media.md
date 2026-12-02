# 按需私呼和首应答：主叫收到 183 或 200 OK 之后做什么？

TS 24.379 V19.4.0，Rel-19 Stage 3，在网带话权的按需私呼或首应答呼叫，限发出初始 SIP INVITE 的 MCPTT 客户端。

| 收到对该初始 INVITE 的响应 | 客户端行为 |
| --- | --- |
| SIP 183 (Session Progress) | **可**向发出邀请的 MCPTT 用户提示会话建立进度。 |
| SIP 200 (OK) | **须**按所引 TS 24.380 与媒体面交互。 |

前者是可选提示，后者是必须执行的动作，不等于媒体已经可用或话权已获得。这里还核 200 OK 响应的步骤 4–5，不展开步骤 2–3。初始请求的构造与发送见[始发客户端](on-demand-private-client-origination-gates.md)。

## 被叫 ID 显示和建呼成功提示

**步骤 4：** 原 INVITE 是发起首应答，且 200 OK 的 `application/vnd.3gpp.mcptt-info+xml` 消息体在 `mcpttinfo/mcptt-Params` 下含 `mcptt-called-party-id` 时，主叫客户端可显示这个值，不是必须显示。

**步骤 5：** 响应规程执行到这一步，客户端须通知用户呼叫已成功建立；不以首应答或显示被叫 ID 为条件。此提示不能代替媒体和话权状态的验证。

依据：[TS 24.379 V19.4.0 印刷页 420](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=421)。§11.1.1.2.1.1，收到对该 INVITE 的 SIP 183 后步骤 1，以及 SIP 200 OK 后步骤 1、4–5；印刷页 420–421。 新增步骤见[原文印刷页 421](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=422)。
