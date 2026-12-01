# MCPTT 临时组告警通知：客户端显示谁，何时清自己的告警？

收到临时组紧急告警的 SIP MESSAGE 通知后，客户端先看正文的 `adhoc-alert-ind`：`true` 是告警，`false` 是告警撤销。**显示的发起者可以从两个字段选；清本地告警只认 `originated-by` 里的本人 ID。** 显示谁和改不改状态，是两条规则。

## 告警和撤销通知各显示什么

下表指含 `application/vnd.3gpp.mcptt-info+xml` 正文的指定通知。“宜显示”是 `should`，不是 `shall`。

| 通知里的 `adhoc-alert-ind` | 客户端宜显示 |
| --- | --- |
| `true` | 告警、`mcptt-calling-group-id` 中的组身份、`mcptt-calling-user-id` 中的发起者、`mc-org` 中发起者所属的任务关键通信组织，以及 `anyExt/adhoc-additional-information` 的附加信息（如果有）。发起者的功能别名若有提供，客户端**可**显示。注 1 说明这是另一用户的告警通知。 |
| `false` | 撤销提示、`mcptt-calling-group-id` 中的组身份，以及**原告警发起者**。有 `originated-by` 就取它，没有才取 `mcptt-calling-user-id`。不能把两处值都当作撤销者。 |

## 何时清本地告警

在 `false` 的撤销通知里，**`originated-by` 存在，且其中的 MCPTT ID 等于接收用户自己的 MCPTT ID**，客户端才须把本地**临时组告警状态**置为 `AH-MEA 1: no-adhoc-alert`。这是第 2(b) 项。它没有“必须先处于 AH-MEA 4”的条件，也没要求清整体 `MCPTT emergency state`。本条也没有为 `true` 分支规定告警状态转换。

例：甲获准撤销乙的告警。若乙和丙都收到了 `originated-by=乙` 的撤销通知，两边都宜显示原发起者乙；只有乙的客户端满足这里的置状态条件。若通知没有 `originated-by`，但 `mcptt-calling-user-id=乙`，客户端仍宜把乙显示为原发起者，不能凭这个字段清除本地告警。

## 200 (OK) 是对哪条消息的回复

对这类收到的通知，客户端**必须**按 TS 24.229 生成 SIP 200 (OK) 并发往 MCPTT 服务器。第 5、6 项不以告警位的值、原发起者是否为本人或用户是否看到为条件；它们不规定任意无效 SIP 消息如何回复。

若你要判断自己刚发出的撤销请求是不是得到结果，看[撤销请求后的关联结果](adhoc-group-alert-cancellation.md)（§12.1A.1.2）：检查 `adhoc-alert-ind-rcvd=true` 和客户端 ID 是否匹配等条件。不要把这些条件搬进本页的通知处理，也不要拿本页回给服务器的 200 (OK) 代替撤销结果。

通知怎样从终接 PF 到达这个用户，见[PF 转发临时组告警](adhoc-group-alert-pf-forwarding.md)。

依据：[TS 24.379 V19.4.0 §12.1A.1.3](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=558)，印刷页 557–558。本条第 3、4 项是 `void`；紧接的[§12.1A.1.4](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=559)也是 `Void`，不是另一段接收步骤。[结构化条件](adhoc-group-alert-notification-client.json)。
