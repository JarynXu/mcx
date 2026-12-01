# 在网广播发起时，哪些组通信可以终止？

**要看广播在哪类组上传送。** 两条要求的触发点都是发起广播组通信，不是广播送达或结束。原文都写 `shall optionally support`，规定的是可选支持的终止能力，不要求每次发起都终止其他通信。

| 广播发在哪类组 | 同一 MCX 业务内可终止的通信 | TS 22.280 V20.2.0，印刷页 35 |
| --- | --- | --- |
| 组广播组（Group-Broadcast Group，例如公告组） | 从属组的全部组通信，或其中一部分。 | R-6.5.2-001 |
| 用户广播组（User-Broadcast Group，例如系统通信） | 涉及该用户层级内用户的全部组通信，排除 MCX 业务紧急组通信（MCX Service Emergency Group Communications）。 | R-6.5.3-001 |

组广播组这一条没写怎样选出要终止的通信，也没写用户广播组那条的紧急通信排除条件。只看到广播发起，不能判断功能已启用或哪路通信已经终止；这两条 Stage 1 要求也不规定结束通信的信令。

**MCPTT 和 MCVideo 均列两项，但仍是可选能力。** 规范性表 A.1（页 73）、B.1（页 84）在两节各列对应编号；MCData 的 C.1（页 95）在两节各标 `NA`。不适用不是禁止实现。

查这条广播本身发给谁、能否按地理区域发，见[在网广播的接收范围](on-network-broadcast-group-recipients-and-area.md)。查发起者离开、时长或剩余参加者人数，见[在网通信的其他终止条件](on-network-communication-termination-criteria.md)。

依据：[3GPP TS 22.280 V20.2.0（Rel-20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) 第 6 章（在网，印刷页 31）、§6.5.2、§6.5.3（页 35）及规范性表 A.1/B.1/C.1 · [来源记录](../../sources.json) · [结构化记录](on-network-broadcast-group-termination.json)
