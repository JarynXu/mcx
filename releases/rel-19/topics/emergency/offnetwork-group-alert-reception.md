# MCPTT 离网组紧急告警：什么时候回 ACK，什么时候只重启 TFE1？

**先用入站告警的发起用户 ID 查紧急用户名单。** 不在名单里，客户端登记、发 ACK、启动该用户的 `TFE1`。已经在名单里，可以更新位置，必须重启该用户的 `TFE1`；这一支没有另写发 ACK。两支都保持本端的 `E1` 或 `E2` 状态。

适用于离网 MCPTT 客户端在 `E1: Not in emergency state` 或 `E2: Emergency state` 收到 `GROUP EMERGENCY ALERT`。告警状态机按 MCPTT 组分开；[状态图](offnetwork-group-alert-state-machine.md)把收件画为留在本组原来的状态。两支用来查名单的是收到的 **`Originating MCPTT user ID`**，不是组 ID、本机 ID，也不是报文是否逐字节相同。所谓“首次”指此刻名单未存这个 ID，不要求它从未发送过告警。

## 名单没有这个 ID：登记、发 ACK、启动 TFE1

1. [§12.2.3.3 第 1 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=571)要求把收到的发起用户 ID IE 和位置 IE 存入紧急用户名单。告警报文的[位置 IE 在消息表中是可选项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=612)；本条没有说入站缺位置时怎样填或怎样处置，不能补出默认值、拒绝条件或删除操作。
2. 按 §15.1.17 生成 `GROUP EMERGENCY ALERT ACK`：

   | ACK 字段 | 填什么 |
   | --- | --- |
   | `MCPTT group ID` | **收到的告警**里的组 ID。 |
   | `Sending MCPTT user ID` | **回 ACK 的本客户端**自己的 MCPTT 用户 ID。 |
   | `Originating MCPTT user ID` | **收到的告警**里的发起用户 ID。 |

   [表 15.1.17.1-1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=612)还要求 ACK 的消息类型标识。按 [§10.2.1.1.1](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=382) 发 ACK，完整 MONP 消息作 UDP 负载，发往该组的组播地址，目的端口 `8809`，IP TTL 为 `255`。不是 SIP 响应。
3. 发送后启动 `TFE1`，保持当前状态。注说明每个 `TFE1` 实例对应一个 MCPTT 用户 ID；别用收到甲的告警启动或更新乙的计时。

## 名单已有这个 ID：位置可更新，计时须重启

[§12.2.3.4](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=571)允许用本次收到的 `Location IE` 更新该用户的已存位置，要求**重启该用户关联的 `TFE1`**，并保持当前状态。重启不是位置更新成功后才做，也不需要位置变化才发生。该分支没有再次构造或发送 ACK 的步骤；这不是一条对所有其他过程的禁令。

例：甲发来 A 组的告警，乙已经因自己的告警处在 A 组的 `E2`。乙的名单没有甲时，ACK 写组 A、发送者乙、发起者甲，启动甲的 `TFE1`，乙仍在 `E2`。之后再收到甲的告警且甲还在名单里，乙走重启甲的 `TFE1` 的分支。两次动作都不能证明其他成员已收到，也不把乙自己的紧急状态切换成甲的状态。

本页只讲终接收件。自己怎样首发或按 `TFE2` 重发，查[发起端的首发和重发](offnetwork-group-alert-origination-and-retransmission.md)；[收到显式撤销](offnetwork-group-alert-explicit-cancellation.md)和 [TFE1 到期后的名单处理](offnetwork-group-alert-implicit-cancellation-and-timers.md)是另外的事件。

依据：3GPP TS 24.379 V19.4.0，[§12.2.3.3–.4](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=571)，印刷页 570–571；相关状态机、消息表及载体见正文。[结构化条件](offnetwork-group-alert-reception.json)。
