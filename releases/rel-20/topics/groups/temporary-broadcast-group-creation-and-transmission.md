# 临时广播组：用哪些组或用户创建，谁能发送？

在网 MCX 业务须让获授权的 MCX 用户创建临时广播组。**按输入区分三种创建要求；建成后，业务只允许创建者在该组上发送。**

| 创建所用的输入 | 创建的组 | TS 22.280 §6.6.3 |
| --- | --- | --- |
| 本业务内的多个 MCX 业务组 | 临时组广播组（Group-Broadcast Group） | -001 |
| 本业务内的多个 MCX 用户 | 临时用户广播组（User-Broadcast Group） | -001a |
| 本业务内的多个 MCX 业务组加多个 MCX 用户 | 临时广播组（Broadcast Group） | -001b |

混合输入中的**组和用户各为多个**。-001b 没有把一组加一人、一组加多人或多组加一人列为该条的业务义务，也没有规定这些组合应被拒绝。

**谁能发送？** -002 只允许临时广播组的创建者在该组上发送（transmit）。拥有创建授权不等于已经建组；只有创建者能发送也不说明谁能接收。查一般的[在网广播组通信送达范围](on-network-broadcast-group-recipients-and-area.md)，要另按 §6.5.1 的条件和适用表判断，不能把输入名单当成某次通信已送达的名单。

A.1（MCPTT，印刷页 73）、B.1（MCVideo，页 84）和 C.1（MCData，页 95）三张规范性适用表均列这四项。§6.5.1 的 MCData 行标为 `NA`，不影响 §6.6.3 对 MCData 的明列要求。

- 查[用户档里的创建请求权限](../identity/user-profile-broadcast-group-creation-requests.md)，用 TS 24.484 V20.1.0 Stage 3。它回答谁有权发送请求，不能据此断定组已创建、可按混合输入创建，或该用户有权在组上发送。
- 查[广播组能不能作为按组重组的输入](group-regroup-inputs-and-notifications.md)，用 §6.6.2.2。广播组可作为一种输入，不代表临时广播组能绕过 -011 对临时组的限制。

依据：[3GPP TS 22.280 V20.2.0 原文](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip)，第 6 章在网业务（印刷页 31）、§6.6.3 R-6.6.3-001、-001a、-001b、-002（页 37）。[结构化记录](temporary-broadcast-group-creation-and-transmission.json) · [来源目录](../../sources.json)
