# 离网 MCPTT 广播组呼：当前状态没规定怎么处理这个事件，怎么办？

**用当前状态和实际事件一起判断。** 只有规范没有规定当前状态如何处理该事件时，才用下表。依据是 Rel‑19 Stage 3、TS 24.379 V19.4.0 [§10.3.2.4.14.1–.3，印刷页 414](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=415)。

| 本端发生什么 | 何时适用 | 客户端须做什么 | 条款 |
| --- | --- | --- | --- |
| 收到一条 MONP 消息 | 当前状态没有规定如何处理这条 MONP 消息。 | MCPTT 客户端须丢弃该 MONP 消息。 | §10.3.2.4.14.1 |
| 收到来自 MCPTT 用户的指示 | 当前状态没有规定如何处理这项用户指示。 | MCPTT 客户端须忽略该用户指示。 | §10.3.2.4.14.2 |
| 本端一个计时器到期 | 当前状态没有规定如何处理该计时器的到期。 | MCPTT 客户端须忽略这次计时器到期。 | §10.3.2.4.14.3 |

`B4` 的名字虽是“忽略同一呼叫标识”，但收到同 Call ID 的 `GROUP CALL BROADCAST` 已有[处理规则](offnetwork-broadcast-matching-messages.md)：重启 `TFB1`，保持 `B4`。终接端在 `B3` 时，[用户接受、拒绝、`TFB3` 到期](offnetwork-broadcast-b3-outcomes.md)各有步骤；发起 UE 在 `B2` 的[本地 `TFB2` 到期](offnetwork-broadcast-tfb2-retransmission.md)也有专门步骤。这些都不适用兜底。其他入口见[发起与首次接收](offnetwork-broadcast-start.md)和[用户释放或 `TFB1` 到期](offnetwork-broadcast-user-release-and-duration-expiry.md)。

没匹配某一条分支，不能证明规范对该事件没有处理。也不能单凭 Call ID 不匹配、消息重复或格式异常就套用本页。本库没收录不等于规范没规定；这三条不另定义响应消息或状态转移。
