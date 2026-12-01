# 离网 MCPTT 组呼：探测、公告、接受与模式结束的 MONP 字段

## 探测、公告和接受

这三种 MONP 消息都由 UE 发给其他 UE。PROBE 查询有没有进行中的组呼，ANNOUNCEMENT 公告正在进行的组呼，ACCEPT 表示发件 UE 接受组呼。表中的 `M` 和 `O` 说明**字段在该消息中是否必带**，不说明何时必须发整条消息。

| 消息 | M：必带字段 | O：表列可选字段 |
| --- | --- | --- |
| `GROUP CALL PROBE` | `Group call probe message identity`；`MCPTT group ID`。 | 无。 |
| `GROUP CALL ANNOUNCEMENT` | `Group call announcement message identity`；`Call identifier`；`Call type`；`Refresh interval`；`Call start time`；`Last call type change time`；`MCPTT group ID`；`SDP`；`Originating MCPTT user ID`；`Last user to change call type`。 | `Confirm mode indication`；`Probe response`。 |
| `GROUP CALL ACCEPT` | `Group call accept message identity`；`Call identifier`；`Call type`；`MCPTT group ID`；`Sending MCPTT user ID`。 | 无。 |

PROBE 有组 ID，表里没有 `Call identifier`。ANNOUNCEMENT 分开记录发起用户和最后改变呼叫类型的用户；ACCEPT 记录本条消息的发送用户。ANNOUNCEMENT 的两个可选字段不代表每次都须有探测响应或等对端发 ACCEPT。什么时候探测、公告或确认，分别见[探测与发起](offnetwork-group-probe-and-start.md)及[接受与周期公告](offnetwork-group-acceptance-and-announcement.md)。

一台 UE 的 ACCEPT 不证明其他 UE 都接受、已送达媒体或已取得话权。这里只列消息表字段，不展开编码及报文构造。

依据：TS 24.379 V19.4.0 [§15.1.2.1、表 15.1.2.1-1 及 §15.1.3.1 定义，印刷页 604](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=605)、[表 15.1.3.1-1 和 §15.1.4.1、表 15.1.4.1-1，页 605](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=606)。[结构化记录](offnetwork-group-monp-message-contents.json)

## 结束组呼中的迫近危险或紧急模式

这两种 MONP 消息都由一台 UE 发给其他 UE。它们表示**对应模式结束**，不是释放整通组呼。

两张表都必带 `Call identifier`、`Last call type change time`、`Last user to change call type`、`MCPTT group ID`、`Originating MCPTT user ID`，再加各自的消息标识，共六项。两张表都未列出可选字段。

| 消息 | 各自的消息标识（必带） | 用途 |
| --- | --- | --- |
| `GROUP CALL IMMINENT PERIL END` | `Group call imminent peril end message identity` | 表示组呼中的迫近危险模式结束。 |
| `GROUP CALL EMERGENCY END` | `Group call emergency end message identity` | 表示组呼中的紧急模式结束。 |

最后改变呼叫类型的用户和组呼发起用户是两个字段。不能从消息的发送方向推定发件 UE 一定是其中一方。表里没有规定何时发送，也不能用一条已发的消息证明其他 UE 都收到、已退出相应模式、已撤销告警或已终止媒体。

两张表的 `Last call type change time` 在 Type/Reference 列都印作 §15.2.16。印刷页 620 的 §15.2.16 标题是 `Probe response`，§15.2.15 的标题才是 `Last call type change time`。这里保留表列字段名和必带性，不改写原表的引用编号。 [对照：印刷页 620](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=621)。

依据：TS 24.379 V19.4.0 [§15.1.14.1 定义，印刷页 609](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=610)；[表 15.1.14.1-1、§15.1.15.1 和表 15.1.15.1-1，印刷页 610](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=611)。

显式紧急降级的发起、重发与接收条件另见[离网 MCPTT 组呼：显式紧急降级](offnetwork-group-emergency-explicit-downgrade.md)。
