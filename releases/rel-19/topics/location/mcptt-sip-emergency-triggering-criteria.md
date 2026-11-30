# MCPTT SIP 紧急位置上报规则放在哪？正文和 XSD 怎么读？

**紧急上报规则查 `Configuration/anyExt/EmergencyTriggeringCriteria`。** 其中 `anyExt` 是 `Configuration` 自己的子元素，不在非紧急的 `TriggeringCriteria` 里面。本页依据 TS 24.379 V19.4.0 的 MCPTT SIP 位置 XML。

| 要找什么 | 从 `Configuration` 往下 | F.3.3 正文的要求 |
| --- | --- | --- |
| 非紧急状态下的上报触发 | `TriggeringCriteria` | 第 3 项：必填。 |
| 紧急状态下的上报触发 | `anyExt/EmergencyTriggeringCriteria` | 第 4 项：须包含 `anyExt`；第 4(a) 项：扩展内须有紧急触发元素。 |
| 紧急情况下所请求的位置信息 | `EmergencyLocationInformation` | 第 2 项：这个信息块可选。它不替代紧急触发元素。 |

依据：[F.3.3 第 2、3 项，印刷页 757](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=758)；[第 4、4(a) 项，印刷页 761](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=762)。

## XSD 有全局声明，正文称“未声明”

F.3.2 的 `tConfigurationType` 把 `TriggeringCriteria` 列为必有的直接子元素，把同层 `anyExt` 写成 `minOccurs="0"`，未写 `maxOccurs`，该处可出现 0 或 1 次。`EmergencyTriggeringCriteria` 没列在直接子元素的命名序列中；印刷页 756 的 Configuration 扩展段**有这个全局元素声明**，类型为 `mcpttloc:TriggeringCriteriaType`。扩展容器的 XSD 使用通配符，没有把这个全局元素列成必有的子元素。[F.3.2 配置类型，印刷页 748](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=749)；[扩展类型与全局声明，印刷页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)。

F.3.3 第 4 项要求包含扩展，同时把其中元素描述成 “not declared in the XML schema”。两处原文有出入：**XSD 不要求该扩展出现，正文要求；XSD 有全局声明，正文称未声明。** 不能把 XSD 的可省略写成正文许可，也不能用正文改写 XSD 的出现次数。[F.3.3 第 4、4(a) 项，印刷页 761](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=762)。

例如，看到 `EmergencyLocationInformation` 和普通 `TriggeringCriteria`，却没看到配置层 `anyExt` 里的紧急触发元素，可以说没找到第 4(a) 项要求的配置。不能凭这几项判定报文会被接受还是拒绝、客户端的紧急状态或报告发送时机。另查 [Full／Update 的配置含义](mcptt-sip-location-configscope.md)和[客户端上报条件](mcptt-target-location-request-and-report-trigger.md)；[LMS HTTP](lms-location-report-publish.md)是另一接口。
