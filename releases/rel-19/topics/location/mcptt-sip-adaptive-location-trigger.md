# MCPTT SIP 非紧急位置上报：自适应时间和距离触发

**距离从上次发位置报告时所在的位置算，时间从上次报告发出时算。** 非紧急 MCPTT SIP 的自适应规则先看是否超过距离门槛，再等候复查；距离分支未发报告时，还有按时间报告的分支。它不是[独立的周期或距离触发](mcptt-sip-periodic-report-and-travelled-distance.md)。

## 两次比较和两条发送路径

1. **首次发现时用大于。** 客户端发现距上次发报告位置的距离 **超过** `MinDistance`，从这次发现开始等 `PersistencePeriod`，再用更新后的位置复查。
2. **复查时用大于等于。** 与同一个上次发报告位置相距**至少** `MinDistance`，复查才通过。不能把两次比较都写成大于，也不把两次测量之间的累计路程当作判定距离。
3. **比较距离分支与定时分支。** 按 p761 NOTE 1，从上次发报告时起，距离报告至少等 `MinPeriod + PersistencePeriod` 秒，并须满足距离分支条件；距离分支未发时，距上次发送满 `MinPeriod + PersistencePeriod + AdditionalTime` 秒就走定时分支。以先满足条件的分支为准。新报告发出后重置这项触发，以这次发送时刻作为下一轮起点，不从对方应答起算。

依据：[F.3.3 第 3(m)(I–IV)，印刷页 760](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=761)；[NOTE 1，印刷页 761](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=762)。这两条是 Annex F 的自适应规则，不能用来改写[通用的 minimumReportInterval 和报告条件](mcptt-target-location-request-and-report-trigger.md)，也不证明[报告已经发出或到达](mcptt-client-send-location-report.md)。

## 四个参数分清正文和 XSD

| 参数 | 正文：含义、单位、未配置时的默认值 | F.3.2 印刷 XSD 类型 |
| --- | --- | --- |
| `MinPeriod` | 两次报告的最短等待，不随距离变化；整数秒 ≥ 0，默认 0。 | `tIntegerAttributeType` |
| `MinDistance` | 距上次发报告位置的距离门槛；正整数米，默认无穷。 | `xs:positiveInteger` |
| `PersistencePeriod` | 首次超门槛到复查之间的等待；整数秒 ≥ 0，默认 0。 | `tIntegerAttributeType` |
| `AdditionalTime` | 距离未发时加入定时分支的时长；正整数秒，默认 1。 | `xs:positiveInteger` |

四项都是可选的。这些默认值来自正文，不是此处 XSD 的默认值声明；不要在 XML 中把“无穷”写成 `MinDistance` 的数值。UE **接收 MBS 流量且处于 `RRC_INACTIVE` 时**，正文列出四个对应的可选参数：`RRC_INACTIVE_MinPeriod`、`RRC_INACTIVE_MinDistance`、`RRC_INACTIVE_PersistencePeriod`、`RRC_INACTIVE_AdditionalTime`。含义和行为各同对应项；这几句没有另定缺项是否沿用普通字段的已配值，也没定状态切换时怎样迁移计时。印刷 XSD 把这四项都写成 `tIntegerAttributeType`，不能因内容类型是整数就放宽正文的范围。[参数正文，印刷页 760–761](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=761)；[V–VIII，印刷页 761](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=762)。

## 对照原文的字段名和 TriggerId

正文把可选的 `AdaptiveTrigger` 放在非紧急 `TriggeringCriteria` 的 `anyExt` 下；F.3.2 印成 `AddaptiveTrigger`。正文的 `RRC_INACTIVE_PersistencePeriod` 在 XSD 印成 `name=" RRC_INACTIVE_PersistencePeriod"`，引号后有一个前导空格。这里只保留两处印法差异，不替规范纠正，也不据此断言完整 XSD 验证或设备接受情况。

外层触发项本身有必填的字符串 `TriggerId`，正文要求该值唯一。六个 `tIntegerAttributeType` 参数若出现，XSD 为每项声明了自己的必填字符串 `TriggerId`；普通 `MinDistance` 和 `AdditionalTime` 则是直接的 `xs:positiveInteger`，没有这种内层属性声明。正文在这里没有另定内外层 ID 的对应关系。两层不能互相代填。

依据：[F.3.2 两处印法和参数类型，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[外层属性，印刷页 750](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=751)；[整数内容类型，印刷页 752](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=753)、[内层属性，印刷页 753](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)。[LMS HTTP 的自适应规则](lms-location-report-publish.md)另按它的接口读。
