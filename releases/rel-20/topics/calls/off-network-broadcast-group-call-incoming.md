# 离网广播组呼到达时，终止端何时等用户、何时直接入呼？

终止端在 **B1** 收到 `GROUP CALL BROADCAST`，且消息中的**呼叫标识**与任何正在进行的广播组呼都不匹配，才走这里的来呼流程。终止端须保存收到的呼叫标识、呼叫类型（作为收到的当前类型）、SDP、发起者 MCPTT 用户 ID 和 MCPTT 组 ID。用来判定是否匹配的是呼叫标识，不是组 ID。

| 终止 UE 的来呼配置 | 客户端须执行的动作 | 转入状态 |
|---|---|---|
| 需要本地用户应答 | 启动 TFB3（等待用户），通知 MCPTT 用户 | B3，等待用户动作 |
| 不需要本地用户应答 | 按已存 SDP 建立媒体会话；按 TS 24.380 §7.2 以终止方话权参与者启动话权控制；启动 TFB1（最长持续时间） | B2，广播组呼进行中 |

进了 B3 后，再看[用户接听、拒绝或等到超时](off-network-broadcast-group-call-user-decisions.md)。这里说的应答是本地用户的决定，§10.3.2.4.2 没有要求发送 `GROUP CALL ACCEPT`。如果收到的是 `GROUP CALL ANNOUNCEMENT`，应查[基本组呼的 S 状态流程](off-network-group-setup-incoming-announcement.md)，不能套用这里的 B 状态。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.3.2.4.2 步骤 1–7。
