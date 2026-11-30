# MCPTT SIP 位置报告里的方位和速度放在哪，怎么读 XSD？

查 `Report/CurrentLocation/anyExt/CL_BearingAndSpeed`。这是 MCPTT SIP 位置报告的可选项，`anyExt` 是 `CurrentLocation` 自己的扩展，不是 `Report` 的同名扩展。配置里的 `R_BearingAndSpeed` 选择要报告这项数据，不是实际值。依据：[TS 24.379 V19.4.0 F.3.2 声明，印刷页 753–754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)；[F.3.3 配置项，页 756–757](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)；[F.3.3 Report 第 3(f)、3(f)(vii) 项，页 764–765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)。

## 14 个十六进制字符表示什么？

F.3.3 把这项数据写成**七个字节，由 14 个十六进制字符表示**。它编码 UE 的方位角、水平和垂直速度、水平和垂直速率的不确定度。编码参照 TS 23.032 §8.15，备用位按 F.3.3 置零。只数够 14 个十六进制字符，不能证明备用位或内容正确。[F.3.3 第 3(f)(vii) 项，页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)。

## 正文与印刷 XSD 要分开看

- **字符串在哪一层。** 正文用字符串描述 `CL_BearingAndSpeed`；XSD 把它全局声明为 `mcpttloc:tBearingAndSpeedType`，要求在外层内有一个 `BearingAndSpeed` 子元素，子元素才使用 `mcpttloc:BearingAndSpeedFormat`。外部命名空间元素的通配符在这个必有子元素之后。[F.3.2 类型，页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[全局声明，页 754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=755)。
- **字面模式。** 印刷 XSD 写 `^[A-Fa-f0-9]{14}$`。按 [W3C XML Schema Part 2 附录 F](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/#regexs) 的正则语法，模式匹配整个字面量；这里的 `^` 和 `$` 是字符，不是首尾锚点。用从本版 PDF 提取的 XSD 在 libxml2 2.14.6 验证，内层 `0123456789aBcD` 未通过该模式，带字面首尾符号的内层 `^0123456789aBcD$` 通过。后者只是模式对照，不是报文写法建议，也不符合正文所述的 14 个十六进制字符。[F.3.2，页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[F.3.3，页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)。
- **保护分支。** 已包含这项数据时，F.3.3 的 1(b) 写不需要保密保护则 `type="Normal"`、值为明文；2(a)、2(c) 写需要保密保护则 `type="Encrypted"`，并包含 `xenc:EncryptedData`。印刷 XSD 的 `tBearingAndSpeedType` 没有单独声明 `type` 属性，只留 `xs:anyAttribute` 通配符，序列也没有把外部元素列成必有 `BearingAndSpeed` 的替代项。[F.3.3 第 1(b) 项，页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)；[第 2(a)、2(c) 项，页 766](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=767)；[F.3.2，页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)。

保留这几处出入，不据此补字段、改模式、规定加解密流程或预测对端接收结果。缺这个可选项不能说明 UE 静止。若抓到的是 LMS HTTP 的 JSON，查[该接口里的 bearingAndSpeed](lms-location-report-request.md#索要航向和速度后到哪里确认拿到了)，不套用 SIP XML；若要找同一报告的[小区和广播区域](mcptt-sip-report-current-radio-areas.md)或[报告装在哪条 SIP 请求](mcptt-client-send-location-report.md)，另查各自主题。
