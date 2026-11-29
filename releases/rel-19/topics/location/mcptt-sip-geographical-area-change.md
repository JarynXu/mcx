# MCPTT SIP 的非紧急地理区域触发：任意变化、进出和边界宽度

这里看 `Configuration/TriggeringCriteria` 下的非紧急 `GeographicalAreaChange`。**[附录 F.3.3 第 3(i) 项，印刷页 759](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=760)写它可选；F.3.2 的印刷 XSD 未写 `minOccurs` 或 `maxOccurs`，两者缺省都为 1，即该项出现一次。** 这是同一版本的两处写法，不据此断言某个接收端会接受或拒绝缺项。[非紧急触发条件，印刷页 757](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=758)；[序列声明，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)。

## 区域变化、进入和退出怎样分开？

在 XSD 的 `xs:sequence` 中，下面三个命名子元素各可出现 0 或 1 次：各自写了 `minOccurs="0"`，未写 `maxOccurs`。只看到一个空的 `GeographicalAreaChange` 外层，不能据此认定有任何地理触发已生效。按 F.3.3，采用哪一项就给该项的 `TriggerId` 属性填唯一字符串。

| 项 | 触发条件和区域要求 |
| --- | --- |
| `AnyAreaChange` | 地理区域有变化时触发。语义正文要求至少有一个 `GeographicalArea` 及其子元素，可在本触发项或另一项仍生效的触发条件里。XSD 将这里的类型声明为带必填 `TriggerId` 的空内容类型，未声明直接的 `GeographicalArea` 子元素；不把“在本触发项”直接写成可校验的 XML 布局。 |
| `EnterSpecificAreaType` | 进入指定区域时触发。语义对里面的 `GeographicalArea` 标了可选；XSD 让进入和退出都用 `tSpecificAreaType`，在这个类型中 `GeographicalArea` 是必有的子元素，`TriggerId` 也是必填属性。 |
| `ExitSpecificAreaType` | 退出指定区域时触发。语义要求包含区域定义，子元素按进入项所述定义；XSD 使用上述同一类型。 |

[F.3.2 空内容类型与 TriggerId，印刷页 750](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=751)；[区域变化和指定区域的类型，印刷页 754](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=755)；[F.3.3 第 3(i) 项，印刷页 759](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=760)。

## 跨哪条线才算进出？

`GeographicalArea` 中的 `PolygonArea` 和 `EllipsoidArcArea` 在 XSD 序列里各自可选。F.3.3 分别指向 TS 23.032 §5.4 和 §5.7；这里不补形状选择优先级或几何算法。

两种宽度在 F.3.2 的 `tGeographicalAreaDef` 扩展声明旁标为米，声明类型是整数 `0..127`。按 F.3.3，只在相应宽度出现且非零时，才用另一条线替代区域原轮廓判断相应方向：

- **进入**：`InnerBorderWidth` 给内侧地带的宽度，向内运动跨过与轮廓平行的内侧围栏才触发。
- **退出**：`OuterBorderWidth` 给外侧地带的宽度，向外运动跨过与轮廓平行的外侧围栏才触发。

这样可以避免在原边界附近来回折返时反复触发。这里不规定宽度缺项应填什么、边界点归属或如何求平行轮廓。[形状、宽度声明和数值类型，印刷页 755](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=756)；[边界宽度语义，印刷页 759](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=760)。

若要查[整份配置的 Full/Update](mcptt-sip-location-configscope.md)或[触发后何时实际发报告](mcptt-target-location-request-and-report-trigger.md)，分别按对应规则；本项不说明设备已经越界或上报。[LMS HTTP 的地理区域配置](lms-location-report-publish.md)使用另一套模型，本页也不把本项时序或类型套到紧急配置。
