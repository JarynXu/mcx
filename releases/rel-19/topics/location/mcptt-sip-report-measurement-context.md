# MCPTT SIP 位置报告：何时测量，哪个别名事件触发，网络从哪切到哪？

看 `Report/CurrentLocation/anyExt`，不是 `Report/anyExt`。这三个字段都是可选的，分别回答这次位置**何时测量**、**哪次功能别名状态变化触发测量**、**发生了哪种跨系统切换**。它们描述报告里的测量背景，不是配置下一次上报的指令。[TS 24.379 V19.4.0，F.3.3 Report 3(f)(i–ii)，印刷页 764](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)；[第 3(f)(iii) 项，页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)。

| 报告字段 | 怎么读 |
| --- | --- |
| `locTimestamp` | 位置测量的日期和时间，XSD 类型为 `xs:dateTime`。例如 10:03 收到报告，字段写的是 09:58，报告给出的测量时刻就是 09:58。字段缺失时不能用接收时刻或发送时刻补，也不能只凭这个字段判断位置是否仍有效。 |
| `FunctionalAlias` | 正文说它表达**触发本次测量的功能别名状态变化**；XSD 只声明值的类型为 `xs:anyURI`。这两处没有规定怎样把激活和停用分别编码到 URI。不能只看一个别名 URI 就断定它刚激活，或把它当成当前所有已激活别名的清单。 |
| `InterRatType` | 报告本次跨系统切换的**方向和承载方式**，不是当前小区号。按下表读完整值；缺少这项不等于没有切换。 |

[三个全局字段及枚举，F.3.2，印刷页 754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=755)。XSD 将 `anyExt` 列在 `CurrentLocation` 的序列里，靠通配符接纳扩展子元素；不能从通配符的次数给每个字段单独定上限。[F.3.2，页 753](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)；[扩展容器，页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)。

## 四种切换方向

| `InterRatType` 的原值 | 从 | 到 |
| --- | --- | --- |
| `5G-MBS-to-LTE-MBMS` | 5G MBS 会话 | LTE MBMS 承载 |
| `5G-MBS-to-LTE-unicast` | 5G MBS 会话 | LTE 单播承载 |
| `LTE-MBMS-to-5G-MBS` | LTE MBMS | 5G MBS 会话 |
| `LTE-MBMS-to-5G-unicast` | LTE MBMS | 5G 单播 PDU 会话 |

例如，`LTE-MBMS-to-5G-unicast` 的目标是 **5G 单播 PDU 会话**，不是 5G MBS 会话；两者虽然都到 5G，不能互换。[F.3.3 Report 3(f)(iii)(A–D)，印刷页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)；[F.3.2 的 `tInterRatType`，页 754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=755)。

若问题是「要配置哪些变化才触发上报」，查[别名激活与停用](mcptt-sip-non-emergency-call-and-functional-alias-triggers.md)或[小区和接入制式变化](mcptt-sip-cell-and-rat-change.md)。若问题是「报告列了哪条已触发的规则」，看 `Report/TriggerId`，不是上述三个字段。[F.3.3 Report 第 1 项，印刷页 764](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)。找服务小区和邻区查[报告中的无线区域](mcptt-sip-report-current-radio-areas.md)；拿到的是 LMC 向 LMS 发布的 HTTP JSON 报告时，查[HTTP 位置报告里的测量时间、别名与切换类型](lms-location-report-publish.md)。
