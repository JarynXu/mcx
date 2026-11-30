# 离网 ProSe 中继私用通信：怎样查目标是否在范围内？

离网 MCX 业务须提供手段，让源终端的 MCX 用户以目标终端的 MCX 用户为对端，经**一个或多个 ProSe UE-to-UE 中继**进行私用通信（Private Communication，R-7.15.1-001）。这项能力没有把目标在源终端的直通通信范围外作为前提。该条件只用于 R-7.15.1-003 的替代发现，不能据此判断实际选择的路径。条款未给中继数上限，也不保证走任一条路径都能建立通信。

**用户查询与终端发现分开。** R-7.15.1-002 要求离网 MCX 业务提供机制，让源 MCX 用户查询某个指定的目标 MCX 用户是否在 ProSe 直通通信范围内。R-7.15.1-003 要求 MCX 终端具备以下发现能力：

1. 发现目标 MCX 用户的终端是否在**源终端的直通通信范围**内。
2. 若不在，改为发现目标终端是否在某个 **ProSe UE-to-UE 中继的通信范围**内；该中继须在**源终端的直通通信范围**内。

第 2 项只在目标终端不在直通范围时才是替代分支。目标终端到中继这一段写的是“通信范围”，原文未加“直通”。未得到发现结果不等同于目标终端不在直通范围。条款没有规定如何处理无响应，也没有给出多跳发现、选路或话权控制。

规范性表 A.1（MCPTT，印刷页 78）、B.1（MCVideo，页 89）、C.1（MCData，页 100）各直接列出 R-7.15.1-001 至 -003。§7.15 总标题对应的 NA 不代替这三项。

能收发哪些流、怎样约束切换时的中断，查 [终端间中继的流与切换](off-network-prose-ue-relay-transition.md)。[终端到网络中继](prose-ue-to-network-relay.md)是另一类路径。组通信另查[授权配置、双路包排序和重复识别](off-network-prose-ue-relay-group-communication.md)。

依据：[3GPP TS 22.280 V20.2.0（Release 20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) §7.15.1，印刷页 64 · [来源记录](../../sources.json) · [结构化记录](off-network-prose-ue-relay-private-communication.json)
