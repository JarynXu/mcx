# 离网 MCPTT 组呼：收到需要用户确认的公告，仍留在 T0

TS 24.379 V19.4.0，Rel-19 Stage 3。空闲的离网 MCPTT 客户端处于 T0，收到 GROUP CALL ANNOUNCEMENT，且需要 MCPTT 用户确认。

客户端按公告的 Call type IE 保存呼叫类型和优先级。三个分支都不要求本端原来保存了某个类型。

| 公告中的 Call type IE | 客户端须先设保存的类型，再设保存的 ProSe 每包优先级 |
| --- | --- |
| `EMERGENCY GROUP CALL` | 紧急组呼；TS 24.483 对应的离网 MCPTT 紧急组呼优先级。 |
| `IMMINENT PERIL GROUP CALL` | 迫近危险组呼；TS 24.483 对应的离网 MCPTT 迫近危险组呼优先级。 |
| `BASIC GROUP CALL` | 普通组呼；TS 24.483 对应的离网 MCPTT 普通组呼优先级。 |

客户端须先从公告的 Last call type change time IE 设置已保存的最近类型变更时间，再从同一公告的 Last user to change call type IE 记录最后变更者，然后留在 T0。 这三步不列在某个类型分支内。

本条不要求启动降级计时器，也不说明用户已确认或接受、基本呼叫控制 S 的状态、组呼已建立或媒体已接通。不从本条推断未知 Call type IE 的处理。 如果公告是[组呼探测的回复](./offnetwork-group-probe-response-type-control.md)，另查 §10.2.3.4.3 的条件；[无需用户确认时](./offnetwork-group-announcement-without-user-confirmation.md)另查 §10.2.3.4.5。

依据：[TS 24.379 V19.4.0 §10.2.3.4.4，印刷页 398](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=399)。

用户后来接受时，查[按保存类型启动计时器和切换 T 状态](./offnetwork-group-call-started-type-control.md)（§10.2.3.4.6）。
