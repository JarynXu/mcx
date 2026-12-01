# 离网 MCPTT 组呼：PROBE、ANNOUNCEMENT 和 ACCEPT 各带什么？

这三种 MONP 消息都由 UE 发给其他 UE。PROBE 查询有没有进行中的组呼，ANNOUNCEMENT 公告正在进行的组呼，ACCEPT 表示发件 UE 接受组呼。表中的 `M` 和 `O` 说明**字段在该消息中是否必带**，不说明何时必须发整条消息。

| 消息 | M：必带字段 | O：表列可选字段 |
| --- | --- | --- |
| `GROUP CALL PROBE` | `Group call probe message identity`；`MCPTT group ID`。 | 无。 |
| `GROUP CALL ANNOUNCEMENT` | `Group call announcement message identity`；`Call identifier`；`Call type`；`Refresh interval`；`Call start time`；`Last call type change time`；`MCPTT group ID`；`SDP`；`Originating MCPTT user ID`；`Last user to change call type`。 | `Confirm mode indication`；`Probe response`。 |
| `GROUP CALL ACCEPT` | `Group call accept message identity`；`Call identifier`；`Call type`；`MCPTT group ID`；`Sending MCPTT user ID`。 | 无。 |

PROBE 有组 ID，表里没有 `Call identifier`。ANNOUNCEMENT 分开记录发起用户和最后改变呼叫类型的用户；ACCEPT 记录本条消息的发送用户。ANNOUNCEMENT 的两个可选字段不代表每次都须有探测响应或等对端发 ACCEPT。什么时候探测、公告或确认，分别见[探测与发起](offnetwork-group-probe-and-start.md)及[接受与周期公告](offnetwork-group-acceptance-and-announcement.md)。

一台 UE 的 ACCEPT 不证明其他 UE 都接受、已送达媒体或已取得话权。这里只列消息表字段，不展开编码及报文构造。

依据：TS 24.379 V19.4.0 [§15.1.2.1、表 15.1.2.1-1 及 §15.1.3.1 定义，印刷页 604](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=605)、[表 15.1.3.1-1 和 §15.1.4.1、表 15.1.4.1-1，页 605](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=606)。[结构化记录](offnetwork-group-monp-message-contents.json)
