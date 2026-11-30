# MCPTT SIP 位置 XML：接收方怎样处理未知元素和属性？

收到 `application/vnd.3gpp.mcptt-location-info+xml` 正文，**接收方忽略不认识的 XML 元素和属性**。这条规则写在 F.3.3 的最后一段，F.3.4 的媒体类型登记又对 MIME 正文的接收方写了一遍。它不限于前一段的加密报告，也不能套到别的 SIP 正文、SIP 头域或 LMS 的 HTTP JSON。配置、查询和报告仍按各自的条件处理。[F.3.3 结尾，印刷页 766](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=767)；[F.3.4 互通考虑，印刷页 767](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=768)。

## “忽略未知”不等于 XSD 放行

用 `Report/CurrentLocation` 举例。印刷 XSD 的直接子元素位置有 `namespace="##other"`，只匹配其他命名空间的元素，不匹配本命名空间或无命名空间；`CurrentLocation/anyExt` 的子元素通配符是 `##any`。两处都写 `processContents="lax"`：先匹配放置位置和命名空间，能唯一找到声明时，仍按声明校验。[F.3.2 tCurrentLocationType，印刷页 753](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)；[anyExtType，印刷页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)；[W3C XML Schema Part 1 §3.10](https://www.w3.org/TR/2004/REC-xmlschema-1-20041028/#Wildcards)。

在本版印刷 XSD 上，把下面的元素各放进同一份报告分别校验：

| 对照内容 | 局部改动的结果 |
| --- | --- |
| 假设未声明的 `FutureAccessQuality`，与 `location-info` 同命名空间 | 直接放在 `CurrentLocation` 下不通过；放进该层自己的 `anyExt` 可通过。 |
| 同样未声明的元素，改用另一个命名空间 | 放在 `CurrentLocation` 允许外部命名空间子元素的位置可通过。 |
| 本命名空间的 `anyExt/locTimestamp` | 全局声明为 `xs:dateTime`。合法时间值可通过；`not-a-date` 不通过。写错值不等于字段未知。 |

这里的 `locTimestamp` 指 `CurrentLocation/anyExt` 中与全局声明同名、同命名空间的元素。另一命名空间的同名元素不因此成为标准时间字段。[F.3.2 locTimestamp，印刷页 754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=755)；[F.3.3 Report 第 3(f)(i) 项，印刷页 764](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)。

**属性也要看它写在哪一层。** `CurrentLocation` 有 `xs:anyAttribute`，`anyExtType` 只有子元素通配符。假设未知的 `futureMarker` 属性，放在前者可通过，放在后者不通过。根下 `Report` 的 `ReportType` 是必填的已知属性，只接受 `Emergency` 或 `NonEmergency`；写成小写开头的 `reportType`，即使匹配属性通配符，也不能顶替必填属性。[F.3.2 tReportType，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[tCurrentLocationType，印刷页 753](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)；[anyExtType，印刷页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)。

这些是印刷 XSD 的对照结果。忽略未知项不修复不完整或语法错误的 XML；也不能由校验结果推出设备回什么 SIP 状态、是否接受整份报告、是否转发。问业务接收条件，查[参与功能如何接收报告](mcptt-report-reception.md)；问时间值的含义，查[测量时刻与切换方向](mcptt-sip-report-measurement-context.md)。
