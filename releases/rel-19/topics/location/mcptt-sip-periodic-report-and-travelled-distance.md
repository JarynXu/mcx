# MCPTT SIP 非紧急位置上报：周期和行进距离

MCPTT 的非紧急 SIP 位置配置里，`PeriodicReport` 的数值是**上报周期，单位秒**；`TravelledDistance` 的数值是**触发上报所用的行进距离，单位米**。两项独立可选，不是给同一个字段换单位。

| `Configuration/TriggeringCriteria` 的直接子元素 | 数值含义 |
| --- | --- |
| `PeriodicReport` | F.3.3 第 3(f) 项指定周期上报；整数内容表示上报间隔的秒数。 |
| `TravelledDistance` | F.3.3 第 3(g) 项指定由行进距离触发上报；整数内容表示行进距离的米数。 |

每个命名子元素各可出现 0 或 1 次：F.3.2 写了 `minOccurs="0"`，没有写 `maxOccurs`。两项都用 `tIntegerAttributeType`：**元素内容是 `xs:integer` 的数值，`TriggerId` 是必填的字符串属性**。F.3.3 要求各项采用时将其 ID 设为唯一字符串。[两个元素的声明，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[类型开头，印刷页 752](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=753)；[必填属性，印刷页 753](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)；[周期和距离语义，印刷页 758](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=759)。

## 别被相似的类型名带偏

这里的 `TravelledDistance` 用的是 `tIntegerAttributeType`，其内容类型是 `xs:integer`。印刷页 753 另有一个叫 `tTravelledDistanceType` 的类型，里面定义同名的 `xs:positiveInteger` 子元素。非紧急 `TriggeringCriteria` 的直接声明没有引用那个类型。不能用另一个类型把这一项改写为正整数，也不能只由本处的 XSD 类型断言设备怎样处理零或负值。[直接元素声明，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[同名子元素的类型声明，印刷页 753](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)。

这两项说明**配什么触发**，不能据此算出实际发包时刻或确定距离算法。要判断事件发生后是否发报告，另查[最短间隔和客户端报告条件](mcptt-target-location-request-and-report-trigger.md)；删改触发项另查[整份 SIP 配置的 Full 和 Update](mcptt-sip-location-configscope.md)。[LMS HTTP 的同名概念](lms-location-report-publish.md)另按 TS 24.283 读。
