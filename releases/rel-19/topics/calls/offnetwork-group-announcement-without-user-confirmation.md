# 离网 MCPTT 组呼：收到无需用户确认的公告，T0 怎样切换？

TS 24.379 V19.4.0，Rel-19 Stage 3。空闲的离网 MCPTT 客户端处于 T0，收到 GROUP CALL ANNOUNCEMENT，且不需要 MCPTT 用户确认。

客户端须先用公告的 Last call type change time IE 设置已保存的最近类型变更时间，再用同一公告的 Last user to change call type IE 记录最后变更者。这两步列在下列类型分支之前。

| 公告中的 Call type IE | 客户端按顺序执行 |
| --- | --- |
| `EMERGENCY GROUP CALL` | 保存紧急组呼类型，再保存 TS 24.483 对应该类离网组呼的 ProSe 每包优先级。按 §10.2.3.4.1.1 的值启动 TFG13 后进入 T1。 |
| `IMMINENT PERIL GROUP CALL` | 保存迫近危险组呼类型，再保存 TS 24.483 对应该类离网组呼的 ProSe 每包优先级。按 §10.2.3.4.1.2 的值启动 TFG14 后进入 T3。 |
| `BASIC GROUP CALL` | 保存普通组呼类型，再保存 TS 24.483 对应该类离网组呼的 ProSe 每包优先级。进入 T2。本分支未指定启动计时器。 |

三个分支都未另设已保存类型条件。两个计时器的取值见[隐式降级计时器计算](./offnetwork-group-implicit-downgrade-timer-calculation.md)。

[需要用户确认](./offnetwork-group-announcement-awaiting-user-confirmation.md)的公告另查 §10.2.3.4.4：按公告类型先设类型和优先级，再记两项变更记录，仍留在 T0。[作为组呼探测回复](./offnetwork-group-probe-response-type-control.md)的公告另查 §10.2.3.4.3；该条迫近危险和普通分支另检查本端已保存类型。

本条不规定未知或缺失 Call type IE 的处理，不证明基本呼叫控制 S 的状态、整组呼叫已建立、媒体已接通或用户已接受。

依据：[TS 24.379 V19.4.0 §10.2.3.4.5，印刷页 398–399](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=399)。
