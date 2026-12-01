# MCX 覆盖扩展：离网终端要搜索什么，ProSe 中继要转发什么？

离网的是 MCX 终端，使用的仍是在网 MCX 业务。§6.18 的 UE-to-Network 中继接向在网业务；离网终端间的 UE-to-UE 中继另见 [§7.15.1 私用通信](off-network-prose-ue-relay-private-communication.md)和 [§7.15.2 组通信](off-network-prose-ue-relay-group-communication.md)。

若只问[当前未连接服务网络的终端由中继获得什么业务](on-network-ue-to-network-relay-service.md)，查 §6.4.8。这里的搜索条件是“无法从 3GPP 网络获得服务”，不要用“当前未连接”替换。

| TS 22.280 V20.2.0 §6.18（印刷页 56） | 谁在什么条件下做什么 |
| --- | --- |
| R-6.18-001 | 支持 ProSe 且获准担任 UE-to-Network 中继的终端，须在获授权的前提下（`if authorized`）支持 MCX 终端与在网 MCX 业务之间的双向转发。信令走控制面，数据走用户面。 |
| R-6.18-002 | 获准担任 MCX 业务中继的 UE-to-Network 中继，须在 **ProSe 接口**通告它**当前正在中继**的 MCX 业务（组）。判断依据是它当前中继哪些业务（组），不是只看授权名单。 |
| R-6.18-003 | 无法从 3GPP 网络获得服务的 MCX 终端，**必须搜索**能为该用户已归属的 MCX 业务组提供 MCX 业务的 ProSe UE-to-Network 中继（`shall search`）。 |
| R-6.18-004 | 获准在 MCX 终端和在网 MCX 业务之间做覆盖扩展中继的 ProSe UE-to-Network 中继，须提供机制，让离网 MCX 终端经在网业务归属到一个或多个 MCX 业务组。 |
| R-6.18-005 | 已让 MCX 终端经在网业务归属到某个 MCX 业务组的中继，随后须支持**这同一业务组**的信令（控制面）和数据（用户面）在该终端与在网业务之间双向转发。条文要求的是促成该次归属的中继。 |
| R-6.18-006 | 获准在 MCX 终端与在网业务之间双向转发信令（控制面）和数据（用户面）的 ProSe UE-to-Network 中继，须提供机制，让离网 MCX 终端经在网 MCX 业务**发起和/或接收**私用通信（`initiate and/or receive`）。本条没有把组归属列作前提。 |

**搜索义务不等于使用义务。** [§5.14 R-5.14-002](prose-relay-requirements.md)说终端宜尝试使用附近一个或多个合适的中继（`should attempt`）；§6.18 R-6.18-003 的强制要求是搜索符合业务组条件的中继。这两条都不保证搜到或接入。R-6.18-004 要求提供组归属机制。R-6.18-005 另外要求促成归属的中继随后支持该组的双向转发。R-6.18-006 单列私用通信，不应拼成组归属后的固定流程。

这六项在 MCPTT、MCVideo 和 MCData 的规范性适用表中均直接列出：A.1（页 77）、B.1（页 88）、C.1（页 99）。这些是 Stage 1 要求。它们未规定发现消息、授权发放流程或选路算法。查实时数据的转发授权和节点选择，读 [§7.12.1](prose-ue-to-network-relay.md)。

依据：[3GPP TS 22.280 V20.2.0（Rel-20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) §6.18（印刷页 56）。[来源记录](../../sources.json) · [结构化记录](prose-coverage-extension.json)
