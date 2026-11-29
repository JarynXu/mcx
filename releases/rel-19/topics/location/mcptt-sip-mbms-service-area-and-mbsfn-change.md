# MCPTT SIP 非紧急位置上报：MBMS 服务区与 MBSFN 区域变化

**要配置“任意变化”，先分清区域：MBMS 服务区把标记直接放进 `MbmsSaChange`；MBSFN 区域要多进一层，放进 `MbsfnAreaChange/anyExt`。** 两个容器本身都是非紧急 `Configuration/TriggeringCriteria` 的可选直接子元素。[TS 24.379 V19.4.0 F.3.2，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[F.3.3 第 3 项适用条件，印刷页 757](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=758)。

| 想让什么变化触发报告 | MBMS 服务区：从 `MbmsSaChange` 往下 | MBSFN 区域：从 `MbsfnAreaChange` 往下 |
| --- | --- | --- |
| 任意变化 | `AnyMbmsSaChange` | `anyExt/AnyMbsfnAreaChange` |
| 进入指定区域 | `EnterSpecificMbmsSa` | `EnterSpecificMbsfnArea` |
| 退出指定区域 | `ExitSpecificMbmsSa` | `ExitSpecificMbsfnArea` |

**同方向要配多个区域，额外的项放在该容器自己的 `anyExt` 里。** 两种容器都为直接的进入、退出各留了 0 或 1 个位置。扩展里的额外项仍用表中相应的进入或退出元素名；“额外”是多配一个区域，不是一种叫“区域新增”的事件。[MBMS 直接项与全局声明，印刷页 751](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=752)；[MBSFN 直接项与全局声明，印刷页 752](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=753)；[扩展类型，印刷页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)；[两种区域各自的五项规则，F.3.3 第 3(d)/(e)，印刷页 758](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=759)。

**区域编号是指定进出元素的内容；`TriggerId` 是标识这条触发项的属性。** 前者按 XSD 取整数：MBMS 服务区为 0 至 65535，MBSFN 区域为 0 至 255，均含端点。例如 300 在 MBMS 服务区编号的范围内，却不在 MBSFN 范围内。任意变化标记不填区域编号。两种任意变化标记、直接和扩展中的每个指定进出项，都要求自己的 `TriggerId` 字符串属性；正文要求其值唯一。[空内容标记的属性类型，印刷页 750](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=751)；[两个身份类型与范围，印刷页 752](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=753)；[TriggerId 的正文要求，印刷页 758](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=759)。

上面讲的是配置，不是终端已经发出了报告。查[客户端何时上报](mcptt-target-location-request-and-report-trigger.md)、[5G MBSFSA 变化](mcptt-sip-5g-mbsfsa-change.md)或 [LMS HTTP 的位置上报配置](lms-location-report-publish.md)，分别走对应的入口。
