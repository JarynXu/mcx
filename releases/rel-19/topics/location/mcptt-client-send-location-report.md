# MCPTT 客户端怎样发位置报告：随其他请求，还是另发 MESSAGE？

**客户端已有别的原因要发 SIP 请求，就在那条请求里附带位置报告；否则才另建一条 SIP MESSAGE。** 只有单独发 MESSAGE 的分支从收到的**位置上报配置**里取目的地址，不从索要这份位置的查询里取。

## 报告放在哪条请求上？

| 客户端眼下要不要发别的 SIP 请求 | §13.3.4.2 要做什么 |
| --- | --- |
| 要发 | 在那条请求里带 `application/vnd.3gpp.mcptt-location-info+xml` 正文。原文以携带 MBMS 监听报告的 SIP MESSAGE 为例；这一分支没有另定原请求的目的地址。 |
| 不需要 | 按 TS 24.229 和 RFC 3428 另建 SIP MESSAGE。把[收到的位置上报配置 MESSAGE](mcptt-location-reporting-configuration-to-client.md)的 `P-Asserted-Identity` 所载 **SIP URI** 放入 `Request-URI`。设置 `Content-Type: application/vnd.3gpp.mcptt-location-info+xml`，并带这个类型的正文。按 RFC 3841 设置 `Accept-Contact`：媒体特征标签是 **`g.3gpp.mcptt`**，带 `require` 和 `explicit`；不是查位置时的 `g.3gpp.icsi-ref` 写法。 |

单独发送这一支没有写从查询的 PAI 取地址，也没有给未收到配置时的其他寻址办法。附带报告的分支不套用这行的单独 MESSAGE 头字段。

## 位置只写在 `P-Access-Network-Info` 头里行不行？

不行。客户端用 SIP MESSAGE 发送位置报告时，报告放在附录 F.3 定义的 `application/vnd.3gpp.mcptt-location-info+xml` 正文里，元素按客户端的上报配置填写。`P-Access-Network-Info` 头字段**可以另带**位置信息：本条不要求每份报告都在这个头里写位置。反过来，如果只在头里写了位置，就缺了报告正文。[TS 24.379 V19.4.0 §13.3.1 第二段，印刷页 579](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=580)

## 两条分支怎样填报告？

- 两条分支的 `application/vnd.3gpp.mcptt-location-info+xml` 正文都以 `<location-info>` 为根，带 `<Report>`。**由位置请求触发这份报告时**，这一节印的是用入站 `Request` 的 **`RequestID`** 值填报告的 **`ReportID`**。发起查询处的 `RequestId` 等拼写见[客户端发送位置查询的对照](mcptt-client-send-location-query.md)；不在这里改写大小写。
- 报告还列出已触发条件的 `<TriggerId>` 子元素，值取关联的 `<Trigger-Id>`，并包含与这些已触发条件对应的位置报告元素。保留原文两种写法；不拿配置里的全部条件代替本次已触发条件，也不在本节补完整 XML 或采样规则。

两条分支都须把 `minimumReportInterval` 计时器设为规定的间隔并启动，再复位**全部触发条件**。单独 MESSAGE 的第 7 步在这些动作之后，要求按 TS 24.229 发送。[目标客户端实收查询后的计时器重置](mcptt-target-location-request-and-report-trigger.md)由 §13.3.3.1 单列；复位触发条件、设值并启动计时器、重置计时器是不同表述，这里不把两节拼成新的计时器时序。

依据：[TS 24.379 V19.4.0 §13.3.4.2 附带报告分支开头和第 1(a)–(b) 步，印刷页 581](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=582)；[该分支余项及单独 MESSAGE 分支，印刷页 582](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=583)。发送动作不证明[参与功能已收到或已转发](mcptt-report-reception.md)，也不证明客户端生成了新测量。
