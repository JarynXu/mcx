# 用户接听，或本机在 TFG1 到期时发出通告，呼叫类型状态机转到哪里？

在 T0（等待呼叫建立），以下**任一**事件触发同一处理：

- 这次来呼需要 MCPTT 用户应答，且用户已经接受呼叫。
- **基本呼叫控制**的 TFG1（等待呼叫通告）到期，本机因此**发送**了 `GROUP CALL ANNOUNCEMENT`。本分支写的是发送，不是收到别人的通告，也不是只看 TFG1 是否到期。

呼叫**类型**状态机接下来读本机**已保存的当前呼叫类型**：

| 已存类型 | 必须执行的动作 |
|---|---|
| 紧急组呼（EMERGENCY GROUP CALL） | 按 §10.2.3.4.1.1 的值启动 TFG13（紧急组呼隐式降级），进入 T1 |
| 紧迫险情组呼（IMMINENT PERIL GROUP CALL） | 按 §10.2.3.4.1.2 的值启动 TFG14（紧迫险情组呼隐式降级），进入 T3 |
| 基本组呼（BASIC GROUP CALL） | 进入 T2；本分支没有启动这两个隐式降级计时器的步骤 |

因此 TFG1 不是 TFG13 或 TFG14 的别名：前者属于基本呼叫控制，后两者由类型状态机按已存类型选用。[TFG1 到期时，基本呼叫控制如何发送通告](off-network-group-setup-probe-timeout.md)；[若是收到通告，何时留在 T0](off-network-group-call-type-incoming-announcement.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.2.3.4.6 条件 a、b 与步骤 1–3。
