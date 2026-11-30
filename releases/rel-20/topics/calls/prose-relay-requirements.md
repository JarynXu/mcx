# MCX 终端用哪种 ProSe 中继：尝试经中继入网，还是离网终端间通信？

终端取不到 3GPP 网络服务时，规范**建议它尝试经附近合适的中继接入网络**（UE-to-Network）。两台 MCX 终端在离网场景中通信时，规范**要求支持终端间中继**（UE-to-UE）。前者说的是终端该尝试什么，后者说的是离网必须具备什么功能。两者都不能单凭条文判定某次通信实际经过了中继。

| TS 22.280 V20.2.0 §5.14 | 谁在什么条件下做什么 |
| --- | --- |
| R-5.14-001 | MCX 业务须能使用 TS 22.278 [5] 和 TS 22.468 [6] 定义的 ProSe 中继能力。 |
| R-5.14-002 | **MCX 终端无法从 3GPP 网络获得服务时**，宜尝试使用附近一个或多个合适的 ProSe UE-to-Network 中继。原文是 `should attempt`：建议尝试，不保证一定找到中继或成功接入。此条指向覆盖扩展 §6.18（印刷页 56）。 |
| R-5.14-003 | **离网时**，MCX 终端之间须支持 ProSe UE-to-UE 中继功能。此条指向 §7.15（页 64）；[私用通信](off-network-prose-ue-relay-private-communication.md)和[组通信](off-network-prose-ue-relay-group-communication.md)分列在 §7.15.1 和 §7.15.2。 |
| R-5.14-004 | **MCX 业务**须提供手段，使**机器人中的 MCX 终端**具备 ProSe UE-to-Network 中继能力。这是让该终端能充当中继，不是要求每个机器人都装一台，也不是要求它一直转发。 |

**搜索中继和使用中继不是同一个动作。** R-5.14-002 的 `should` 修饰“尝试使用”。它指向的 §6.18 另有 [R-6.18-003](prose-coverage-extension.md)：当 MCX 终端无法从 3GPP 网络获得服务时，终端**必须搜索**能为该用户已归属的 MCX 业务组提供 MCX 业务的 UE-to-Network 中继。`shall search` 不保证找得到，也不把“尝试使用”改成“必须接入”。

四项均适用于 MCPTT、MCVideo 和 MCData：规范性表 A.1（页 71）、B.1（页 82）和 C.1（页 93）各列出全部四个编号。第 5 章是在网与离网的共用要求，不能据此略掉 R-5.14-002 的无服务条件或 R-5.14-003 的离网条件。

要查实时数据转发的授权和选中继节点的要求，读 [§7.12.1 终端到网络中继](prose-ue-to-network-relay.md)；它不是 R-5.14-002 原文所指的 §6.18。若手里的 R-5.14-002 或 -003 说的是**降噪**，先看规范号：[TS 22.179 §5.14](mcptt-voice-quality-mos-lqo.md) 与本页所读的 TS 22.280 §5.14 含义不同。

依据：[3GPP TS 22.280 V20.2.0（Rel‑20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) §5.14（印刷页 26）。[来源记录](../../sources.json) · [结构化记录](prose-relay-requirements.json)
