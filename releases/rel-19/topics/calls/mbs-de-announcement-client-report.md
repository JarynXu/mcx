# MCPTT 5G MBS：客户端何时发 deleting 和 not-deleting？

先查 §14B.3.3.1 的发送条件，再查 §14B.3.3.2 的字段和计数。客户端报告的是撤公告状态变化，不是会话已经删除、流量已经恢复或 [PF 已完成处置](mbs-listening-and-de-announcement-reception.md)的证明。

## 两组发送条件

两组都要求：该会话**最近一次已上报的监听状态是 `listening`**，客户端**没有收到**把 `mbs-session-de-announcement-acknowledgement` 显式设成 `false` 的公告。没有收到显式 `false` 不等于收到 `true`，也不定义字段缺省值。

- 两项都满足时，条文要求报告会话即将删除。
- 两项都满足，并且客户端曾报告该会话即将删除、尚未检测到删除时，条文要求报告不再即将删除。

后一组包含前一组的条件。本段没规定两组都成立时的优先级或去重办法；不能只凭这一段判定客户端同时发送两种状态。下节构造步骤另有各自条件，不能套入旧 LTE 的 RAN 触发条件。

## 怎样写状态和会话 ID

满足对应的撤公告上报条件时，客户端按 §14.3.3.2 的 **MBMS 承载暂停状态**流程和 §L.3.4 术语映射构造 SIP MESSAGE，正文用 `application/vnd.3gpp.mcptt-mbs-usage-info+xml`。

| 构造条件 | `mbs-session-de-announcement-status` 和 ID | `number-of-reported-sessions` |
| --- | --- | --- |
| 至少一个 MBS 会话即将删除 | 写 `deleting`；每个即将删除的会话带一个 `deleted-mbs-session-id`。若有其他待删除会话的 ID，可带 `other-mbs-session-id`。 | 实际包含的这两种 ID 元素数量之和。 |
| MBS 会话不再即将删除 | 写 `not-deleting`；每个不再即将删除的会话带一个对应的 `deleted-mbs-session-id`。本分支未列上面的另一种 ID 许可。 | 只计实际包含的 `deleted-mbs-session-id`。 |

## 本版有三处不能静默改写

- **回指：** §14B.3.3.2 内层两项回指 §14.2.2.2 第 1 步的 f)、g)，但被点名的步骤没有这两个子项。外层回引的是 §14.3.3.2 的暂停报告流程，那里有 f)、g)。保留两处，不把对照当作已发布的勘误。
- **数量和类型：** §F.2A.2 的 XSD 中，`deleted-mbs-session-id` 可缺失且最多一个；构造条文要求每个匹配会话一项。XSD 将计数字段写为 `xs:integer`，§F.2A.3 的语义段称 `hex binary`。
- **接收侧字段名：** 构造流程和 XSD 写 `deleted-mbs-session-id`；PF 接收流程写 `de-announcement-mbs-session-id`。这些差异不定义别名、兼容编码或优先级。

查[客户端何时上报正在监听或未在监听](mbs-listening-status-client-report.md)，见 §14B.3.3.1 的前两个条件块。

依据：TS 24.379 V19.4.0 [§14B.3.3.1/.2，印刷页 601–602](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=602)、[§14.2.2.2 第 1 步，页 583](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=584)、[§14.3.3.2，页 592–593](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=593)、[§L.3.4，页 814–815](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=815)、[§F.2A.2，页 736](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=737)、[§F.2A.3，页 739](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=740)。[结构化记录](mbs-de-announcement-client-report.json)
