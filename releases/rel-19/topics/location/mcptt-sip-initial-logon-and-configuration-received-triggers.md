# MCPTT SIP 的两个上报触发：初次登录与收到位置配置

非紧急的 MCPTT SIP 位置配置可以把**初次登录**和**收到位置配置**分别设为上报触发。两项都在 `Configuration/TriggeringCriteria/McpttSignallingEvent` 下，配置其中一项不要求同时有另一项。

| 配置项 | 相符的事件 | 不能只凭什么认定事件发生 |
| --- | --- | --- |
| `InitialLogOn` | 初次登录。第 3(h)(I) 项没有把它指定为某一笔注册、授权或其响应。 | 普通 IMS REGISTER/200、MCPTT 业务授权或 LMS HTTP 注册 POST/201 都不能单独证明这项初次登录事件。 |
| `LocationConfigurationReceived` | MCPTT 客户端实际收到位置配置。 | 只有参与功能发出的记录，或只有业务授权成功，不能代替客户端收件。条文没有为收到这份配置新加的触发项规定生效顺序。 |

对应项已配置且相符事件发生时，是位置报告的**触发**，还要按[事件触发后的发送条件](mcptt-target-location-request-and-report-trigger.md)判断报告是否应发送。不能由收件或触发认定已发送报告。[F.3.3 第 3(h) 开头与 (I)，印刷页 758](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=759)；[第 3(h)(IV) 项，印刷页 759](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=760)。

## 配置时写元素和 TriggerId

F.3.2 把外层 `McpttSignallingEvent` 列为可选。它的 `tSignallingEventType` 序列中，这两个命名子元素各写了 `minOccurs="0"`，未写 `maxOccurs`，因此各为 0 或 1 次。两项都用 `tEmptyTypeAttribute`：**元素没有内容，`TriggerId` 是必填的字符串属性**，不是在元素里填 `true` 或 `false`。F.3.3 分别要求采用的触发项有唯一的字符串 `TriggerId`；本处未定义分配或校验唯一性的范围。

依据：[外层声明，印刷页 749](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=750)；[空内容与属性声明，印刷页 750](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=751)；[tSignallingEventType，印刷页 753](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=754)。

何时[按业务授权发送配置、客户端怎样处理收到的配置](mcptt-location-configuration-trigger-and-reception.md)是另一条规则。整份配置怎样[替换或追加](mcptt-sip-location-configscope.md)、[LMS HTTP 的信令事件](lms-registration-configuration.md)也各按自己的入口。
