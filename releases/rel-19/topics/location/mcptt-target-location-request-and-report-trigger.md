# MCPTT 客户端何时发位置报告：收到查询还是命中上报条件？

**实际收到一份符合条件的位置查询时，目标客户端须发送位置报告，再重置 `minimumReportInterval`。** 由上报规则触发是另一条路径：触发时计时器正在运行才在该分支等到期，并查到期时是否仍有上报条件为真。

## 收到位置查询

§13.3.3.1 要求客户端收到的 SIP MESSAGE 同时符合三项：

1. `Accept-Contact` 的媒体特征标签 `g.3gpp.icsi-ref` 为 `urn:urn-7:3gpp-service.ims.icsi.mcptt`。
2. `Content-Type` 头字段为 `application/vnd.3gpp.mcptt-location-info+xml`。
3. 有同类型的 MIME 正文，`<Request>` 位于 `<location-info>` 根内。

头字段和实际正文要分别核对。只在报文里看到位置 MIME 类型，不够确定消息是查询；[收到位置配置](mcptt-location-configuration-trigger-and-reception.md)的正文是 `<Configuration>`。

三项都符合时，先按 §13.3.4 发送报告，再重置计时器。[§13.3.3.1，印刷页 580](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=581)。§13.3.4.1 末段也明说：实际收到 §13.3.3 所述的查询，须按 §13.3.4.2 发报告。两处都没有给该收件路径加上等待计时器到期或届时检查触发条件的门槛，也没有写须等报告收到应答再重置。

## 上报条件触发

1. 有位置上报触发发生时，客户端检查 `minimumReportInterval` 是否正在运行。
2. 若正在运行，等到期。到期时**至少一项**上报触发仍为真，须按 §13.3.4.2 发送报告；不必是最初那一项。如果届时没有条件为真，就不按这一条发送。
3. §13.3.4.1 未说明触发发生时计时器没运行该怎样发；既不由此推立刻发，也不推不能发。[§13.3.4.1，印刷页 581](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=582)。

这里说明客户端何时调用发报告过程，不展开 [§13.3.4.2 的报告字段](mcptt-client-send-location-report.md)。触发、计时器到期或发出报告都不能证明测量是新的或对方已收到。[参与功能发给目标客户端的请求](mcptt-location-request-to-client.md)、[请求者客户端发起的查询](mcptt-client-send-location-query.md)和[参与功能收到报告](mcptt-report-reception.md)分别按各自入口查。
