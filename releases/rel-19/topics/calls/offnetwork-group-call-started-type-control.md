# 离网 MCPTT 组呼：用户接受或本端发出公告后，T0 怎样切换？

TS 24.379 V19.4.0，Rel-19 Stage 3。离网 MCPTT 客户端处于 T0，且符合以下任一条件：需要 MCPTT 用户确认时，用户已接受呼叫；或者基本呼叫控制的 TFG1（等待呼叫公告）到期时，本端已发送 GROUP CALL ANNOUNCEMENT。

客户端读取**本端已保存的呼叫类型**，不是新收到的 Call type IE。

| 已保存类型 | 客户端须执行 |
| --- | --- |
| `EMERGENCY GROUP CALL` | 按 §10.2.3.4.1.1 的值启动 TFG13，再进入 T1。 |
| `IMMINENT PERIL GROUP CALL` | 按 §10.2.3.4.1.2 的值启动 TFG14，再进入 T3。 |
| `BASIC GROUP CALL` | 进入 T2。本分支没有规定启动计时器。 |

[需要用户确认时收到公告](./offnetwork-group-announcement-awaiting-user-confirmation.md)只是准备：记录类型等信息，仍留在 T0。[无需用户确认时收到公告](./offnetwork-group-announcement-without-user-confirmation.md)另按 §10.2.3.4.5。两个降级计时器的取值见[计时器计算](./offnetwork-group-implicit-downgrade-timer-calculation.md)。

仅看提示、收到公告或 TFG1 到期不足以命中本条。本条不规定重设保存的类型、优先级或变更记录，也不证明基本呼叫控制 S 的状态、其他端已建立呼叫或媒体已接通。

依据：[TS 24.379 V19.4.0 §10.2.3.4.6，印刷页 399](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=400)。

若用户在呼叫进行中请求升为紧急或迫近危险组呼，另查[本端升级条件](./offnetwork-group-originating-user-local-upgrade.md)（§10.2.3.4.7.1）。
