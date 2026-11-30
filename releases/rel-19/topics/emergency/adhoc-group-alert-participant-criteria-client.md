# MCPTT 临时组告警：客户端怎样修改参与者条件，从哪条消息存结果？

**客户端把修改发给服务自己的参与 MCPTT 功能（PF）；存条件靠 PF 发回的另一条 SIP MESSAGE，不靠第一条请求的事务响应。** 两条消息把组身份放在不同的正文字段里。

## 发修改请求：给谁发，正文怎么写

用户提出修改请求后，客户端须按 TS 24.229 与 RFC 3428 生成 SIP MESSAGE，并按 TS 24.229 发送。注 1 假定它在对话外。**请求行的 `Request-URI` 是服务这位用户的 PF 的公共服务身份（PSI），不是临时组身份。**

- `P-Preferred-Service` 须带 ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`；`Accept-Contact` 须在 `g.3gpp.icsi-ref` 中带同一 ICSI，并带 `require` 和 `explicit`。`P-Preferred-Identity` 可带一个公共用户身份。
- `application/vnd.3gpp.mcptt-info+xml` 正文的 `mcpttinfo/mcptt-Params` 下，`mcptt-request-uri` 写临时组身份，`mcptt-client-id` 写发起此次修改的客户端 ID。
- 同一层的 `anyExt` 里，`adhoc-alert-ind` 须为 `true`，`req-type` 须为 `ad-hoc-emergency-alert-participant-criteria-modification`。`call-participants-criterias` 须有至少一个条件，多项用逗号分隔。这里的 `true` 不表示要重新发起告警，修改请求有自己的 `req-type`。
- 客户端需要带已激活的功能别名时，在 `anyExt/functional-alias-URI` 写所用别名的 URI（注 2 指向 §9A.2.1.3）。用户要求附加告警信息时，在 `anyExt/adhoc-additional-information` 写用户给的值。

**位置可带，不是必带。** 本条第 5 项用 `may`，带时按 §6.2.9.1；[首次发起告警](adhoc-group-alert-origination.md)才在对应第 5 项要求携带指定位置。整体 `MCPTT emergency state` 尚未设置时，客户端可以设置它，这也是 `may`。本条没有规定改变临时组告警的 AH-MEA 状态。

## 收修改响应：存哪两个字段，200 回哪一条

PF 发来的业务消息虽叫 *participant criteria modification response*，在线上仍是**一条 SIP MESSAGE 请求**。客户端收到这类消息后，须从 `application/vnd.3gpp.mcptt-info+xml` 正文的 `mcpttinfo/mcptt-Params` 保存两项：

| 保存什么 | 收到的正文字段 |
| --- | --- |
| 临时组身份 | `mcptt-calling-group-id`。发修改请求时写的是 `mcptt-request-uri`。 |
| 参与者条件 | `anyExt/call-participants-criterias`。这是筛选条件，不是筛完后的成员名单。 |

客户端**可**把存下的这两项告知用户，**须**按 TS 24.229 生成 SIP 200 (OK) 并发给 PF。这个 200 应答的是 **PF 刚发来的 MESSAGE**。若抓包只看到最初发出的修改请求得到 2xx，不能用它替代后续 MESSAGE 的组身份和条件，也不能据此断言哪些人被选中。这里没有定义先前 `mcptt-client-id` 的匹配条件，不把[撤销请求关联结果](adhoc-group-alert-cancellation.md)的条件搬进来。

要看中间的 PF 怎样查申请人、转给 CF，或把结果送回来，查[PF 的两个方向](adhoc-group-alert-participant-criteria-pf.md)。

依据：TS 24.379 V19.4.0 [§12.1A.1.5，发送](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=559)（印刷页 558）、[§12.1A.1.6，接收](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=560)（印刷页 559）。若收到的是告警/撤销通知而不是修改响应，查[通知处理](adhoc-group-alert-notification-client.md)。[结构化条件](adhoc-group-alert-participant-criteria-client.json)。
