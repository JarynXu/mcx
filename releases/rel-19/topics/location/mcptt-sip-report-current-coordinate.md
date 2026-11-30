# MCPTT SIP 报告一定有经纬度吗？高度和误差放在哪？

**位置报告不一定给坐标。** 在 MCPTT SIP XML 中，`Report` 必须有 `CurrentLocation`；里面的 `CurrentCoordinate` 可以不写。写了坐标，就要成对给出 `longitude` 和 `latitude`，印刷 XSD 要求先经度、后纬度，各一次。只有服务小区的报告，可以没有经纬度；不能把缺失补成零度。[TS 24.379 V19.4.0，F.3.3 Report 第 3、3(e) 项，印刷页 764](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)；[F.3.2 坐标项，页 753](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)；[坐标点序列，页 754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=755)。

## 高度和误差在哪一层？

看 `Report/CurrentLocation/CurrentCoordinate/anyExt`，不是存测量时间的 `CurrentLocation/anyExt`。坐标点的这个扩展本身可省，所以没有高度也能给经纬度。如果带扩展，正文 A 项写 `altitude`，B、C 项分别把两种不确定度标为可选。XSD 给三个元素作全局声明，扩展容器则使用通配符，没有要求其中必须出现名为 `altitude` 的子元素。这是正文与结构校验能证明的不同事情。[F.3.3 Report 3(e)(ii)、3(f)，印刷页 764](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)；[F.3.2 全局声明，页 755](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=756)；[扩展容器，页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)。

| 字段 | 印刷 XSD 的明文子元素与整数范围（含两端） | F.3.3 指向的 TS 23.032 编码条款 |
| --- | --- | --- |
| `longitude`、`latitude` | 各自的 `threebytes`：0 至 16777215 | §6.1 经度与纬度 |
| `altitude` | `twobytes`：−32768 至 32767 | §6.3 高度 |
| `horizontalaccuracy` | `onebyteunsignedhalfrange`：0 至 127 | §6.2 经纬度的不确定度 |
| `verticalaccuracy` | `onebyteunsignedhalfrange`：0 至 127 | §6.4 高度的不确定度 |

这些是 XML 的整数编码范围，不是可直接读取的角度、米数或定位精度。两种不确定度共用一个子元素名，但描述的量不同；缺失不表示误差为零。[F.3.2 简单类型，印刷页 755](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=756)；[F.3.3 Report 3(e)，页 764](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=765)。

## 为什么 `three-bytes` 和 `threebytes` 都能在标准里看到？

- **不要求保密时**，F.3.3 第 1(d) 项把已包含的经度、纬度、高度及两个不确定度字段各自标为 `type="Normal"`，值放在各自的明文子元素。经纬度子元素在该段拼作 **`three-bytes`（有连字符）**，F.3.2 在相同位置声明的是 **`threebytes`（无连字符）**。这是两个不同的 XML 名字；不能把它们说成 XSD 承认的两个别名。[明文分支前提，印刷页 765](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=766)；[F.3.3 第 1(d) 项，页 766](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=767)；[F.3.2，页 755](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=756)。
- **要求保密时**，第 2(b/c) 项在上述每个已包含的字段上标 `type="Encrypted"`，并在该字段内放 `xenc:EncryptedData`（命名空间 `http://www.w3.org/2001/04/xmlenc#`）。每个 `EncryptedData` 必须有 `CipherData/CipherValue` 承载密文，空外壳不够。大写的 `Type` 属性、`EncryptionMethod` 和 `KeyInfo` 是可选项，不是这个必有的密文内容。并非在整个 `CurrentCoordinate` 上标一次。这项规则不会让原先可省的坐标或误差变成必填。[F.3.3 第 2(b)、2(c)(i–iv) 项，印刷页 766](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=767)。
- **XSD 能检查什么？** 经纬度用 `tCoordinateType`，高度用 `tCoordinateType2Bytes`，两个不确定度用 `tCoordinateType1Byte`。每个类型在明文子元素、其他命名空间元素与 `anyExt` 之间作选择；明文子元素和 `anyExt` 两个分支都允许零次。各类型声明 `type` 属性，但未标必填；XSD 也没有把该属性值与所选子元素配对。因此，通过 XSD 不等于已经按正文填了值、满足保密要求或收到了对端认可。[F.3.2 三种坐标类型，印刷页 755](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=756)。

找报告的[测量时间](mcptt-sip-report-measurement-context.md)、[方位和速度](mcptt-sip-report-bearing-and-speed.md)，查同一报告的其他字段。要**配置**终端进入或离开哪个区域时上报，看[地理区域触发](mcptt-sip-geographical-area-change.md)。若拿到的是 LMC 向 LMS 发布的 HTTP JSON，看[HTTP 位置发布](lms-location-report-publish.md)，不套用这里的 XML 名字。
