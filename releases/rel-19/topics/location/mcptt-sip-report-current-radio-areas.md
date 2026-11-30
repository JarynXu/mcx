# MCPTT SIP 位置报告里，服务小区、邻区和广播区域各看哪个字段？

从 `Report/CurrentLocation` 开始找。按 TS 24.379 V19.4.0 附录 F.3.3 的报告字段清单，LTE 小区和 MBMS 区域直接放在这一层；NR 小区和 5G MBSFSA 放在这一层自己的 `anyExt` 里。**报告必须有一个 `CurrentLocation`，下表七个无线字段都可选。**

| 相对 `CurrentLocation` 的路径 | 这项报告什么 | 出现次数或正文说明 | 无需保密时，F.3.3 点名的值元素 |
| --- | --- | --- | --- |
| `CurrentServingEcgi` | 服务小区的 ECGI | 0 或 1 | `Ecgi` |
| `NeighbouringEcgi` | 客户端能探测到的一个邻区的 ECGI | 0 至多次，每项一个邻区 | `Ecgi` |
| `MbmsSaId` | 客户端正在使用的 MBMS 服务区 ID | 0 或 1 | `SaId` |
| `MbsfnArea` | 客户端所在的 MBSFN 区域 | 0 或 1 | `MbsfnAreaId` |
| `anyExt/CurrentServingNcgi` | 服务小区的 NCGI | 正文列为可选 | `Ncgi` |
| `anyExt/CL_NeighbouringNcgi` | 客户端能探测到的一个邻区的 NCGI | 正文明确可选、可重复 | `Ncgi` |
| `anyExt/CL_5GMbsfsaArea` | 客户端所在的 5G MBSFSA | 正文列为可选 | `NR5GMbsfsaAreaId` |

例如，报告列出两项 `CL_NeighbouringNcgi`，它们是两条邻区记录，不是两个服务小区。没列邻区，只能说这份报告没给出该项；不能断定终端周围没有邻区。[F.3.3 Report 第 3(a–d)、3(f) 项，印刷页 764](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)；[第 3(f)(iv–vi) 项，印刷页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)。

**XSD 怎样限定次数？** `tReportType` 要求一个 `CurrentLocation`。[F.3.2，页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)。`tCurrentLocationType` 的直接序列逐项声明表中前四个字段，并允许一个可省略的 `anyExt`。后三个字段有各自的全局声明；这七个字段的类型都是 `mcpttloc:tLocationType`。扩展容器用可重复的通配符，没有为每个全局声明分别写出上限。不要把容器最多出现一次读成里面的邻区只能有一项。[F.3.2，页 753](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)、[页 754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=755)、[页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)。

## 什么情况下内层值是明文？

**无需保密且字段已包含时**，第 1(a)、1(c) 项要求在每个外层无线字段上写 `type="Normal"`。上表最后一列是承载该项明文值的元素；`type` 不写在值元素上，也不是写在 `CurrentLocation` 上的一次性设置。字段可省时，不因这条保护规则而变成必填。[F.3.3 保护规则开头和第 1(a)、1(c) 项，印刷页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)。

**`MbmsSaId` 在明文规则里出现两次。** Report 第 3(c) 项和 XSD 的直接序列都把它放在 `CurrentLocation` 下；第 1(a)(iii) 项在这条直接路径下说明 `SaId`。第 1(c) 项又在 `CurrentLocation/anyExt` 的语境中列了 `MbmsSaId` 的 `Normal` 标记及其 `SaId` 明文。保留这处差异；它不证明 Report 第 3(f) 项另列了一个字段、两处必须同发，或设备会拒绝扩展写法。[F.3.3 Report 第 3(c)、3(f) 项，印刷页 764–765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)；[第 1(a)(iii)、1(c)(iii) 项，页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)。

## NR 与 5G 的值，为什么 XSD 多一层 `anyExt`？

第 1(c) 项点名 `Ncgi` 和 `NR5GMbsfsaAreaId` 为各自外层字段的子元素，未写内层 `anyExt`。在印刷 XSD 中，它们只有全局声明，不是 `tLocationType` 的直接命名选项；直接的 `##other` 通配符也不匹配本命名空间。要让这两个同命名空间元素按印刷 XSD 的对应声明匹配，路径是：

- `CurrentLocation/anyExt/CurrentServingNcgi/anyExt/Ncgi`
- `CurrentLocation/anyExt/CL_NeighbouringNcgi/anyExt/Ncgi`
- `CurrentLocation/anyExt/CL_5GMbsfsaArea/anyExt/NR5GMbsfsaAreaId`

第一个 `anyExt` 容纳外层无线字段。第二个属于该字段自己的 `tLocationType`，通过 `anyExtType` 的 `##any`、`processContents="lax"` 接纳内层值。拼写按声明，用 `Ncgi`，不是 `NCGI`。宽松通配符能放过未知名字，不等于这些名字匹配同一声明。[F.3.2 `tLocationType` 和两项全局声明，印刷页 754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=755)；[`anyExtType`，页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)；[F.3.3 第 1(c) 项，页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)。

**XSD 通过不能替代正文核对。** 七个外层字段复用 `tLocationType`：它在 `Ecgi`、`SaId`、`MbsfnAreaId`、`##other` 元素、`anyExt` 中作选择，没有按外层名字绑定值元素。XSD 的 `type` 只列 `Normal`、`Encrypted`，未标必填，也未为 `Normal` 指定内容分支。这些地方与正文按字段规定明文值和标记是两层约束。[F.3.2，印刷页 753–754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)；[F.3.3 第 1(a)、1(c) 项，页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)。

按印刷 XSD，`SaId`、`MbsfnAreaId`、`NR5GMbsfsaAreaId` 使用的三种区域值类型都要求在**值元素上**写字符串属性 `TriggerId`；第 1(a)、1(c) 项的正文未把这条属性要求写进明文说明。它也不同于 `Report/TriggerId`：后者是报告层用来列出已触发规则的元素。不能据此指定值元素属性的取值来源，或补一条设备处理规则。[F.3.2 区域值类型，印刷页 752](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=753)；[值元素声明，页 754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=755)；[F.3.3 Report 第 1 项，页 764](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)；[明文规则，页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)。

## 三个区域标识的值能写什么？

同一个值 `256`，放进 `SaId` 在范围内，放进 `MbsfnAreaId` 就越界。两者都是 `xs:integer`，上下限都包含在内：

| 报告的明文值元素 | 印刷 XSD 的取值范围 |
| --- | --- |
| `SaId`（MBMS 服务区） | `0` 至 `65535`；`65536` 越界 |
| `MbsfnAreaId`（MBSFN 区域） | `0` 至 `255`；`256` 越界 |

`NR5GMbsfsaAreaId` 则是字符串。印刷 XSD 的模式是 `^[A-Fa-f0-9]{6}$`。按 [W3C XML Schema Part 2 附录 F](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/#regexs)，模式匹配整个字符串；在这里，字符组之外的 `^` 和 `$` 代表字符本身。用本版印刷 XSD 校验，`A1b2C3` 不通过，`^A1b2C3$` 通过。这个例子说明的是模式的实际效果。F.3.3 第 1(c)(iv) 项只说该元素装明文区域值，没有要求发送方给区域 ID 添上这两个符号。[F.3.2 三种值格式，印刷页 752](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=753)；[三个值元素的类型，页 754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=755)；[F.3.3 明文值，页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)。

[客户端如何发送报告](mcptt-client-send-location-report.md)、[小区变化怎样触发报告](mcptt-sip-cell-and-rat-change.md)和 [LMS HTTP 位置上报](lms-location-report-publish.md)分别查各自过程。
