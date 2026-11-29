# MCPTT 客户端怎样发位置查询：目标、RequestId 和可选条件

获准的 MC 用户 A 要查一个或多个 MCPTT 客户端的位置，A 的客户端须生成 SIP MESSAGE。**`Request-URI` 写服务 A 的参与 MCPTT 功能的公共业务标识（PSI）。** 这条请求按 A 的服务方选地址，目标用正文的名单或已激活的功能别名指定。

## 服务头和目标怎么写？

- `P-Preferred-Service` 须带 ICSI `urn:urn-7:3gpp-service.ims.icsi.mcptt`，按 TS 24.229 编码、依 RFC 6050 写入。 `Accept-Contact` 的 `g.3gpp.icsi-ref` 也须用此值，按 RFC 3841 带 `require` 和 `explicit`。
- 客户端可在 `P-Preferred-Identity` 中带公共用户标识（PUI），按 TS 24.229。此处是可选的首选身份；[参与功能收件时用的 P-Asserted-Identity](mcptt-client-location-request.md)是另一处头字段。
- 第 5 步给出两个目标写法：按 RFC 5366 在 `application/resource-lists+xml` 正文的 `resource-lists/list/entry` 的各个 `uri` 属性写被查用户的 MCPTT ID；**或**在 `application/vnd.3gpp.mcptt-info+xml` 正文的 `mcpttinfo/mcptt-Params/anyExt/location-of-functional-alias-URI` 填**一个已激活的功能别名**的 URI。

发送条文给了别名选项。同版 [§13.2.3.2 第 4 步](mcptt-client-location-request.md)仍要求入站有 `application/resource-lists+xml` 正文，缺了便回 403/192；只带别名信息正文不能越过这一步。这里保留两处写法，不规定两份正文一起带、补一个空名单或让接收方跳过检查。

## 位置正文写请求本身

还须带 `application/vnd.3gpp.mcptt-location-info+xml` 正文，在 `<location-info>` 根下有 `<Request>`，以 `RequestId` 属性标识此次查询。第 6 步及其注用 `RequestId`／`ReportId` 表达查询与报告的关联；Annex F.3.3 的说明也写 `ReportId`。Annex F.3.2 的 XSD 写的是请求的 `RequestId` 必填、报告的 **`ReportID`** 可选。

对照参与功能构造本地报告的[§13.2.3.2 第 7A(b)(v)(B) 项，印刷页 576](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=577)：这一项印作将入站 `RequestID` 的值放入报告 `ReportID`，请求字段的大小写与本条发送侧也不同。不能在 XML 里把两个报告属性拼法当作等价；通用 XSD 的可选性也不能替代[报告接收与转发的具体条件](mcptt-report-reception.md)。

| 可选项 | 本条怎么填 |
| --- | --- |
| 需要即时更新 | 第 7 步可在 `Request` 带 `refresh="true"`。这是提出更新要求，不是已经取得新值。 |
| 只问某个区域内或外的人 | 第 8 步把 `LocationFilter` 写作 `location-info` 的 `anyExt` 中的元素，与 `Request` 一起带；`AreaIdentifier` 写该地理区域关联的 `TriggerId`。`AreaIn=true` 限所查用户在区域内，`false` 限在区域外。这里不补固定 XML 布局或省略时的取值。 |

客户端按 TS 24.229 和 RFC 3428 生成请求，按 TS 24.229 发送。发送不表示参与功能受理、目标同意共享或报告已到。[§13.3.3.2 开头和第 1–3 步，印刷页 580](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=581)；[第 4–9 步及注，印刷页 581](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=582)。[Annex F.3.2，印刷页 748–749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=749)；[F.3.3，印刷页 764](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)。若 A 要[改位置上报配置](mcptt-client-send-location-configuration-change.md)，应查另一条出站规则。
