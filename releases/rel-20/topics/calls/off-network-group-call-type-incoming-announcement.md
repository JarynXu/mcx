# 离网终端收到组呼通告，为什么有时还留在 T0？

空闲 MCPTT 客户端在 T0（等待呼叫建立）收到 `GROUP CALL ANNOUNCEMENT` 时，**是否需要本地用户应答，决定了呼叫类型状态机是继续等，还是当场转态。** 两个分支都要保存通告里的信息：

- 按 `Call type` 保存当前呼叫类型，并把当前 ProSe 逐包优先级设为该类型在 TS 24.483 中的对应值。
- 从 `Last call type change time`、`Last user to change call type` 分别取出上次改类型的时间和用户。第二个值取自专门的信息元素，不是直接填这条通告的发送者。

| 来呼类型 | 需要用户应答 | 不需要用户应答 |
|---|---|---|
| 紧急（EMERGENCY GROUP CALL） | 留在 T0 | 启动隐式降级计时器 TFG13，进入 T1 |
| 紧迫险情（IMMINENT PERIL GROUP CALL） | 留在 T0 | 启动隐式降级计时器 TFG14，进入 T3 |
| 基本（BASIC GROUP CALL） | 留在 T0 | 进入 T2；本分支没有启动 TFG13 或 TFG14 的步骤 |

例如，终端若须等用户接听，收到紧急组呼通告时，就已保存紧急类型和相应优先级；**此刻仍在 T0**。等到[用户接受，才按已存类型启动 TFG13 并进入 T1](off-network-group-call-type-on-start.md)。TFG13、TFG14 的启动值分别见 §10.2.3.4.1.1、§10.2.3.4.1.2。

这里的 T0–T3 属于呼叫**类型**状态机。要判断是否发送 `GROUP CALL ACCEPT`，看[基本呼叫控制对来呼和确认模式的处理](off-network-group-setup-incoming-announcement.md)，不是只看 T 状态。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.2.3.4.4 步骤 1–6、§10.2.3.4.5 步骤 1–5。
