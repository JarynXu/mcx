# MCPTT SIP 非紧急位置上报：小区变化与跨 RAT 触发

**小区变化用 `CellChange`，跨制式变化用 `RatTypeChange`。** 这是 MCPTT 非紧急 SIP 配置里的两类上报触发。前者是 `Configuration/TriggeringCriteria` 的直接子元素；后者在该 `TriggeringCriteria` 的 `anyExt` 下。不能把跨 RAT 的报告值填进触发标记。

## 小区变化：任意变化、指定进入或退出

| `CellChange` 下的位置 | 触发项与值 | 出现次数 |
| --- | --- | --- |
| 直接子元素 | `AnyCellChange`：标记任意小区变化，不填小区值。 | 0 或 1 |
| 直接子元素 | `EnterSpecificCell`、`ExitSpecificCell`：各填指定 ECGI，分别在进入或退出该小区时触发。 | 进入和退出各可列多项 |
| 自己的 `anyExt` | `EnterSpecificNRCell`、`ExitSpecificNRCell`：各填指定 NCGI，分别在进入或退出该小区时触发。 | 正文各列为可选，不能套用上一行的直接声明 |

`CellChange` 本身写了 `minOccurs="0"`，未写 `maxOccurs`，因此为 0 或 1 次。直接的两个 ECGI 元素各写了 `minOccurs="0" maxOccurs="unbounded"`；NR 进出是单独声明的扩展元素，不是它们的别名。印刷 XSD 中，`tSpecificCellType` 的内容用 `tEcgi`（`\d{3}\d{3}[0-1]{28}`），`tSpecificNRCellType` 的内容用 `tNcgi`（`\d{3}\d{3}[0-1]{36}`）。这里只给两种类型的原文模式，不从模式推无线标识的字段拼法或设备校验。

依据：[F.3.2 直接容器，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[小区类型、扩展和身份，印刷页 750](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=751)；[F.3.3 第 3(a)，印刷页 757](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=758)。

## 跨 RAT：标记没有方向值

`AnyRatTypeChange` 是 `RatTypeChange` 内的可选空内容标记，单个容器内最多一项。相符的系统间 RAT 变化是触发。F.3.3 第 3(j) 项写的是可选触发及其含义，没有在正文重述外层的 `anyExt` 位置；扩展位置按 F.3.2 的声明读取。`AnyCellChange` 和 `AnyRatTypeChange` 都用 `tEmptyTypeAttribute`。包括指定小区进出在内，上述每项采用时都在自己的元素写必填字符串属性 `TriggerId`，并按正文给它唯一的值。

对照同页的 `InterRatType`：那是报告位置内容扩展中另外声明的值类型，不是 `AnyRatTypeChange` 的内容或属性。`tInterRatType` 的四个 XML 值为 `5G-MBS-to-LTE-MBMS`, `5G-MBS-to-LTE-unicast`, `LTE-MBMS-to-5G-MBS`, `LTE-MBMS-to-5G-unicast`。不以这套值限定配置触发，也不从标记或标识推出报告一定携带该字段。

依据：[F.3.2 扩展声明，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[标记与必填属性，印刷页 750](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=751)；[tRatTypeChange 和 InterRatType，印刷页 754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=755)；[扩展容器，印刷页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)；[F.3.3 第 3(j)，印刷页 759](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=760)。

要判断事件后是否发送报告，另查[客户端的报告条件](mcptt-target-location-request-and-report-trigger.md)。如果问的是[跟踪区或 PLMN](mcptt-sip-tracking-area-and-plmn-change.md)，或 [LMS HTTP 的 JSON](lms-location-report-publish.md)，请走各自入口。
