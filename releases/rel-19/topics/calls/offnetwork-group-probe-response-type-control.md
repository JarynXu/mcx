# 离网 MCPTT 组呼：探测收到公告后，T0 怎样切换？

TS 24.379 V19.4.0，Rel-19 Stage 3，离网 MCPTT 组呼类型控制。MCPTT 客户端处于 T0，已收到作为 GROUP CALL PROBE 回复的 GROUP CALL ANNOUNCEMENT。

| 公告中的 Call type IE | 对本端已保存类型的要求 | 客户端按顺序执行 |
| --- | --- | --- |
| 紧急组呼（`EMERGENCY GROUP CALL`） | 无额外限制 | 将已保存的当前类型设为紧急组呼，再将已保存的 ProSe 每包优先级设为 TS 24.483 对应该离网组呼类型的值。先从同一公告的 Last call type change time IE 更新已保存的变更时间，再从 Last user to change call type IE 更新已保存的最后变更者。按 §10.2.3.4.1.1 的值启动 TFG13，再进入 T1。 |
| 迫近危险组呼（`IMMINENT PERIL GROUP CALL`） | 不是紧急组呼 | 将已保存的当前类型设为迫近危险组呼，再将已保存的 ProSe 每包优先级设为 TS 24.483 对应该离网组呼类型的值。先从同一公告的 Last call type change time IE 更新已保存的变更时间，再从 Last user to change call type IE 更新已保存的最后变更者。按 §10.2.3.4.1.2 的值启动 TFG14，再进入 T3。 |
| 普通组呼（`BASIC GROUP CALL`） | 也是普通组呼 | 先从同一公告的 Last call type change time IE 更新已保存的变更时间，再从 Last user to change call type IE 更新已保存的最后变更者。再进入 T2。本分支没有要求重设类型或优先级，也没有要求启动计时器。 |

发起探测时，本端按[用户探测时的类型选择](./offnetwork-group-type-selection-on-user-probe.md)保存本端时间和用户 ID。收到探测回复后，上表的两项变更记录取自公告。TFG13 和 TFG14 的取值另见[隐式降级计时器计算](./offnetwork-group-implicit-downgrade-timer-calculation.md)。

本条不规定未命中三项条件如何处理，不判定 S 状态、整组呼叫是否建立或媒体是否已接通。公告需要或不需要用户确认时另查 §10.2.3.4.4/.5。

依据：[TS 24.379 V19.4.0 §10.2.3.4.3，印刷页 397–398](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=398)。

若问空闲客户端在 T0 收到公告且需要用户确认，另见[为什么仍留在 T0](./offnetwork-group-announcement-awaiting-user-confirmation.md)（§10.2.3.4.4）。
