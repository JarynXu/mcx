# MCPTT 离网组紧急告警：TFE1 到期清谁，TFE2 到期发什么？

**本组处于 E1 或 E2 时，接收端为已存用户计的 TFE1 到期，须从紧急用户名单移除这个用户的 ID 和关联位置，本端状态不变。发起端在 E2 时，自己的 TFE2 到期，须重发告警。**

## 没收到撤销，也能从名单移除用户吗？

能。[§12.2.3.7](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=572) 的触发条件是：本组的告警状态机在 `E1: Not in emergency state` 或 `E2: Emergency state`，且**与某个已存 MCPTT 用户 ID 关联的 TFE1 到期**。客户端须移除这个 ID 和关联位置，并保持本端当前状态。本分支没有生成或发送 `GROUP EMERGENCY ALERT CANCEL` 或 ACK 的步骤。

例如，乙正处在 E2，也记录了甲在同一组发来的告警。甲对应的 TFE1 到期后，乙移除甲的记录，自己仍在 E2。这不能证明甲已经主动撤销，也不表示全组的告警都结束了。若乙实际收到甲的撤销报文，且甲仍在乙的名单，才是[收到显式 CANCEL 的处理](offnetwork-group-alert-explicit-cancellation.md)，其中列有发送 CANCEL ACK 的步骤。

## 两个定时器各管什么？

[表 B.3.4-1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=718) 的时间单位是秒；“最大值”是计时长度的上限，两项都可配置。表中所说的 ALERT 和 CANCEL 分别是 `GROUP EMERGENCY ALERT` 和 `GROUP EMERGENCY ALERT CANCEL`。

| 定时器 | 默认值／最大值 | 启动 | 正常停止 | 到期 |
| --- | --- | --- | --- | --- |
| TFE1（接收端，按名单用户） | 30 秒／60 秒 | 收到 ALERT，发起者不在名单时启动；已在名单时重启其 TFE1 | 收到名单中该发起者的 CANCEL | 从本端名单移除对应 ID 和关联位置，本端 E 状态不变 |
| TFE2（告警发起端） | 5 秒／10 秒 | 发送 ALERT | 发送 CANCEL | 本端在 E2 时重新生成并发送 ALERT，再启动 TFE2，保持 E2 |

收件的 ID 判据见[首次接收和再次接收](offnetwork-group-alert-reception.md)，发件侧见[首发和 E2 重发](offnetwork-group-alert-origination-and-retransmission.md)。不能把默认值 30 秒除以 5 秒，就说“重发六次后必须停止”：TFE1 维护接收端的一条记录，TFE2 安排发起者的下一次重发，表中没有重发次数。

表 B.3.4-1 把 TFE1 和 TFE2 的取值分别指向 UE 初始配置的 `/<x>/OffNetwork/Timers/TFE1`、`/<x>/OffNetwork/Timers/TFE2`。这是 TS 24.379 引用 TS 24.483 时列出的路径，不是某台 UE 的实配值。

依据：3GPP TS 24.379 V19.4.0，[§12.2.3.7](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=572)，印刷页 571；[表 B.3.4-1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=718)，印刷页 717。[结构化条件](offnetwork-group-alert-implicit-cancellation-and-timers.json)。
