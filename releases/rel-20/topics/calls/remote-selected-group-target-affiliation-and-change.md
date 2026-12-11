# 远程换组时，目标客户端要先归属新组，还是直接切换？

看目标 MCPTT 客户端收到的 SIP MESSAGE。其 `application/vnd.3gpp.mcptt-info+xml` 正文里，`<mcptt-calling-group-id>` 指明要切到哪个组；`<affiliation-required>` 决定本次切换是否要先取得归属结果。

| 收到的要求 | 目标客户端如何处理 |
|---|---|
| `<affiliation-required>` 是 `true` | 必须按 §9.2.1.2 [请求归属到指定组](../groups/mcptt-client-publish-group-affiliation-change.md)。如果尚未调用 §9.2.1.3 的[归属状态查询流程](../groups/mcptt-client-determines-user-group-affiliation.md)，还须调用该流程。 |
| 没有 `<affiliation-required>` 元素 | 直接进入步骤 2，切换到指定组，并判断切换动作是否成功。 |
| 显式写成 `false` | 步骤 2 的原文列出的是“`true` 且归属成功”或“元素不存在”。没有把显式 `false` 列进这两条路径，也没有为它另定处理结果。 |

**怎么知道归属成功？** 对于 `true`，客户端要等到 SIP NOTIFY 中的 `<p-id>` 与步骤 1a 所发 SIP PUBLISH 的 `<p-id>` 相同，再据通知判断来件所指组的归属是否成功。标识匹配只说明这是对应的通知，不表示归属成功。只有归属成功，才进入步骤 2，切换本机选定组并判断切换本身是否成功。需要归属却失败时，不进入这条切换分支，按[目标客户端的结果 MESSAGE](remote-selected-group-target-outcome-message.md)报告失败。

[发起客户端的权限检查](remote-group-selection-client-authorization.md)发生在发请求前，不能代替目标客户端的归属判断。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.4.2.2 接收条件、步骤 1a–c、2a–b 和 3e(ii)C。
