# MCPTT SIP：哪些通话和功能别名事件可以触发非紧急位置上报？

**非紧急组呼、非紧急私呼、功能别名激活和停用，都可以单独配置为位置上报触发。** 在 `Configuration/TriggeringCriteria/McpttSignallingEvent` 中，组呼和私呼直接写；别名的两项要写在这个 `McpttSignallingEvent` 自己的 `anyExt` 里。[F.3.2 配置与触发容器，印刷页 748–749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=749)；[F.3.3 第 3 项，印刷页 757](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=758)与[第 3(h) 项，印刷页 758](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=759)。

| 希望哪件事触发上报 | 从 `McpttSignallingEvent` 往下的 XML 路径 |
| --- | --- |
| 发生非紧急组呼 | `GroupCallNonEmergency` |
| 发生非紧急私呼 | `PrivateCallNonEmergency` |
| 功能别名激活 | `anyExt/FunctionalAliasActivation` |
| 功能别名停用 | `anyExt/FunctionalAliasDeactivation` |

例如，只配了别名激活，别名停用不会命中**这条**规则。四项都是可选的；两个通话项在直接子元素序列中各可出现 0 或 1 次，别名项则是为扩展声明的全局元素。[F.3.2 信令事件类型及全局声明，印刷页 753](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)；[扩展容器类型，印刷页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)；[四项的含义，F.3.3 第 3(h)(II)、(III)、(V)(A/B)，印刷页 759](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=760)。

**每个采用的元素都没有内容，但要带自己的 `TriggerId` 属性。** XSD 将它声明为必填的 `xs:string`，不是要在元素里写 `true`。正文要求把它设为唯一字符串；这几项没有说明唯一性的分配范围或算法。[F.3.2 空类型及属性，印刷页 750](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=751)；[F.3.3 第 3(h)，印刷页 759](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=760)。

这些是上报规则，不是通话日志或别名操作授权。条文没有把“非紧急组呼／私呼”绑定到某一条 SIP 报文；配置中出现事件名也不能证明事件发生或报告已发。实际发送看[客户端上报条件](mcptt-target-location-request-and-report-trigger.md)。同一容器的[初次登录与收到位置配置](mcptt-sip-initial-logon-and-configuration-received-triggers.md)、不同接口的 [LMS HTTP 位置上报](lms-location-report-publish.md)另查。
