# 离网 MCPTT 组呼：隐式降级计时器从哪个时间点算？

**从最后一次改变呼叫类型的时间算，不从组呼建立的时间算。** 客户端须用配置时长减去自本次类型变更以来已过的时间，即 `X − (Y − Z)` 秒。Y 是当前 UTC 秒数，从 1970 年 1 月 1 日 00:00 UTC 起算，不计闰秒。

| 计时器 | X：组配置时长 | Z：取哪条消息里的类型变更时间 |
| --- | --- | --- |
| TFG13（紧急组呼） | `/<x>/<x>/OffNetwork/EmergencyCallCancel` | GROUP CALL ANNOUNCEMENT 或 GROUP CALL EMERGENCY END 中的 Last call type change time IE。 |
| TFG14（迫近危险组呼） | `/<x>/<x>/OffNetwork/ImminentPerilCallCancel` | GROUP CALL ANNOUNCEMENT 或 GROUP CALL IMMINENT PERIL END 中的 Last call type change time IE。 |

X 的叶节点由 TS 24.483 描述。两条都明确取**最后类型变更时间**，不能替换为 TFG6 用的呼叫开始时间。不从这两条补出字段缺失、负剩余时间、时钟偏差或回拨的处理；此处规则只计算时长，计时器何时启动及到期怎样改状态另查。

要查[对应计时器到期后的本端隐式降级](offnetwork-group-implicit-downgrade.md)，按 T1/TFG13 或 T3/TFG14 分流；[T 的记录和状态](offnetwork-group-call-type-control.md)另查。

依据：TS 24.379 V19.4.0 [§10.2.3.4.1.1–.2，印刷页 396](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=397)。[结构化记录](offnetwork-group-implicit-downgrade-timer-calculation.json)
