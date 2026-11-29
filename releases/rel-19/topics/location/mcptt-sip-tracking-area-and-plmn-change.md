# MCPTT SIP 非紧急位置上报：跟踪区和 PLMN 变化

**先选对象，再选方向。** MCPTT 的非紧急 SIP 位置配置把跟踪区、PLMN 和 5G 跟踪区分开。每组都可以设任意变化，也可以分别设进入或退出哪些指定对象。

| 非紧急 Configuration/TriggeringCriteria 下的位置 | 任意变化（0 或 1 项） | 进入指定对象（可列多项） | 退出指定对象（可列多项） |
| --- | --- | --- | --- |
| `TrackingAreaChange`，直接子元素 | `AnyTrackingAreaChange` | `EnterSpecificTrackingArea` | `ExitSpecificTrackingArea` |
| `PlmnChange`，直接子元素 | `AnyPlmnChange` | `EnterSpecificPlmn` | `ExitSpecificPlmn` |
| `anyExt/NR5GTrackingAreaChange`，走扩展 | `Any5GTrackingAreaChange` | `EnterSpecific5GTrackingArea` | `ExitSpecific5GTrackingArea` |

F.3.2 的两个直接容器各写了 `minOccurs="0"`，未写 `maxOccurs`。5G 容器是单独声明的扩展元素；F.3.3 第 3(l) 项把它放在非紧急 `TriggeringCriteria` 的 `anyExt` 中，不是上表第一个容器的子元素。表中次数是**各容器内的命名子元素**：各 `Any…` 均写了 `minOccurs="0"`，未写 `maxOccurs`，因此最多一项；各 `Enter…`、`Exit…` 则分别写了 0 到 `unbounded`。不把这些次数套到 5G 扩展容器本身。

依据：[F.3.2 直接容器和扩展声明，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[跟踪区与 5G 类型开头，印刷页 750](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=751)、[5G 类型续页和 PLMN 类型，印刷页 751](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=752)；[anyExtType，印刷页 756](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=757)；[F.3.3 第 3(b)，印刷页 757](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=758)、[第 3(c)，印刷页 758](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=759)、[第 3(l)，印刷页 760](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=761)。

## 对象值不是 TriggerId

`Any…` 用空内容的 `tEmptyTypeAttribute`，不填要匹配的对象值。指定进入或退出时，元素内容是相应身份值，各用自己的类型：

- 跟踪区：`tTrackingAreaIdentity`，其内容模式为 `\d{3}\d{3}[0-1]{16}`。
- PLMN：`tPlmnIdentity`，其内容模式为 `\d{3}\d{3}`。
- 5G 跟踪区：`t5GTrackingAreaIdentity`，其内容模式为 `(^[A-Fa-f0-9]{4}$)|(^[A-Fa-f0-9]{6}$)`。

九个命名触发元素各有必填的字符串属性 `TriggerId`；F.3.3 要求采用的每项把该属性设为唯一字符串。以上照录 XSD 的类型和模式，不推断现网标识的位宽、标识子字段拼法或设备校验。[F.3.2 空内容类型，印刷页 750](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=751)；[三个身份声明，印刷页 751](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=752)。

命中相应事件是上报触发，不等于已发报告；另查[客户端报告发送条件](mcptt-target-location-request-and-report-trigger.md)。[地理围栏](mcptt-sip-geographical-area-change.md)和 [LMS HTTP 的 PLMN／跟踪区变化](lms-location-report-publish.md)各按自己的字段读。
