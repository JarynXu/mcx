# MCPTT SIP 非紧急位置上报：5G MBSFSA 变化

**在 MCPTT 的非紧急 SIP 位置配置里，指定一个 5G MBSFSA 的进入或退出可以用直接元素；任意变化和增加的指定区域项放在内层扩展。** 这几项同属可选的 `NR5GMbsfsaAreaChange`。该容器本身在 `Configuration/TriggeringCriteria/anyExt` 里。[F.3.2 的容器声明，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[F.3.3 第 3(k) 开头，印刷页 759](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=760)。

| `NR5GMbsfsaAreaChange` 中的位置 | 写法 | 触发 |
| --- | --- | --- |
| 直接子元素 | `EnterSpecific5GMbsfsaArea` 或 `ExitSpecific5GMbsfsaArea`。在 `t5GMbsfsaAreaChangeType` 序列中，进入和退出各可出现 0 或 1 次。 | 实际进入或退出相应指定的 5G MBSFSA。 |
| 容器自己的 `anyExt` | 可选 `Any5GMbsfsaAreaChange`。它有全局声明，不是上面的直接子元素。 | 任意 5G MBSFSA 变化。 |
| 容器自己的 `anyExt` | 可添加更多 `EnterSpecific5GMbsfsaArea` 或 `ExitSpecific5GMbsfsaArea`，用各自同名的全局声明。 | 仍是进入或退出相应指定的 5G MBSFSA。“更多”指增加配置项，不等于另有“区域新增”或“区域丢失”事件。 |

直接项的 0..1 来自 `minOccurs="0"` 且没写 `maxOccurs`。不要把这一上限套给扩展中额外的进入或退出项，也不从通配声明判断设备能收多少项。[F.3.2 的直接项和全局声明，印刷页 752](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=753)；[anyExtType，印刷页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)；[F.3.3 第 3(k)(I–V)，印刷页 760](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=761)。

## 区域值与 TriggerId

直接和扩展中的指定进出项都用 `t5GMbsfsaAreaIdentity`。**元素内容是区域值**，其印刷 XSD 模式为 `^[A-Fa-f0-9]{6}$`。`Any5GMbsfsaAreaChange` 用 `tEmptyTypeAttribute`，没有区域值。每个采用的触发项都有自己的必填字符串属性 `TriggerId`，正文要求给它唯一值。它不是区域身份。[空内容标记，印刷页 750](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=751)；[身份内容与属性，印刷页 752](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=753)；[各项正文条件，印刷页 760](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=761)。

第 3(k) 开头印的是 `5G MBSFA`，续页各项印的是 `5G MBSFSA` 或其复数。按实际列出的 XML 元素阅读；这处正文写法不同，不另造标签或触发条件。事件匹配不证明报告已发；另查[客户端的报告条件](mcptt-target-location-request-and-report-trigger.md)。[5G 跟踪区](mcptt-sip-tracking-area-and-plmn-change.md)和 [LMS HTTP 的相应配置](lms-location-report-publish.md)各有自己的字段。
