# MCPTT 离网组紧急告警：本端什么时候切换 E1 和 E2？

**先确定是哪一个 MCPTT 组，再看本 UE 的状态。** E1 是起始状态。图把本端发告警画为 E1 到 E2，把本端撤销画为 E2 到 E1。收到别人的告警可以更新名单，不能据此把本端判为 E2。

## 图中的状态和箭头

[§12.2.2.3](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=570) 把 E1 定义为 `Not in emergency state`（起始状态），把 E2 定义为 `Emergency state`，对应**本 UE 已发送** `GROUP EMERGENCY ALERT` 的状态。例如，同一 UE 在 A 组为 E2，在 B 组为 E1。它在 B 组进入收到告警的处理分支后，B 组仍在 E1；不能用 A 组的 E2 代替 B 组的状态。

[图 12.2.2.2-1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=570) 画的是主要状态和转移。回到同一个状态的箭头不等于没有动作。

| 图中的事件 | 图中的去向 | 执行条件及动作 |
| --- | --- | --- |
| 用户侧发告警 | E1 → E2 | [首发](offnetwork-group-alert-origination-and-retransmission.md) |
| 用户侧撤销告警 | E2 → E1 | [本端发 CANCEL](offnetwork-group-alert-explicit-cancellation.md) |
| 收到 `GROUP EMERGENCY ALERT` | E1 → E1，E2 → E2 | [收告警或再次收告警](offnetwork-group-alert-reception.md) |
| 收到 `GROUP EMERGENCY ALERT CANCEL` | E1 → E1，E2 → E2 | [接收端处理 CANCEL](offnetwork-group-alert-explicit-cancellation.md) |
| TFE1 到期 | E1 → E1，E2 → E2 | [本地名单项到期](offnetwork-group-alert-implicit-cancellation-and-timers.md) |
| TFE2 到期 | 只画了 E2 → E2 | [E2 下重发](offnetwork-group-alert-origination-and-retransmission.md) |

图中用户侧的发告警、撤销标签没有列出准入条件；查具体过程才能确定本次事件会不会进入该分支。图也没有给出 E1 下 TFE2 到期的处理，不能补一条 E1 的定时器转移。

## 状态机带哪些信息？

[§12.2.2.2](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=570) 列出两项关联信息：该 MCPTT 组的已存紧急状态，以及本客户端的已存组织名称（第二项原文写作 `MCPPT client`）。这两项描述的是与状态机关联的信息，不是告警报文的字段表。

该条注说，离网 MCPTT 组呼和私呼过程都会引用这个告警状态机。注没有写在哪一步引用，也没有说明告警状态改变会启动、升级或释放通话。

依据：3GPP TS 24.379 V19.4.0，[§12.2.2.2 的图引入](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=569)及[图 12.2.2.2-1、§12.2.2.2–.3](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=570)，印刷页 568–569。[结构化条件](offnetwork-group-alert-state-machine.json)。
